# KSKKPL · Kejohanan Lawn Bowls

Webapp statik kejohanan lawn bowls triples: 64 pasukan, 8 kumpulan, 8 rink dan 192 pemain demo. Tema merah, biru, kuning dan putih.

## Struktur

- `index.html`, `app.js`, `style.css`: paparan awam.
- `admin/`: paparan pentadbir.
- `flags/`, `players/`: bendera dan gambar pemain.
- `tests/validate.cjs`: semakan jadual, keputusan, kelayakan dan interaksi.

## Jalankan

Jalankan `python -m http.server 3000` dari folder ini. Buka `http://localhost:3000` untuk paparan awam, atau `http://localhost:3000/admin/` untuk pentadbir.

Semakan: `node tests/validate.cjs`.

## Data semasa

Kumpulan A selesai enam pusingan; Kumpulan B–H selesai tujuh pusingan. Jumlah 220 perlawanan kumpulan selesai. Baki empat perlawanan Kumpulan A dan semua perlawanan kalah mati belum dimainkan. Top 4 setiap kumpulan layak ke Top 32.

Menang +2 Point, seri +1 Point, kalah tanpa point tambahan. Perlawanan terdiri daripada 13 Ends; keputusan seri dalam kalah mati memerlukan Extra Ends.

## Paparan

Jadual dan Remarks, kedudukan kumpulan, matriks lawan, Last 5, Next Match, penanda pergerakan kedudukan dan profil pasukan. Navigasi hamburger disediakan untuk telefon dan iPad.

Paparan awam: https://gelanggang-lawn-bowls-awam.apengtakahashi.chatgpt.site

## Had penyimpanan

Kemas kini admin disimpan dalam localStorage pelayar tersebut. Paparan awam menggunakan data contoh yang diterbitkan dan belum disegerakkan dengan perubahan admin. Laluan admin statik bukan kawalan akses; jangan gunakannya untuk data sulit tanpa pengesahan pengguna pada pelayan.

Repo ini mengandungi salinan sumber aplikasi sahaja. Konfigurasi hosting, token dan sejarah repo esports tidak disertakan.
