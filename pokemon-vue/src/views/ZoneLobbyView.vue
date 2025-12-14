<template>
  <div class="zone-lobby-container">
    <h1 class="zone-title">
      Zona Lobby {{ id }} - {{ zone.nombre }}
    </h1>

    <!-- NPCs disponibles -->
    <section class="npc-section">
      <h2>NPCs Disponibles</h2>
      <ul>
        <li v-for="npc in npcs" :key="npc.nombre">
          {{ npc.nombre }} - {{ npc.rol }}
          <button class="npc-btn" @click="interactuarNPC(npc.nombre)">
            Hablar
          </button>
        </li>
      </ul>
    </section>

    <!-- Entrenadores online -->
    <section class="trainers-section">
      <h2>Entrenadores Online</h2>
      <ul>
        <li v-for="e in entrenadoresOnline" :key="e.nombre">
          {{ e.nombre }} - {{ e.estado }}
          
          <!-- ⭐ NUEVO BOTÓN -->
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

    <button class="back-btn" @click="volverAlMapa">
      Atrás
    </button>
    <button class="pvp-btn" @click="$router.push('/pvp')">
  ⚔ Batalla
</button>
  </div>
</template>

<script>
import { zonasStore } from "../store";

export default {
  name: "ZoneLobbyView",
  props: ["id"],
  setup(props) {
    const zone = zonasStore.zonas.find((z) => z.id == props.id);

    const npcs = [
      { nombre: "Líder del Bosque", rol: "Entrenador" },
      { nombre: "Anciano Sabio", rol: "Consejero" },
    ];

    const entrenadoresOnline = [
      { nombre: "Ash", estado: "Disponible" },
      { nombre: "Misty", estado: "Ocupada" },
    ];

    const iniciarCaptura = () => {
      alert(`Iniciando captura de Pokémon en la Zona ${zone.nombre}`);
    };

    const verMisiones = () => {
      alert(`Mostrando misiones de la Zona ${zone.nombre}`);
    };

    const interactuarNPC = (npc) => {
      alert(`Interactuando con ${npc} en la Zona ${zone.nombre}`);
    };

    /* ⭐ NUEVA FUNCIÓN: inspeccionar entrenador */
    const inspeccionarEntrenador = (entrenador) => {
      alert(`Inspeccionando a ${entrenador.nombre} (${entrenador.estado})`);
    };

    const volverAlMapa = () => {
      zonasStore.desbloquearSiguiente(Number(props.id));
      window.history.back();
    };

    return {
      zone,
      npcs,
      entrenadoresOnline,
      iniciarCaptura,
      verMisiones,
      interactuarNPC,
      inspeccionarEntrenador,
      volverAlMapa,
    };
  },
};
</script>

<style scoped>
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

/* FILA DE NPCS Y ENTRENADORES */
li {
  margin-bottom: 12px;
  font-weight: bold;
  color: #b2ebf2;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

/* ⭐ Botón para NPCs y entrenadores */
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
  box-shadow: 0 0 12px rgba(0, 255, 255, 0.3);
}

.actions-section button:hover {
  background: rgba(0, 255, 255, 0.35);
  box-shadow: 0 0 20px #29b6f6;
  transform: scale(1.05);
}

/* ⭐ BOTÓN VOLVER */
.back-btn {
  margin-top: 15px;
  background: rgba(0, 255, 255, 0.15);
  border: 1px solid #29b6f6;
  padding: 10px 25px;
  border-radius: 12px;
  color: #29b6f6;
  font-weight: bold;
  cursor: pointer;
  backdrop-filter: blur(4px);
  transition: 0.25s;
  box-shadow: 0 0 12px rgba(0, 255, 255, 0.3);
}

.back-btn:hover {
  background: rgba(0, 255, 255, 0.35);
  box-shadow: 0 0 20px #29b6f6;
  transform: scale(1.05);
}

/* ⭐ BOTÓN PvP (CORRECTO) */
.pvp-btn {
  margin-top: -10px;
  padding: 15px 25px;
  width: auto;
  border-radius: 18px;
  background: linear-gradient(135deg, #ff1744, #f50057);
  color: white;
  font-size: 18px;
  font-weight: bold;
  border: 0;
  cursor: pointer;
  box-shadow: 0 0 20px rgba(255, 23, 68, 0.35);
  transition: 0.3s;
}

.pvp-btn:hover {
  transform: scale(1.1);
  box-shadow: 0 0 30px rgba(255, 23, 68, 0.6);
}
</style>
