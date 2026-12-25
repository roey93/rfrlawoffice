# RFR Law Office — Pengukuran prospek (Tahap 3)

## Tujuan
Mengukur minat dan jalur kontak pengunjung agar RFR dapat mengevaluasi halaman layanan dan CTA yang paling membantu calon klien mengambil langkah berikutnya.

## Event GA4
| Event | Kapan dikirim | Parameter |
|---|---|---|
| `contact_click` | Pengunjung mengeklik tautan WhatsApp atau telepon | `contact_channel`, `lead_segment`, `cta_location`, `page_path` |
| `service_path_select` | Pengunjung memilih salah satu halaman layanan dari tautan internal | `service_segment`, `page_path` |
| `klik_konsultasi_segment` | Event lama pada CTA halaman layanan | `segmen`, `halaman` |
| `klik_whatsapp` / `klik_telepon` | Pelacakan klik global yang sudah ada pada halaman kontak tertentu | `halaman`, `posisi` |
| `generate_lead` | Kunjungan halaman terima kasih dengan parameter `f`, sesuai skrip lama | `formulir` |

Segmen layanan: `perusahaan-hr`, `umkm-bisnis`, `perorangan`; klik yang tidak terkait segmen diberi label `umum`.

Lokasi CTA: `floating`, `header`, `hero`, `final_cta`, atau `content`.

## Privasi dan batas interpretasi
- Skrip baru hanya mengirim nama event dan parameter kategori/halaman ke GA4.
- Skrip tidak mengirim teks pesan WhatsApp, isi formulir, nama, nomor telepon, email, kronologi perkara, atau dokumen.
- Jangan menambahkan PII (personal identifiable information) sebagai parameter GA4.
- `contact_click` adalah sinyal niat menghubungi, bukan bukti pesan terkirim, konsultasi terlaksana, klien diterima, atau perkara menjadi penugasan.
- `service_path_select` mengukur klik jalur layanan, bukan identitas pengunjung.
- Data agregat harus digunakan untuk mengevaluasi halaman dan CTA, bukan untuk menyimpulkan kualitas perkara atau menjanjikan hasil.

## Konfigurasi GA4 setelah deploy
1. Buka GA4 property dengan Measurement ID `G-DMYZGP65DR`.
2. Pada Admin / Events, pastikan `contact_click` dan `service_path_select` muncul setelah menerima traffic nyata.
3. Tandai `contact_click` sebagai key event (conversion) jika sesuai tujuan bisnis.
4. Buat custom dimensions event-scoped untuk `contact_channel`, `lead_segment`, `cta_location`, dan `service_segment`.
5. Bandingkan event menurut landing page, segmen, kanal, dan posisi CTA. Periksa rentang tanggal dan volume traffic sebelum mengambil keputusan.

## Pemeriksaan sebelum rilis
- Uji klik WhatsApp dan telepon dari desktop dan mobile.
- Gunakan GA4 DebugView / Tag Assistant untuk memastikan event dan parameter masuk sekali per interaksi.
- Uji semua tiga landing page serta tautan dari homepage.
- Pastikan tidak ada parameter yang mengandung data pribadi.
- Periksa apakah event lama dan event baru menyebabkan duplikasi metrik di laporan; gunakan `contact_click` sebagai metrik utama dan event lama sebagai kompatibilitas sementara.
- Pantau event setelah deploy. Pengujian source code saja tidak membuktikan data telah diterima GA4.

## Tahap berikutnya
Agar funnel menjadi lengkap, RFR perlu merekam status prospek secara terpisah di sistem internal yang aksesnya dibatasi: diterima, dihubungi, konsultasi terjadwal, konsultasi terlaksana, proposal dikirim, penugasan diterima/ditolak. Jangan mengirim status atau identitas calon klien ke GA4. Tahap ini membutuhkan proses internal dan persetujuan operasional terpisah.
