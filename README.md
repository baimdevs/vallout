# VaultKu 🔐

**VaultKu** adalah aplikasi **Password Manager & Teks Terenkripsi offline** untuk Android yang dibangun dengan **Kotlin + Jetpack Compose (Material 3)** dan mesin kriptografi **Rust (`cargo-ndk` + JNI)**.

Seluruh akun, password, dan catatan teks disimpan terenkripsi penuh dalam satu file `.enc` di luar folder aplikasi (misalnya `/sdcard/Documents/VaultKu.enc`), sehingga data tetap aman dan bisa dibuka kembali meski APK di-uninstall dan di-install ulang.

---

## ✨ Fitur Utama

- **Enkripsi Penuh (Zero Plaintext)** — Menggunakan **Argon2id** (32 MiB, iterasi 3, paralelisme 2) untuk derivasi kunci dan **XChaCha20-Poly1305** (AEAD) melalui modul native Rust dengan `zeroize` untuk membersihkan kunci/password dari RAM.
- **Penyimpanan Persisten (SAF)** — Menggunakan Storage Access Framework untuk membuat dan membuka file `.enc` pilihan pengguna tanpa memerlukan izin `MANAGE_EXTERNAL_STORAGE`.
- **Anti-Screenshot & Anti-Recording** — Memasang `FLAG_SECURE` untuk memblokir screenshot, perekaman layar, dan menyembunyikan preview layar di menu Recent Apps.
- **Salin Aman + Auto-Clear 30 Detik** — Memakai `ClipDescription.EXTRA_IS_SENSITIVE` (Android 13+) agar teks sensitif tidak tampil di popup/riwayat keyboard, lengkap dengan timer otomatis hapus clipboard 30 detik dan indikator progress bar tipis.
- **Biometric Unlock (Opsional)** — Mendukung pembukaan vault dengan sidik jari (`BiometricPrompt` + Android Keystore `BIOMETRIC_STRONG`).
- **Auto-Lock** — Vault otomatis mengunci saat aplikasi berpindah ke background atau layar dimatikan (`ON_STOP`).
- **UI Modern & Micro-Animasi** — Tema gelap Material 3 dengan transisi spring `AnimatedContent`, kartu expandable (`animateContentSize`), animasi *shake* saat password salah, tombol salin interaktif berubah menjadi ikon centang, dan generator password acak bawaan.

---

## 🛠 Tech Stack & Arsitektur

| Lapisan | Teknologi |
| :--- | :--- |
| UI / UX | Kotlin, Jetpack Compose, Material 3 |
| Core Enkripsi | Rust (`argon2`, `chacha20poly1305`, `getrandom`, `zeroize`) |
| Bridge Native | `cargo-ndk` + `jni` (`libvault_core.so`) |
| Target ABI | `arm64-v8a`, `armeabi-v7a` (16 KB page alignment) |
| Penyimpanan | Android Storage Access Framework (SAF) |
| Build / CI | Gradle 8.9 + GitHub Actions (`ubuntu-latest`) |

### Format File Vault (`.enc`)

```text
[MAGIC: "VLT1" (4B)] [VERSION: 0x01 (1B)] [FLAGS: 0x00 (1B)] [SALT (16B)] [NONCE (24B)] [CIPHERTEXT + POLY1305 TAG]
```

Header total berukuran **46 byte**. Tidak ada data akun atau judul yang disimpan dalam bentuk plaintext.

### Struktur Proyek

```text
vault-android/
├── app/
│   ├── build.gradle.kts
│   ├── proguard-rules.pro
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── java/com/vaultandroid/app/
│       │   ├── MainActivity.kt
│       │   ├── crypto/VaultCrypto.kt
│       │   ├── data/VaultModels.kt
│       │   ├── ui/
│       │   │   ├── VaultViewModel.kt
│       │   │   ├── components/EntryEditorSheet.kt
│       │   │   ├── screens/{WelcomeScreen,LockScreen,VaultListScreen}.kt
│       │   │   └── theme/Theme.kt
│       │   └── util/{BiometricHelper,SafStorageHelper,SecureClipboardHelper,WindowSecurity}.kt
│       └── jniLibs/                 # Output compile Rust .so
└── rust-core/
    ├── Cargo.toml
    └── src/
        ├── crypto.rs                # Logika Argon2id + XChaCha20-Poly1305
        └── lib.rs                   # Jembatan JNI tahan-panic
```

---

## 📲 Cara Menggunakan

1. **Download & Install** file APK dari halaman **Releases** repositori ini (aktifkan izin *Install from unknown sources* bila diminta).
2. Saat pertama kali dibuka:
   - Pilih **Buat Vault Baru** untuk menyimpan file `VaultKu.enc` baru di lokasi pilihan (disarankan `/sdcard/Documents/`) dan buat Master Password.
   - Atau pilih **Buka Vault Lama (.enc)** untuk memulihkan vault lama setelah install ulang.
3. Setelah terbuka, tekan tombol **`+`** untuk menambah **Password** (tersedia generator password acak) atau **Teks Aman**.
4. Ketuk ikon **sidik jari** di pojok kanan atas untuk mengaktifkan atau menonaktifkan Biometric Unlock.
5. **Penting:** Jangan lupa Master Password. Karena aplikasi 100% offline dan *zero plaintext*, tidak ada fitur reset password jika password hilang.

---

## 🔨 Build dari Source

### Prasyarat
- JDK 17
- Gradle 8.9
- Android SDK Platform 35, Build-Tools 35.0.0, dan NDK r27 (`27.2.12479018`)
- Rust stable dengan target `aarch64-linux-android` & `armv7-linux-androideabi`
- `cargo-ndk` (`cargo install cargo-ndk --locked`)

### Perintah Build

```bash
# 1. Jalankan unit test Rust
cd vault-android/rust-core
cargo test --release

# 2. Compile library native Rust (.so) dengan alignment 16 KB
mkdir -p ../app/src/main/jniLibs
RUSTFLAGS="-C link-arg=-Wl,-z,max-page-size=16384" \
  cargo ndk -t arm64-v8a -t armeabi-v7a -o ../app/src/main/jniLibs build --release

# 3. Verifikasi simbol JNI
cd ..
nm -D --defined-only app/src/main/jniLibs/arm64-v8a/libvault_core.so | grep Java_com_vaultandroid_app_crypto_VaultCrypto

# 4. Build Debug APK
gradle assembleDebug
```

Hasil APK tersedia di `vault-android/app/build/outputs/apk/debug/`.

---

## ⚠️ Catatan Versi Debug

- Hanya mendukung perangkat Android fisik berarsitektur ARM (`arm64-v8a` & `armeabi-v7a`), belum menyertakan `x86_64` untuk emulator.
- Di-sign dengan *debug keystore* bawaan Gradle; saat beralih ke versi Release APK nantinya, uninstall versi debug terlebih dahulu lalu buka kembali file `.enc` yang sama.
- Belum tersedia fitur **Ganti Master Password** dan backup/rotasi file otomatis.
- Pastikan menggunakan penyimpanan lokal (seperti `/sdcard/Documents/`) untuk dukungan penuh izin tulis persisten SAF.
- Pada beberapa layar kecil, keyboard bisa menutupi sebagian tombol input di sheet/lock screen (akan disempurnakan di iterasi berikutnya).

---

## Lisensi

Bebas digunakan dan dikembangkan untuk kebutuhan pribadi maupun pembelajaran.
