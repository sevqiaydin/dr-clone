<template>
  <div class="firsat-container">

    <img :src="titleImage" class="firsat-title-img" />

    <div class="firsat-slider">

      <button class="arrow" @click="prev">‹</button>

      <div class="slider-window">
        <div 
          class="slider-items"
          :style="{ transform: `translateX(-${currentIndex * 100}%)` }"
        >
          <div class="item" v-for="(item, i) in items" :key="i">
            <img :src="item.img" />
          </div>
        </div>
      </div>

      <button class="arrow" @click="next">›</button>

    </div>

  </div>
</template>

<script>
export default {
  name: "GununFirsatiSlider",

  props: {
    items: {
      type: Array,
      required: true
    },
    titleImage: {
      type: String,
      required: true
    }
  },

  data() {
    return {
      currentIndex: 0,
    };
  },

  methods: {
    next() {
      this.currentIndex = (this.currentIndex + 1) % this.items.length;
    },
    prev() {
      this.currentIndex =
        (this.currentIndex - 1 + this.items.length) % this.items.length;
    },
  },
};
</script>

<style scoped>
.firsat-container {
  width: 700px;
  height: 310px;
  background-color: #0b1432;
  border-radius: 12px;
  padding: 10px;
  margin-left: 30px;
  display: flex;
  flex-direction: column;
  align-items: center;
}

.firsat-title-img {
  width: 100%;
  margin-bottom: 8px;
}

.firsat-slider {
  display: flex;
  align-items: center;
  width: 100%;
  height: 100%;
}

.slider-window {
  width: 100%;
  height: 220px;
  overflow: hidden;
}

.slider-items {
  display: flex;
  transition: 0.5s ease;
}

.item {
  min-width: 100%;
  height: 100%;
  display: flex;
  justify-content: center;
  align-items: center;
}

.item img {
  max-width: 100%;
  max-height: 100%;
  object-fit: contain;
}

.arrow {
  background: rgba(255,255,255,0.2);
  border: none;
  font-size: 26px;
  color: white;
  cursor: pointer;
  border-radius: 50%;
  width: 34px;
  height: 34px;
}
</style>





