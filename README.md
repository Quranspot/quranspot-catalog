# Katalog qari QuranSpot

Aplikasi QuranSpot membaca `reciters.json` dari repo ini saat dibuka.
Aplikasi memakai katalog hanya bila nomor `version` lebih besar dari versi
yang sudah tersimpan di HP. Data qari bawaan (assets/quranspot.db) tetap
dipakai sebagai cadangan, dan tidak ada qari yang dihapus oleh katalog.

Alamat berkas:
`https://raw.githubusercontent.com/Quranspot/quranspot-catalog/main/reciters.json`

## Cara menambah qari baru

1. Buka `reciters.json` di GitHub, tekan ikon pensil.
2. Tambahkan satu objek ke daftar `reciters`.
3. Naikkan `version`, misalnya dari 1 menjadi 2.
4. Simpan. Tidak perlu membangun ulang APK.

## Isi setiap qari

- `id`, `moshaf_id`: nomor unik qari. `moshaf_id` dipakai aplikasi sebagai kunci,
  jadi jangan memakai nomor yang sudah ada (favorit pengguna memakai nomor itu).
- `name`: nama qari.
- `letter`: huruf awal untuk tampilan.
- `server_url`: folder audio yang berisi `001.mp3` sampai `114.mp3`.
- `moshaf_name`: jenis bacaan, misalnya `Rewayat Hafs A'n Assem - Murattal`.
- `surah_total`: jumlah surah yang tersedia (maksimal 114).
- `surah_list`: daftar nomor surah. Boleh dihapus bila lengkap 1 sampai 114.
- `read_id`: nomor bacaan untuk data waktu ayat. Isi 0 bila tidak ada.
- `photo_url`: alamat foto qari (https). Boleh dihapus.
- `photo_resource_name`: cadangan foto bawaan aplikasi (misalnya `bg_avatar/1.png`).

## Contoh

```json
{
  "version": 2,
  "reciters": [
    {
      "id": 30001,
      "moshaf_id": 30001,
      "name": "Nama Qari",
      "letter": "N",
      "server_url": "https://server.contoh.net/qari/",
      "moshaf_name": "Rewayat Hafs A'n Assem - Murattal",
      "surah_total": 114,
      "read_id": 0,
      "photo_url": "https://contoh.net/foto/nama-qari.jpg"
    }
  ]
}
```
