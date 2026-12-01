# DevSpace 
Adull DevSpace v2.1 — Website Development Satu File HTML
Pemilik: Adull (Admin Development) — WhatsApp +62 895-4022-20153

Cara pakai
Buka devspace.html langsung di browser (klik dua kali, tidak perlu server). Semua data
(API key, proyek, log akses) tersimpan di localStorage browser — tidak pernah dikirim ke mana pun.

Fitur
Gerbang izin akses — pengunjung mengirim pesan izin otomatis ke WhatsApp admin;
admin menjawab Iya (diterima + tutorial otomatis) atau Tidak (ditolak).
Nomor admin masuk otomatis.
WhatsApp anti-blokir (baru di v2.1) — 5 jalur alternatif kalau link wa.me keblokir
WiFi/browser: api.whatsapp.com, WhatsApp Web, protokol whatsapp://, Salin Pesan
(tempel manual), dan QR Code yang dibuat langsung di browser (offline, tanpa API eksternal).
API Key generator — key acak kriptografis, tersimpan + bisa diekspor JSON.
Web Hosting Studio — editor HTML + preview live, template siap pakai, unduh index.html,
panduan deploy gratis (Netlify Drop, GitHub Pages, Tiiny, Cloudflare Pages, Vercel).
Bot Hosting kit — generator kode bot Telegram/Discord siap jalan + opsi hosting gratis 24 jam.
Subdomain checker — cek ketersediaan via DNS-over-HTTPS asli (dns.google),
daftar layanan subdomain gratis aktif (is-a.dev, DuckDNS, js.org, eu.org).
IP & Jaringan — deteksi IP publik, lookup IP lain, tes reachability website.
Dev Tools — JSON formatter, Base64/URL encoder-decoder, SHA-256, UUID, konverter timestamp.
Panel Admin (khusus nomor admin) — log percobaan akses + aturan akses aktif.
Catatan teknis QR
QR code digenerate murni di browser (tanpa API eksternal): byte mode, ECC level M,
versi 1–10, 8 mask dengan pemilihan penalty standar. Sudah diverifikasi terbaca
oleh decoder OpenCV untuk semua payload di situs ini
