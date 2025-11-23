<template>
  <footer class="footer">

    <!-- ÜST KISIM -->
    <div class="footer-top">

      <!-- SOL: 8 BAŞLIK -->
      <div class="footer-sections">

        <div 
          v-for="(section, index) in sections" 
          :key="index"
          class="footer-column"
        >
          <h4>{{ section.title }}</h4>

          <ul>
            <li v-for="(link, i) in section.links" :key="i">
              {{ link }}
            </li>
          </ul>
        </div>

      </div>

      <!-- SAĞ: BİLGİ + SOSYAL -->
      <div class="footer-right">

        <div class="footer-info">
          <div 
            v-for="(item, index) in infoLinks" 
            :key="index" 
            class="info-item"
          >
            <img :src="item.icon" />
            <span>{{ item.text }}</span>
          </div>
        </div>

        <div class="social-section">
          <p>Bizi Takip Edin</p>
          <div class="social-icons">
            <img 
              v-for="(icon, index) in socials" 
              :key="index"
              :src="icon"
              class="social-icon"
            />
          </div>
        </div>

        <div class="app-section">
          <p>Mobil Uygulamalar</p>
          <img :src="appStore" />
          <img :src="googlePlay" />
        </div>

      </div>

    </div>

    <!-- ALT KISIM -->
    <div class="footer-bottom">
      <p>
        © Copyright 2000 - 2025 Turkuvaz Müzik Kitap Mağazacılık ve Pazarlama A.Ş. 
        Tüm hakları saklıdır.
      </p>

      <div class="payment-icons">
        <img 
          v-for="(icon, index) in paymentIcons" 
          :key="index"
          :src="icon"
        />
      </div>
    </div>

  </footer>
</template>

<script>
export default {
  name: "FooterPage",

  props: {
    sections: Array,
    infoLinks: Array,
    socials: Array,
    appStore: String,
    googlePlay: String,
    paymentIcons: Array
  }
};
</script>

<style scoped>
.footer {
  margin-top: 80px;
  padding: 40px 60px;
  background: white;
  border-top: 1px solid #eee;
  font-family: Arial, sans-serif;
}

.footer-top {
  display: flex;
  justify-content: space-between;
  gap: 40px;
}

/* Sol alan */
.footer-sections {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 50px 80px;
}

.footer-column h4 {
  margin-bottom: 12px;
  font-size: 15px;
  font-weight: 600;
}

.footer-column ul {
  list-style: none;
  padding: 0;
  margin: 0;
}

.footer-column li {
  font-size: 13px;
  padding: 4px 0;
  cursor: pointer;
  color: #555;
}

.footer-column li:hover {
  color: #0046be;
}

/* Sağ alan */
.footer-right {
  width: 260px;
}

.footer-info .info-item {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 10px;
  font-size: 13px;
  color: #555;
}

.footer-info img {
  width: 18px;
  height: 18px;
}

.social-section {
  margin-top: 20px;
}

.social-icons {
  display: flex;
  gap: 10px;
  margin-top: 5px;
}

.social-icon {
  width: 30px;
  height: 30px;
}

.app-section {
  margin-top: 20px;
}

.app-section img {
  display: block;
  width: 130px;
  margin-top: 6px;
}

/* ALT */
.footer-bottom {
  border-top: 1px solid #eee;
  margin-top: 40px;
  padding-top: 20px;
  font-size: 12px;
  color: #999;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.payment-icons img {
  height: 30px;
  margin-left: 10px;
}
</style>


