# Skill dan Tool yang Bisa Dipakai Orang Lain

Diperbarui: 30 Desember 2026

Dari semua skill dan tool di [README](README.md), ini yang bisa dipakai orang lain, dibagi menurut cara mendapatkannya. Yang tidak masuk daftar ini berarti terikat akun, suara, atau file pribadi pemilik workflow ini.

## 1. Langsung ambil dari sumber publiknya

| Skill / Tool | Untuk apa | Ambil di mana |
|---|---|---|
| Lemo-Opuscar | Membuat film pendek sepenuhnya dengan kode dalam 99 gaya film, tanpa model video generatif | [github.com/lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) |
| reel-skills | 66 gaya video vertikal pendek untuk agent, tiap gaya ada contoh 24 detik, storyboard, dan SKILL.md, plus skill inti pemilih gaya, QA gate, dan caption per kata. Lisensi MIT | [github.com/satyaxbt/reel-skills](https://github.com/satyaxbt/reel-skills) |
| Magic UI, React Bits, Animate UI | Library komponen UI animasi untuk React, masing-masing punya skill agent resmi di repo-nya. Magic UI MIT; React Bits dan Animate UI MIT + Commons Clause, boleh dipakai di produk, komponennya tidak boleh dijual atau didistribusikan ulang | [magicuidesign/magicui](https://github.com/magicuidesign/magicui), [DavidHDev/react-bits](https://github.com/DavidHDev/react-bits), [imskyleen/animate-ui](https://github.com/imskyleen/animate-ui) |
| Motion, NumberFlow, dnd kit, Liquid Glass React, Affect UI, bezier-easing | Mesin animasi spring/layout, angka animasi, drag and drop, efek kaca cair, set komponen besar, dan kurva easing. Semuanya MIT | [motiondivision/motion](https://github.com/motiondivision/motion), [barvian/number-flow](https://github.com/barvian/number-flow), [clauderic/dnd-kit](https://github.com/clauderic/dnd-kit), [rdev/liquid-glass-react](https://github.com/rdev/liquid-glass-react), [flohoeller/affectui](https://github.com/flohoeller/affectui), [gre/bezier-easing](https://github.com/gre/bezier-easing) |
| Motion Prompt | Pustaka bernomor gerakan kamera, transisi, dan motion graphics untuk dipilih lalu dibangun ulang | [github.com/showheyohtaki/motion-prompt](https://github.com/showheyohtaki/motion-prompt) dan [showheyohtaki.github.io/motion-prompt](https://showheyohtaki.github.io/motion-prompt) |

Catatan lisensi Lemo-Opuscar: kodenya MIT, dokumentasi dan prompt gayanya CC BY-NC 4.0 dengan izin tertulis memakai untuk membuat film sendiri termasuk film komersial, tetapi dokumentasinya tidak boleh didistribusikan ulang atau dijual. Film yang dibuat dengannya sepenuhnya milik pembuatnya. Karena itu ambil langsung dari repo aslinya, bukan dari salinan di repo ini.

## 2. Skill buatan workflow ini, bisa dibagikan

Skill berikut isinya aturan kerja umum, bukan data pribadi. File-nya ada di repo ini, klik namanya. Orang lain bisa memakainya dengan menyesuaikan aturan di dalamnya ke kebutuhan mereka, lalu menyimpannya sebagai `SKILL.md` di folder skill mereka:

| Skill | Untuk apa | Syarat pakai |
|---|---|---|
| [Campaign Series Angle Novelty](skill-campaign-series-angle-novelty.md) | Memastikan angle konten baru beda wilayah, lensa, dan struktur dari konten sebelumnya | Catatan konten terakhir project yang sama |
| [Nucleus Campaign Onboarding](skill-nucleus-campaign-onboarding.md) | Membaca campaign Nucleus utuh sebelum menyusun rencana slot | Akses halaman campaign di nucleus.codes |
| [Promo Video from Tweet](skill-promo-video-from-tweet.md) | Membuat video promo pendek dari tweet, brief, screenshot, atau rekaman | Tool render video dan narasi |
| [Session-Gated Portal Checks](skill-session-gated-portal-checks.md) | Mengecek portal yang butuh login atau connect wallet dengan aman | Browser dengan sesi login pengguna |
| [X Reply Queue](skill-x-reply-queue.md) | Membalas antrean link tweet secara massal dengan aturan bahasa dan deduplikasi | Akun X sendiri, aturan reply disesuaikan |
| [Monid](skill-monid.md) | Menjalankan endpoint data dan scraping berbayar per panggilan | Akun dan API key Monid sendiri, saldo wallet sendiri |

## 3. Tool terbuka, siapa pun bisa pasang

| Tool | Untuk apa di workflow ini |
|---|---|
| FFmpeg | Render, gabung audio-video, kompres tempo narasi, konversi file |
| Python 3, PIL, NumPy | Menggambar frame video dengan kode, memotong screenshot, sintesis musik |
| Node.js dan npm | Menjalankan library Motion Prompt dan tool JavaScript |
| XTTS v2 (Coqui) | Kloning suara untuk narasi, memakai rekaman suara masing-masing pengguna |
| Whisper / ASR lokal | Memeriksa narasi hasil sintesis kata per kata |
| Chromium | Membuka situs live dan mengambil screenshot bukti |
| git dan GitHub CLI (`gh`) | Version control dan operasi repo GitHub dari terminal |

## 4. Yang tidak bisa dipakai orang lain dari workflow ini

- Rekaman suara dan model kloning suara pemilik workflow. Orang lain memakai XTTS v2 dengan rekaman suara mereka sendiri.
- System skill Muse (59 skill bawaan). Itu bagian dari produk Muse, didapat dengan memakai Muse, bukan diambil dari repo ini.
- Connector dan akun yang terhubung, termasuk wallet Monid dan sesi login campaign. Setiap orang menghubungkan akunnya sendiri.
- Pipeline Motion Studio lokal dan file project per campaign. Itu aset kerja internal, belum dikemas untuk publik.
- Data peringkat, referral, dan catatan campaign pribadi.

## Ringkasnya

Kalau orang lain mau meniru workflow ini, bahan publiknya adalah: Lemo-Opuscar, Motion Prompt, dan reel-skills dari repo aslinya, enam skill buatan di atas, lalu FFmpeg, Python, Node.js, dan XTTS v2 dengan suara mereka sendiri.
