Struktur Data dan Analisis Kompleksitas Waktu/Ruang

1. Karakteristik Memori dan Akses Data

Array memiliki lokasi memori yang berurutan (kontinu) sehingga setiap elemen dapat diakses langsung menggunakan indeks. Alamat memori elemen ke-i dapat dihitung dengan rumus:

Alamat = alamat_awal + (indeks × ukuran_elemen)

Karena alamat dapat dihitung secara langsung tanpa harus melewati elemen lain, proses akses membutuhkan waktu O(1) (konstan).

Sebaliknya, pada Singly Linked List, setiap node disimpan pada lokasi memori yang tidak berurutan (non-kontinu). Setiap node hanya menyimpan data dan pointer ke node berikutnya. Untuk mengakses elemen tertentu, program harus menelusuri node satu per satu mulai dari head hingga node yang dicari. Oleh karena itu, waktu akses menjadi O(n) karena bergantung pada jumlah node yang dilewati.

⸻

2. Analisis Efisiensi Operasi Manipulasi

Linked List lebih unggul dibandingkan Array ketika sering dilakukan operasi penyisipan (insertion) dan penghapusan (deletion), terutama di awal atau di tengah data.

Pada Array, ketika menyisipkan atau menghapus elemen, seluruh elemen setelah posisi tersebut harus digeser sehingga kompleksitas waktunya O(n).

Pada Linked List, jika posisi node sudah diketahui, proses insertion maupun deletion hanya perlu mengubah pointer antar node tanpa menggeser data. Kompleksitas waktunya menjadi O(1).

Dengan demikian, Linked List lebih efisien untuk data yang sering berubah ukurannya atau sering mengalami penambahan dan penghapusan.

⸻

3. Konsep Doubly Linked List

Node pada Doubly Linked List terdiri dari tiga bagian:

* Prev Pointer → menunjuk ke node sebelumnya.
* Data → menyimpan nilai.
* Next Pointer → menunjuk ke node berikutnya.

Keberadaan pointer tambahan (prev) menyebabkan penggunaan memori lebih besar dibandingkan Singly Linked List karena setiap node menyimpan dua pointer.

Namun, keuntungan utamanya adalah proses penelusuran dapat dilakukan maju maupun mundur (dua arah). Selain itu, operasi penghapusan atau penyisipan node menjadi lebih fleksibel karena node sebelumnya dapat diakses secara langsung.

⸻

4. Mekanisme Circular Linked List

Perbedaan utama Circular Linked List dengan Linked List biasa adalah node terakhir tidak bernilai NULL, melainkan menunjuk kembali ke node pertama (head). Dengan demikian, struktur membentuk lingkaran dan penelusuran dapat dilakukan secara terus-menerus tanpa mencapai akhir.

Contoh penggunaan yang efektif adalah Round Robin Scheduling pada sistem operasi. Setiap proses dijalankan secara bergantian dalam urutan melingkar sehingga setelah proses terakhir selesai, eksekusi kembali ke proses pertama secara otomatis.

⸻

5. Array Dinamis di Python

Python list diimplementasikan sebagai Dynamic Array.

Ketika kapasitas array masih tersedia, operasi append() hanya menambahkan elemen di posisi berikutnya sehingga rata-rata memiliki kompleksitas O(1).

Namun, jika kapasitas sudah penuh, Python akan:

1. Mengalokasikan blok memori baru dengan kapasitas yang lebih besar.
2. Menyalin seluruh elemen dari array lama ke array baru.
3. Menambahkan elemen yang baru.
4. Menghapus referensi ke array lama sehingga memori dapat dibebaskan.

Proses penyalinan tersebut membutuhkan waktu O(n). Meskipun demikian, karena proses pembesaran kapasitas tidak terjadi setiap kali append(), kompleksitas rata-rata (amortized time) operasi append() tetap O(1).

⸻

Kesimpulan

Array memiliki keunggulan pada kecepatan akses data karena menggunakan memori yang berurutan, sedangkan Linked List lebih unggul dalam operasi penyisipan dan penghapusan karena hanya memanipulasi pointer. Doubly Linked List memberikan fleksibilitas penelusuran dua arah dengan konsekuensi penggunaan memori yang lebih besar. Circular Linked List cocok digunakan pada sistem yang membutuhkan perputaran data secara terus-menerus. Sementara itu, Python menggunakan Dynamic Array agar ukuran list dapat bertambah secara otomatis sesuai kebutuhan.
