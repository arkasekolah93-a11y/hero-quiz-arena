# Hero Quiz Arena V2

Versi V2: multi jenis kuis + multi mata pelajaran + dashboard admin + live leaderboard.

## Fitur Baru
- Pilihan kuis/mata pelajaran di halaman peserta.
- Dashboard admin di tab terpisah.
- Leaderboard live dari Google Sheet.
- Statistik total peserta, rata-rata, skor tertinggi.
- Export leaderboard ke CSV.
- Support format Excel lama dan format V2.

## Sheet yang disarankan
### Sheet `Quizzes`
Header: `quizId | title | subject | grade | isActive`

Contoh: `math-uts-01 | UTS Matematika Kelas 1 | Matematika | Kelas 1 | TRUE`

### Sheet `Questions` Format V2
Header: `quizId | subject | grade | question | type | option1 | option2 | option3 | option4 | option5 | answer | time | image | explanation`

Untuk pilihan ganda, `answer` berisi nomor opsi: `1`, `2`, `3`, dst. Untuk jawaban singkat, `type` bisa `text` dan `answer` berisi teks kunci.

## Deploy
1. Paste `Code.gs` ke Apps Script dari Google Sheet.
2. Deploy sebagai Web App, akses Anyone.
3. Copy URL GAS.
4. Paste URL ke `script.js` pada konstanta `GAS_API_URL`.
5. Upload frontend ke GitHub Pages.

Sample berisi 25 soal Matematika dari Excel dan 1 soal demo IPA.
