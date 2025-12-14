<template>
  <div class="zone-lobby-container">
    <h1 class="zone-title">
      Zona Lobby {{ id }} - {{ zone.nombre }}
    </h1>

    <!-- NPCs disponibles -->
    <section class="npc-section">
      <h2>NPCs Disponibles</h2>

      <ul>
        <li v-for="npc  in npcs" :key="npc.id">
          {{ npc.nombre }} - {{ npc.rol }}
          <span v-if="avisosNPC[npc.id]"> (se ira en {{ avisosNPC[npc.id] }}) </span>
          <button class="npc-btn" @click="interactuarNPC(npc.nombre)">
            Hablar
          </button>
        </li>
      </ul>

      <!-- CONTROLES NPC (MISMO DISEÑO) -->
      <div class="npc-controls">
        <input v-model="nombreNPC" placeholder="Nombre del NPC" class="npc-input" />
        <button class="npc-btn" @click="agregarNPCConNombre">
          Agregar Npc Personalizado
        </button>
        <button class="npc-btn" @click="agregarNPCRandom">
          Agregar Npc Visitante
        </button>
      </div>
    </section>

    <!-- Entrenadores online -->
    <section class="trainers-section">
      <h2>Entrenadores Disponibles</h2>

      <!-- SWITCH -->
      <div class="switch-container">
        <label>
          <input type="checkbox" v-model="mostrarEntrenadores" />
          Mostrar Entrenadores
        </label>
      </div>

      <ul v-if="mostrarEntrenadores">
        <li v-for="e in entrenadoresOnline" :key="e.nombre" class="trainer-item">
          <div class="trainer-info">
            <span class="status-dot" :class="e.estado === 'Disponible' ? 'online' : 'offline'"></span>
            <span>
              {{ e.nombre }} - {{ e.estado }}
            </span>
          </div>
          <button class="trainer-btn" @click="inspeccionarEntrenador(e)">
            Inspeccionar
          </button>
        </li>
      </ul>
    </section>

    <!-- Acciones rápidas -->
    <section class="actions-section">
      <button @click="iniciarCaptura">Capturar Pokémon</button>
      <button @click="verMisiones">Ver Misiones</button>
    </section>

    <!-- ESTADO CAPTURA -->
    <p v-if="buscandoPokemon" class="estado-busqueda">
      Buscando Pokémon salvaje...
    </p>

    <p v-if="pokemonEncontrado" class="estado-encontrado">
      ¡Un {{ pokemonEncontrado }} apareció!
    </p>

    <button class="back-btn" @click="volverAlMapa">
      Atrás
    </button>

    <!-- BOTÓN BATALLA SOLO SI HAY POKÉMON -->
    <button v-if="pokemonEncontrado" class="pvp-btn" @click="$router.push('/pvp')">
      ⚔ Batalla Pokémon
    </button>
  </div>
</template>

<script>
import { ref, reactive } from "vue";
import { useRoute } from "vue-router";
import { zonasStore } from "../store";

export default {
  name: "ZoneLobbyView",
  setup() {
    const route = useRoute();
    const id = Number(route.params.id); // ⭐ FASE 3: obtener ID desde URL
    const zone = zonasStore.zonas.find(z => z.id === id);

    /* ================= NPCs ================= */
    const npcs = ref([
      { id: 1, nombre: "Líder del Bosque", rol: "Entrenador" },
      { id: 2, nombre: "Anciano Sabio", rol: "Consejero" },
    ]);

    const nombreNPC = ref("");
    const avisosNPC = reactive({}); // ⭐ usar reactive para FASE 3

    const agregarNPCConNombre = () => {
      if (!nombreNPC.value) return;

      const npc = {
        id: Date.now(),
        nombre: nombreNPC.value,
        rol: "Visitante",
      };

      npcs.value.push(npc);
      nombreNPC.value = "";

      let tiempo = 20;
      avisosNPC[npc.id] = tiempo;

      const interval = setInterval(() => {
        tiempo--;
        avisosNPC[npc.id] = tiempo;
        if (tiempo <= 0) {
          npcs.value = npcs.value.filter(n => n.id !== npc.id);
          delete avisosNPC[npc.id];
          clearInterval(interval);
        }
      }, 1000);
    };

    const agregarNPCRandom = () => {
      const npc = {
        id: Date.now(),
        nombre: "NPC Visitante",
        rol: "Explorador",
      };

      npcs.value.push(npc);

      let tiempo = 5;
      avisosNPC[npc.id] = tiempo;

      const interval = setInterval(() => {
        tiempo--;
        avisosNPC[npc.id] = tiempo;
        if (tiempo <= 0) {
          npcs.value = npcs.value.filter(n => n.id !== npc.id);
          delete avisosNPC[npc.id];
          clearInterval(interval);
        }
      }, 1000);
    };

    /* ================= Entrenadores ================= */
    const entrenadoresOnline = [
      { nombre: "Ash", estado: "Disponible" },
      { nombre: "Misty", estado: "Ocupada" },
    ];

    const mostrarEntrenadores = ref(true);

    /* ================= Captura Pokémon ================= */
    const buscandoPokemon = ref(false);
    const pokemonEncontrado = ref("");

    const pokemonsPorZona = {
      1: ["Pidgey", "Caterpie"],
      2: ["Geodude", "Slugma"],
      3: ["Wingull", "Electrike"],
    };

    const iniciarCaptura = () => {
      buscandoPokemon.value = true;
      pokemonEncontrado.value = "";

      setTimeout(() => {
        const lista = pokemonsPorZona[id] || []; // ⭐ FASE 3: Pokémon según zona
        pokemonEncontrado.value =
          lista[Math.floor(Math.random() * lista.length)];

        setTimeout(() => {
          buscandoPokemon.value = false;
        }, 1000);
      }, 1500);
    };

    const interactuarNPC = npc =>
      alert(`Interactuando con ${npc} en la Zona ${zone.nombre}`);

    const inspeccionarEntrenador = e =>
      alert(`Inspeccionando a ${e.nombre} (${e.estado})`);

    const verMisiones = () =>
      alert(`Mostrando misiones de la Zona ${zone.nombre}`);

    const volverAlMapa = () => {
      zonasStore.desbloquearSiguiente(id);
      window.history.back();
    };

    return {
      id,
      zone,
      npcs,
      avisosNPC,
      nombreNPC,
      agregarNPCConNombre,
      agregarNPCRandom,
      entrenadoresOnline,
      mostrarEntrenadores,
      iniciarCaptura,
      buscandoPokemon,
      pokemonEncontrado,
      interactuarNPC,
      inspeccionarEntrenador,
      verMisiones,
      volverAlMapa,
    };
  },
};
</script>

