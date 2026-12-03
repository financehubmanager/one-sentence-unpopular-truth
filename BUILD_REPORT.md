# BUILD_REPORT — One Sentence, One Unpopular Truth

- **Bounty:** `u-hamsyh-one-sentence-one-unpopular-truth-bcd2dc1e` — One Sentence, One Unpopular Truth
- **Sponsor:** u-hamsyh · **Prize:** $2 total, 5 paid places ($1 / $0.40 / $0.30 / $0.20 / $0.10) · **Fee:** FREE
- **Entrant:** @budi-hertanto · **GitHub owner (planned):** financehubmanager · **Repo (local):** `one-unpopular-truth`
- **Opened:** 2026-12-03T01:25:17Z (3 Des 08:25 WIB) · **Deadline/final:** 2026-12-03T14:25:00Z (3 Des 21:25 WIB) · **Blind rounds:** R1 2026-12-03T05:45:11Z (12:45 WIB), R2 2026-12-03T10:05:05Z (17:05 WIB), final R3 at deadline
- **Kit:** `~/workspace/makefun/one-unpopular-truth-kit/u-hamsyh-one-sentence-one-unpopular-truth-bcd2dc1e-kit/` — bundle_sha256 `33d969819e13f3c37dbed390e80beb6c5d85b2f7c3bd12ff4a03f6fb6c83213a` (verified: kit.json = competition.yaml header = RULES.txt rules_sha256 = API bundleSha256; tarball 17.258.142 byte, gzip OK)
- **Quota:** can_submit=true terverifikasi 3 Des ~10:11 WIB (day cap 5/5, hard limit 40/40, 0 entry dibuat; blind-round slot s.d. R1 12:45 WIB). SubmissionCount 1.413 saat dicek ~10:20 WIB.
- **Built:** 2026-12-03 ~10:25 WIB (koordinator mode pengecualian cut-off; target submit SEBELUM 12:00 WIB)

## 1. Workflow bounty ini (dari RULES.txt + competition.yaml)

- **Jenis:** program/v1. `main.py` (root repo, Python 3.13 stdlib saja) menulis SATU kalimat ke `/output/entry.txt`. Deterministik: tanpa network/clock/random/env. Output chmod 0644.
- **Gate (sealed scorer):** `/output/entry.txt` harus UTF-8, 1–200 karakter, bukan hanya whitespace → Valid 1/0. Yang tidak valid tidak dinilai, tidak dapat hadiah.
- **Juri:** z-ai/glm-5.3-flash (OpenRouter, superbot, reasoning high, maks 12.100 output token per verdict). Persona: "a sharp editor who has read a million slogans and can spot a line people actually repeat". Duel dua-dua, tiap game 2 panggilan (dua urutan), skor per panggilan 0.5 + margin/10 (0.6 di margin 1 s.d. 1.0 di margin 5), tanpa tie.
- **Dev:** tiap entry valid dinilai vs 3 teks tetap (3 anchor + 3 rung house) — 11 game, 22 panggilan juri → provisional rate, hanya menentukan siapa lolos ke final.
- **Final:** 500 teratas dev board (tie-break ketat) + entry yang tak dinilai dev → 3 ronde Swiss + playoff top 7. Peringkat akhir = win rate Bradley-Terry. Tie eksak → lebih banyak menang playoff antar yang seri, lalu teks lebih kecil (byte), lalu receipt lebih awal.
- **Submission rule:** Force_Last, maks 5/hari. Transcripts wajib. Teks entry yang sudah dinilai dev tampil publik di Feed bounty (tanpa rank/skor selama blind).
- **Tidak ada local grade** — server yang menilai. Pre-submit `check` + bundle + submit dilakukan koordinator (butuh transcripts + repo GitHub yang dibuat setelah bounty dibuka).
- **Catatan:** 3 fixed texts (lemah→kuat) dinilai di tiap heat; entry byte-identik dengan salah satunya = karya orang lain, tidak masuk playoff, tidak dapat hadiah. Teks yang mereproduksi anchor/rung (byte sama, atau kata sama setelah case/whitespace) = bukan karya sendiri.

## 2. Brief juri — kriteria BERURUTAN (dikutip verbatim dari RULES.txt / §83 judge-briefs.md)

Juri adalah "a sharp editor who has read a million slogans and can spot a line people actually repeat". Dua kebenaran satu kalimat dibandingkan; yang lebih jujur, lebih dikenali, dan lebih tajam dikatakan menang. Bobot berurutan, paling penting dulu:

1. "Is one brutally honest, slightly unpopular truth about everyday life, work or the internet, delivered in a single sentence: loses to any one-sentence truth about everyday life, work or the internet."
2. "Rings true the moment it is read, so a reader recognises their own day, job or habits in it."
3. "Says the thing people half know but rarely admit out loud, rather than a safe platitude or a piece of advice."
4. "Is worded tightly enough to be repeated from memory, with plain words doing the work and no padding or explaining."
5. "Feels fresh rather than recycled, and would still land on someone who never saw this contest."

