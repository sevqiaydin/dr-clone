<template>
  
  <div class="cart-wrapper">


    <!-- ÜST SEKMELER -->
    <div class="tabs">
      <span :class="{ active: activeTab === 'cart' }" @click="activeTab = 'cart'">
        Sepetim
      </span>
      <span :class="{ active: activeTab === 'favorite' }" @click="activeTab = 'favorite'">
        Favorilerim
      </span>
    </div>

    <div class="cart-body">

      <!-- ================= SEPET SOL ================= -->
      <div class="cart-left" v-if="activeTab === 'cart'">

        <!-- ÜRÜN -->
        <div class="cart-item">
          <input type="checkbox" />
          <img src="@/assets/nutuk.jpg" class="product-img" />

          <div class="product-info">
            <h3>Nutuk Mustafa Kemal Atatürk</h3>
            <p>Ciltli</p>

            <p class="cargo">
              Tahmini Kargoya Verilme Tarihi:
              <span>25 Kasım Salı</span>
            </p>

            <div class="quantity">
              <button @click="decrease">-</button>
              <span>{{ quantity }}</span>
              <button @click="increase">+</button>
            </div>
          </div>

          <div class="right-area">
            <div class="favorite-btn">❤</div>
            <div class="price-info">
              <p class="old-price">200,00 TL</p>
              <p class="discounted">İndirimli Fiyat: <span>129,80 TL</span></p>
            </div>
          </div>
        </div>

        <!-- 🎁 HEDİYE PAKETİ -->
        <div class="gift-row">
          <div class="gift-left">🎁 Hediye Paketi Ekle</div>
          <button @click="toggleGift">
            {{ giftOpen ? "Kapat" : "Ekle" }}
          </button>
        </div>

        <div v-if="giftOpen" class="gift-box">
          <p>
            Hediye paketi adeti sepetindeki toplam ürün sayısından az ise ürünlerin paketlenmeden gönderilecektir.
            Hediye paketleri orta boy standart paket olarak gönderilir.
          </p>

          <div class="gift-product">
            <span>Hediye Paketi</span>
            <span>19,90 TL</span>
            <button @click="toggleGiftPrice">
              {{ giftSelected ? "Çıkar" : "Ekle" }}
            </button>
          </div>

          <textarea
            class="gift-textarea"
            placeholder="Lütfen Hediye Paketi Notunuzu Yazınız">
          </textarea>
        </div>

        <!-- ✅ TAKSİT SEÇENEKLERİ (YERİ VE YAPISI KORUNDU) -->
        <div class="installment-box">
          <div class="installment-header" @click="toggleInstallment">
            <span>Taksit Seçenekleri</span>
            <span class="arrow">{{ installmentOpen ? "▲" : "▼" }}</span>
          </div>

          <div v-if="installmentOpen" class="installment-content">
            <div class="banks">
              <div class="bank-card" v-for="(bank, index) in banks" :key="index">

                <div class="bank-logo">
                  <img :src="bank.logo" />
                </div>

                <div class="bank-table">

                  <div class="row-header">
                    <span>Taksit</span>
                    <span>Aylık</span>
                    <span>Tutar</span>
                  </div>

                  <div class="row-data">
                    <span>Peşin</span>
                    <span>189,70 TL</span>
                    <span>189,70 TL</span>
                  </div>

                  <div class="bank-note">
                    <p>* Vade farkı dahildir.</p>
                    <p>KDV dahildir.</p>
                  </div>

                </div>
              </div>
            </div>
          </div>
        </div>
        

        <!-- ✅ SLIDER (SEPETİN BİTTİĞİ YERİN ALTINA) -->
        <SepeteOzelUrunlerSlider
          title="Sepetinize Özel Ürünler"
          :products="specialProducts"
          :visibleCount="4"
        />

      </div>

      <!-- ================= FAVORİLER ================= -->
      <div v-if="activeTab === 'favorite'" class="favorite-area">
        <div class="no-fav">
          <div class="empty-heart">♡</div>
          <h3>Hiç Favori Ürünün Yok</h3>
          <p>Burası boş gözüküyor fakat D&R'da binlerce ürün favorin olmayı bekliyor!</p>
          <button>Hemen Alışverişe Başla</button>
        </div>
      </div>

      <!-- ================= SİPARİŞ ÖZETİ SAĞ ================= -->
      <div class="cart-right">

        <h3 class="summary-title">Sipariş Özeti <small>(1 Ürün)</small></h3>

        <div class="summary-line">
          <span>Sepet Toplamı</span>
          <span>200,00 TL</span>
        </div>

        <div class="summary-line">
          <span>Kargo Ücreti</span>
          <span>59,90 TL</span>
        </div>

        <div class="summary-discount">
          <div class="discount-row">
            <span class="green-text">Toplam İndirim</span>
            <span class="green-text">-70,20 TL</span>
          </div>

          <div class="discount-sub">
            <span class="green-text">Doğan Kitap Sepette %35</span>
            <span class="green-text">-70,20 TL</span>
          </div>
        </div>

        <div class="summary-total">
          <span>Ödenecek Tutar</span>
          <strong>{{ finalTotal }} TL</strong>
        </div>

        <button class="summary-btn">Devam Et</button>

        <div class="summary-bottom">
          <p>Sepete 620,20 TL'lik ürün ekle kargon bedava olsun</p>

          <div class="progress-bar">
            <div class="progress-fill" :style="{ width: progressPercent + '%' }"></div>
          </div>

          <div class="bottom-text">
            <span>Sepet Tutarı {{ finalTotal }} TL</span>
            <span>750,00 TL</span>
          </div>
        </div>

      </div>

    </div>
  </div>