<style scoped>
/* Todo tu CSS original sin cambios, funciona perfectamente */
.zone-lobby-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 25px;
  padding-top: 40px;
}

.zone-title {
  font-size: 30px;
  color: #4fc3f7;
  text-shadow: 0 0 12px #4fc3f7;
  margin-bottom: 20px;
}

section {
  background: rgba(0, 255, 255, 0.07);
  border: 2px solid rgba(0, 255, 255, 0.35);
  backdrop-filter: blur(10px);
  padding: 20px;
  border-radius: 15px;
  width: 400px;
  box-shadow: 0 0 20px rgba(0, 255, 255, 0.2);
}

h2 {
  color: #29b6f6;
  text-shadow: 0 0 8px #29b6f6;
  margin-bottom: 10px;
  text-align: center;
}

ul {
  list-style: none;
  padding: 0;
}

li {
  margin-bottom: 12px;
  font-weight: bold;
  color: #b2ebf2;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.npc-btn,
.trainer-btn {
  padding: 6px 12px;
  border-radius: 8px;
  border: 1px solid #29b6f6;
  background: rgba(0, 255, 255, 0.15);
  color: #29b6f6;
  font-weight: bold;
  cursor: pointer;
  backdrop-filter: blur(4px);
  transition: 0.25s;
  font-size: 14px;
}

.npc-btn:hover,
.trainer-btn:hover {
  background: rgba(0, 255, 255, 0.35);
  box-shadow: 0 0 12px #29b6f6;
  transform: scale(1.05);
}

.npc-controls {
  display: flex;
  gap: 10px;
  justify-content: center;
  margin-top: 10px;
}

.npc-input {
  padding: 8px 10px;
  border-radius: 10px;
  border: 1px solid #29b6f6;
  background: rgba(0, 255, 255, 0.1);
  color: #b2ebf2;
  font-weight: bold;
  backdrop-filter: blur(6px);
}

.npc-input::placeholder {
  color: #81d4fa;
}

.actions-section {
  display: flex;
  gap: 20px;
  justify-content: center;
}

.actions-section button {
  padding: 10px 20px;
  border-radius: 12px;
  border: 1px solid #29b6f6;
  background: rgba(0, 255, 255, 0.15);
  color: #29b6f6;
  font-weight: bold;
  cursor: pointer;
  backdrop-filter: blur(4px);
  transition: 0.25s;
}

.actions-section button:hover {
  background: rgba(0, 255, 255, 0.35);
  box-shadow: 0 0 20px #29b6f6;
}

.estado-busqueda {
  color: #ffeb3b;
  font-weight: bold;
}

.estado-encontrado {
  color: #00e676;
  font-weight: bold;
}

.back-btn {
  margin-top: 15px;
  background: rgba(0, 255, 255, 0.15);
  border: 1px solid #29b6f6;
  padding: 10px 25px;
  border-radius: 12px;
  color: #29b6f6;
  font-weight: bold;
  cursor: pointer;
  transition: 0.25s;
}

.pvp-btn {
  margin-top: -10px;
  padding: 15px 25px;
  border-radius: 18px;
  background: linear-gradient(135deg, #ff1744, #f50057);
  color: white;
  font-size: 18px;
  font-weight: bold;
  border: 0;
  cursor: pointer;
  transition: 0.3s;
}

/* ⭐ CONTENEDOR INFO ENTRENADOR */
.trainer-info {
  display: flex;
  align-items: center;
  gap: 10px;
}

/* ⭐ PUNTO DE ESTADO */
.status-dot {
  width: 12px;
  height: 12px;
  border-radius: 50%;
  box-shadow: 0 0 8px currentColor;
}

/* ONLINE */
.status-dot.online {
  background: #00e676;
  color: #00e676;
}

/* OFFLINE / OCUPADO */
.status-dot.offline {
  background: #ff1744;
  color: #ff1744;
}

.back-btn:hover {
  background: rgba(0, 255, 255, 0.35);
  box-shadow: 0 0 12px #29b6f6;
}
</style>
