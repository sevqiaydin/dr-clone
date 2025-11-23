<template>
  <div class="login-container">
    <div class="login-box">

      <!-- SOL TARAF -->
      <div class="login-form">
        <h2>{{ title }}</h2>

        <!-- Sekmeler -->
        <div class="tabs">
          <button 
            :class="{ active: activeTab === 'email' }" 
            @click="activeTab = 'email'"
          >
            E-Posta
          </button>

          <button 
            :class="{ active: activeTab === 'phone' }" 
            @click="activeTab = 'phone'"
          >
            Cep Telefonu
          </button>
        </div>

        <!-- EMAIL FORM -->
        <div v-if="activeTab === 'email'">
          <label>E-Posta Adresi</label>
          <input type="text" />

          <label>Şifre</label>
          <input type="password" />
        </div>

        <!-- TELEFON FORM -->
        <div v-if="activeTab === 'phone'">
          <label>Cep Telefon No</label>
          <input type="text" placeholder="(5__) ___ __ __" />
        </div>

        <div class="checkbox-row">
          <label><input type="checkbox" /> Beni Hatırla</label>
          <span class="forgot">Şifremi Unuttum</span>
        </div>

        <!-- SAHTE ROBOT KUTUSU -->
        <div class="captcha">
          <input type="checkbox" />
          <span>Ben robot değilim</span>
          <img src="@/assets/recaptcha.png" alt="recaptcha" />
        </div>

        <a href="#" class="privacy">Gizlilik İlkesi</a>

        <button class="login-btn">{{ buttonText }}</button>

        <p class="register-text">
          Hesabınız Yok Mu? <span>Üye Olun</span>
        </p>
      </div>

      <!-- SAĞ TARAF GÖRSEL -->
      <div class="login-image">
        <img :src="image" />
      </div>

    </div>
  </div>
</template>

<script>
export default {
  name: "LoginForm",

  props: {
    title: String,
    buttonText: String,
    image: String
  },

  data() {
    return {
      activeTab: "email"
    };
  }
};
</script>

<style scoped>
.login-container {
  display: flex;
  justify-content: center;
  margin-top: 60px;
}

.login-box {
  display: flex;
  width: 1000px;
  background: white;
}

.login-form {
  width: 40%;
  padding: 30px;
}

.login-form h2 {
  margin-bottom: 20px;
}

.tabs {
  display: flex;
  gap: 15px;
  margin-bottom: 20px;
}

.tabs button {
  padding: 10px 20px;
  border: 1px solid #ddd;
  background: #f6f6f6;
  cursor: pointer;
  border-radius: 5px;
}

.tabs button.active {
  background: #0a3fa8;
  color: white;
  border: none;
}

.login-form label {
  display: block;
  margin-top: 15px;
  font-weight: bold;
}

.login-form input[type="text"],
.login-form input[type="password"] {
  width: 100%;
  padding: 12px;
  margin-top: 6px;
  background: #eef3f9;
  border: none;
  border-radius: 5px;
}

.checkbox-row {
  margin: 15px 0;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.forgot {
  color: red;
  cursor: pointer;
  font-size: 14px;
}

.captcha {
  display: flex;
  align-items: center;
  margin: 15px 0;
  background: #f6f6f6;
  padding: 10px;
  gap: 10px;
}

.captcha img {
  height: 35px;
}

.privacy {
  display: block;
  margin-bottom: 20px;
  color: #0a3fa8;
  font-size: 14px;
}

.login-btn {
  width: 100%;
  padding: 14px;
  background: #0a3fa8;
  color: white;
  font-size: 16px;
  border: none;
  cursor: pointer;
  border-radius: 5px;
}

.register-text {
  margin-top: 20px;
  text-align: center;
}

.register-text span {
  color: #0a3fa8;
  font-weight: bold;
  cursor: pointer;
}

/* SAĞ FOTO */
.login-image {
  width: 60%;
}

.login-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}
</style>

