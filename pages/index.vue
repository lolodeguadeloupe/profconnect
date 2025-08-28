<template>
  <div class="landing-page">
    <header class="header">
      <div class="logo">superprof</div>
      <nav class="navigation">
        <nuxt-link to="/donner-cours">Donner des cours</nuxt-link>
        <nuxt-link to="/connexion">Connexion</nuxt-link>
      </nav>
    </header>

    <main class="hero-section">
      <h1 class="hero-title">Trouvez le professeur parfait</h1>
      <div class="search-bar">
        <input type="text" placeholder="Essayez &quot;Yoga&quot;" />
        <button>Rechercher</button>
      </div>
      <div class="categories">
        <span>Anglais</span>
        <span>Maths</span>
        <span>Coach sportif</span>
        <span>Français</span>
        <span>Piano</span>
        <span>Natation</span>
        <span>Chant</span>
        <span>Tennis</span>
        <span>Guitare</span>
      </div>
    </main>

    <section class="teacher-gallery">
      <h2 class="gallery-title">Découvrez nos professeurs</h2>
      <div class="gallery-grid">
        <div v-for="teacher in teachers" :key="teacher.id" class="teacher-card">
          <img :src="teacher.imageUrl" :alt="teacher.name" class="teacher-image">
          <h3 class="teacher-name">{{ teacher.name }}</h3>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup>
import { ref } from 'vue';

const teachers = ref([
  {
    id: 1,
    name: 'Professeur Alpha',
    imageUrl: 'https://images.unsplash.com/photo-1580894732444-8ecded7948ca?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxzZWFyY2h8Mnx8dGVhY2hlcnxlbnwwfHwwfHx8MA%3D%3D&auto=format&fit=crop&w=500&q=60'
  },
  {
    id: 2,
    name: 'Professeur Beta',
    imageUrl: 'https://images.unsplash.com/photo-1543269865-cbf427effbad?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxzZWFyY2h8NHx8dGVhY2hlcnxlbnwwfHwwfHx8MA%3D%3D&auto=format&fit=crop&w=500&q=60'
  },
  {
    id: 3,
    name: 'Professeur Gamma',
    imageUrl: 'https://images.unsplash.com/photo-1517486808906-6ca8b3f04846?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxzZWFyY2h8MTV8fHRlYWNoZXJ8ZW58MHx8MHx8fDA%3D&auto=format&fit=crop&w=500&q=60'
  },
  {
    id: 4,
    name: 'Professeur Delta',
    imageUrl: 'https://images.unsplash.com/photo-1590650213165-c1fef80648c4?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxzZWFyY2h8MjB8fHRlYWNoZXJ8ZW58MHx8MHx8fDA%3D&auto=format&fit=crop&w=500&q=60'
  }
]);
</script>

<style scoped>
.landing-page {
  font-family: Arial, sans-serif;
  background-color: #fff0f5; /* Light pink background similar to image */
  min-height: 100vh;
  padding: 20px;
  box-sizing: border-box;
}

.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 10px 40px;
  background-color: white; /* Header background */
  border-bottom-left-radius: 20px;
  border-bottom-right-radius: 20px;
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
  margin-bottom: 40px; /* Space below header */
}

.logo {
  font-size: 24px;
  font-weight: bold;
  color: #ff4500; /* Orange-red color for logo */
}

.navigation a {
  margin-left: 20px;
  text-decoration: none;
  color: #333;
  font-weight: 500;
}

.hero-section {
  text-align: center;
  padding: 40px 20px;
  background-color: white;
  border-radius: 20px;
  box-shadow: 0 4px 8px rgba(0,0,0,0.1);
}

.hero-title {
  font-size: 48px;
  font-weight: bold;
  color: #333;
  margin-bottom: 30px;
}

.search-bar {
  display: flex;
  justify-content: center;
  align-items: center;
  margin-bottom: 30px;
  background-color: #f8f8f8;
  border-radius: 30px;
  padding: 10px;
  max-width: 600px;
  margin-left: auto;
  margin-right: auto;
}

.search-bar input {
  flex-grow: 1;
  border: none;
  padding: 15px 20px;
  font-size: 16px;
  border-radius: 25px 0 0 25px;
  outline: none;
  background-color: transparent;
}

.search-bar button {
  background-color: #ff69b4; /* Pink search button */
  color: white;
  border: none;
  padding: 15px 30px;
  font-size: 16px;
  font-weight: bold;
  border-radius: 25px;
  cursor: pointer;
  margin-left: -25px; /* Overlap for seamless look */
}

.categories {
  display: flex;
  justify-content: center;
  flex-wrap: wrap;
  gap: 15px;
  margin-top: 20px;
}

.categories span {
  background-color: #f0f0f0;
  padding: 10px 20px;
  border-radius: 20px;
  font-size: 14px;
  cursor: pointer;
  transition: background-color 0.3s ease;
}

.categories span:hover {
  background-color: #e0e0e0;
}

.teacher-gallery {
  margin-top: 60px;
  padding: 0 20px;
}

.gallery-title {
  font-size: 32px;
  font-weight: bold;
  color: #333;
  text-align: center;
  margin-bottom: 40px;
}

.gallery-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 30px;
}

.teacher-card {
  background-color: white;
  border-radius: 15px;
  box-shadow: 0 4px 12px rgba(0,0,0,0.1);
  overflow: hidden;
  text-align: center;
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.teacher-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 16px rgba(0,0,0,0.15);
}

.teacher-image {
  width: 100%;
  height: 280px;
  object-fit: cover;
}

.teacher-name {
  font-size: 20px;
  font-weight: 600;
  color: #333;
  padding: 20px 15px;
  margin: 0;
}

/* Media Queries for Responsiveness */
@media (max-width: 768px) {
  .header {
    flex-direction: column;
    padding: 10px 20px;
  }

  .navigation {
    margin-top: 10px;
  }

  .navigation a {
    margin-left: 10px;
    margin-right: 10px;
  }

  .hero-title {
    font-size: 36px;
  }

  .search-bar {
    flex-direction: column;
    padding: 10px;
  }

  .search-bar input {
    border-radius: 25px;
    margin-bottom: 10px;
    width: calc(100% - 40px); /* Adjust width considering padding */
  }

  .search-bar button {
    width: 100%;
    margin-left: 0;
    border-radius: 25px;
  }

  .categories span {
    font-size: 12px;
    padding: 8px 15px;
  }

  .gallery-grid {
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 20px;
  }

  .teacher-image {
    height: 220px;
  }

  .teacher-name {
    font-size: 18px;
  }
}

@media (max-width: 480px) {
  .landing-page {
    padding: 10px;
  }

  .header {
    padding: 10px 15px;
  }

  .logo {
    font-size: 20px;
  }

  .hero-title {
    font-size: 28px;
  }

  .search-bar input {
    font-size: 14px;
    padding: 12px 15px;
  }

  .search-bar button {
    font-size: 14px;
    padding: 12px 20px;
  }

  .categories {
    gap: 10px;
  }

  .categories span {
    padding: 6px 12px;
  }

  .gallery-title {
    font-size: 24px;
  }

  .teacher-card {
    border-radius: 10px;
  }

  .teacher-image {
    height: 180px;
  }

  .teacher-name {
    font-size: 16px;
    padding: 15px 10px;
  }
}
</style>