</template>



<script>
import SepeteOzelUrunlerSlider from "@/components/SepeteOzelUrunlerSlider.vue";

export default {
  name: "CartPage",

  components: {
    SepeteOzelUrunlerSlider
  },

  data() {
    return {
      activeTab: "cart",
      quantity: 1,
      giftOpen: false,
      giftSelected: false,
      giftPrice: 19.9,
      installmentOpen: false,

      banks: [
        { logo: require("@/assets/banka1.png") },
        { logo: require("@/assets/banka2.png") },
        { logo: require("@/assets/banka3.png") },
        { logo: require("@/assets/banka4.png") },
        { logo: require("@/assets/banka5.png") },
        { logo: require("@/assets/banka6.png") },
        { logo: require("@/assets/banka7.png") },
        { logo: require("@/assets/banka8.png") }
      ],

      specialProducts: [
        {
          name: "Kürk Mantolu Madonna-Sabahattin Ali",
          price: "60,00 TL",
          image: require("@/assets/urun1.jpg")
        },
        {
          name: "Martin Eden-Jack London",
          price: "198,00 TL",
          image: require("@/assets/urun2.jpg")
        },
        {
          name: "Kendime Düşünceler-Yunus Emre Ceren",
          price: "70,00 TL",
          image: require("@/assets/urun3.jpg")
        },
        {
          name: "Olağanüstü Bir Gece-Stefan Zweig",
          price: "66,00 TL",
          image: require("@/assets/urun4.jpg")
        },
        {
         name: "Savaş Sanatı-Sun Tzu",
          price: "48,00 TL",
          image: require("@/assets/urun5.jpg")
        },
        {
         name: "Yeraltından Notlar - Hasan Ali Yücel Klasikleri",
          price: "82,00 TL",
          image: require("@/assets/urun6.jpg")
        },
        {
         name: "Lego Botanicals Mini Orchid 10343",
          price: "1.499,00 TL",
          image: require("@/assets/urun7.jpg")
        },
        {
         name: "Onvec Smart Tag Akıllı Takip Cihazı (Apple uyumlu)",
          price: "329,00 TL",
          image: require("@/assets/urun8.jpg")
        },
        {
         name: "Lego Kalp Süsü Dekoratif Ev Eşyası 40638",
          price: "629,00 TL",
          image: require("@/assets/urun9.jpg")
        },
        {
         name: "Casio Mx-12B-Gnrd-W-Dc Masaüstü Hesap Makinesi",
          price: "299,00 TL",
          image: require("@/assets/urun10.jpg")
        }


      ]
    };
  },

  computed: {
    totalProduct() {
      return this.quantity * 129.8;
    },

    totalGift() {
      return this.giftSelected ? this.giftPrice : 0;
    },

    finalTotal() {
      return (this.totalProduct + this.totalGift).toFixed(2).replace(".", ",");
    },

    progressPercent() {
      return Math.min((this.totalProduct / 750) * 100, 100);
    }
  },

  methods: {
    increase() {
      this.quantity++;
    },

    decrease() {
      if (this.quantity > 1) this.quantity--;
    },

    toggleGift() {
      this.giftOpen = !this.giftOpen;
    },

    toggleGiftPrice() {
      this.giftSelected = !this.giftSelected;
    },

    toggleInstallment() {
      this.installmentOpen = !this.installmentOpen;
    }
  }
};
</script>



<style scoped>
/* ------- SEKME ------- */
 

.tabs {
  display: flex;
  gap: 40px;
  border-bottom: 2px solid #eee;
  margin-bottom: 20px;
}
.tabs span {
  cursor: pointer;
  padding-bottom: 8px;
  font-weight: bold;
}
.tabs .active {
  border-bottom: 3px solid #0047ba;
  color: #0047ba;
}
.tabs {
  display: flex;
  gap: 40px;
  margin-left: 250px;
}

/* ------- ANA YERLEŞİM ------- */
.cart-body {
  display: flex;
  gap: 30px;
  align-items: flex-start;
}

.cart-left {
  flex: 3;    /* Sepet alanı */
}

.cart-right {
  flex: 1;    /* Sipariş Özeti */
  min-width: 340px;  /* Çok daralmasın */
}


