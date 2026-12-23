# Jalan Pelan — Travel Itinerary Planner

Aplikasi web *mobile-first* untuk merencanakan liburan dan menyesuaikan *itinerary* secara fleksibel saat sedang di perjalanan.

## Fitur Utama
- **Dual-Mode Lokasi:** Pencarian 1-klik Nominatim (hanya saat tombol **Cari** diklik atau `Enter`), **GPS**, dan *fallback* klik langsung di peta.
- **Smart Basecamp Simpel:** Basecamp pertama otomatis dipakai di seluruh hari; menambah basecamp baru cukup memilih chip hari (`Hari 1`, `Hari 2`, `Hari 3`) dengan konfirmasi jika hari tersebut sudah terisi.
- **Resilient Map Layer:** **CartoDB Voyager** sebagai *tile* utama, *fallback* otomatis ke **Esri World Street**, lalu **Grid Darurat** bila terjadi `tileerror`.
- **Kalkulasi Jarak:** Estimasi jarak (*Haversine*), waktu tempuh per moda transportasi, dan tautan navigasi Google Maps.
- **Penyimpanan Lokal:** Otomatis tersimpan di `localStorage` (`jalan_pelan_state_v2`).

## Cara Menjalankan di GitHub Pages
1. Upload `index.html` dan `README.md` ke *root* repositori GitHub.
2. Buka **Settings → Pages**.
3. Pilih **Source: Deploy from a branch**, branch **`main`**, folder **`/ (root)**, lalu **Save**.
4. Tunggu 1–2 menit lalu buka `https://<username>.github.io/<nama-repo>/`.
