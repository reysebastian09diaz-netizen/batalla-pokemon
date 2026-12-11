<script setup>
import { ref, computed, onMounted, nextTick } from 'vue'
import { getdebilidades, getpokemon } from './api/pokeapi.js'

const colores = {
  fire: '#F08030', water: '#6890F0', grass: '#78C850', electric: '#F8D030',
  psychic: '#F85888', ice: '#98D8D8', dragon: '#7038F8', dark: '#705848',
  fairy: '#EE99AC', normal: '#A8A878', fighting: '#C03028', flying: '#A890F0',
  poison: '#A040A0', ground: '#E0C068', rock: '#B8A038', bug: '#A8B820',
  ghost: '#705898', steel: '#B8B8D0'
}

const emojis = {
  normal: '⚪', fire: '🔥', water: '💧', grass: '🌿', electric: '⚡',
  ice: '❄️', fighting: '🥊', poison: '☠️', ground: '🌍', flying: '🪽',
  psychic: '🔮', bug: '🐛', rock: '🪨', ghost: '👻', dragon: '🐉',
  dark: '🌑', steel: '⚙️', fairy: '🧚'
}

// --- Estado Pokédex ---
const pokemon = ref()
const loading = ref(true)
const tipos = ref([])
const debilidades = ref([])
const busqueda = ref('')
const combatienteA = ref(null)
const combatienteB = ref(null)

// --- Estado Batalla ---
const enBatalla = ref(false)
const turno = ref('A')
const logs = ref([])
const seccionBatalla = ref(null)

async function cargarPokemon(idOrName) {
  loading.value = true
  try {
    let data
    if (idOrName === undefined) {
      data = await getpokemon()
    } else {
      const res = await fetch(`https://pokeapi.co/api/v2/pokemon/${idOrName.toString().toLowerCase()}`)
      if (!res.ok) throw new Error('No encontrado')
      data = await res.json()
    }

    pokemon.value = data
    tipos.value = data.types.map(t => t.type.name)
    const urlTipo = data.types[0].type.url
    const deb = await getdebilidades(urlTipo)
    debilidades.value = deb.damage_relations.double_damage_from.map(t => t.name)
  } catch (e) {
    console.error('Error:', e)
    if (idOrName !== undefined) {
      alert('Pokémon no encontrado')
      await cargarPokemon()
    }
  } finally {
    loading.value = false
  }
}

onMounted(() => cargarPokemon())

function pokemonAleatorio() { cargarPokemon() }
function buscarPorInput() { if (busqueda.value.trim()) cargarPokemon(busqueda.value.trim()) }

// --- Selección de Combatientes ---
function crearCombatiente() {
  const p = pokemon.value
  const hp = p.stats.find(s => s.stat.name === 'hp').base_stat
  return {
    id: p.id,
    name: p.name,
    sprite: p.sprites.other.home.front_default,
    types: p.types.map(t => t.type.name),
    stats: p.stats.reduce((acc, s) => (acc[s.stat.name] = s.base_stat, acc), {}),
    hpBase: hp,
    hpActual: hp
  }
}

function asignarA() {
  combatienteA.value = crearCombatiente()
  if (enBatalla.value) iniciarBatalla()
}

function asignarB() {
  combatienteB.value = crearCombatiente()
  if (enBatalla.value) iniciarBatalla()
}

function limpiar(slot) {
  slot === 'A' ? combatienteA.value = null : combatienteB.value = null
  enBatalla.value = false
}

const listosParaBatalla = computed(() => combatienteA.value && combatienteB.value)

// --- Lógica de Batalla ---
const ganador = computed(() => {
  if (!combatienteA.value || !combatienteB.value) return null
  if (combatienteA.value.hpActual <= 0) return combatienteB.value
  if (combatienteB.value.hpActual <= 0) return combatienteA.value
  return null
})

async function iniciarBatalla() {
  if (!listosParaBatalla.value) return

  combatienteA.value.hpActual = combatienteA.value.hpBase
  combatienteB.value.hpActual = combatienteB.value.hpBase

  turno.value = combatienteA.value.stats.speed >= combatienteB.value.stats.speed ? 'A' : 'B'
  const primero = turno.value === 'A' ? combatienteA.value.name : combatienteB.value.name

  logs.value = [
    `Comienza el combate entre ${combatienteA.value.name.toUpperCase()} y ${combatienteB.value.name.toUpperCase()}.`,
    `${primero.toUpperCase()} ataca primero por tener mayor velocidad.`
  ]

  enBatalla.value = true
  await nextTick()
  seccionBatalla.value?.scrollIntoView({ behavior: 'smooth' })
}

