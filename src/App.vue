<template>
  <div id="app">

    <!-- HEADER HER ZAMAN VAR -->
    <Header />

    <!-- MOD BUTONU -->
    <div class="mode-switch">
      <button @click="showShowcase = !showShowcase">
        {{ showShowcase ? "Normal Siteyi Göster" : "Component Showcase Aç" }}
      </button>
    </div>

    <!-- ============ NORMAL SİTE ============ -->
    <div v-if="!showShowcase">

      <main>
        <Home />
      </main>

      <Footer
        :sections="footerSections"
        :infoLinks="footerInfo"
        :socials="socialIcons"
        :appStore="appStore"
        :googlePlay="googlePlay"
        :paymentIcons="paymentMethods"
      />

    </div>

    <!-- ============ COMPONENT SHOWCASE ============ -->
    <div v-else>
      <ComponentShowcase />
    </div>

  </div>
</template>

<script>
import Header from "./components/Header.vue";
import Footer from "./components/Footer.vue";
import Home from "./components/Home.vue";
import ComponentShowcase from "./components/ComponentShowcase.vue";

export default {
  components: {
    Header,
    Footer,
    Home,
    ComponentShowcase
  },

  data() {
    return {
      /* MOD KONTROL */
      showShowcase: false,

      /* FOOTER VERİLERİN */
      footerSections: [
        {
          title: "Kitap",
          links: [
            "e-Kitap",
            "Edebiyat",
            "Çocuk ve Gençlik",
            "Eğitim Başvuru",
            "Araştırma ve Tarih",
            "Yabancı Dilde Kitaplar"
          ]
        },
        {
          title: "Elektronik",
          links: [
            "Kulaklıklar",
            "Bluetooth Hoparlör",
            "Cep Telefonu Aksesuarları",
            "Oyun & Konsol",
            "Foto Kamera ve Aksesuarları"
          ]
        },
        {
          title: "Hobi Oyuncak",
          links: [
            "Puzzle",
            "Eğitim Oyuncakları",
            "Figürler",
            "0-3 Yaş Oyuncakları",
            "Kutu Oyunları"
          ]
        },
        {
          title: "Kırtasiye",
          links: [
            "Kalemler",
            "Defterler",
            "Okul Çantası & Matara",
            "Sanatsal Malzemeler",
            "Ofis Teknolojileri"
          ]
        },
        {
          title: "Müzik",
          links: [
            "Yerli Plaklar",
            "Yabancı Plaklar",
            "Kulaklıklar",
            "Bluetooth Hoparlör"
          ]
        },
        {
          title: "Yardım / İletişim",
          links: [
            "Siparişler",
            "Teslimat ve Kargo",
            "Fatura",
            "Sipariş İptali",
            "İade İşlemleri",
            "e-Kitap",
            "Ödeme Yöntemleri",
            "İşlem Rehberi",
            "Hediye Kartları"
          ]
        },
        {
          title: "Editörden Seçimler",
          links: [
            "Keşfet",
            "Harry Potter",
            "1001 Kitap",
            "Ödüllü Kitaplar",
            "Sizin İçin Seçtiklerimiz"
          ]
        },
        {
          title: "Kurumsal",
          links: [
            "D&R Hakkında",
            "İnternet Sitesi Üyeliği Aydınlatma Metni",
            "İnternet Sitesi Çerez Bilgilendirme Metni",
            "D&R Mağazalar",
            "Mağaza Dijital Kart Üyeliği",
            "Mağaza Dijital Kart Aydınlatma Metni",
            "Mağaza Dijital Kart Üyelik Sözleşmesi",
            "D&R Mağaza Etkinlikleri"
          ]
        }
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

<style>
body {
  margin: 0;
  font-family: Arial, sans-serif;
}

main {
  padding: 20px;
  min-height: 80vh;
}

/* MOD BUTONU */
.mode-switch {
  text-align: center;
  padding: 15px;
  background: #f3f3f3;
  border-bottom: 1px solid #ddd;
}

.mode-switch button {
  background: #0047ba;
  color: white;
  border: none;
  padding: 10px 18px;
  font-size: 14px;
  border-radius: 6px;
  cursor: pointer;
}

.mode-switch button:hover {
  background: #003c9e;
}
</style>


