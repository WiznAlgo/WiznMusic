KEYSTORE DIKECUALIKAN DEMI KEAMANAN
=================================
File signing private key (release.keystore / debug.keystore) sengaja TIDAK disertakan di dalam ZIP ini.

Untuk build APK sendiri:
1. Buat keystore release baru (jika belum punya):
   keytool -genkeypair -v -keystore release.keystore -alias wiznmusic \
     -keyalg RSA -keysize 2048 -validity 10000
2. Simpan file release.keystore di folder ini (WiznMusic/app/keystore/release.keystore).
3. Salin local.properties.example -> local.properties dan isi password/alias.
4. Untuk GitHub Actions (.github/workflows/build.yml), encode keystore ke base64 lalu simpan ke GitHub Secrets:
   - RELEASE_KEYSTORE
   - RELEASE_STORE_PASSWORD
   - RELEASE_KEY_ALIAS
   - RELEASE_KEY_PASSWORD
   - DEBUG_KEYSTORE (opsional)
   - DEBUG_STORE_PASSWORD / DEBUG_KEY_ALIAS / DEBUG_KEY_PASSWORD (opsional)

Catatan penting: jika Anda ingin update APK langsung di atas instalasi WiznMusic lama tanpa uninstall,
WAJIB memakai release.keystore asli yang sama (jangan diganti dengan keystore baru).
