### **Format Tabulasi**

Format tabulasi yang kita harapkan adalah:
```
Central n
West    n
East    n
```
### **Algoritma Konversi**
Berdasarkan format data json yang ada, kita perlu untuk mengkonversi sehingga menjadi tabulasi yang diharapkan. Ikuti algoritma berikut untuk membuatnya:

1. Buatlah variabel array C.
2. Lakukan perulangan untuk setiap data.
3. Jika belum terdapat region yang sama didalam C simpan variabel region dan unit.
4. Jika terdapat region yang sama dalam C maka jumlahkan unit.
Algoritma diatas kita konversi dalam PHP:
```
<?php
defined('BASEPATH') OR exit('No direct script access allowed');
class Visin extends CI_Controller {
	public function index(){
          $dataUrl=base_url('assets/sales.json');
          $dataStringJson=file_get_contents($dataUrl);
          $dataJson=json_decode($dataStringJson);
          $data=$dataJson[2]->data;
          //tabulasi data penjualan berdasarkan region
          $region=$this->region($data);
          echo json_encode($region);
          //$this->load->view('visin');
    }
    function region($data)
    {
        $result=array();
        foreach($data as $row)
        {
            if(isset($result[$row->Region]) == false)
            {
                $result[$row->Region]=$row->Units;
            }else{
                $units=$result[$row->Region];
                $result[$row->Region]=$units + $row->Units;
            }
        };
        return $result;
    }
}
```
Perhitungan tabulasi menggunakan fungsi `region($data)`. Buka browser maka akan muncul hasil sebagai berikut:

```
{"Central":1199,"East":691,"West":231}
```

Data akumulasi jumlah units berdasarkan region sudah diperoleh. Tapi format data tersebut belum seperti yang diharapkan. Sekarang kita perlu untuk mengkonversi data tersebut agar sesuai. Lakukan prosedur konversi sehingga fungsi region() menjadi seperti kode berikut:

```function region($data)
    {
        $result=array();
        foreach($data as $row)
        {
            if(isset($result[$row->Region]) == false)
            {
                $result[$row->Region]=$row->Units;
            }else{
                $units=$result[$row->Region];
                $result[$row->Region]=$units + $row->Units;
            }
        };
        //konversi dalam format tabulasi
        $keys=array_keys($result);
        $tabs=[['Region','Units']];
        foreach($keys as $row)
        {
            $dt=[$row,$result[$row]];
            array_push($tabs,$dt);
        }
        return $tabs;
    }
```

Perubahan kode diatas akan menghasilkan luaran sebagai berikut:

```
[["Region","Units"],["Central",1199],["East",691],["West",231]]
```
Format data diatas sudah sesuai dengan tabulasi yang diharapkan. Selanjutnya kita dapat menggunakan data tersebut untuk divisualisasikan.

### **Visualisasi**

Jika format data sudah sesuai maka selanjutnya adalah memvisualkan data menggunakan Google Charts. Pertama, pastikan kode pada file `controllers/Visin.php` adalah seperti berikut:
```<?php
defined('BASEPATH') OR exit('No direct script access allowed');
class Visin extends CI_Controller {
	public function index(){
           $dataUrl=base_url('assets/sales.json');
           $dataStringJson=file_get_contents($dataUrl);
           $dataJson=json_decode($dataStringJson);
           //mengambil data row
           $data=$dataJson[2]->data;
           //memanggil fungsi region()
           $output['region']=$this->region($data);
           //mengirim variabel $output ke view      
           $this->load->view('visin',$output);
           //echo json_encode($output['bulanan']);
    }
    function region($data)
    {
        $result=array();
        foreach($data as $row)
        {
            if(isset($result[$row->Region]) == false)
            {
                $result[$row->Region]=$row->Units;
            }else{
                $units=$result[$row->Region];
                $result[$row->Region]=$units + $row->Units;
            }
        };
        //konversi dalam format tabulasi
        $keys=array_keys($result);
        $tabs=[['Region','Units']];
        foreach($keys as $row)
        {
            $dt=[$row,$result[$row]];
            array_push($tabs,$dt);
        }
        return json_encode($tabs);
    }
}
```
Selanjutnya update kode Javascript yang ada pada file `view/visin.php` menjadi seperti berikut ini:
```
<script type="text/javascript">
    // Mengambil API visualisasi.
    google.charts.load('current', {'packages':['corechart']});
    //mengambil data dari variabel PHP
    var region=[];
    region['dataStr'] = '<?php echo $region;?>';        
    region['dataArray'] = JSON.parse(region['dataStr']);   
    //menggambar grafik
    google.charts.setOnLoadCallback(function(){
        drawChart(region['dataArray'], 'pie','region');       
    });
    // Menentukan data yang akan ditampilkan
    function drawChart(dataArray,type,container) {
        // Membuat data tabel yang sesuai dengan format google chart dari sumber data array javascript
        var data = new google.visualization.arrayToDataTable(dataArray,false);      
        // Tentukan pengaturan chart
        var options = {
            legend:'bottom',            
            titlePosition:'none',
            titleTextStyle:{fontSize:18},
            chartArea:{width:'80%',height:'70%'}                      
            };
        if(type == 'pie')
        {
            var chart = new google.visualization.PieChart(document.getElementById(container));
        }
        if(type == 'column')
        {
            var chart = new google.visualization.ColumnChart(document.getElementById(container));
        }
        if(type == 'bar')
        {
            var chart = new google.visualization.BarChart(document.getElementById(container));
        }
        chart.draw(data, options);
    }
</script>
```
Kode di atas menunjukkan bahwa proses menggambar grafik dilakukan oleh fungsi `drawChart(dataArray,type,container)`. Teknik ini dipakai untuk mengurangi penulisan kode secara berulang. Parameter pada fungsi `drawChart()` diantaranya adalah:

- dataArray
Data dalam format Array yang diperoleh dari hasil parsing data yang diperoleh dari variabel PHP. Proses parsing data dilakukan menggunakan Javascript menggunakan fungsi `JSON.parse()`.
- type
Tipe chart yang digunakan (‘pie', ‘bar', ‘column')
- container
Nama id dari elemen yang akan digunakan sebagai container grafik. Menampilkan data penjualan berdasarkan region dilakukan oleh kode berikut:
```
...
 drawChart(region['dataArray'], 'pie','region');
 ...
```
Kode diatas menjukkan bahwa grafik digambar pada elemen dengan id region seperti yang ditunjukkan pada elemen HTML dibawah ini. (lihat kode pada bagian layout)
```
...
 <div id="region" style="height:350px;"></div>
 ...
```
Jalankan browser maka akan terlihat tampilan seperti berikut:

![](https://github.com/herisps16/Visualisasi-data/blob/master/assets/gambar/layout2.PNG)

