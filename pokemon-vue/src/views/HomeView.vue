<template>
  <div class="home-container">
    <div class="panel">
      <h1 class="title">Pokédex</h1>
      <p class="subtitle">By Maria</p>

      <router-link to="/seleccionar" class="start-btn">
        ✦ Selecionar Pokemon
      </router-link>
    </div>
  </div>
</template>

<style scoped>
.home-container {
  display: flex;
  justify-content: center;
}

.panel {
  background: rgba(0, 255, 255, 0.05);
  border: 2px solid rgba(0, 255, 255, 0.3);
  backdrop-filter: blur(8px);
  box-shadow: 0 0 20px rgba(0, 255, 255, 0.3);
  border-radius: 20px;
  padding: 50px;
  width: 350px;
  text-align: center;
}

.title {
  font-size: 2.4rem;
  margin-bottom: 5px;
  color: #4fc3f7;
  text-shadow: 0 0 12px #4fc3f7;
}

.subtitle {
  font-size: 1.2rem;
  margin-bottom: 35px;
  opacity: 0.8;
}

.start-btn {
  background: #00e5ff;
  padding: 12px 25px;
  border-radius: 10px;
  color: black;
  text-decoration: none;
  font-weight: bold;
  font-size: 1.2rem;
  box-shadow: 0 0 15px #00e5ff;
  transition: 0.3s;
}

.start-btn:hover {
  background: white;
  box-shadow: 0 0 25px white;
}
</style>
