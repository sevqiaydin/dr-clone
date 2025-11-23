<template>
  <div class="slider-wrapper">

    <h2 class="slider-title">{{ title }}</h2>

    <div class="slider-container">

      <!-- SOL OK -->
      <button class="arrow left" @click="prev">
        ‹
      </button>

      <div class="slider-window">
        <div class="slider-track" :style="{ transform: `translateX(-${currentIndex * 270}px)` }">

          <div
            class="slider-item"
            v-for="(product, index) in products"
            :key="index"
          >
            <img :src="product.image" class="product-img" />

            <div class="product-info">
              <span class="star">★★★★★</span>
              <p class="product-name">{{ product.name }}</p>
              <p class="product-price">{{ product.price }}</p>
            </div>

            <button class="cart-btn">
              🛒
            </button>
          </div>

        </div>
      </div>

      <!-- SAĞ OK -->
      <button class="arrow right" @click="next">
        ›
      </button>

    </div>

  </div>
</template>

<script>
export default {
  name: "SepeteOzelUrunlerSlider",

  props: {
    title: {
      type: String,
      default: "Sepetinize Özel Ürünler"
    },

    products: {
      type: Array,
      required: true
    },

    visibleCount: {
      type: Number,
      default: 4
    }
  },

  data() {
    return {
      currentIndex: 0
    };
  },

  computed: {
    maxIndex() {
      return this.products.length - this.visibleCount;
    }
  },

  methods: {
    next() {
      if (this.currentIndex < this.maxIndex) {
        this.currentIndex++;
      }
    },

    prev() {
      if (this.currentIndex > 0) {
        this.currentIndex--;
      }
    }
  }
};
</script>

<style scoped>
.slider-wrapper {
  max-width: 850px;
  margin: 50px 0;
}

.slider-title {
  font-size: 22px;
  font-weight: bold;
  margin-bottom: 20px;
}

.slider-container {
  position: relative;
  display: flex;
  align-items: center;
}

.slider-window {
  overflow: hidden;
  width: 100%;
}

.slider-track {
  display: flex;
  gap: 20px;
  transition: transform 0.4s ease;
}

.slider-item {
  width: calc(25% - 20px); 
  border: 1px solid #eee;
  border-radius: 12px;
  padding: 15px;
  background: #fff;
  position: relative;
  flex-shrink: 0;
  transition: 0.3s;
}

.slider-item:hover {
  box-shadow: 0 6px 20px rgba(0,0,0,0.08);
}

.product-img {
  width: 100%;
  height: 180px;
  object-fit: contain;
  margin-bottom: 10px;
}

.product-info {
  text-align: left;
}

.star {
  color: #fbc02d;
  font-size: 14px;
}

.product-name {
  font-size: 14px;
  min-height: 40px;
  margin-top: 8px;
}

.product-price {
  font-size: 18px;
  font-weight: bold;
  color: #0047ba;
  margin-top: 5px;
}

.cart-btn {
  position: absolute;
  bottom: 15px;
  right: 15px;
  background: #0047ba;
  color: white;
  border: none;
  border-radius: 50%;
  width: 34px;
  height: 34px;
  cursor: pointer;
}

.arrow {
  position: absolute;
  width: 34px;
  height: 34px;
  background: white;
  border: 1px solid #ccc;
  border-radius: 50%;
  font-size: 22px;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 5;
}

.arrow.left {
  left: -45px;
}

.arrow.right {
  right: -45px;
}
</style>