/* ------- ÜRÜN KARTI ------- */
.cart-item {
  display: flex;
  align-items: center;
  border: 1px solid #eee;
  padding: 15px;
  gap: 15px;
  margin-top: 10px;
}
.product-img {
  width: 80px;
}
.product-info {
  flex: 1;
}
.right-area {
  text-align: right;
}
.favorite-btn {
  width: 28px;
  height: 28px;
  border: 1px solid #eee;
  border-radius: 5px;
  text-align: center;
  line-height: 28px;
  font-size: 18px;
  color: red;
  margin-bottom: 8px;
}
.old-price {
  text-decoration: line-through;
  color: gray;
}
.discounted span {
  color: #2f7d32;
  font-weight: bold;
}
.cargo {
  color: #006db7; /* D&R tarzı mavi */
  font-size: 13px; /* Yazı puntosu küçültüldü */
  margin-top: 4px;
}

/* ------- HEDİYE PAKETİ ------- */
.gift-row {
  margin-top: 15px;
  border: 1px solid #eee;
  padding: 10px;
  display: flex;
  justify-content: space-between;
}
.gift-box {
  border: 1px solid #ddd;
  padding: 15px;
  margin-top: 6px;
  background: #fafafa;
  font-size: 13px;
}
.gift-product {
  display: flex;
  justify-content: space-between;
  margin: 10px 0;
}
.gift-textarea {
  width: 100%;
  min-height: 120px;
  padding: 10px;
  font-size: 14px;
}
.gift-box {
  color: #d32f2f;
  font-weight: 500;
}

/* ------- FAVORİ ------- */
.no-fav {
  text-align: center;
  margin-top: 80px;
}
.empty-heart {
  font-size: 60px;
  color: red;
}

/* ------- SİPARİŞ ÖZETİ ------- */
.summary-title {
  font-size: 16px;
  margin-bottom: 10px;
}
.summary-line {
  display: flex;
  justify-content: space-between;
  margin: 6px 0;
  font-size: 13px;
}
.summary-discount {
  background: #f1f8f1;
  padding: 8px;
  margin: 10px 0;
  font-size: 13px;
}
.discount-row,
.discount-sub {
  display: flex;
  justify-content: space-between;
}
.summary-total {
  display: flex;
  justify-content: space-between;
  margin: 12px 0;
  font-size: 14px;
}
.summary-total strong {
  font-size: 16px;
  color: #0047ba;
}
.summary-btn {
  width: 100%;
  background: #0047ba;
  color: white;
  border: none;
  padding: 9px;
  margin-top: 10px;
}

/* ALT BİLGİ */
.summary-bottom {
  background: #f1f8f1;
  padding: 8px;
  margin-top: 10px;
  font-size: 12px;
}
.progress-bar {
  background: #ddd;
  height: 6px;
  border-radius: 5px;
  margin: 6px 0;
}
.progress-fill {
  height: 6px;
  background: #2f7d32;
  border-radius: 5px;
}
.bottom-text {
  display: flex;
  justify-content: space-between;
  font-size: 12px;
}
.green-text {
  color: #1a7f37 !important; /* D&R yeşiline yakın ton */
  font-weight: 600;
}


.cart-body {
  display: flex;
  align-items: flex-start;
  gap: 40px;
}

.cart-left {
  flex: 3;
}

.cart-right {
  width: 360px;
  min-width: 360px;
}

.slider-wrapper {
  max-width: 100%;
  margin-top: 40px;
}

.installment-box {
  margin-top: 20px;
  border: 1px solid #ddd;
}
.installment-header {
  background: #eef4fb;
  color: #0047ba;
  font-weight: bold;
  padding: 12px 16px;
  display: flex;
  justify-content: space-between;
  cursor: pointer;
}
.installment-content {
  padding: 20px;
  background: white;
}
.banks {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
}
.bank-card {
  border: 1px solid #eee;
  padding: 15px;
  background: #fff;
}
.bank-logo {
  text-align: center;
  margin-bottom: 10px;
}
.bank-logo img {
  max-width: 120px;
  height: auto;
}
/* Banka tablosu satırları düzgün dizilsin */
.bank-table {
  width: 100%;
}

.row-header,
.row-data {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr; /* 3 kolon */
  gap: 10px;
  align-items: center;
  margin-top: 6px;
}

.row-header span,
.row-data span {
  white-space: normal;   /* Satır taşmasın */
  font-size: 14px;
  text-align: center;
}

/* Uzun fiyatlar alta kaymasın */
.row-data span {
  line-height: 1.6;
}

/* Yazıların birbirine girmemesi için */
.bank-note {
  margin-top: 10px;
  line-height: 1.5;
  font-size: 11px;   /* ⬅ Yazıyı küçültür */
  color: #555;
}

/* Logo ve tablo arası boşluk */
.bank-logo {
  margin-bottom: 15px;
}

/* Kart içi sıkışıklığı açalım */
.bank-card {
  padding: 12px;
}

</style>











