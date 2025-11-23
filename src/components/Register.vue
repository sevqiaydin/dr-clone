<template>
  <div class="register-container">
    <div class="register-box">

      <!-- SOL FORM -->
      <div class="register-form">
        <h2>{{ title }}</h2>

        <label>Adınız <span class="required">*</span></label>
        <input type="text" />

        <label>Soyadınız <span class="required">*</span></label>
        <input type="text" />

        <label>E-Posta Adresiniz <span class="required">*</span></label>
        <input type="email" />

        <label>Şifre  <span class="required">*</span></label>
        <input type="password" />

        <div class="password-rules">
          • 6 Karakter &nbsp; • 1 Harf &nbsp; • 1 Rakam
        </div>

        <!-- CHECKBOX ALANLARI -->
        <div class="checkbox-group">
          <div class="checkbox-item">
            <input type="checkbox" />
            <span>
              Turkuvaz Müzik Kitap Mağazacılık Pazarlama A.Ş tarafından
              ticari elektronik ileti gönderilmesi için
              <a href="#">burada</a> belirtilenlere iznim vardır.
            </span>
          </div>

          <div class="checkbox-item">
            <input type="checkbox" />
            <span><a href="#">Üyelik Sözleşmesi</a>'ni okudum, onaylıyorum.</span>
          </div>

          <div class="checkbox-item">
            <input type="checkbox" />
            <span><a href="#">D&R Üyeliği Aydınlatma Metni</a>'ni okudum, anladım.</span>
          </div>
        </div>

        <!-- SAHTE CAPTCHA -->
        <div class="captcha">
          <input type="checkbox" />
          <span>Ben robot değilim</span>
          <img src="@/assets/recaptcha.png" />
        </div>

        <button class="register-btn">{{ buttonText }}</button>

        <p class="login-text">
          Hesabınız Var mı? <span>Giriş Yap</span>
        </p>
      </div>

      <!-- SAĞ GÖRSEL -->
      <div class="register-image">
        <img :src="image" />
      </div>

    </div>
  </div>
</template>

<script>
export default {
  name: "RegisterForm",

  props: {
    title: String,
    buttonText: String,
    image: String
  }
};
</script>

<style scoped>
.register-container {
  display: flex;
  justify-content: center;
  margin-top: 60px;
}

.required {
  color: red; /*yıldızları kırmızı yaptım */
}


.register-box {
  display: flex;
  width: 1000px;
  background: white;
}

/* SOL */
.register-form {
  width: 40%;
  padding: 30px;
}

.register-form h2 {
  margin-bottom: 20px;
}

.register-form label {
  display: block;
  margin-top: 15px;
  font-weight: bold;
}

.register-form input[type="text"],
.register-form input[type="email"],
.register-form input[type="password"] {
  width: 100%;
  padding: 12px;
  margin-top: 6px;
  background: #eef3f9;
  border: none;
  border-radius: 5px;
}

.password-rules {
  font-size: 13px;
  margin: 10px 0 15px;
  color: #444;
}

/* CHECKBOX ALANI */
.checkbox-group {
  margin-top: 20px;
  display: flex;
  flex-direction: column;
  gap: 15px;
}

.checkbox-item {
  display: flex;
  align-items: flex-start;
  gap: 10px;
}

.checkbox-item span {
  font-size: 14px;
  line-height: 1.5;
}

.checkbox-item a {
  color: #0a3fa8;
  text-decoration: underline;
}

/* CAPTCHA */
.captcha {
  margin-top: 20px;
  display: flex;
  align-items: center;
  background: #f6f6f6;
  padding: 10px;
  gap: 10px;
}

.captcha img {
  height: 35px;
}

/* BUTTON */
.register-btn {
  margin-top: 20px;
  width: 100%;
  padding: 14px;
  background: #0a3fa8;
  color: white;
  font-size: 16px;
  border: none;
  cursor: pointer;
  border-radius: 5px;
}

/* ALT YAZI */
.login-text {
  margin-top: 20px;
  text-align: center;
}

.login-text span {
  color: #0a3fa8;
  font-weight: bold;
  cursor: pointer;
}

/* SAĞ FOTO */
.register-image {
  width: 60%;
}

.register-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}
</style>
