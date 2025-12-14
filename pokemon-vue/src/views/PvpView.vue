<template>
  <div class="pvp-container">
    <h1 class="title">Batalla</h1>

    <div class="pvp-menu">
      <button>Batalla De Captura Pokemon</button>
      <button>Reto Entrenador</button>
      <button>Ranked</button>
    </div>

    <p class="desc">*Esta sección estará disponible en un futuro sprint*</p>
  </div>
  <button class="back-btn" @click="$router.push('/')">
      Atrás
    </button>
</template>

<script setup>
</script>

<style scoped>
.pvp-container {
  text-align: center;
  padding: 40px;
  color: white;
}

.title {
  font-size: 32px;
  text-shadow: 0 0 10px #29b6f6;
  margin-bottom: 20px;
}

.pvp-menu {
  display: flex;
  justify-content: center;
  gap: 20px;
  margin-bottom: 25px;
}

button {
  background: rgba(0, 255, 255, 0.15);
  border: 2px solid #29b6f6;
  padding: 12px 20px;
  border-radius: 12px;
  color: #29b6f6;
  font-weight: bold;
  cursor: pointer;
  transition: 0.25s;
}

button:hover {
  background: rgba(0, 255, 255, 0.35);
  transform: scale(1.05);
  box-shadow: 0 0 15px #29b6f6;
}

.desc {
  opacity: 0.7;
  font-style: italic;
}
</style>
