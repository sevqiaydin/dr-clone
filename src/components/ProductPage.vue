<template>
  <div class="product-page-wrapper">
    <div class="product-container">

      <!-- SOL - ÜRÜN RESMİ -->
      <div class="product-left">
        <img :src="image" class="main-image" alt="Ürün Fotoğrafı" />
      </div>

      <!-- SAĞ - ÜRÜN BİLGİLERİ -->
      <div class="product-right">

        <h2 class="title">{{ title }}</h2>

        <div class="info-line">
          Yazar: {{ author }} | Hazırlayan: {{ editor }} | Yayınevi: {{ publisher }}
        </div>

        <div class="stats">
          ❤️ {{ favoriteCount }} kişi favoriledi |
          🛒 {{ cartCount }} kişi septetine ekledi
        </div>

        <div class="price-area">
          <span class="old">{{ oldPrice }}</span>
          <span class="badge">Sepette</span>
          <span class ="new">{{ newPrice }}</span>
        </div>

        <!-- FORMAT -->
        <h4>Tüm Formatlar (1 Adet)</h4>

        <div class="format-box">
          <img :src="image" class="small-image" />
          <span>Ciltli</span>
        </div>

        <!-- BUTON -->
        <button class="cart-btn">Sepete Ekle</button>

        <!-- KARGO -->
        <div class="shipping">
          🚚 Tahmini Kargoya Verilme Tarihi: {{ shippingDate }} <br>
          🎁 750 TL ve üzeri siparişlerinizde kargo bedava!
        </div>

        <!-- ÖNE ÇIKAN BİLGİLER -->
        <div class="details">
          <h4>Öne Çıkan Bilgiler</h4>

          <div class="detail-grid">
            <div><b>Hamur Tipi:</b> {{ paperType }}</div>
            <div><b>İlk Baskı:</b> {{ printYear }}</div>
            <div><b>Medya:</b> {{ mediaType }}</div>
            <div><b>Ebat:</b> {{ size }}</div>
            <div><b>Dil:</b> {{ language }}</div>
          </div>

        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: "ProductPage",

  props: {
    image: String,
    title: String,
    author: String,
    editor: String,
    publisher: String,
    oldPrice: String,
    newPrice: String,
    favoriteCount: Number,
    cartCount: Number,
    shippingDate: String,
    paperType: String,
    printYear: String,
    mediaType: String,
    size: String,
    language: String
  }
};
</script>

<style scoped>

.product-page-wrapper {
  display: flex;
  justify-content: center;
  margin-top: 60px;
}

.product-container {
  display: flex;
  gap: 60px;
  width: 900px;
}

.product-left {
  display: flex;
  justify-content: center;
  align-items: flex-start;
}

.main-image {
  width: 260px;
  object-fit: contain;
}

.product-right {
  flex: 1;
}

.title {
  margin-bottom: 10px;
}

.info-line {
  margin: 10px 0;
  color: #444;
}

.stats {
  margin: 8px 0;
  color: #555;
}

.price-area {
  margin-top: 15px;
  margin-bottom: 10px;
  font-size: 18px;
}

.old {
  text-decoration: line-through;
  margin-right: 10px;
  color: #888;
}

.badge {
  background: #9cff9c;
  padding: 4px 8px;
  margin-right: 10px;
  font-weight: bold;
}

.new {
  color: green;
  font-size: 22px;
  font-weight: bold;
}

/* Format kutusu */
.format-box {
  display: flex;
  align-items: center;
  gap: 10px;
  border: 1px solid red;
  width: 140px;
  padding: 6px;
  margin-top: 8px;
}

.small-image {
  width: 40px;
  height: auto;
}

/* Sepete Ekle Butonu */
.cart-btn {
  width: 100%;
  padding: 14px;
  background: #0a3fa8;
  color: white;
  border: none;
  font-size: 16px;
  margin: 20px 0;
  cursor: pointer;
}

.cart-btn:hover {
  background: #08338a;
}

/* Kargo Yazıları */
.shipping {
  color: #0a3fa8;
  margin-bottom: 25px;
  line-height: 1.6;
}

/* Öne Çıkan Bilgiler */
.detail-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 8px;
  color: #444;
  margin-top: 10px;
}

</style>
