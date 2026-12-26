# Simulasi Peradaban Islam
Buka `index.html` di Chrome, Edge, Firefox, atau Safari terbaru, pilih bahasa, lalu narasi suara, peta, dan teks berjalan bersama. Tidak perlu internet. Ekstrak ZIP lebih dulu, jangan dibuka dari dalam ZIP.

**English:** extract the ZIP, open `index.html` in a recent browser, and choose a language. Voice, map, and narration run together. No internet needed.

- `web/`: berkas aplikasi daring. `src/`: skrip dan data penyusun (`titik.txt` nilai sebaran; `isi.py`, `tambahan.py`, `tambahan2.py`, dan `tambahan3.py` isi sejarah; `en.py` terjemahan Inggris; `narasi.py` naskah narasi; `suara.py` pembuat suara). Urutan bangun: `model.py`, `data.py`, `suara.py id`, `suara.py en`, `dwibahasa.py`, `luring.py`.
- Indeks sebaran adalah perkiraan penyusun, bukan sensus. Batas kekuasaan adalah pendekatan per abad.

## Sumber dan lisensi
- Wilayah kekuasaan: historical-basemaps, A. Ourednik, https://github.com/aourednik/historical-basemaps, GPL-3.0. `kekuasaan.json` adalah turunannya (disederhanakan, diberi nama Indonesia, ditambah poligon perkiraan) dan mengikuti GPL-3.0; skrip pembuatnya ada di `src/data.py`.
- Relief dan elevasi: Terrain Tiles (Mapzen/AWS). Rona dan batas negara: Natural Earth (domain publik).
- Persen Muslim 1945–2010: World Religion Project, National Religion Dataset v1.1 (Maoz & Henderson).
- three.js r128: MIT. Fon Reem Kufi dan Figtree: SIL Open Font License.
- Isi sejarah: PDF dan gambar referensi proyek, historyofislam.com (terbaca sampai 1223), dan linimasa Wikipedia abad ke-7 sampai ke-20 (CC BY-SA 4.0). Rujukan tiap peristiwa tampil di aplikasi.
- Suara narasi: suara komputer Piper. Inggris `en_GB-cori-high` (rekaman LibriVox, domain publik). Indonesia `id_ID-news_tts-medium`; data latihnya tampaknya INDspeech News TTS, CC BY-NC-SA 4.0, jadi anggap untuk pemakaian nonkomersial sampai lisensinya dipastikan.
