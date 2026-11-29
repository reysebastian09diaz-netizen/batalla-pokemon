<script setup>
import { ref, onMounted } from 'vue'

const p1 = ref(null)
const p2 = ref(null)
const hp1 = ref(100)
const hp2 = ref(100)
const mensaje = ref('¡Avance Batalla Pokémon listo!')

// Carga dos Pokémon aleatorios de la PokéAPI
const cargarBatalla = async () => {
  const id1 = Math.floor(Math.random() * 150) + 1
  const id2 = Math.floor(Math.random() * 150) + 1

  const res1 = await fetch(`https://pokeapi.co/api/v2/pokemon/${id1}`)
  const res2 = await fetch(`https://pokeapi.co/api/v2/pokemon/${id2}`)

  p1.value = await res1.json()
  p2.value = await res2.json()
  hp1.value = p1.value.stats[0].base_stat
  hp2.value = p2.value.stats[0].base_stat
  mensaje.value = `¡${p1.value.name.toUpperCase()} vs ${p2.value.name.toUpperCase()}!`
}

// Ataque básico de prueba para el avance
const atacar = () => {
  if (hp2.value > 0) {
    hp2.value = Math.max(0, hp2.value - 15)
    mensaje.value = `${p1.value.name.toUpperCase()} atacó (-15 HP)`
  }
}

onMounted(cargarBatalla)
</script>

<template>
  <div class="arena">
    <h1>⚔️ Arena Pokémon (Avance 30%)</h1>
    <p class="estado">{{ mensaje }}</p>

    <div class="combate" v-if="p1 && p2">
      <!-- Jugador 1 -->
      <div class="card">
        <span class="badge">Jugador 1</span>
        <img :src="p1.sprites.front_default" :alt="p1.name" />
        <h2>{{ p1.name }}</h2>
        <p>❤️ HP: {{ hp1 }}</p>
        <button @click="atacar" :disabled="hp2 === 0">Atacar</button>
      </div>

      <div class="vs">VS</div>

      <!-- Jugador 2 -->
      <div class="card">
        <span class="badge">Jugador 2</span>
        <img :src="p2.sprites.front_default" :alt="p2.name" />
        <h2>{{ p2.name }}</h2>
        <p>❤️ HP: {{ hp2 }}</p>
        <button disabled>Esperando turno...</button>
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
  width: 200px;
  text-transform: capitalize;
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
button {
  margin-top: 10px;
  padding: 8px 16px;
  border: none;
  border-radius: 8px;
  background: #22c55e;
  color: white;
  font-weight: bold;
  cursor: pointer;
}
button:disabled {
  background: #64748b;
  cursor: not-allowed;
}
.btn-nuevo {
  margin-top: 25px;
  background: #f59e0b;
}
</style>