function cerrarBatalla() {
  enBatalla.value = false
  window.scrollTo({ top: 0, behavior: 'smooth' })
}

function calcularDano(atacante, defensor, esEspecial) {
  const atk = esEspecial ? atacante.stats['special-attack'] : atacante.stats.attack
  const def = esEspecial ? defensor.stats['special-defense'] : defensor.stats.defense
  const potencia = esEspecial ? 65 : 50
  const random = (Math.floor(Math.random() * 16) + 85) / 100
  const danoBase = (((2 * 50 / 5 + 2) * potencia * (atk / def)) / 50) + 2
  return Math.max(1, Math.floor(danoBase * random))
}

function ejecutarAtaque(esEspecial) {
  if (ganador.value) return

  const atacante = turno.value === 'A' ? combatienteA.value : combatienteB.value
  const defensor = turno.value === 'A' ? combatienteB.value : combatienteA.value
  const tipoAtaque = esEspecial ? 'Ataque Especial' : 'Ataque Físico'

  const dano = calcularDano(atacante, defensor, esEspecial)
  defensor.hpActual = Math.max(0, defensor.hpActual - dano)

  logs.value.unshift(
    `${atacante.name.toUpperCase()} usó ${tipoAtaque} e hizo ${dano} de daño a ${defensor.name.toUpperCase()}.`
  )

  if (defensor.hpActual === 0) {
    logs.value.unshift(`${defensor.name.toUpperCase()} se debilitó. ${atacante.name.toUpperCase()} gana la batalla.`)
  } else {
    turno.value = turno.value === 'A' ? 'B' : 'A'
  }
}

function porcentajeVida(poke) {
  return (poke.hpActual / poke.hpBase) * 100
}

function colorBarraVida(poke) {
  const pct = porcentajeVida(poke)
  if (pct > 50) return '#2ecc71'
  if (pct > 20) return '#f1c40f'
  return '#e74c3c'
}
</script>

