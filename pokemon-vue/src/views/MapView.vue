<template>
  <div class="map-container">
    <h2 class="map-title">Mapa Principal</h2>

    <div class="zones">
      <div
        v-for="(zone, index) in zonasStore.zonas"
        :key="zone.id"
        class="zone-wrapper"
      >
        <!-- Línea punteada entre zonas -->
        <div v-if="index !== 0" class="dotted-line"></div>

        <!-- Botón redondo futurista -->
        <button
          class="zone-btn"
          :class="[
            !zone.desbloqueado ? 'locked' : '',
            `zone-${zone.id}`
          ]"
          :disabled="!zone.desbloqueado"
          @click="$router.push(`/zone/${zone.id}`)"
        >
          <span>{{ zone.nombre }}</span>
        </button>
      </div>
    </div>

    <!-- BOTÓN VOLVER -->
    <button class="back-btn" @click="$router.push('/')">
      Atrás
    </button>
  </div>
</template>

<script>
import { zonasStore } from "../store";

export default {
  name: "MapView",
  setup() {
    return { zonasStore };
  },
};
</script>

<style scoped>
/* CONTENEDOR GENERAL */
.map-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding-top: 30px;
}

.map-title {
  font-size: 28px;
  color: #4fc3f7;
  text-shadow: 0 0 12px #4fc3f7;
  margin-bottom: 40px;
}

/* LISTA DE ZONAS */
.zones {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0px;

}

/* ENVOLTURA */
.zone-wrapper {
  display: flex;
  flex-direction: column;
  align-items: center;
}

/* LÍNEA PUNTEADA */
.dotted-line {
  width: 2px;
  height: 90px; /* ajusta según necesites */
  border-right: 2px dotted #00eaff;
  opacity: 0.7;
  margin: 20px 0; /* separa arriba y abajo uniformemente */
}

/* BOTÓN REDONDO FUTURISTA */
.zone-btn {
  width: 130px;
  height: 130px;
  border-radius: 50%;
  border: none;
  background: rgba(0, 255, 255, 0.15);
  backdrop-filter: blur(8px);
  box-shadow: 0 0 25px rgba(0, 200, 255, 0.4);
  display: flex;
  align-items: center;
  justify-content: center;
  color: white;
  font-weight: bold;
  text-align: center;
  padding: 10px;
  cursor: pointer;
  transition: 0.3s ease;
  position: relative;
  animation: float 2.5s infinite ease-in-out;
}

.zone-btn span {
  text-shadow: 0 0 10px rgba(0, 255, 255, 0.7);
}

/* Flotación suave */
@keyframes float {
  0% { transform: translateY(0); }
  50% { transform: translateY(-6px); }
  100% { transform: translateY(0); }
}

/* BLOQUEADO */
.locked {
  opacity: 0.45;
  cursor: not-allowed;
  filter: grayscale(1);
  animation: none;
  box-shadow: none;
}

/* HOVER */
.zone-btn:not(.locked):hover {
  transform: scale(1.1);
  box-shadow: 0 0 30px #00eaff;
}

/* ESTILOS POR ZONA */
.zone-1 {
  background: rgba(0, 255, 136, 0.2);
  box-shadow: 0 0 25px rgba(0, 255, 136, 0.4);
}

.zone-2 {
  background: rgba(255, 80, 0, 0.25);
  box-shadow: 0 0 25px rgba(255, 80, 0, 0.4);
}

.zone-3 {
  background: rgba(0, 135, 255, 0.25);
  box-shadow: 0 0 25px rgba(0, 135, 255, 0.4);
}

/* BOTÓN VOLVER */
.back-btn {
  margin-top: 50px;
  background: rgba(0, 255, 255, 0.15);
  border: 1px solid #29b6f6;
  padding: 10px 18px;
  border-radius: 10px;
  color: #29b6f6;
  font-weight: bold;
  cursor: pointer;
  transition: 0.25s;
}

.back-btn:hover {
  transform: scale(1.05);
  box-shadow: 0 0 20px #29b6f6;
}
</style>
