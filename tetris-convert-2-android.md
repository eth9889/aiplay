Cara termudah untuk mengubah kode HTML/JS game Tetris di atas menjadi aplikasi Android (APK) adalah dengan menggunakan **WebView**. Karena game kita sudah berbasis web (HTML5), kita bisa "membungkus"nya ke dalam aplikasi Android tanpa perlu menulis ulang kodenya dalam Java/Kotlin.

Berikut adalah 3 metode mulai dari yang paling mudah hingga yang paling profesional:

### Metode 1: Menggunakan Converter Online (Paling Cepat & Mudah)
Jika Anda tidak ingin menginstall software apa pun, Anda bisa menggunakan layanan konverter online.

**Alat:** [AppsGeyser](https://appsgeyser.com/) atau [AndroChef](https://androchef.com/)

**Langkah-langkah:**
1.  Simpan kode game di atas menjadi file `index.html`.
2.  Upload file tersebut ke hosting gratis (seperti GitHub Pages atau Netlify) agar punya URL. *Atau gunakan fitur "Paste HTML Code" jika disediakan.*
3.  Daftar di **AppsGeyser**.
4.  Pilih opsi **"Create App"** -> pilih kategori **"HTML/JS"** atau **"Website"**.
5.  Masukkan URL game Anda atau paste kodenya.
6.  Beri nama aplikasi (misal: "Tetris Mini"), pilih ikon, dan klik **Create**.
7.  Unduh file APK-nya.

*Kelebihan:* Instan, tidak perlu coding Android.
*Kekurangan:* Terkadang ada iklan bawaan dari platform converter.

---

### Metode 2: Menggunakan Apache Cordova (Standar Developer)
Ini adalah cara standar yang digunakan developer web untuk membuat aplikasi mobile.

**Alat yang diperlukan:** Node.js, JDK, dan Android Studio (untuk build APK).

**Langkah-langkah:**

1.  **Install Cordova** (via Command Prompt/Terminal):
    ```bash
    npm install -g cordova
    ```

2.  **Buat Project Baru:**
    ```bash
    cordova create tetris-app com.example.tetris TetrisApp
    cd tetris-app
    ```

3.  **Masukkan Game Anda:**
    *   Buka folder project `tetris-app`.
    *   Masuk ke folder `www`.
    *   Hapus file default di dalamnya, lalu copy-paste file `index.html` game tetris Anda tadi ke situ.

4.  **Tambahkan Platform Android:**
    ```bash
    cordova platform add android
    ```

5.  **Build APK:**
    ```bash
    cordova build android
    ```

6.  File APK akan berada di folder `platforms/android/app/build/outputs/apk/debug/`.

*Kelebihan:* Aplikasi asli tanpa iklan pihak ketiga, bisa diupload ke Play Store.
*Kekurangan:* Perlu setup environment (JDK, Gradle, Android Studio) yang agak ribet untuk pemula.

---

### Metode 3: Menggunakan Android Studio (WebView Manual)
Jika Anda ingin belajar pemrograman Android native sambil memanfaatkan kode web Anda.

**Alat:** Android Studio.

**Langkah-langkah Singkat:**
1.  Buat Project baru di Android Studio (pilih "Empty Views Activity").
2.  Buka `res/layout/activity_main.xml`, tambahkan komponen `<WebView>` yang memenuhi layar.
3.  Buka folder `app/src/main/assets`. Buat folder `assets` jika tidak ada.
4.  Copy file `index.html` game Anda ke dalam folder `assets`.
5.  Buka `MainActivity.java` (atau `.kt`), tambahkan kode untuk memuat WebView:
    ```java
    WebView webView = findViewById(R.id.webview);
    webView.getSettings().setJavaScriptEnabled(true);
    webView.loadUrl("file:///android_asset/index.html");
    ```
6.  Klik menu **Build** -> **Build Bundle(s) / APK(s)** -> **Build APK(s)**.

### Rekomendasi
Jika hanya untuk main sendiri atau berbagi ke teman, gunakan **Metode 1 (AppsGeyser)**. Namun, jika Anda serius ingin mengembangkan game ini lebih lanjut, gunakan **Metode 2 (Cordova)** atau **Metode 3 (Android Studio)** karena memberikan kontrol penuh atas aplikasi.