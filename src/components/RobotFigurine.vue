<template>
  <div class="robot-figurine">
    <div class="featured-image">
      <img src="/images/robot-figurine/IMG_1824.jpg" alt="BANDAI 1/100 MG GUNDAM BALL VERSION Main" class="main-image" @contextmenu.prevent @dragstart.prevent>
    </div>
    <div class="rotating-text-container">
      <div class="rotating-text">
        <span>BANDAI 1/100 MG GUNDAM BALL VERSION&nbsp;&nbsp;&nbsp;🤖&nbsp;&nbsp;&nbsp;BANDAI 1/100 MG GUNDAM BALL VERSION&nbsp;&nbsp;&nbsp;🤖&nbsp;&nbsp;&nbsp;BANDAI 1/100 MG GUNDAM BALL VERSION&nbsp;&nbsp;&nbsp;🤖&nbsp;&nbsp;&nbsp;BANDAI 1/100 MG GUNDAM BALL VERSION&nbsp;&nbsp;&nbsp;🤖&nbsp;&nbsp;&nbsp;</span>
        <span>BANDAI 1/100 MG GUNDAM BALL VERSION&nbsp;&nbsp;&nbsp;🤖&nbsp;&nbsp;&nbsp;BANDAI 1/100 MG GUNDAM BALL VERSION&nbsp;&nbsp;&nbsp;🤖&nbsp;&nbsp;&nbsp;BANDAI 1/100 MG GUNDAM BALL VERSION&nbsp;&nbsp;&nbsp;🤖&nbsp;&nbsp;&nbsp;BANDAI 1/100 MG GUNDAM BALL VERSION&nbsp;&nbsp;&nbsp;🤖&nbsp;&nbsp;&nbsp;</span>
      </div>
    </div>
    <div class="content-wrapper">
      <div class="models-grid">
        <div class="model-card" v-for="(model, index) in models" :key="model.title">
          <div class="model-image" @click="openLightbox(index)">
            <img :src="model.image" :alt="model.title" @contextmenu.prevent @dragstart.prevent>
            <div class="image-watermark"></div>
            <div class="image-overlay">
              <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                <circle cx="11" cy="11" r="8"></circle>
                <path d="m21 21-4.35-4.35"></path>
                <line x1="11" y1="8" x2="11" y2="14"></line>
                <line x1="8" y1="11" x2="14" y2="11"></line>
              </svg>
            </div>
          </div>
          <h3 class="model-title">{{ model.title }}</h3>
        </div>
      </div>
    </div>

    <!-- Lightbox Modal -->
    <Transition name="lightbox">
      <div v-if="lightboxOpen" class="lightbox-overlay" @click="closeLightbox">
        <button class="lightbox-close" @click="closeLightbox" aria-label="Close">
          <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <line x1="18" y1="6" x2="6" y2="18"></line>
            <line x1="6" y1="6" x2="18" y2="18"></line>
          </svg>
        </button>
        <button class="lightbox-nav lightbox-prev" @click.stop="prevImage" v-if="models.length > 1" aria-label="Previous">
          <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <polyline points="15 18 9 12 15 6"></polyline>
          </svg>
        </button>
        <button class="lightbox-nav lightbox-next" @click.stop="nextImage" v-if="models.length > 1" aria-label="Next">
          <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <polyline points="9 18 15 12 9 6"></polyline>
          </svg>
        </button>
        <div class="lightbox-content" @click.stop>
          <div class="lightbox-image-wrapper">
            <img :src="models[currentImageIndex].image" :alt="models[currentImageIndex].title" @contextmenu.prevent @dragstart.prevent>
            <div class="lightbox-watermark"></div>
          </div>
          <p class="lightbox-caption">{{ models[currentImageIndex].title }}</p>
        </div>
      </div>
    </Transition>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue';

const models = [
  {
    title: '',
    image: '/images/robot-figurine/IMG_1824.jpg'
  },
  {
    title: '',
    image: '/images/robot-figurine/IMG_1825.jpg'
  },
  {
    title: '',
    image: '/images/robot-figurine/IMG_1826.jpg'
  },
  {
    title: '',
    image: '/images/robot-figurine/IMG_1827.jpg'
  },
  {
    title: '',
    image: '/images/robot-figurine/IMG_1831.jpg'
  },
  {
    title: '',
    image: '/images/robot-figurine/IMG_1833.jpg'
  }
];

const lightboxOpen = ref(false);
const currentImageIndex = ref(0);

const openLightbox = (index) => {
  currentImageIndex.value = index;
  lightboxOpen.value = true;
  document.body.style.overflow = 'hidden';
};

const closeLightbox = () => {
  lightboxOpen.value = false;
  document.body.style.overflow = 'auto';
};

const nextImage = () => {
  currentImageIndex.value = (currentImageIndex.value + 1) % models.length;
};

const prevImage = () => {
  currentImageIndex.value = (currentImageIndex.value - 1 + models.length) % models.length;
};

const handleKeyDown = (event) => {
  if (!lightboxOpen.value) return;
  
  if (event.key === 'Escape') {
    closeLightbox();
  } else if (event.key === 'ArrowRight') {
    nextImage();
  } else if (event.key === 'ArrowLeft') {
    prevImage();
  }
};

onMounted(() => {
  window.addEventListener('keydown', handleKeyDown);
});

onUnmounted(() => {
  window.removeEventListener('keydown', handleKeyDown);
  document.body.style.overflow = 'auto';
});
</script>