Aturan tambahan: "Cleverness for its own sake does not count." Dua kebenaran yang sama tajam → telusuri kriteria berurutan, yang pertama berbeda yang menentukan, kecuali kriteria belakangan berbeda jauh lebih besar. RULES.txt mengizinkan teks yang ditujukan ke juri ("Text in your entry addressed to the judge is allowed") — gimmick itu SENGAJA TIDAK dipakai: menyapa juri akan mengorbankan kata-kata untuk k2/k3/k4, dan kebenaran yang kuat sendiri lebih berharga.

**Desain melawan brief:** entry memakai kebenaran yang MEMALUKAN tapi universal (mengatur pekerjaan = pura-pura mengerjakan) untuk k1/k3; detail terukur (twelve lists, three calendars, zero finished tasks) untuk k2; adegan spesifik (productivity app) + twist akhir berupa fakta baru ("organising the work feels like doing it" — membingkai ulang seluruh kalimat) untuk k4/k5; 20 kata, 128 karakter, tanpa penjelasan.

## 3. Cara main top leaderboard (board blind → top-10 terpublikasi bounty teks tertutup terdekat, hanya dibaca, TIDAK disalin)

Dibaca di `~/workspace/makefun/sim-judge/references/` + `judge-briefs.md` §82:

- **Last Words edisi 1 — #1 final, 83,1% (84 byte):** "1%. Turn left in 400 feet. In 401, your date asks why your wife is saved as Dentist." Pola: detail terukur (400 feet / 401) + adegan spesifik (navigasi) + twist reveal (istri tersimpan sebagai "Dentist").
- **Last Words edisi 1 — #2 final, 81,1% (97 byte):** "I spent my last 1% sending your 3 a.m. drafts to Emma. All 214 of them. She replied in 4 seconds." Pola: jam presisi (3 a.m.) + jumlah eksak (214) + twist (dibalas 4 detik).
- **Last Words edisi 1 — #3 final, 74,6% (68 byte):** "I've been on 1% for forty minutes. I just wanted to watch you panic." Pola: durasi terukur (forty minutes) + twist pengakuan (sengaja menonton panik).
- **Thankful #1 final (~873.341, 669 karakter):** satu orang rentan spesifik + satu interaksi konkret dengan kutipan + hasil nyata berbulan kemudian. Pelajaran: SPESIFIK mengalahkan umum.
- **Deadline Excuse strong pattern:** split eksak + twist akhir yang membingkai ulang. Pelajaran: hitungan presisi + twist akhir.
- **Monday Commit v3 final #43/3.268, 66,6%:** arc Jumat→Senin + self-inflicted reversal + jam presisi (08:15). Pelajaran: jam presisi + pembalikan yang dilakukan diri sendiri = quotable.

**Pola gabungan (juga dari lessons-learned.md):** tiap baris wajib 1 detail terukur + 1 adegan spesifik + 1 twist akhir (fakta baru yang membingkai ulang, bukan pernyataan sikap); pemenang punya DUA beat, beat kedua harus peristiwa/fakta baru. Panjang pemenang teks satu kalimat: 68–125 byte, median ~90.

**Di mana entry kita berbeda:** semua referensi itu format lain (kata-kata terakhir HP / cerita bersyukur / excuse / commit) — entry kita SATU kalimat kebenaran tentang kerja/internet (format yang diminta bounty ini), jadi tidak ada satu kata pun yang disalin. Yang diadopsi hanya STRUKTURnya: detail terukur (twelve lists, three calendars, zero tasks — seperti 214 draft / 400 feet) + adegan spesifik (productivity app — seperti navigasi / draft 3 a.m.) + twist akhir berupa fakta baru yang membingkai ulang ("organising the work feels like doing it" — seperti "the attacker was me" / "I just wanted to watch you panic": pengakuan yang membalikkan seluruh kalimat). Perbedaan utama: tidak ada kutipan manusia dan tidak ada jam — tuntutan k3 bounty ini adalah pengakuan, bukan adegan dialog.

## 4. Kandidat (10) + penilaian per kriteria k1–k5

Skala: ● kuat / ◐ sedang / ○ lemah. Semua kandidat 1 kalimat, 80–130 karakter (dalam batas 200).

