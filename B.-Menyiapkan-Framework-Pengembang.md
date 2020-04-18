Framework yang digunakan pada visualisasi data ini adalah:

- Codeigniter v3.x.x [PHP Framework](https://codeigniter.com/download)
- Uikit v3.x.x [UI Framework](https://getuikit.com/docs/introduction)
- Google Charts (Visualization Framework)

### **Syarat Pengembangan**
- Web Service (Misal: Apache). Jika belum memiliki, Anda dapat memasangnya melalui pihak ketiga misalnya [Xampp](https://www.apachefriends.org/download.html).
- PHP (otomatis tersedia jika menggunakan Xampp).
- Mysql (otomatis tersedia jika menggunakan Xampp).

>Disarankan menggunakan webservice Xampp , oleh sebab itu proses instalasi perangkat yahg di perlukan disesuaikan pada ekosistem Xampp

### **Instalasi Codeigniter**

Codeigniter merupakan perangkat lunak dengan sumber daya terbuka (open source) yang dapat digunakan oleh pengembang dalam membangun aplikasi berbasis server menggunakan bahasa PHP. Instalasi Codeigniter dilakukan dengan cara:
- Unduh file master Codeigniter v3.x.x
- Extrak file CI dan letakkan folder CI pada folder `htdocs` Xampp. Nama folder yang kita gunakan adalah `visin-gcharts`.
- Pastikan Xampp sudah berjalan dan akses melalui browser ke alamat `localhost/visin-gcharts.`

### **Instalasi Uikit**

Uikit merupakan framework User Interface (UI) yang akan kita gunakan untuk membuat elemen-elemen desain seperti card dan layout. Uikit menyediakan file CSS dan Javascript yang dapat kita integrasikan pada project Codeigniter. Berikut ini adalah langkah untuk mengintegrasikan Uikit kedalam Codeigniter:

- Unduh Uikit dari web resmi. Versi yang kita gunakan adalah Uikit Versi 3.
- Buat folder pada proyek Codeigniter dengan nama `vendor`. Simpan folder CSS dan JS dari Uikit kedalam folder vendor/uikit/.
- Buka file `application/config/autoload.php` dan cari baris kode `$autoload['helper']=array().` Update menjadi `$autoload['helper']=array('url')` agar fungsi-fungsi berkaitan dengan URL dan URI dapat berfungsi seperti base_url().
- Buat file `application/views/visin.php` dan isi dengan kode berikut :

```
<?php
defined('BASEPATH') OR exit('No direct script access allowed');
?><!DOCTYPE html>
<html lang="en">
   <head>
      <meta charset="utf-8">
   <title>Visin Google Charts</title>
   <link rel="stylesheet" href="<?php echo base_url('vendor/uikit/css/'); ?>uikit.css">
   </head>
<body>
  <div class="uk-flex uk-flex-column uk-flex-middle uk-flex-center uk- height-viewport" style="background-color:#ccc; height:300px;">
    <span>Hello</span>  
    <div uk-spinner></div>
  </div>
  <script src="<?php echo base_url('vendor/uikit/js/'); ?>uikit.js"> 
  </script>
</body>
</html>
```

- Selanjutnya membuat file `application/controllers/Visin.php` dan isi dengan kode dibawah ini. Fungsi `$this->load->view('visin');` akan menampilkan view ke file `view/visin.php`

```
<?php
defined('BASEPATH') OR exit('No direct script access allowed');
  class Visin extends CI_Controller {
  public function index(){
	$this->load->view('visin');
  }
}
```

- Selanjutnya Update File `application/config/routes.php`. Cari kode ( letaknya paling bawah ) 
```
$route['default_controller'] = 'welcome';
$route['404_override'] = '';
$route['translate_uri_dashes'] = FALSE;
```
dan di ganti menjadi 
```
$route['default_controller'] = 'visin';
$route['404_override'] = '';
$route['translate_uri_dashes'] = FALSE;
```
- Jengjeng! :) Uikit sudah berhasil dipasang di Codeigniter akses di browser `localhost/visualisasi-data` spinner yang berada di tengah halaman.

![](https://github.com/herisps16/Visualisasi-Informasi/blob/master/assets/gambar/instalasiuikit.PNG)

### **Instalasi Google Charts**

Google Charts merupakan framework visualisasi data. Berisi grafik-grafik yang dapat digunakan secara mudah untuk memvisualkan data. Google Charts tidak menyediakan file-file yang harus disimpan dalam file lokal kita, tapi menyediakan tautan librari yang dapat diintegrasikan kedalam proyek Codeigniter. Ikuti langkah berikut untuk memasang Google Charts kedalam Codeigniter.

- Tambahkan kode library JavaScript pada elemen head di `application/views/visin.php`
```
...
<head>
  <meta charset="utf-8">
   <title>Visin Google Charts</title>
   <link rel="stylesheet" href="<?php echo base_url('vendor/uikit/css/'); ?>uikit.css">
   <script type="text/javascript" 
   src="https://www.gstatic.com/charts/loader.js"></script>    
</head>
...
```

- Selanjutnya membuat memasukan sample grafik untuk memeriksa apakah librari sudah berhasil diintegrasikan kedalam Codeigniter. update file `application/views/visin.php`
```
<?php
defined('BASEPATH') OR exit('No direct script access allowed');
?><!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8">
      <title>Visin Google Charts</title>
    <link rel="stylesheet" href="<?php echo base_url('vendor/uikit/css/'); ?>uikit.css">
    <script type="text/javascript" src="https://www.gstatic.com/charts/loader.js"></script>
    <script type="text/javascript">

    // Mengambil API visualisasi.
    google.charts.load('current', {'packages':['corechart']});

    // Memanggil fungsi drawChart()
    google.charts.setOnLoadCallback(drawChart);

    // Menentukan data yang akan ditampilkan
     function drawChart() {
     // Membuat data tabel
     var data = new google.visualization.DataTable();
     data.addColumn('string', 'Topping');
     data.addColumn('number', 'Slices');
     data.addRows([
      ['Mushrooms', 3],
      ['Onions', 1],
      ['Olives', 1],
      ['Zucchini', 1],
      ['Pepperoni', 2]
    ]);
    // Tentukan pengaturan chart
    var options = {'title':'How Much Pizza I Ate Last Night',
                   'width':400,
                   'height':300};
    // Gambar chart kedalam elemen dengan id 'diagram-pie' yang ada dalam body
    var chart = new google.visualization.PieChart(document.getElementById('diagram-pie'));
    chart.draw(data, options);
  }
     </script>   
</head>
<body>
   <div class="uk-flex uk-flex-column uk-flex-middle uk-flex-center uk-height-viewport" style="background-color:#ccc; height:300px;">
     <div id="diagram-pie"></div>
   </div>
   <script src="<?php echo base_url('vendor/uikit/js/'); ?>uikit.js"> 
</script>
</body>
</html>
```

- Jengjeng! pertama sudah berhasil di tampilkan buka menggunakan browser dengan memasukan alamat `localhost/visualisasi-data`

![](https://github.com/herisps16/Visualisasi-Informasi/blob/master/assets/gambar/hasil%20pie.PNG) 




