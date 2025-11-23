<template>
  <div class="component-showcase">

    <!-- SOL TARAF: COMPONENT LİSTESİ -->
    <div class="left-menu">
      <h3>Componentler</h3>

      <button
        v-for="(comp, index) in componentList"
        :key="index"
        :class="{ active: activeComponent === comp.name }"
        @click="activeComponent = comp.name"
      >
        {{ comp.label }}
      </button>
    </div>

    <!-- SAĞ TARAF: COMPONENT GÖSTERME ALANI -->
    <div class="right-content">

      <Header v-if="activeComponent === 'Header'" />

      <MainSlider
        v-else-if="activeComponent === 'MainSlider'"
        :images="sliderImages"
      />

      <GununFirsati
        v-else-if="activeComponent === 'GununFirsati'"
        :titleImage="firsatTitle"
        :items="firsatlar"
      />

      <Login
        v-else-if="activeComponent === 'Login'"
        title="Giriş Yap"
        buttonText="Giriş Yap"
        :image="loginImage"
      />

      <Register
        v-else-if="activeComponent === 'Register'"
        title="Üye Ol"
        buttonText="Üye Ol"
        :image="registerImage"
      />

      <ProductPage
        v-else-if="activeComponent === 'ProductPage'"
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

      <CartPage v-else-if="activeComponent === 'CartPage'" />

      <SepeteOzelUrunlerSlider
        v-else-if="activeComponent === 'SepeteOzelUrunlerSlider'"
        title="Sepetinize Özel Ürünler"
        :products="specialProducts"
        :visibleCount="4"
      />

      <Footer
        v-else-if="activeComponent === 'Footer'"
        :sections="footerSections"
        :infoLinks="footerInfo"
        :socials="socialIcons"
        :appStore="appStore"
        :googlePlay="googlePlay"
        :paymentIcons="paymentMethods"
      />

    </div>

  </div>
</template>

<script>
import Header from "./Header.vue";
import MainSlider from "./MainSlider.vue";
import GununFirsati from "./GununFirsati.vue";
import Login from "./Login.vue";
import Register from "./Register.vue";
import ProductPage from "./ProductPage.vue";
import CartPage from "./CartPage.vue";
import SepeteOzelUrunlerSlider from "./SepeteOzelUrunlerSlider.vue";
import Footer from "./Footer.vue";