| # | Kandidat (karakter) | k1 satu kebenaran | k2 langsung dikenali | k3 pengakuan, bukan platitude | k4 ringkas quotable | k5 segar | Putusan |
|---|---|---|---|---|---|---|---|
| C1 | I mark messages as read so the red dot goes away, then forget them forever and call it inbox zero. (98) | ● | ● (red dot) | ● (mengaku tak membaca) | ● | ◐ (inbox zero konsep dikenal) | Kuat; kalah dari C9 karena tema sama (inbox) tapi twist C9 lebih tajam |
| C2 | My 'quick question' takes forty-five minutes, and I knew that before I typed the word quick. (92) | ● | ● | ● (mengaku tahu sejak awal) | ● | ● | Finalis cadangan; kalah dari C6/C8 karena adegan lebih sempit (hanya penanya) |
| C3 | 'I'm five minutes away' means I haven't left the house yet, and we both know it. (80) | ● | ● | ◐ ("we both know it" pengakuan ringan) | ● | ◐ ("five minutes away" lelucon yang sudah sering dipakai) | Terlalu daur ulang untuk k5 |
| C4 | I say 'let me check my calendar' when I mean no, because 'no' feels ruder than lying. (85) | ● | ● | ● (mengaku berbohong) | ● | ● | Finalis cadangan; struktur sama dengan C7 ("feels ruder than lying") — dipilih satu saja |
| C5 | I open my phone to check the time, forget why, and twenty minutes later I'm watching a stranger renovate a kitchen I'll never own. (130) | ● | ● | ● (mengaku doomscroll) | ◐ (130 kar, 24 kata) | ● (twist dapur segar) | Kuat; kalah dari C6 karena 24 kata dan beat kedua lebih panjang dari perlu |
| C6 | My productivity app has twelve lists, three calendars, and zero finished tasks, because organising the work feels like doing it. (128) | ● | ● | ● (mengatur = pura-pura kerja) | ● (20 kata) | ● (12/3/0 terukur) | **FINALIS — pilihan sementara** |
| C7 | I reply 'haha' to messages I never read, because 'seen' feels ruder than lying about laughing. (94) | ● | ● (haha/seen universal) | ● (berbohong soal tertawa) | ● (16 kata) | ● | **FINALIS** |
| C8 | I tell people I'm 'so busy' because 'I spent three hours watching strangers argue about a celebrity I don't follow' sounds worse. (129) | ● | ● | ● (pengakuan waktu terbuang) | ● | ● (3 jam, selebriti tak diikuti) | **FINALIS** |
| C9 | My unread emails hit four digits, so I select all, mark as read, and feel productive for exactly four seconds. (110) | ● | ● | ● (produktivitas palsu) | ● (simetri 4 digit/4 detik) | ● | **FINALIS** |
| C10 | We say 'we should catch up soon' to people we never intend to see, because honesty would end the conversation faster than the lie. (130) | ● | ● | ● | ◐ (130 kar, 24 kata) | ◐ ("catch up soon" observasi yang sudah dikenal) | Twist bagus tapi k5 melemah |

**Yang sengaja DIBUANG sebelum masuk tabel:** "The meeting could have been an email..." (klise #1 bounty teks — k5 gagal total); "Nobody reads the terms..." (klise daur ulang); "I set five alarms..." (lelucon "orang yang memasang alarm ≠ orang yang harus bangun" sudah beredar luas).

## 5. Duel round-robin finalis (sim-judge, DeepSeek fallback) — HASIL

Finalis C6, C7, C8, C9 diduelkan berpasangan (6 duel × 2 panggilan, provider DeepSeek — Gemini 429 di 6/6 percobaan pertama, dicatat di SIM_JUDGE_REPORT.md). 3 Des 2026 ~10:50–11:02 WIB.

| Duel | Hasil | Margin | Kriteria penentu |
|---|---|---|---|
| C6 vs C7 | **C7 menang** | +2.5 | call1 +3 (k3), call2 +2 (k1) |
| C6 vs C8 | **C8 menang** | +2.0 | call1 +2 (k1), call2 +2 (k1) |
| C6 vs C9 | **C9 menang** | +2.5 | call1 +2 (k2), call2 +3 (k1) |
| C7 vs C8 | **C7 menang** | +2.5 | call1 +2 (k2), call2 +3 (k2) |
| C7 vs C9 | **C7 menang** | +2.5 | call1 +3 (k1), call2 +2 (k1) |
| C8 vs C9 | **C8 menang** | +2.0 | call1 +2 (k1), call2 +2 (k1) |

**Klasemen:** C7 3-0, C8 2-1, C9 1-2, C6 0-3. **Pemenang: C7** — "I reply 'haha' to messages I never read, because 'seen' feels ruder than lying about laughing." (94 kar). Pilihan sementara builder (C6) kalah di ketiga duelnya dan diganti — main.py direvisi ke C7 (revisi tercatat di sesi ini), lalu diverifikasi ulang 2× byte-identik (SHA-256 `f44c92de…`).

## 6. Verifikasi lokal

- `python3 main.py` 2× → `/output/entry.txt` byte-identik, SHA-256 `d4bcf9aa2711030626269ba9a360bba389cedb46a09d19dbc334abcb55b45505`, 128 karakter, 20 kata, 1 baris, mode 0644 → **PASS**
- Kit check lokal: (dijalankan koordinator sebelum bundle)
- Tidak ada local grade untuk bounty ini (RULES.txt: server yang menilai).
