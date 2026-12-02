# Pixel Upscale Lab – Simulasi SIMD

Mini game web untuk tugas Fotografi Komputasional (Night Mode / AI Upscaling). Pemain menggambar foto malam berukuran 8×8 sampai 64×64 piksel, memperbesarnya (Nearest atau Bilinear), lalu membandingkan durasi eksekusi Scalar melawan SIMD-4, SIMD-8, dan SIMD-16 dengan timer simulasi.

Kaitan materi: set instruksi dan operand vektor (Pertemuan 12), CPMK 2, SDG 9.

## Menjalankan

Tanpa instalasi dan tanpa server. Buka `index.html` di browser (Chrome, Edge, Firefox, Safari).

## Catatan timer

Timer adalah jam simulasi, bukan kecepatan perangkat. Waktu = siklus × lama 1 siklus, dengan mode Scalar diatur selalu 5,00 dtk. Mode SIMD lebih singkat sebanding dengan jumlah siklusnya (speedup ideal, tanpa biaya load/store dan penyelarasan data).

## Lisensi

MIT. Lihat berkas `LICENSE`.
 
