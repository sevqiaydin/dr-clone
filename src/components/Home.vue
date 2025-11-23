<template>
  <div class="homepage">

    <!-- SLIDERLER -->
    <div class="top-sliders">
      <MainSlider :images="sliderImages" />

      <GununFirsatiSlider 
        :items="firsatlar" 
        :titleImage="firsatTitle" 
      />
    </div>

    <!-- ALT KAMPANYALAR -->
    <div class="kampanya-grid">
      <img 
        v-for="(img, index) in kampanyalar" 
        :key="index" 
        :src="img" 
      />
    </div>

    <!-- LOGIN -->
    <LoginForm 
      title="Giriş Yap"
      buttonText="Giriş Yap"
      :image="loginImage"
    />

    <!-- REGISTER -->
    <RegisterForm 
      title="Üye Ol"
      buttonText="Üye Ol"
      :image="loginImage"
    />

    <!-- ÜRÜN SAYFASI -->
    <ProductPage 
      :image="product.image"
      :title="product.title"
      :author="product.author"
      :editor="product.editor"
      :publisher="product.publisher"
      :oldPrice="product.oldPrice"
      :newPrice="product.newPrice"
      :favoriteCount="product.favoriteCount"
      :cartCount="product.cartCount"
      :shippingDate="product.shippingDate"
      :paperType="product.paperType"
      :printYear="product.printYear"
      :mediaType="product.mediaType"
      :size="product.size"
      :language="product.language"
    />

    <!-- ✅ SEPET ALANI -->
    <Sepetim
      :product-title="cartProduct.title + ' ' + cartProduct.author"
      product-type="Ciltli"
      :product-image="cartProduct.image"
      :price="200"
      :discounted-price="129.8"
      cargo-date="24 Kasım Pazartesi"
      :shipping="59.90"
      :discount="70.20"
    />

  </div>
</template>

<script>
import MainSlider from "@/components/MainSlider.vue";
import GununFirsatiSlider from "@/components/GununFirsati.vue";
import LoginForm from "@/components/Login.vue";
import RegisterForm from "@/components/Register.vue";
import ProductPage from "@/components/ProductPage.vue";
import Sepetim from "@/components/CartPage.vue";

export default {
  name: "HomePage",

  components: {
    MainSlider,
    GununFirsatiSlider,
    LoginForm,
    RegisterForm,
    ProductPage,
    Sepetim
  },

  data() {
    return {
      sliderImages: [
        require("@/assets/slider1.png"),
        require("@/assets/slider2.png"),
        require("@/assets/slider3.png"),
        require("@/assets/slider4.png"),
        require("@/assets/slider5.png"),
      ],

      firsatTitle: require("@/assets/gunun-firsati.png"),

      firsatlar: [
        { img: require("@/assets/firsat1.png") },
        { img: require("@/assets/firsat2.png") },
        { img: require("@/assets/firsat3.png") },
      ],

      kampanyalar: [
        require("@/assets/kampanya1.png"),
        require("@/assets/kampanya2.png"),
        require("@/assets/kampanya3.png"),
        require("@/assets/kampanya4.png"),
        require("@/assets/kampanya5.png"),
        require("@/assets/kampanya6.png")
      ],

      loginImage: require("@/assets/login-img.webp"),

      product: {
        image: require("@/assets/nutuk.jpg"),
        title: "Nutuk",
        author: "Mustafa Kemal Atatürk",
        editor: "Ahmet Köklügiller",
        publisher: "Doğan Kitap",
        oldPrice: "200,00 TL",
        newPrice: "129,80 TL",
        favoriteCount: 237,
        cartCount: 359,
        shippingDate: "24 Kasım Pazartesi",
        paperType: "1. Hamur",
        printYear: "2007",
        mediaType: "Ciltsiz",
        size: "14x23",
        language: "Türkçe"
      },

      cartProduct: {
        title: "Nutuk",
        author: "Mustafa Kemal Atatürk",
        image: require("@/assets/nutuk.jpg")
      }
    };
  }
};
</script>

<style scoped>

.homepage {
  max-width: 1400px;
  margin: 0 auto;
}

/* SLIDER ALANI */
.top-sliders {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-top: 40px;
  padding: 0 40px;
}

/* KAMPANYALAR */
.kampanya-grid {
  margin-top: 40px;
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
  padding: 0 40px;
}

.kampanya-grid img {
  width: 100%;
  border-radius: 10px;
  object-fit: contain;
}

</style>

