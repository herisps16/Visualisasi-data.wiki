Untuk menyajikan data yang besar sekaligus maka kita perlu mengerjakan visualisasi ini secara bertahap. yahapan yang dapat kita lakukan adalah sebagai berikut.

- Menentukan data row yang akan kita ilah. data row merupakan sekumpulan baris data yang memuat beberapa variabel informasi. Tabel di bawah ini merupakan contoh data row. Data row berasal dari satu atau beberapa tabel dalam sql, misalnya , atau berasal dari sumber lain misal API sebuah sistem atau file excel. Tahapan pertama yang harus kita siapkan dalam visualisasi data adalah memastikan bahwa data yang kita miliki sudah dalam bentuk terstruktur dalam baris data. contohnya sebagai berikut:

|Nim|gender|semester|IPK|
|---|------|--------|---|
|0786373 | L | 3 | 3.25 |
| 0786374 | P | 3 | 3.45 |

- Menyusun problem statement. Data row pada poin 1 memuat variable gender, semester , dan ipk untuk mahasiswa dengan nim 0786373 adalah laki-laki yang sedang menempuh semester 3 dan memiliki IPK 3.25, Tetapi data tersebut belum memiliki informasi secara menyeluruh yang dapat memberikan pengetahuan tertentu. Oleh sebab itu kita perlu untuk menyusun problem statement yang dapat menggambarkan informasi apa saka yang akan disampaikan kepada pengguna

Contoh problem statement berdasarkan baris data pada poin 1, misalnya; a) Bagaimana rata-rata IPK berdasarkan semester. b) Bagaimana perbandingan jumlah mahasiswa laki-laki dan perempuan. c) Bagaimana perbandingan jumlah mahasiswa laki-laki dan perempuan berdasarkan semester. d) Bagaimana perbandingan jumlah mahasiswa berdasdarkan semester. e) Bagaimana perbandingan jumlah mahasiswa berdasarkan rentang IPK tertentu.

1. Membuat data tabel dalam format cross tabulation. Langkah berikutnya adalah menyusun cross tabulation berdasarkan baris data dan problem statement. Satu probem statement akan menghasilkan satu cross tabulation. Mungkin tahap ini akan memerlukan algoritma untuk membuat data row menjadi format cross tabulation yang kita inginkan.

2. Menentukan teknik visualisasi. Teknik visualisasi merupakan bentuk visual yang digunakan untuk menampilkan data. Secara umum teknik visualisasi terdiri dari Pie Chart (diagram lingkaran), Bar Chart (diagram batang), line chart (diagram garis), atau gabungan antara bar chart dan line chart. Pada tahap ini, kita menganisa teknik yang tepat untuk setiap cross tabulation yang sudah dibuat pada tahap sebelumnya.

3. Menentukan layout. Tahap layouting merupakan tahap menentukan posisi dari setiap visualisasi pada layar utama visualisasi agar pengguna dapat menerima sejumlah besar informasi sekaligus. Oleh sebab itu halaman visualisasi sebaiknya merupakan single page sehingga aspek penyampaian informasi secara sekaligus dapat terpenuhi.

> langkah ini menggunakan satu data row yang akan kita praktikan secara menyeluruh menggunakan tyahapan visual