<template>
  <main v-if="loading" class="cargando">Cargando datos del Pokémon...</main>

  <main v-else class="pagina-pokemon">
    <header class="encabezado">
      <p>POKÉDEX</p>
      <div class="buscador">
        <input v-model="busqueda" @keyup.enter="buscarPorInput" placeholder="Nombre o #ID (ej. pikachu / 25)" />
        <button @click="buscarPorInput">Buscar</button>
        <button @click="pokemonAleatorio" class="btn-aleatorio">Aleatorio</button>
      </div>
    </header>

    <section class="contenedor-todo">
      <article class="contenedor-pokemon"
        :style="{ background: pokemon.types.length === 2
          ? `linear-gradient(135deg, ${colores[pokemon.types[0].type.name]} 0%, ${colores[pokemon.types[0].type.name]} 50%, ${colores[pokemon.types[1].type.name]} 50%, ${colores[pokemon.types[1].type.name]} 100%)`
          : colores[pokemon.types[0].type.name]
        }">
        <h1>{{ pokemon?.name }}</h1>
        <img :src="pokemon?.sprites?.other?.home?.front_default" :alt="pokemon?.name" />
        <div class="medidas">
          <p>Altura: {{ pokemon.height / 10 }} m</p>
          <p>Peso: {{ pokemon.weight / 10 }} kg</p>
        </div>
      </article>

      <section class="informacion">
        <p class="numero"># {{ String(pokemon.id).padStart(3, '0') }}</p>

        <h2>Tipos del Pokémon</h2>
        <div class="etiquetas">
          <p v-for="tipo in tipos" :key="tipo" class="etiqueta" :style="{ backgroundColor: colores[tipo] }">
            {{ emojis[tipo] }} {{ tipo }}
          </p>
        </div>

        <h2>Debilidades</h2>
        <div class="etiquetas">
          <p v-for="debilidad in debilidades" :key="debilidad" class="etiqueta" :style="{ backgroundColor: colores[debilidad] }">
            {{ emojis[debilidad] }} {{ debilidad }}
          </p>
        </div>
      </section>

      <section class="estadisticas">
        <h2>Estadísticas</h2>
        <div v-for="stat in pokemon.stats" :key="stat.stat.name" class="statistica">
          <p>{{ stat.stat.name }}: {{ stat.base_stat }}/255</p>
          <div class="barra">
            <div class="relleno" :style="{ width: (stat.base_stat / 255 * 100) + '%', backgroundColor: colores[pokemon.types[0].type.name] }"></div>
          </div>
        </div>
      </section>

      <!-- SLOTS DE BATALLA -->
      <div class="slots-batalla">
        <div class="slot" :class="{ lleno: combatienteA }">
          <button v-if="!combatienteA" @click="asignarA">Poner como Combatiente A</button>
          <div v-else class="mini-ficha">
            <img :src="combatienteA.sprite" :alt="combatienteA.name" />
            <span>{{ combatienteA.name }}</span>
            <button @click="limpiar('A')">Quitar</button>
          </div>
        </div>

        <div class="slot" :class="{ lleno: combatienteB }">
          <button v-if="!combatienteB" @click="asignarB">Poner como Combatiente B</button>
          <div v-else class="mini-ficha">
            <img :src="combatienteB.sprite" :alt="combatienteB.name" />
            <span>{{ combatienteB.name }}</span>
            <button @click="limpiar('B')">Quitar</button>
          </div>
        </div>
      </div>

      <button v-if="listosParaBatalla && !enBatalla" class="btn-batalla" @click="iniciarBatalla">
        Iniciar Batalla
      </button>
    </section>

    <!-- ARENA DE BATALLA EN LA PARTE INFERIOR -->
    <section v-if="enBatalla && listosParaBatalla" ref="seccionBatalla" class="arena-batalla">
      <hr class="divisor-batalla" />
      <div class="header-batalla">
        <h2>Arena de Combate</h2>
        <button class="btn-cerrar-arena" @click="cerrarBatalla">Cerrar</button>
      </div>

      <div class="escenario">
        <!-- COMBATIENTE A -->
        <div class="tarjeta-peleador" :class="{ activo: turno === 'A' && !ganador, debilitado: combatienteA.hpActual === 0 }">
          <span class="badge-turno" v-if="turno === 'A' && !ganador">Turno actual</span>
          <h3>{{ combatienteA.name }}</h3>
          <div class="barra-hp-contenedor">
            <div
              class="barra-hp-relleno"
              :style="{ width: porcentajeVida(combatienteA) + '%', backgroundColor: colorBarraVida(combatienteA) }"
            ></div>
          </div>
          <p class="texto-hp">HP: {{ combatienteA.hpActual }} / {{ combatienteA.hpBase }}</p>
          <img :src="combatienteA.sprite" :alt="combatienteA.name" />
          <div class="mini-stats">
            <span>ATK: {{ combatienteA.stats.attack }}</span>
            <span>DEF: {{ combatienteA.stats.defense }}</span>
            <span>VEL: {{ combatienteA.stats.speed }}</span>
          </div>
        </div>

        <div class="vs">VS</div>

        <!-- COMBATIENTE B -->
        <div class="tarjeta-peleador" :class="{ activo: turno === 'B' && !ganador, debilitado: combatienteB.hpActual === 0 }">
          <span class="badge-turno" v-if="turno === 'B' && !ganador">Turno actual</span>
          <h3>{{ combatienteB.name }}</h3>
          <div class="barra-hp-contenedor">
            <div
              class="barra-hp-relleno"
              :style="{ width: porcentajeVida(combatienteB) + '%', backgroundColor: colorBarraVida(combatienteB) }"
            ></div>
          </div>
          <p class="texto-hp">HP: {{ combatienteB.hpActual }} / {{ combatienteB.hpBase }}</p>
          <img :src="combatienteB.sprite" :alt="combatienteB.name" />
          <div class="mini-stats">
            <span>ATK: {{ combatienteB.stats.attack }}</span>
            <span>DEF: {{ combatienteB.stats.defense }}</span>
            <span>VEL: {{ combatienteB.stats.speed }}</span>
          </div>
        </div>
      </div>

      <!-- CONTROLES DE ATAQUE -->
      <div class="controles-batalla">
        <template v-if="!ganador">
          <p class="indicador-turno">
            Turno de <strong>{{ turno === 'A' ? combatienteA.name : combatienteB.name }}</strong>
          </p>
          <div class="botones-ataque">
            <button class="btn-fisico" @click="ejecutarAtaque(false)">Ataque Físico</button>
            <button class="btn-especial" @click="ejecutarAtaque(true)">Ataque Especial</button>
          </div>
        </template>

        <div v-else class="panel-victoria">
          <h3>{{ ganador.name }} es el ganador</h3>
          <button class="btn-reiniciar" @click="iniciarBatalla">Revancha</button>
        </div>
      </div>

      <!-- REGISTRO DE COMBATE -->
      <div class="consola-logs">
        <h4>Registro de Batalla</h4>
        <ul>
          <li v-for="(log, index) in logs" :key="index">{{ log }}</li>
        </ul>
      </div>
    </section>
  </main>
