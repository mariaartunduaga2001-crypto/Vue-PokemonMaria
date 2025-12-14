    <template>
      <div class="card">
        <img :src="sprite" class="poke-img" />
        <h3>{{ nombre }}</h3>
        <p class="type">Tipo: {{ tipo }}</p>
      </div>
    </template>

    <script>
    export default {
      props: {
        nombre: String,
        sprite: String,
        tipo: String,
      },
    };
    </script>

    <style scoped>
    .card {
      background: rgba(0, 255, 255, 0.08);
      border: 2px solid rgba(0, 255, 255, 0.4);
      backdrop-filter: blur(6px);
      padding: 20px;
      border-radius: 15px;
      width: 160px;
      text-align: center;
      box-shadow: 0 0 20px rgba(0, 255, 255, 0.2);
      transition: 0.3s;
      cursor: pointer;
    }

    .card:hover {
      transform: scale(1.1);
      box-shadow: 0 0 25px #00e5ff;
      border-color: #00e5ff;
    }

    .poke-img {
      width: 180px;
      filter: drop-shadow(0 0 12px #00e5ff);
    }

    .type {
      font-weight: bold;
      color: #b2ebf2;
      margin-top: 8px;
    }
    </style>