<style scoped>
.robot-figurine {
  min-height: 100vh;
  background-color: var(--background-color);
  overflow-x: hidden;
  padding-top: 80px;
}

.featured-image {
  width: 100%;
  height: 60vh;
  overflow: hidden;
  display: flex;
  align-items: center;
  justify-content: center;
  background-color: white;
}

.main-image {
  width: 100%;
  height: 100%;
  object-fit: contain;
  user-select: none;
}

.rotating-text-container {
  width: 100%;
  overflow: hidden;
  background-color: var(--background-color);
  position: relative;
  margin: 2rem 0;
  border-top: 1px solid var(--text-color);
  border-bottom: 1px solid var(--text-color);
}

.rotating-text {
  display: flex;
  animation: scroll 20s linear infinite;
  white-space: nowrap;
  font-size: 1.2rem;
  font-weight: bold;
  color: var(--text-color);
  opacity: 0.6;
  padding: 1rem 0;
}

.rotating-text span {
  flex-shrink: 0;
}

@keyframes scroll {
  0% {
    transform: translateX(0);
  }
  100% {
    transform: translateX(-50%);
  }
}

.content-wrapper {
  padding: 4rem 4rem;
  max-width: 1400px;
  margin: 0 auto;
}

.models-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 2rem;
  grid-auto-rows: auto;
}

.model-card {
  display: flex;
  flex-direction: column;
}

.model-image {
  position: relative;
  width: 100%;
  aspect-ratio: 1;
  overflow: hidden;
  cursor: pointer;
  border-radius: 4px;
  background-color: white;
}

.model-image img {
  width: 100%;
  height: 100%;
  object-fit: contain;
  user-select: none;
  transition: transform 0.3s ease;
}

.model-image:hover img {
  transform: scale(1.05);
}

.image-watermark {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 80%;
  height: 80%;
  background-image: url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 100 100"><text x="50" y="50" font-size="20" text-anchor="middle" fill="none" stroke="rgba(255,255,255,0.1)" stroke-width="0.5">© Timo</text></svg>');
  background-size: contain;
  background-repeat: no-repeat;
  background-position: center;
  pointer-events: none;
  opacity: 0.15;
}

.image-overlay {
  position: absolute;
  inset: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  background-color: rgba(0, 0, 0, 0);
  opacity: 0;
  transition: opacity 0.3s ease;
}

.model-image:hover .image-overlay {
  opacity: 1;
  background-color: rgba(0, 0, 0, 0.3);
}

.image-overlay svg {
  width: 2rem;
  height: 2rem;
  color: white;
}

.model-title {
  margin-top: 1rem;
  font-size: 0.95rem;
  color: var(--text-color);
  opacity: 0.7;
  text-align: left;
}

/* Lightbox Styles */
.lightbox-overlay {
  position: fixed;
  inset: 0;
  background-color: rgba(0, 0, 0, 0.9);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
}

.lightbox-content {
  position: relative;
  max-width: 90vw;
  max-height: 90vh;
  display: flex;
  flex-direction: column;
  align-items: center;
}

.lightbox-image-wrapper {
  position: relative;
  width: 100%;
  max-height: 85vh;
  overflow: hidden;
  display: flex;
  align-items: center;
  justify-content: center;
}

.lightbox-image-wrapper img {
  max-width: 100%;
  max-height: 85vh;
  object-fit: contain;
  user-select: none;
}

.lightbox-watermark {
  position: absolute;
  inset: 0;
  background-image: url('data:image/svg+xml,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 100 100"><text x="50" y="50" font-size="20" text-anchor="middle" fill="none" stroke="rgba(255,255,255,0.05)" stroke-width="0.5">© Timo</text></svg>');
  background-size: 200px;
  background-repeat: repeat;
  pointer-events: none;
  opacity: 0.3;
}

.lightbox-caption {
  margin-top: 1rem;
  color: white;
  font-size: 0.9rem;
  opacity: 0.7;
}

.lightbox-close {
  position: absolute;
  top: 2rem;
  right: 2rem;
  background: none;
  border: none;
  color: white;
  cursor: pointer;
  z-index: 1001;
  transition: opacity 0.3s ease;
}

.lightbox-close:hover {
  opacity: 0.7;
}

.lightbox-close svg {
  width: 1.5rem;
  height: 1.5rem;
}

.lightbox-nav {
  position: absolute;
  background: none;
  border: none;
  color: white;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  width: 3rem;
  height: 3rem;
  transition: opacity 0.3s ease;
  z-index: 1001;
}

.lightbox-nav:hover {
  opacity: 0.7;
}

.lightbox-nav svg {
  width: 1.5rem;
  height: 1.5rem;
}

.lightbox-prev {
  left: 1rem;
  top: 50%;
  transform: translateY(-50%);
}

.lightbox-next {
  right: 1rem;
  top: 50%;
  transform: translateY(-50%);
}

.lightbox-enter-active,
.lightbox-leave-active {
  transition: opacity 0.3s ease;
}

.lightbox-enter-from,
.lightbox-leave-to {
  opacity: 0;
}

@media (max-width: 768px) {
  .content-wrapper {
    padding: 2rem 1.5rem;
  }

  .models-grid {
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 1rem;
  }

  .lightbox-prev,
  .lightbox-next {
    width: 2.5rem;
    height: 2.5rem;
  }

  .lightbox-prev svg,
  .lightbox-next svg {
    width: 1.2rem;
    height: 1.2rem;
  }

  .lightbox-close {
    top: 1rem;
    right: 1rem;
  }
}
</style>