</template>

<style>
body { background-color: #f4f7fb; }
h1 { color: #1f1f1f; text-transform: capitalize; }
h2 { color: #1f1f1f; }

.contenedor-pokemon {
  width: 100%;
  min-height: 390px;
  border-radius: 20px;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  overflow: hidden;
  color: white;
  padding: 20px;
  box-sizing: border-box;
  box-shadow: 0 8px 18px #00000025;
}

.contenedor-todo {
  display: grid;
  grid-template-columns: minmax(260px, 1fr) minmax(240px, 1fr) minmax(260px, 1fr);
  gap: 32px;
  align-items: center;
  max-width: 1200px;
  margin: 0 auto;
  padding: 25px;
}

.pagina-pokemon {
  min-height: 100vh;
  padding-bottom: 50px;
}

.encabezado {
  max-width: 1200px;
  margin: 0 auto;
  padding: 22px 25px 0;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.encabezado p {
  color: #e33535;
  font-size: 28px;
  font-weight: bold;
  letter-spacing: 2px;
}

.contenedor-pokemon h1 { margin: 0 0 5px; color: white; font-size: 32px; }
.contenedor-pokemon img { width: min(250px, 80%); height: 255px; object-fit: contain; }

.medidas {
  display: flex;
  width: 100%;
  justify-content: space-around;
  font-style: italic;
  font-weight: bold;
}

.informacion, .estadisticas { text-align: center; }

.numero {
  color: #e87929;
  font-size: 55px;
  font-weight: bold;
  margin-bottom: 22px;
}

.informacion h2, .estadisticas h2 { margin: 22px 0 12px; }

.etiquetas {
  display: flex;
  justify-content: center;
  flex-wrap: wrap;
  gap: 10px;
}

.etiqueta {
  color: white;
  padding: 7px 12px;
  border-radius: 6px;
  text-transform: capitalize;
  font-size: 14px;
  box-shadow: 0 2px 4px #00000030;
}

.statistica { text-align: left; margin-bottom: 13px; }
.statistica p {
  color: #222;
  font-size: 14px;
  font-weight: bold;
  text-transform: capitalize;
  margin-bottom: 4px;
}

.barra {
  height: 16px;
  border: 1px solid #777;
  border-radius: 10px;
  overflow: hidden;
  background: white;
}

.relleno { height: 100%; border-radius: 10px; }

.cargando {
  min-height: 100vh;
  display: grid;
  place-items: center;
  font-size: 20px;
  color: #333;
}

/* Buscador y slots */
.buscador { display: flex; gap: 8px; align-items: center; }
.buscador input {
  padding: 8px 12px;
  border: 1px solid #ccc;
  border-radius: 6px;
  font-size: 14px;
  min-width: 220px;
}
.buscador button {
  border: none;
  border-radius: 6px;
  padding: 8px 14px;
  background: #e33535;
  color: white;
  cursor: pointer;
  font-size: 14px;
}
.buscador button:hover { background: #bd2020; }
.btn-aleatorio { background: #6c757d; }
.btn-aleatorio:hover { background: #5a6268; }

.slots-batalla {
  display: flex;
  justify-content: center;
  gap: 20px;
  margin-top: 24px;
  flex-wrap: wrap;
}
.slot { width: 140px; text-align: center; }
.mini-ficha {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 6px;
  background: #fff;
  border-radius: 12px;
  padding: 10px;
  box-shadow: 0 4px 12px #00000015;
}
.mini-ficha img { width: 64px; height: 64px; }
.mini-ficha span { text-transform: capitalize; font-weight: 600; }
.mini-ficha button {
  background: #e33535; color: white; border: none;
  border-radius: 4px; padding: 2px 8px; cursor: pointer; font-size: 12px;
}
.btn-batalla {
  display: block; margin: 24px auto 0; padding: 12px 28px;
  font-size: 18px; background: #2ecc71; color: white;
  border: none; border-radius: 8px; cursor: pointer;
}
.btn-batalla:hover { background: #27ae60; }

/* Estilos Arena de Batalla (limpios y minimalistas) */
.divisor-batalla {
  border: none;
  border-top: 1px solid #dce3ec;
  margin: 20px 0 30px;
}

.arena-batalla {
  max-width: 960px;
  margin: 0 auto;
  padding: 0 25px;
}

.header-batalla {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 24px;
}

.header-batalla h2 {
  color: #1f1f1f;
  font-size: 22px;
  margin: 0;
}

.btn-cerrar-arena {
  background: transparent;
  color: #555;
  border: 1px solid #ccc;
  padding: 6px 14px;
  border-radius: 6px;
  cursor: pointer;
  font-size: 14px;
}
.btn-cerrar-arena:hover {
  background: #e9eef5;
}

.escenario {
  display: flex;
  justify-content: space-around;
  align-items: center;
  gap: 20px;
  flex-wrap: wrap;
}

.tarjeta-peleador {
  background: white;
  border-radius: 14px;
  padding: 20px;
  width: 260px;
  text-align: center;
  border: 2px solid #e2e8f0;
  transition: border-color 0.25s ease, opacity 0.25s ease;
  position: relative;
}

.tarjeta-peleador.activo {
  border-color: #2ecc71;
}

.tarjeta-peleador.debilitado {
  opacity: 0.45;
  filter: grayscale(100%);
}

.badge-turno {
  position: absolute;
  top: -11px;
  right: 14px;
  background: #2ecc71;
  color: white;
  font-size: 11px;
  font-weight: 600;
  padding: 3px 10px;
  border-radius: 10px;
}

.tarjeta-peleador h3 {
  text-transform: capitalize;
  margin: 0 0 12px;
  font-size: 20px;
  color: #1f1f1f;
}

.tarjeta-peleador img {
  width: 150px;
  height: 150px;
  object-fit: contain;
  margin: 10px 0;
}

.barra-hp-contenedor {
  width: 100%;
  height: 10px;
  background: #e9eef5;
  border-radius: 6px;
  overflow: hidden;
}

.barra-hp-relleno {
  height: 100%;
  transition: width 0.35s ease, background-color 0.35s ease;
}

.texto-hp {
  font-weight: 600;
  font-size: 13px;
  margin: 6px 0;
  color: #444;
}

.mini-stats {
  display: flex;
  justify-content: space-around;
  font-size: 12px;
  color: #666;
  border-top: 1px solid #f0f3f7;
  padding-top: 10px;
  margin-top: 6px;
}

.vs {
  font-size: 22px;
  font-weight: 700;
  color: #8898aa;
}

.controles-batalla {
  margin: 24px 0;
  text-align: center;
}

.indicador-turno {
  font-size: 16px;
  color: #333;
  margin-bottom: 12px;
  text-transform: capitalize;
}

.botones-ataque {
  display: flex;
  justify-content: center;
  gap: 12px;
}

.botones-ataque button, .btn-reiniciar {
  padding: 10px 20px;
  font-size: 14px;
  font-weight: 600;
  border: none;
  border-radius: 8px;
  color: white;
  cursor: pointer;
}

.btn-fisico { background: #e67e22; }
.btn-fisico:hover { background: #d35400; }
.btn-especial { background: #3498db; }
.btn-especial:hover { background: #2980b9; }
.btn-reiniciar { background: #2ecc71; }
.btn-reiniciar:hover { background: #27ae60; }

.panel-victoria h3 {
  text-transform: capitalize;
  color: #1f1f1f;
  font-size: 20px;
  margin-bottom: 12px;
}

/* Registro con el mismo fondo de la página */
.consola-logs {
  background-color: #f4f7fb;
  border-top: 1px solid #dce3ec;
  padding-top: 16px;
  max-height: 170px;
  overflow-y: auto;
}

.consola-logs h4 {
  color: #444;
  margin: 0 0 10px;
  font-size: 14px;
  font-weight: 600;
}

.consola-logs ul {
  list-style: none;
  padding: 0;
  margin: 0;
  font-size: 13px;
  color: #555;
}

.consola-logs li {
  padding: 6px 0;
  border-bottom: 1px solid #e6ecf3;
}

@media (max-width: 850px) {
  .contenedor-todo { grid-template-columns: 1fr 1fr; }
  .estadisticas { grid-column: 1 / -1; max-width: 520px; width: 100%; justify-self: center; }
}

@media (max-width: 600px) {
  .contenedor-todo { grid-template-columns: 1fr; padding: 18px; gap: 18px; }
  .estadisticas { grid-column: auto; }
  .encabezado { padding: 18px 18px 0; }
  .encabezado p { font-size: 22px; }
  .numero { font-size: 45px; }
}
</style>