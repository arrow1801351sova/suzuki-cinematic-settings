# Negoro Angin — Status Lanjut Project

Update: 2026-12-20. File ini buat Muse lain / teman yang mau melanjutkan project. Baca ini dulu sebelum generate apa pun.

## Project

- Cover video YouTube landscape 16:9, lagu "Negoro Angin" cover Aan Hanani, durasi sekitar 4:02.
- Rencana full 24 scene x sekitar 10 detik, TIDAK loop.
- Cerita logis mengikuti lagu: ceweknya tinggal di Belanda ("negoro angin"), cowoknya berangkat dari Indonesia sekitar sebelas ribu kilometer menepati janji, sampai di Belanda ceweknya tidak menjemput / tidak datang, mereka nyaris bertemu tapi meleset, dia tetap menunggu.
- Tone: sinematik tapi parodi di tokohnya. Cerita tetap serius mengikuti lagu.

## Tokoh utama (terkunci)

- Ariel KW jamet: mirip-miripin Ariel Peterpan tapi versi KW kampung/jamet, lucu.
- Rambut hitam agak panjang emo miring menutup mata sebelah, wajah kurus, mata sayu, badan kurus, kulit cokelat gelap, kumis tipis, ekspresi sok keren serius, mulut tertutup.
- Pakaian sopan: kemeja longgar lengan panjang kancing tertutup semua, dimasukkan ke celana panjang longgar sampai mata kaki, sabuk, sepatu tertutup.
- Koper cokelat vintage yang sama di semua scene.
- Referensi wajah: `assets/karakter-utama-ariel-kw-jamet.webp`
- Gambar jangan kelihatan AI.

## Aturan keras (jangan dilanggar)

1. Cewek HARUS tutup aurat sempurna: hijab menutup dada, lengan panjang longgar, rok panjang longgar sampai mata kaki. Tidak ketat, tidak transparan, tidak membuka aurat. Ini parodi, tetap tidak boleh ada cewek buka aurat.
2. Cowok juga tutup aurat: pakaian longgar, celana panjang sampai mata kaki. Tidak celana pendek, tidak tanpa lengan, tidak ketat/transparan.
3. Clean: tidak ada teks, judul, subtitle, papan nama, poster, watermark. Icas tambah teks sendiri.
4. Logika dipakai. Tidak ada yang ujug-ujug ada: orang, telepon, koper, kereta, benda apa pun harus sudah ada sejak frame pertama atau masuk dengan jalan/bergerak normal.
5. Gerakan manusia normal dan padat: kaki menapak tanah, tidak melayang, tidak gliding, tidak fade, tidak teleport, tidak transparan kayak hantu.
6. NPC bikin aneh (tembus badan petugas dll). Scene 6 dan 7 sudah direvisi TANPA NPC. Default berikutnya: tanpa NPC, kecuali Icas minta lagi.
7. Continuity: wajah, lokasi, furnitur, properti sama antar scene. Perpindahan antar scene boleh pakai crossfade/transisi halus, jadi frame akhir tidak harus persis sama, tapi lokasi dan arah jalan tetap logis.
8. Urutan perjalanan logis: desa Indonesia -> kereta -> pesawat/awan -> BANDARA Belanda -> stasiun -> telepon umum -> kanal. Jangan loncat dari awan langsung ke kanal.
9. Vibe film jadul 1980-an: grain lembut, warna pudar, kontras lembut, kulit natural, framing tidak sempurna, handheld halus. Jangan glossy AI, jangan drone melayang, jangan zoom cepat.
10. Kamera: diam, push-in pelan, pan pelan mengikuti jalan. Shot kebanyakan 2-3 detik, kadang 5 detik.
11. Jam tangan: angka menghadap dia, tidak pernah menghadap kamera.
12. Workflow: sinopsis scene dulu, Icas koreksi, baru generate. Kalau Icas bilang "lanjut/oke", langsung generate dan kirim hasil + lagu potongan scene itu.

## Status scene (preview kecil + lagu ada di folder `preview/`)

- Scene 1 (0:00-0:10) `preview/scene1.mp4` — Teras desa Indonesia pagi berkabut, koper cokelat sudah ada, push-in lalu pan ke jalan kosong. Tanpa orang.
- Scene 2 (0:10-0:20) `preview/scene2.mp4` — Ariel KW jamet masuk bawa koper, berhenti menatap jalan kosong, jalan pergi searah.
- Scene 3 (0:20-0:30) `preview/scene3.mp4` — Jalan pergi, duduk di kereta jadul dekat jendela, awan dari jendela pesawat.
- Scene 4 REVISI BANDARA (0:30-0:40) `preview/scene4-revisi-bandara.mp4` — Awan pesawat, keluar bandara Belanda jadul bawa koper, celingukan nyari yang janji jemput, tidak ada, jalan pergi ke arah stasiun. Versi lama langsung ke kanal DITOLAK, jangan dipakai.
- Scene 5 (0:40-0:50) `preview/scene5.mp4` — Sampai stasiun kecil Belanda, nyari ceweknya tidak ada, duduk nunggu, cek jam tangan, menatap rel kosong. Versi revisi dengan NPC/petugas bikin aneh, jangan dipakai.
- Scene 6 REVISI TANPA NPC (0:50-1:00) `preview/scene6-revisi-tanpa-npc.mp4` — Nunggu sendiri di peron, kereta pergi, peron kosong, cek jam tangan kecewa. Tanpa NPC/petugas/cewek.
- Scene 7 REVISI TANPA NPC (1:00-1:10) `preview/scene7-revisi-tanpa-npc.mp4` — Jalan normal bawa koper ke telepon umum koin, angkat gagang, tidak dijawab, tutup pelan, nunduk kecewa. Kekurangan: bilik telepon belum kelihatan di frame pertama, baru masuk frame detik 3-4. Koreksi "bilik sudah ada sejak frame pertama" belum bisa digenerate karena limit video tercapai 2026-12-20. Kalau limit sudah reset, ini kandidat revisi pertama, tanya Icas dulu.

## Berikutnya

- Scene 8 belum dibuat. Usulan sinopsis: dia jalan dari stasiun ke kanal Belanda bawa koper, rumah bata, perahu tua, sepeda tua, kincir angin jauh, berhenti di jembatan kanal menatap air. Tanpa NPC, cewek belum muncul, semua benda sudah ada sejak frame pertama, jalan normal.
- Tampilkan sinopsis Scene 8 ke Icas dulu, tunggu koreksi/oke, baru generate.
- Setiap scene jadi: tambah potongan lagu sesuai detiknya, kirim preview kecil yang bisa diputar di chat, sebut kekurangan dengan jujur.

## Script lengkap

Lihat `../../settings/negoro-angin-script-logis.md` dan style di `../../settings/video-style.md`. Skill sinematik di `../../skills/cinematic_scene_video/SKILL.md`.

Catatan: nomor scene di script lama bisa geser 1 karena Scene 4 bandara disisipkan. Ikuti status di file ini.
