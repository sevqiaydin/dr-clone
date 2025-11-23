<template>
  <div class="main-slider-container">
    <div class="slider-wrapper">

      <button class="nav-btn left" @click="prevImage">‹</button>

      <img :src="images[current]" class="slider-image" />

      <button class="nav-btn right" @click="nextImage">›</button>

    </div>
  </div>
</template>

<script>
export default {
  name: "MainSlider",

  props: {
    images: {
      type: Array,
      required: true
    }
  },

  data() {
    return {
      current: 0
    };
  },

  methods: {
    nextImage() {
      this.current = (this.current + 1) % this.images.length;
    },
    prevImage() {
      this.current =
        (this.current - 1 + this.images.length) % this.images.length;
    },
  },

  mounted() {
    setInterval(() => {
      this.nextImage();
    }, 3000);
  },
};
</script>

<style scoped>
.main-slider-container {
  width: 100%;
  display: flex;
  justify-content: flex-start;
}

.slider-wrapper {
  position: relative;
  width: 900px;
  height: 350px;
  margin-left: 40px;
}

.slider-image {
  width: 100%;
  height: 100%;
  object-fit: contain;
  border-radius: 12px;
}

.nav-btn {
  position: absolute;
  top: 50%;
  transform: translateY(-50%);
  background-color: rgba(0,0,0,0.5);
  color: white;
  border: none;
  font-size: 28px;
  width: 40px;
  height: 40px;
  border-radius: 50%;
  cursor: pointer;
}

.left { left: 10px; }
.right { right: 10px; }

.nav-btn:hover {
  background-color: rgba(0,0,0,0.8);
}
</style>

