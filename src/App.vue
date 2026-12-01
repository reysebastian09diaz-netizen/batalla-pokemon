<script setup>
import { ref, computed, onMounted } from 'vue'

const p1 = ref(null)
const p2 = ref(null)
const hp1 = ref(100)
const hp2 = ref(100)
const turno = ref(1)
const mensaje = ref('Cargando batalla...')

const getStat = (poke, nombre) =>
  poke.stats.find((s) => s.stat.name === nombre)?.base_stat || 50

const cargarBatalla = async () => {
  mensaje.value = 'Buscando Pokémon en PokéAPI...'
  const id1 = Math.floor(Math.random() * 150) + 1
  const id2 = Math.floor(Math.random() * 150) + 1

  const res1 = await fetch(`https://pokeapi.co/api/v2/pokemon/${id1}`)
  const res2 = await fetch(`https://pokeapi.co/api/v2/pokemon/${id2}`)

  const d1 = await res1.json()
  const d2 = await res2.json()

  p1.value = {
    name: d1.name,
    sprite: d1.sprites.front_default,
    hp: getStat(d1, 'hp') * 2,
    atk: getStat(d1, 'attack'),
    def: getStat(d1, 'defense'),
    spd: getStat(d1, 'speed'),
    moves: d1.moves.slice(0, 4).map((m, i) => ({
      name: m.move.name.replace('-', ' '),
      power: 40 + i * 10
    }))
  }

  p2.value = {
    name: d2.name,
    sprite: d2.sprites.front_default,
    hp: getStat(d2, 'hp') * 2,
    atk: getStat(d2, 'attack'),
    def: getStat(d2, 'defense'),
    spd: getStat(d2, 'speed'),
    moves: d2.moves.slice(0, 4).map((m, i) => ({
      name: m.move.name.replace('-', ' '),
      power: 40 + i * 10
    }))
  }

  hp1.value = p1.value.hp
  hp2.value = p2.value.hp
  turno.value = p1.value.spd >= p2.value.spd ? 1 : 2
  mensaje.value = `¡${p1.value.name.toUpperCase()} vs ${p2.value.name.toUpperCase()}! Empieza Jugador ${turno.value}`
}

const atacar = (jugador, move) => {
  if (ganador.value || turno.value !== jugador) return

  const atacante = jugador === 1 ? p1.value : p2.value
  const defensor = jugador === 1 ? p2.value : p1.value
  const dano = Math.max(10, Math.round(((atacante.atk / defensor.def) * move.power) / 2))

  if (jugador === 1) {
    hp2.value = Math.max(0, hp2.value - dano)
  } else {
    hp1.value = Math.max(0, hp1.value - dano)
  }

  mensaje.value = `${atacante.name} usó ${move.name} (-${dano} HP)`
  if (!ganador.value) turno.value = jugador === 1 ? 2 : 1
}

const ganador = computed(() => {
  if (hp1.value <= 0) return p2.value?.name
  if (hp2.value <= 0) return p1.value?.name
  return null
})

onMounted(cargarBatalla)
</script>

<template>
  <div class="arena">
    <h1>⚔️ Arena Pokémon (Avance 70%)</h1>
    <p class="estado">{{ ganador ? `🏆 Ganó ${ganador.toUpperCase()}` : mensaje }}</p>

    <div class="combate" v-if="p1 && p2">
      <div class="card" :class="{ activo: turno === 1 && !ganador }">
        <span class="badge">Jugador 1</span>
        <img :src="p1.sprite" :alt="p1.name" />
        <h2>{{ p1.name }}</h2>
        <p>❤️ HP: {{ hp1 }} / {{ p1.hp }}</p>
        <div class="moves">
          <button
            v-for="m in p1.moves"
            :key="m.name"
            :disabled="turno !== 1 || !!ganador"
            @click="atacar(1, m)"
          >
            {{ m.name }}
          </button>
        </div>
      </div>

      <div class="vs">VS</div>

      <div class="card" :class="{ activo: turno === 2 && !ganador }">
        <span class="badge">Jugador 2</span>
        <img :src="p2.sprite" :alt="p2.name" />
        <h2>{{ p2.name }}</h2>
        <p>❤️ HP: {{ hp2 }} / {{ p2.hp }}</p>
        <div class="moves">
          <button
            v-for="m in p2.moves"
            :key="m.name"
            :disabled="turno !== 2 || !!ganador"
            @click="atacar(2, m)"
          >
            {{ m.name }}
          </button>
        </div>
      </div>
    </div>

    <button class="btn-nuevo" @click="cargarBatalla">🔄 Cambiar Pokémon</button>
  </div>
</template>

<style scoped>
.arena {
  font-family: sans-serif;
  text-align: center;
  padding: 20px;
  background: #1e293b;
  color: white;
  min-height: 100vh;
}
.estado {
  background: #334155;
  padding: 10px;
  border-radius: 8px;
  display: inline-block;
  margin-bottom: 20px;
}
.combate {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 20px;
  flex-wrap: wrap;
}
.card {
  background: #0f172a;
  border: 2px solid #38bdf8;
  border-radius: 16px;
  padding: 20px;
  width: 220px;
  text-transform: capitalize;
}
.card.activo {
  border-color: #facc15;
}
.card img {
  width: 120px;
  height: 120px;
}
.badge {
  background: #38bdf8;
  color: #0f172a;
  font-weight: bold;
  padding: 3px 8px;
  border-radius: 6px;
  font-size: 12px;
}
.vs {
  font-size: 28px;
  font-weight: bold;
  color: #facc15;
}
.moves {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 6px;
  margin-top: 10px;
}
button {
  padding: 7px;
  border: none;
  border-radius: 8px;
  background: #22c55e;
  color: white;
  font-weight: bold;
  cursor: pointer;
  font-size: 12px;
  text-transform: capitalize;
}
button:disabled {
  background: #64748b;
  cursor: not-allowed;
}
.btn-nuevo {
  margin-top: 25px;
  background: #f59e0b;
  padding: 10px 18px;
}
</style>