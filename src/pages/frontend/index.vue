<template>
  <div class="container">
    <h1>🎨 My Gallery</h1>
    <p v-if="username" class="welcome">Welcome, {{ username }} 👋</p>

    <div class="card-grid">
      <div class="card" v-for="item in items" :key="item.id">
        <img :src="item.image" alt="Thumbnail" />
        <div class="card-body">
          <h2>{{ item.title }}</h2>
          <p>{{ item.description }}</p>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const username = ref(localStorage.getItem('username') || 'Guest')

const items = ref([
  {
    id: 1,
    title: 'Beautiful Sunset',
    description: 'A stunning view of the sunset at the beach.',
    image:
      'https://static.vecteezy.com/system/resources/previews/036/758/082/non_2x/ai-generated-beautiful-sunset-on-the-beach-sea-waves-and-splashes-photo.jpg'
  },
  {
    id: 2,
    title: 'Mountain Peak',
    description: 'Snowy mountains touching the sky.',
    image:
      'https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQ27QWfoF1Zxd-FZYMVtWysCXOT0-r_Dl132g&s'
  },
  {
    id: 3,
    title: 'Forest Trail',
    description: 'Walkway through a dense forest.',
    image:
      'https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRiGPqbh2yiBUpcssXROqMTpnOd1JPd27QR7A&s'
  },
  {
    id: 4,
    title: 'City Night Lights',
    description: 'Skyline glowing at night.',
    image:
      'https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSlxALQbMenhLg0ilE0h62pADhMBneg6vaZpQ&s'
  },
  {
    id: 5,
    title: 'Ocean Waves',
    description: 'Waves crashing onto the shore.',
    image:
      'https://images.newscientist.com/wp-content/uploads/2020/09/16181027/credit_mohamed-khaki-eyeem-getty-images_web.jpg?crop=16:9,smart&width=1200&height=675&upscale=true'
  },
  {
    id: 6,
    title: 'Desert Dunes',
    description: 'Golden sands and hot sun.',
    image: 'https://cdn.britannica.com/42/150942-050-242D5D33/Sand-dunes-Sahara-desert.jpg'
  }
])
</script>

<style scoped>
.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 2rem;
  min-height: 100vh;

  /* พื้นหลังป่าแท้ ๆ */
  background: linear-gradient(to bottom, rgba(0, 0, 0, 0.55), rgba(0, 0, 0, 0.25)),
    url("https://images.unsplash.com/photo-1501785888041-af3ef285b470?auto=format&fit=crop&w=1920&q=80")
      no-repeat center center fixed;
  background-size: cover;
}

h1 {
  text-align: center;
  margin-bottom: 0.5rem;
  font-size: 2.2rem;
  color: #fefefe;
  text-shadow: 0 2px 6px rgba(0, 0, 0, 0.6);
  letter-spacing: 1px;
}

.welcome {
  text-align: center;
  margin-bottom: 2rem;
  font-size: 1.1rem;
  color: #e2e2e2;
  text-shadow: 0 1px 3px rgba(0, 0, 0, 0.7);
}

.card-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
  gap: 20px;
}

.card {
  background: rgba(255, 255, 255, 0.9); /* โปร่งใสนิด ๆ ให้เห็นพื้นหลัง */
  border-radius: 14px;
  border: 1px solid rgba(255, 255, 255, 0.3);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.3);
  overflow: hidden;
  transition: transform 0.25s ease, box-shadow 0.25s ease;
  backdrop-filter: blur(6px);
}

.card:hover {
  transform: translateY(-6px);
  box-shadow: 0 10px 20px rgba(0, 0, 0, 0.4);
}

.card img {
  width: 100%;
  height: 170px;
  object-fit: cover;
}

.card-body {
  padding: 1rem;
  background: rgba(255, 255, 255, 0.85);
}

.card-body h2 {
  font-size: 1.15rem;
  margin-bottom: 0.4rem;
  color: #2c3e50;
}

.card-body p {
  font-size: 0.9rem;
  color: #444;
  line-height: 1.4;
}
</style>

