Data row dapat bersumber dari berbagai macam sumber daya terstruktur misalnya sql, json, excel, csv, atau xml. Data row tersebut harus disesuaikan dengan framework pengembangan yang kita gunakan. Misalnya jika kita menggunakan Codeigniter sebagai framework pengembangan maka data row harus tersedia dalam format array PHP. Sumber data dapat berupa sql database atau JSON file.

Studi kasus ini menggunakan sumber data dalam format file JSON. Oleh sebab itu kita memerlukan prosedur untuk mengkonversi data pada file JSON menjadi data dalam format Array PHP.

### **Menyiapkan Data dalam File JSON**

Studi kasus ini adalah menggunakan sumber data dari file JSON. Anda dapat memperoleh data tersebut di repostori [Github](https://github.com/faridsurya/dataset). Untuk menggunakan file JSON tersebut pada project Codeigniter, buat folder pada proyek Codeigniter `visualisasi-data/assets` dan letakkan file json di dalamnya.

### **Membaca File JSON**

Update file application/controllers/Visin.php menjadi seperti berikut ini:

```
<?php
defined('BASEPATH') OR exit('No direct script access allowed');
class Visin extends CI_Controller {
	public function index(){
          $dataUrl=base_url('assets/data_row.json');
          $data=file_get_contents($dataUrl);
          echo $data;
          //$this->load->view('visin');
    }
}
```

Untuk sementara kode `$this->load->view('visin');` dinonaktifkan terlebih dahulu untuk memeriksa apakah file json sudah berhasil dibaca. Pembacaan file json tersebut menggunakan fungsi `file_get_contens()`. Buka browser utuk memastikan file berhasil terbaca.

![](https://github.com/herisps16/Visualisasi-data/blob/master/assets/gambar/json1.PNG)

Jika tampilan sudah seperti diatas maka file json sudah berhasil dibaca. Selanjutnya adalah memahami struktur data json untuk dilakukan konversi sesuai dengan struktur yang sesuai dengan data row yang diharapkan.

### **Memahami Struktur Data JSON**
Struktur data yang berhasil dibaca adalah sebagai berikut:
```
// 20200419161101
// http://localhost/visualisasi-data/

[
  {
    "type": "header",
    "version": "4.9.2",
    "comment": "Export to JSON plugin for PHPMyAdmin"
  },
  {
    "type": "database",
    "name": "visin_survey"
  },
  {
    "type": "table",
    "name": "sales",
    "database": "visin_survey",
    "data": [
      {
        "OrderDate": "1/23/19",
        "Region": "Central",
        "Rep": "Kivell",
        "Item": "Binder",
        "Units": "50",
        "UnitCost": " 19.99 ",
        "Total": " 999.50 "
      },
  ...
    ]
  }
]
```
Kita asumsikan bahwa file json tersebut didefinisika sebagai varibell data. Maka untuk mengakses data row pada data json tersebut adalah data[2]['data']. Bilangan 2 merupakan index dari data dimana lokasi data row berada.

Data row yang kita harapkan adalah sebagai berikut:

|23-01-2009|Central|Kivell|Binder|50|19.99|999.50|
|----------|-------|------|------|--|-----|------|

### **Mengkonversi data JSON menjadi Array PHP**
Setelah memahami struktur data json yang akan diolah, tahap berikutnya adalah mengkonversi data json tersebut dalam format Array PHP. Update kode pada `Visin.php` menjadi seperti berikut ini:
```
<?php
defined('BASEPATH') OR exit('No direct script access allowed');
class Visin extends CI_Controller {
	public function index(){
          $dataUrl=base_url('assets/data_row.json');
          $dataStringJson=file_get_contents($dataUrl);
          $dataJson=json_decode($dataStringJson);
          $data=$dataJson[2]->data;
          echo json_encode($data);
          //$this->load->view('visin');
    }    
}
```
Kode diatas memiliki tiga tahapan untuk dapat memperoleh data row. Tahapan tersebut adalah:

1. Memaca file json dalam bentuk string dengan variabel `$dataStringJson`.
2. Mengkonversi data string json menjadi Array Json menggunakan `json_decode()`.
3. Mengakses data row yang diperlukan. Dalam kasus ini data row berada pada index 2 dan variabel `data`.

Variabel `$data=$dataJson[2]->data;` merupakan variabel yang akan kita olah lebih lanjut.
