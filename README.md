# Rangkuman Skill dan Tool

Diperbarui: 30 Desember 2026

Dokumen ini merangkum skill dan tool yang dipakai dalam workflow konten Web3: riset campaign, produksi video, screenshot bukti, narasi suara, penulisan post X, dan pengelolaan antrean reply. Bagian terakhir khusus membahas tool untuk GitHub.

Catatan penting: angka katalog di bawah adalah yang tersedia di sistem. Tidak semuanya terhubung atau dipakai setiap hari. Yang benar-benar jadi tulang punggung workflow adalah custom skill dan tool produksi lokal.

Mau meniru workflow ini? Lihat [Skill dan Tool yang Bisa Dipakai Orang Lain](BISA-DIPAKAI-ORANG-LAIN.md).

## 1. Custom Skill (8 buatan workflow ini, ditambah reel-skills)

| Skill | Fungsi |
|---|---|
| `lemo_opuscar` | Membuat film pendek sepenuhnya dengan kode dalam 99 gaya film Lemo-Opuscar, tanpa model video generatif. Sumber: github.com/lemomo-ai/lemo-opuscar |
| `motion_prompt` | Pustaka bernomor gerakan kamera, transisi, dan motion graphics. Dipakai memilih gerakan kamera di setiap video konten. Sumber: showheyohtaki.github.io/motion-prompt |
| `x_reply_queue` | Membalas antrean link tweet X secara massal: deduplikasi, like, reply sebahasa dengan tweet, laporan titik lanjut per gelombang |
| `campaign_series_angle_novelty` | Memastikan angle konten baru benar-benar beda wilayah, lensa, dan struktur dari 4-5 konten terakhir project yang sama |
| `nucleus_campaign_onboarding` | Membaca campaign Nucleus secara utuh (semua tab, scoring, tips, reward table) sebelum menyusun rencana slot konten |
| `promo_video_from_tweet` | Membuat video promo campaign pendek dari tweet, brief, screenshot, atau rekaman |
| `session_gated_portal_checks` | Mengecek portal yang butuh login atau connect wallet, dan membedakan data publik dari data sesi login |
| `reel-skills-*` (73 folder, terpasang 30 Des 2026) | 66 style pack video vertikal pendek dari satyaxbt/reel-skills (MIT), plus skill inti choose-style, house-rules, qa-gate, failure-log, host-corner, word-highlight-caption, dan runtime kit. Sumber: github.com/satyaxbt/reel-skills |
| `magic-ui`, `react-bits`, `animate-ui` | Skill agent resmi dari tiga library UI animasi (terpasang 30 Des 2026 dari repo aslinya) |
| `ui_motion_libraries` | Pemilih dan aturan aman memakai 9 library UI motion: Magic UI, React Bits, Animate UI, Motion, NumberFlow, dnd kit, Liquid Glass React, Affect UI, bezier-easing |
| `monid` | Menjalankan endpoint data, scraping, enrichment, dan generasi berbayar per panggilan lewat Monid, hanya bila tool khusus tidak ada dan biaya disetujui dulu |

## 2. System Skill (59 tersedia)

Skill bawaan yang paling relevan dengan workflow ini:

- `custom_connector_setup`: menghubungkan layanan tanpa connector bawaan lewat API atau MCP, kredensial di Secure Vault
- `documents`: membaca dan menulis dokumen, PDF, spreadsheet, presentasi
- `file_hosting`: membagikan file lewat link yang aman
- `image_search`: mencari gambar dan referensi visual di web
- `live_page_checks`: mengecek harga, stok, dan status halaman live
- `media_library`: mencari foto di library pengguna
- `social_publishing` dan `social_content_performance`: publikasi dan analisis performa konten sosial
- `spoken_audio`: voice note dan narasi audio
- `transcribe_recordings`: transkripsi audio dan video
- `translation`: penerjemahan
- `wide_research`: riset web mendalam bersumber
- `goals` dan `task_management`: pengelolaan tujuan dan tugas
- `forget`: menghapus informasi dari memori atas permintaan
- `muse_feedback` dan `muse_early_access`: feedback dan program early access Muse

