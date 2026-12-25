# RFR Law Office — Lead Measurement Playbook

## Tujuan
Mengukur perjalanan calon klien dari kunjungan halaman layanan sampai menghubungi kantor, tanpa mengirimkan isi pesan, nama, nomor telepon, alamat email, kronologi perkara, atau dokumen ke Google Analytics.

## Event yang dipasang
| Event | Kapan dikirim | Parameter |
|---|---|---|
| `service_path_select` | Pengunjung memilih tautan menuju landing page layanan | `service_segment`, `page_path` |
| `contact_click` | Pengunjung mengeklik tautan WhatsApp atau telepon | `contact_channel`, `lead_segment`, `cta_location`, `page_path` |

Nilai segmen: `perusahaan-hr`, `umkm-bisnis`, `perorangan`, atau `umum`.
Nilai kanal: `whatsapp` atau `telepon`.
Nilai lokasi CTA: `header`, `hero`, `final_cta`, `floating`, atau `content`.

### Kompatibilitas dengan event lama
Homepage masih memiliki pelacakan lama `klik_whatsapp` dan `klik_telepon`. Pada klik kontak di homepage, event lama dan event baru `contact_click` dapat sama-sama terkirim. Ini bukan dua prospek yang berbeda. Gunakan `contact_click` sebagai metrik utama untuk laporan baru; jangan menjumlahkannya dengan event lama. Event lama dipertahankan sementara agar laporan historis tidak terputus. Halaman layanan baru memakai event `contact_click` dan tidak memasang ulang event lama tersebut.

## Konfigurasi GA4
1. Pastikan Measurement ID `G-DMYZGP65DR` adalah properti GA4 RFR yang benar dan akses pengelolaannya berada pada pihak yang berwenang.
2. Di GA4 Admin → Events, pastikan `contact_click` dan `service_path_select` muncul setelah ada interaksi nyata. Event baru dapat membutuhkan waktu untuk terlihat pada laporan standar; gunakan Realtime/DebugView untuk QA.
3. Tandai `contact_click` sebagai key event bila definisi bisnis RFR menganggap klik kontak sebagai indikator niat menghubungi. Jangan tandai `service_path_select` sebagai konversi utama.
4. Daftarkan custom dimensions dengan scope Event: `contact_channel`, `lead_segment`, `cta_location`, `page_path`, dan `service_segment`.
5. Buat eksplorasi funnel: landing page → `service_path_select` (opsional) → `contact_click`. Bandingkan segmen, kanal, dan lokasi CTA.
6. Buat laporan mingguan: sesi landing page, jumlah event `contact_click`, rasio event klik kontak terhadap sesi, segmen yang paling banyak diminati, dan CTA yang paling sering digunakan. Gunakan periode yang sama saat membandingkan. Angka event adalah jumlah interaksi yang tercatat, bukan jumlah orang unik atau klien.

## Definisi bisnis: klik bukan klien
Klik WhatsApp/telepon hanya menunjukkan niat menghubungi. GA4 tidak membuktikan pesan terkirim, konsultasi berlangsung, calon klien memenuhi syarat, surat kuasa diterima, atau fee dibayar.
Untuk mengukur hasil bisnis, gunakan pencatatan internal yang terpisah dan akses terbatas. Catat status minimal: masuk → dihubungi → konsultasi → lolos konflik kepentingan → proposal/penawaran → penugasan diterima / tidak lanjut. Simpan identitas dan detail perkara hanya di sistem internal yang sesuai, bukan di GA4 atau URL/parameter event. Gunakan kode prospek acak internal jika perlu menghubungkan laporan agregat.

## Privasi dan keamanan
- Jangan menambahkan `link_url`, isi pesan WhatsApp, nama, email, nomor telepon, nama perusahaan, detail perkara, atau nomor dokumen sebagai parameter event.
- Jangan memakai PII sebagai URL query string, UTM, nama event, atau custom dimension.
- Hindari mengirim form field atau isi kalkulator ke Analytics.
- Tinjau kebijakan privasi, konfigurasi cookie/consent, akses GA4, masa retensi, dan kontrak/ketentuan penyedia analitik secara berkala.
- Akses GA4 harus memakai akun individual dengan 2FA; berikan role minimum yang dibutuhkan dan audit pengguna secara berkala.
- Hapus atau minimalkan akses saat anggota tim tidak lagi memerlukannya.

## QA sebelum PR di-merge
1. Buka masing-masing halaman layanan dan homepage di browser.
2. Klik satu CTA WhatsApp; pastikan tab/tujuan WhatsApp terbuka dan satu event `contact_click` tercatat dengan segmen serta lokasi CTA yang benar.
3. Klik tautan telepon pada perangkat yang mendukung; pastikan satu event `contact_click` tercatat dengan `contact_channel=telepon`.
4. Klik tautan antar-landing-page dari homepage; pastikan `service_path_select` tercatat dengan segmen tujuan.
5. Periksa DebugView/Realtime. Jangan gunakan nama atau data calon klien saat QA.
6. Uji desktop dan mobile, serta periksa konsol browser untuk error JavaScript.
7. Catat hasil pengujian, tanggal, perangkat/peramban, dan bukti event tanpa data pribadi.

## Batasan implementasi saat ini
Pelacakan ini mencatat klik tautan yang menuju WhatsApp/telepon dan pilihan jalur layanan pada homepage/landing pages. Ini bukan integrasi CRM dan tidak dapat mengetahui apakah calon klien mengirim pesan, menjawab telepon, atau menerima penawaran. Formulir kontak pada halaman `kontak.html` belum dapat diverifikasi sebagai formulir aktif dari inspeksi HTML statis; jangan menganggap event pengiriman formulir sudah terpasang. Tidak ada data lead yang disimpan dalam database baru oleh perubahan ini.
