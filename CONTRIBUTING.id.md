# Berkontribusi

Terima kasih atas bantuan Anda. Koreksi, bab baru, dan terjemahan sangat diterima, dalam bahasa Indonesia
atau bahasa Inggris. English: [CONTRIBUTING.md](CONTRIBUTING.md).

Untuk perbaikan kecil (salah ketik, tautan rusak), sunting file langsung di GitHub dan buka pull request.
Untuk perubahan yang lebih besar, buka issue terlebih dahulu agar pekerjaan yang sama tidak dikerjakan dua kali.

## Persiapan

```bash
git clone https://github.com/osgeoid/basic-atlas.git
cd basic-atlas
conda env create -f environment.yml
conda activate tutorial
python tools/site.py preview
```

Anda juga memerlukan [Quarto](https://quarto.org/docs/get-started/) 1.11 atau lebih baru di PATH. `preview`
membuka situs di peramban dan memuatnya ulang setiap kali Anda menyimpan file.

## Menulis atau mengubah sebuah bab

- Mulai bab baru dengan `python tools/new_chapter.py NN nama "Judul" --lang id` (tanpa `--lang id` untuk
  bahasa Inggris, `--qmd` untuk halaman tanpa kode). Bab itu ditambahkan ke `tutorial.yml`; sunting
  `summary`-nya di sana.
- Ikuti susunan bab-bab yang sudah ada (Bab 13 adalah contoh yang khas): front matter dengan `glance`, tujuan
  pembelajaran, "Sebelum menjalankan", bagian bernomor, "Lihat dulu sebelum lanjut" setelah sebuah hasil, kesalahan
  dalam bab itu, checkpoint di akhir, pemecahan masalah, dan bagian selanjutnya.
- **Pakai judul yang lugas.** Judul tutorial, bab, bagian, peta, dan grafik menyebutkan topik atau metodenya:
  "Klasifikasi bentuk lahan", bukan "Wajah-wajah bumi". Jangan memakai judul puitis, metafora, atau permainan kata.
  Nama file mengikuti judulnya.
- **Ukur atau kutip.** Setiap angka dan fakta berasal dari satu baris `ledger.md`, dirujuk dalam teks sebagai
  "ledger L1". Baris hasil pengukuran menyebutkan skripnya, biasanya `qgis/check_chNN.py`. Tambahkan barisnya dulu,
  baru kalimatnya.
- Tangkapan layar diambil dengan skrip dalam profil QGIS yang bersih: `python qgis/shoot.py chNN` menjalankan
  `qgis/shots_chNN.py`, lalu `python figures/annotate.py chNN` menulis `en/images/` dan `id/images/`. Beri setiap
  gambar teks alternatif (`fig-alt`).
- Jangan masukkan data ke repositori, kecuali file kecil di `sample-data/` dan skrip yang membuatnya.

## Memperbaiki atau melengkapi terjemahan

Bab berbahasa Indonesia di `id/` dibuat oleh skrip, jadi jangan menyuntingnya langsung. Teksnya ada di
`i18n/id/chNN.yml`, di samping teks Inggrisnya di `i18n/en/chNN.yml`; istilah yang disepakati dan aturan penulisan
angka ada di [`i18n/glossary.md`](i18n/glossary.md).

1. Ubah teks bahasa Indonesia di `i18n/id/chNN.yml`.
2. `python tools/i18n.py build NN` menulis bab `id/NN-nama.qmd`.
3. `python tools/translations.py` menunjukkan apakah setiap terjemahan sudah mutakhir.

Jika teks bahasa Inggris berubah, build berhenti dan menyebutkan bagian yang perlu diterjemahkan ulang. Rinciannya:
[`i18n/README.md`](i18n/README.md).

Bab baru yang belum diterjemahkan dapat dimulai dengan `python tools/translations.py start id/NN-nama`, yang menyalin
teks bahasa Inggrisnya, lalu diterjemahkan di tempat, dicatat dengan `python tools/translations.py stamp id/NN-nama`,
dan dipindahkan ke `i18n/` dengan `python tools/i18n.py export NN`. Tambahkan judul dan ringkasan bahasa Indonesianya ke
`tutorial.yml`.

## Sebelum membuka pull request

```bash
python tools/site.py render
```

Perintah ini menyiapkan halaman yang dibuat otomatis, memeriksa ukuran notebook, merender situs, dan
memeriksanya. Hasil akhirnya harus `check_site: ok`. Pemeriksaan yang sama berjalan di GitHub untuk setiap
pull request.

## File yang tidak perlu Anda sunting

`tools/prepare.py` menulis file-file berikut sebelum setiap render, dan file-file itu tidak di-commit:
`_nav.yml`, `_translation-status.json`, `en/_chapters.md`, `id/_chapters.md`, `en/untranslated/`,
`id/untranslated/`, `en/sources.qmd`, `id/sources.qmd`. Sunting `tutorial.yml` dan `ledger.md` saja.