export default {
  name: "ComponentShowcase",

  components: {
    Header,
    MainSlider,
    GununFirsati,
    Login,
    Register,
    ProductPage,
    CartPage,
    SepeteOzelUrunlerSlider,
    Footer
  },

  data() {
    return {
      activeComponent: "Header",

      componentList: [
        { name: "Header", label: "Header" },
        { name: "MainSlider", label: "Main Slider" },
        { name: "GununFirsati", label: "Günün Fırsatı" },
        { name: "Login", label: "Giriş Yap" },
        { name: "Register", label: "Kayıt Ol" },
        { name: "ProductPage", label: "Ürün Sayfası" },
        { name: "CartPage", label: "Sepetim" },
        { name: "SepeteOzelUrunlerSlider", label: "Sepete Özel Ürünler" },
        { name: "Footer", label: "Footer" }
      ],

      /* SLIDER */
      sliderImages: [
        require("@/assets/slider1.png"),
        require("@/assets/slider2.png"),
        require("@/assets/slider3.png")
      ],

      firsatTitle: require("@/assets/gunun-firsati.png"),
      firsatlar: [
        { img: require("@/assets/firsat1.png") },
        { img: require("@/assets/firsat2.png") }
      ],

      loginImage: require("@/assets/login-img.webp"),
      registerImage: require("@/assets/login-img.webp"),

      product: {
        image: require("@/assets/nutuk.jpg"),
        title: "Nutuk",
        author: "Mustafa Kemal Atatürk",
        editor: "Ahmet Köklügiller",
        publisher: "Doğan Kitap",
        oldPrice: "200,00 TL",
        newPrice: "129,80 TL",
        favoriteCount: 235,
        cartCount: 410,
        shippingDate: "25 Kasım Salı",
        paperType: "1. Hamur",
        printYear: "2007",
        mediaType: "Ciltli",
        size: "14x23",
        language: "Türkçe"
      },

      specialProducts: [
        {
          name: "Kürk Mantolu Madonna",
          price: "60,00 TL",
          image: require("@/assets/urun1.jpg")
        },
        {
          name: "Martin Eden",
          price: "198,00 TL",
          image: require("@/assets/urun2.jpg")
        },
        {
          name: "Olağanüstü Bir Gece",
          price: "66,00 TL",
          image: require("@/assets/urun4.jpg")
        },
        {
          name: "Savaş Sanatı",
          price: "48,00 TL",
          image: require("@/assets/urun5.jpg")
        }
      ],

    footerSections: [
  { title: "Kitap", links: ["e-Kitap","Edebiyat","Çocuk ve Gençlik","Eğitim Başvuru","Araştırma ve Tarih","Yabancı Dilde Kitaplar"] },
  { title: "Elektronik", links: ["Kulaklıklar","Bluetooth Hoparlör","Cep Telefonu Aksesuarları","Oyun & Konsol","Foto Kamera ve Aksesuarları"] },
  { title: "Hobi Oyuncak", links: ["Puzzle","Eğitim Oyuncakları","Figürler","0-3 Yaş Oyuncakları","Kutu Oyunları"] },
  { title: "Kırtasiye", links: ["Kalemler","Defterler","Okul Çantası & Matara","Sanatsal Malzemeler","Ofis Teknolojileri"] },
  { title: "Müzik", links: ["Yerli Plaklar","Yabancı Plaklar","Kulaklıklar","Bluetooth Hoparlör"] },
  { title: "Yardım / İletişim", links: ["Siparişler","Teslimat ve Kargo","Fatura","Sipariş İptali","İade İşlemleri","e-Kitap","Ödeme Yöntemleri","İşlem Rehberi","Hediye Kartları"] },
  { title: "Editörden Seçimler", links: ["Keşfet","Harry Potter","1001 Kitap","Ödüllü Kitaplar","Sizin İçin Seçtiklerimiz"] },
  { title: "Kurumsal", links: ["D&R Hakkında","İnternet Sitesi Üyeliği Aydınlatma Metni","İnternet Sitesi Çerez Bilgilendirme Metni","D&R Mağazalar","Mağaza Dijital Kart Üyeliği","Mağaza Dijital Kart Aydınlatma Metni","Mağaza Dijital Kart Üyelik Sözleşmesi","D&R Mağaza Etkinlikleri"] }
],


       footerInfo: [
        { icon: require("@/assets/magaza.png"), text: "Mağazalar" },
        { icon: require("@/assets/cafe.png"), text: "D&R Cafe" },
        { icon: require("@/assets/telefon.png"), text: "0850 266 37 37" },
        { icon: require("@/assets/kutu.png"), text: "Sipariş Takip" },
        { icon: require("@/assets/whatsapp.png"), text: "Whatsapp" }
      ],

     socialIcons: [
        require("@/assets/x.png"),
        require("@/assets/facebook.png"),
        require("@/assets/instagram.png"),
        require("@/assets/youtube.png")
     ],


     paymentMethods: [
       require("@/assets/visa.png"),
       require("@/assets/mastercard.png"),
        require("@/assets/troy.png")
     ],


      appStore: require("@/assets/appstore.png"),
      googlePlay: require("@/assets/googleplay.png")
    };
  }
};
</script>

<style scoped>
.component-showcase {
  display: flex;
  height: 100vh;
}

.left-menu {
  width: 230px;
  background: #f3f3f3;
  border-right: 1px solid #ddd;
  padding: 20px;
}

.left-menu h3 {
  margin-bottom: 15px;
  font-size: 18px;
}

.left-menu button {
  display: block;
  width: 100%;
  margin-bottom: 8px;
  padding: 10px;
  background: white;
  border: none;
  cursor: pointer;
  text-align: left;
  border-radius: 6px;
}

.left-menu button.active {
  background: #0047ba;
  color: white;
  font-weight: bold;
}

.right-content {
  flex: 1;
  padding: 20px;
  overflow-y: auto;
  background: #fafafa;
}
</style>