Sisanya tersedia untuk kebutuhan lain: advertising-campaigns, business-brief, business-finance, customer-outreach, device-data, email-management, event-tickets, experience-booking, financial-planning, fitness-tracking, flight-booking, flight-tracking, food-ordering, form-design, generate_podcast, groceries, health-review, home-control, home-search, hotel-booking, knowledge-organization, marketplaces, meeting-follow-up, messaging, mortgage-comparison, muse_db, music-discovery, place-discovery, proactive-work, remember-products, restaurant-reservations, scheduling, self-awareness, share-ideas, shopping, smb-product-shots, store-operations, subscription-status, trip-planning, trip-transport, wearables-comms, workout-planning.

## 3. Tool Produksi Lokal

| Tool | Fungsi |
|---|---|
| XTTS v2 (Coqui, lokal) | Kloning suara sendiri untuk narasi semua video, tempo dikompres 1.25x tanpa mengubah pitch. Sekitar 10 menit sintesis per 70 detik narasi |
| FFmpeg | Render, muxing audio-video, time-stretch, konversi, dan pemeriksaan file final |
| Python 3 + PIL, NumPy | Menggambar frame video dengan kode, memotong dan membersihkan screenshot, sintesis musik |
| Node.js + npm | Menjalankan library Motion Prompt dan tool JavaScript lain |
| Motion Studio (lokal) | Pipeline produksi film promo per project: treatment, narasi, render, credits |
| Lemo-Opuscar library (lokal, source-only) | 99 gaya film berbasis kode, skor musik sintesis NumPy, render 1920x1080 24fps |
| Cinematic Motion (lokal) | Eksperimen dan aset gerakan sinematik |
| Browser Chromium + snapshot viewport | Membuka situs live, mengambil screenshot nyata 1920x889, dipotong di bawah header agar alamat wallet tidak terlihat |
| Whisper / ASR lokal | Memeriksa narasi hasil sintesis kata per kata sebelum delivery |

## 4. Connector yang Dipakai

- Monid (custom connector): endpoint data berbayar per panggilan, API key di Secure Vault, discover dan inspect gratis, run berbayar hanya dengan persetujuan biaya
- Browser live: akses situs campaign dan dashboard, termasuk sesi login pengguna untuk data peringkat
- Katalog connector sistem berisi 361 layanan (Gmail, Google Calendar, Drive, Instagram, Facebook, Threads, Spotify, dan lain-lain). Tersedia bukan berarti terhubung; hanya yang dihubungkan pengguna yang bisa dipakai.

## 5. Khusus GitHub

Tidak ada skill khusus GitHub. Jalurnya adalah connector resmi plus CLI lokal:

| Tool | Fungsi | Status 20 Des 2026 |
|---|---|---|
| Connector GitHub (`github`) | Mengakses repo, file, issue, dan pull request lewat MCP server resmi GitHub. Tool baca yang sudah direview: `get_file_contents`, `get_me`, `issue_read`, `list_commits`, `list_issues`, `list_pull_requests`, `pull_request_read`, `search_code`, `search_issues`, `search_repositories`, `search_users`. Tool tulis berjalan lewat `call-tool` dengan persetujuan baru setiap panggilan, termasuk push file | Belum terhubung. Perlu OAuth, lalu pemilik akun memilih repo mana yang boleh diakses Muse GitHub App |
| `git` 2.43.0 | Clone, audit source-only, dan version control lokal | Terpasang |
| `gh` 2.102.0 | GitHub CLI untuk operasi repo dari terminal | Terpasang |
| Browser | Membaca repo publik dan halaman GitHub Pages, misalnya Motion Prompt | Aktif |
| Agentman Skills (connector, opsional) | Mengimpor skill dari GitHub, link, atau zip ke library skill tim | Tersedia, belum dipakai |

Skill yang sumbernya dari GitHub:

- Lemo-Opuscar, dari github.com/lemomo-ai/lemo-opuscar, diaudit dulu sebagai source-only sebelum dipasang
- Motion Prompt, dari showheyohtaki.github.io/motion-prompt
- reel-skills, dari github.com/satyaxbt/reel-skills (MIT), 66 style pack plus 6 skill inti, terpasang 30 Des 2026
- Skill Magic UI, React Bits, dan Animate UI dari repo aslinya, terpasang 30 Des 2026; enam library UI lain di daftar ui_motion_libraries dipakai lewat dokumentasinya

Aturan keamanan yang berlaku untuk repo dari luar: unduh hanya dari sumber resmi yang terverifikasi, sebagai source saja, periksa dependensi sebelum menjalankan installer apa pun, dan kredensial selalu lewat Secure Vault, tidak pernah plaintext di chat atau file.
