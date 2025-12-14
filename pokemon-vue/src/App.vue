<template>
  <div class="fondo">
    <h1 class="titulo">Pokédex</h1>

    <!-- Menú de navegación -->
    <nav class="menu">
      <router-link to="/seleccionar">Escoger Pokémon</router-link>
      <router-link to="/map">Mapa</router-link>
      <router-link to="/missions">Misiones</router-link>
      <router-link to="/pvp">Batalla</router-link>
    </nav>

    <!-- Tarjetas Pokémon SOLO en ruta /seleccionar -->
    <div v-if="$route.name === 'pokemon-select'" class="select-container">
      <div class="pokedex-frame">
        <h2 class="title">Escoge tu Pokémon</h2>

        <div class="cards">
          <PokemonCard
            v-for="poke in pokemons"
            :key="poke.nombre"
            :nombre="poke.nombre"
            :sprite="poke.sprite"
            :tipo="poke.tipo"
          />
        </div>

        <button class="back-btn" @click="$router.push('/')">
          Atrás
        </button>
      </div>
    </div>

    <!-- Aquí se carga la vista según la ruta -->
    <router-view />
  </div>
</template>

<script>
import PokemonCard from "./components/PokemonCard.vue";

export default {
  components: { PokemonCard },
  data() {
    return {
      pokemons: [
        {
          nombre: "Pikachu",
          sprite: "https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/25.png",
          tipo: "Eléctrico",
        },
        {
          nombre: "Eevee",
          sprite: "https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/133.png",
          tipo: "Normal",
        },
        {
          nombre: "Gengar",
          sprite: "https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/94.png",
          tipo: "Fantasma/Veneno",
        },
      ],
    };
  },
};
</script>

<style>
.fondo {
  min-height: 100vh;
  padding: 40px 0;
  background: radial-gradient(circle at 50% 20%, #0a1a33, #020610 70%);
  color: white;
  font-family: 'Orbitron', sans-serif;
}

.titulo {
  text-align: center;
  color: #29b6f6;
  font-size: 36px;
  letter-spacing: 2px;
  text-shadow: 0 0 20px #29b6f6;
  margin-bottom: 30px;
}

/* Menú mejorado estilo juego */
.menu {
  display: flex;
  justify-content: center;
  gap: 25px;
  margin-bottom: 50px;
}

.menu a {
  position: relative;
  display: inline-block;
  padding: 10px 20px;
  color: #fff;
  font-weight: bold;
  text-decoration: none;
  text-transform: uppercase;
  letter-spacing: 1px;
  border-radius: 12px;
  background: linear-gradient(145deg, #29b6f6, #1e88e5);
  box-shadow: 0 6px #0a1a33;
  transition: all 0.2s ease;
}

.menu a:hover {
  transform: translateY(-3px);
  box-shadow: 0 9px #0a1a33;
  background: linear-gradient(145deg, #1e88e5, #29b6f6);
}

.menu a:active {
  transform: translateY(2px);
  box-shadow: 0 3px #0a1a33;
}

.menu a::after {
  content: '';
  position: absolute;
  top: -5px;
  left: -5px;
  width: calc(100% + 10px);
  height: calc(100% + 10px);
  border-radius: 14px;
  background: linear-gradient(45deg, #29b6f6, #ffcc00, #29b6f6);
  filter: blur(15px);
  opacity: 0;
  transition: opacity 0.3s;
  z-index: -1;
}

.menu a:hover::after {
  opacity: 0.6;
}

/* Contenedor y estilo de las cards */
.select-container {
  display: flex;
  justify-content: center;
  padding-top: 20px;
}

.pokedex-frame {
  width: 850px;
  padding: 30px;
  border-radius: 20px;
  background: rgba(0, 255, 255, 0.07);
  border: 2px solid rgba(0, 255, 255, 0.35);
  backdrop-filter: blur(12px);
  box-shadow: 0 0 25px rgba(0, 255, 255, 0.4), inset 0 0 25px rgba(0, 255, 255, 0.25);
  position: relative;
}

.cards {
  display: flex;
  gap: 30px;
  justify-content: center;
  margin-bottom: 70px;
}

.title {
  text-align: center;
  font-size: 28px;
  color: #4fc3f7;
  margin-bottom: 25px;
  letter-spacing: 1px;
  text-shadow: 0 0 10px #4fc3f7;
}

.back-btn {
  position: absolute;
  right: 20px;
  bottom: 20px;
  background: rgba(0, 255, 255, 0.15);
  border: 1px solid #29b6f6;
  padding: 10px 20px;
  border-radius: 10px;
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
</style>
