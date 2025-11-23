
<template>
  <header class="header">
    <!-- Üst Menü -->
    <div class="top-bar">
      <!-- Logo -->
      <div class="logo">
        <img src="@/assets/dr-logo.jpg" alt="D&R Logo" />
      </div>

      <!-- Arama Çubuğu -->
      <div class="search-bar">
        <input type="text" placeholder="Ürün, kategori veya marka arayın." />
        <button class="search-button">
          <img src="@/assets/arama.png" alt="Ara" />
        </button>
      </div>

        <!-- Sağ Menü -->
      <div class="user-actions">

        <!-- ✅ HESABIM (Hover ile Açılan) -->
        <div class="account-area"
             @mouseenter="showAccount = true"
             @mouseleave="showAccount = false">

          <div class="action-item">
            <img src="@/assets/kullanıcı.png" alt="Hesabım" />
            <span>Hesabım</span>
          </div>

          <!-- DROPDOWN -->
          <div v-if="showAccount" class="account-dropdown">
            <p class="welcome-text">Merhaba</p>

            
           <ul>
           <li>Siparişlerim</li>
           <li>Listelerim</li>
           <li>Değerlendirmelerim</li>
           <li>Hediye Kartlarım</li>
           <li>e-Kitaplarım</li>
           <li>Üyelik Bilgilerim</li>
           <li>İlgi Alanları Ekle</li>
           <li>Çıkış Yap</li>
        
        </ul>

          </div>
        </div>
     

        <div class="action-item">
          <img src="@/assets/favori.png" alt="Favoriler" />
          <span>Favori Listem</span>
        </div>

        <div class="action-item">
          <img src="@/assets/sepetim.png" alt="Sepet" />
          <span>Sepetim</span>
        </div>
      </div>
    </div>

    <!-- Alt Menü -->
    <nav class="bottom-bar">
      <ul>
        <li><a href="#">KİTAP</a></li>
        <li><a href="#">EĞİTİM<br />KİTAPLARI</a></li>
        <li><a href="#">ÇOCUK<br />KİTAPLARI</a></li>
        <li><a href="#">YABANCI<br />DİLDE<br />KİTAPLAR</a></li>
        <li><a href="#">ELEKTRONİK</a></li>
        <li><a href="#">HOBİ,<br />OYUNCAK</a></li>
        <li><a href="#">OFİS,<br />KIRTASİYE</a></li>
        <li><a href="#">MÜZİK,<br />HEDİYELİK EŞYA</a></li>
        <li class="special"><a href="#">SÜPER FIRSATLAR</a></li>
      </ul>
    </nav>
         <!-- KARARTMA -->
      <div 
         v-if="showAccount"
         class="overlay"
         @click="showAccount = false">
      </div>
  </header>
</template>

<script>
export default {
  name: "HeaderComponent",
  data() {
    return {
      showAccount: false
    };
  }
};
</script>


<style scoped>
/* Genel */
.header {
  background-color: #ffffff;
  border-bottom: 1px solid #ddd;
  font-family: Arial, sans-serif;
}

/* Üst Menü */
.top-bar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 10px 40px;
}

.logo img {
  height: 65px;
}

/* Arama kutusu */
.search-bar {
  display: flex;
  align-items: center;
  width: 400px;
  background-color: #f7f7f7;
  border-radius: 18px;
  padding: 4px 6px;
  border: 1px solid #ccc;
}

.search-bar input {
  flex: 1;
  border: none;
  outline: none;
  background: transparent;
  font-size: 14px;
  padding: 5px 8px;
}

.search-button {
  background-color: #0046be;
  border: none;
  width: 28px;
  height: 28px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
}

.search-button:hover {
  background-color: #003c9e;
}

.search-button img {
  width: 14px;
  height: 14px;
  object-fit: contain;
  filter: brightness(0) invert(1);
}

/* Sağ Menü */
.user-actions {
  display: flex;
  gap: 40px;
  align-items: center;
}

.action-item {
  display: flex;
  flex-direction: row;
  align-items: center;
  font-size: 12px;
  color: #333;
  cursor: pointer;
  gap: 6px;
}

.action-item img {
  width: 24px;
  height: 24px;
  margin-bottom: 4px;
}

/* Hover açılır menü */
.account-area {
  position: relative;
}

.account-dropdown {
   position: absolute;
  top: 45px;
  right: 0;
  width: 240px;
  background: white;
  padding: 15px;
  border: 1px solid #ddd;
  z-index: 1001;
  box-shadow: 0 10px 20px rgba(0,0,0,0.15);
}


.account-dropdown ul {
  list-style: none;
  padding: 0;
  margin: 0;
}

.account-dropdown ul li {
  padding: 8px 10px;
  transition: 0.2s;
  cursor: pointer;
}
.account-dropdown ul li:hover {
  color: #0655d4ff;
}

/* KARARTMA */
.overlay {
  position: fixed;
  inset: 0;
  background: rgba(0,0,0,0.6);
  z-index: 1000;
}

.welcome-text {
  font-weight: bold;
  margin-bottom: 10px;
}

.login-btn {
  width: 100%;
  background: #0047ba;
  color: white;
  border: none;
  padding: 8px;
  margin-bottom: 6px;
}

.register-btn {
  width: 100%;
  border: 1px solid #0047ba;
  background: white;
  color: #0047ba;
  padding: 8px;
  margin-bottom: 10px;
}

.account-dropdown ul {
  list-style: none;
  padding: 0;
  margin: 0;
  font-size: 14px;
}

.account-dropdown ul li {
  padding: 6px 0;
  cursor: pointer;
}

.account-dropdown ul li:hover {
  background: #f3f6fb;
}


/* Alt Menü */
.bottom-bar {
  background-color: #f7f7f7;
  border-top: 1px solid #ddd;
}

.bottom-bar ul {
  list-style: none;
  display: flex;
  justify-content: center;
  padding: 10px 0;
  margin: 0;
  gap: 70px;
}

.bottom-bar a {
  text-decoration: none;
  color: #333;
  font-weight: 600;
}

.bottom-bar a:hover {
  color: #0046be;
}

/* SÜPER FIRSATLAR */
.bottom-bar .special a {
  color: #d60000;
  font-weight: bold;
}

.bottom-bar .special a:hover {
  text-decoration: underline;
}
</style>

