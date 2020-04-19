Struktur data yang diharapkan untuk menampilkan data penjualan berdasdarkan bulan di tahun tertentu adalah sebagai berikut:
```
[
['Bulan', '2019','2020',..],
['Jan',m,n,..],
.
.
.
]
```

Update file `controllers/Visin.php:`
```
.
.
public function index()
{
    $dataUrl=base_url('assets/sales.json');
    $dataStringJson=file_get_contents($dataUrl);
    $dataJson=json_decode($dataStringJson);
    $data=$dataJson[2]->data;      
    $output['region']=$this->region($data);
    $output['sales']=$this->sales($data);
    $output['produk']=$this->produk($data);
    $output['bulanan']=$this->bulanan($data);
    $this->load->view('visin',$output);   
}
.
.
function bulanan($data)
{
    $result=array();
    foreach($data as $row)
    {
    		//mengambil data tanggal
        $time=strtotime($row->OrderDate);
        $bulan=date('n',$time);
        $tahun=date('Y',$time);		
        if(isset($result[$tahun]) == false)
        {
            $result[$tahun][$bulan]=$row->Units;                
        }else{
            if(isset($result[$tahun][$bulan]) == false)
            {
                $result[$tahun][$bulan]=(int)$row->Units;
            }else{
                $result[$tahun][$bulan]=$result[$tahun][$bulan]+ (int) $row->Units;
            }
        }
    }; 
    //mengkonversi index data $result kedalam array  
    $keys=array_keys($result);
    //membuat data inisial
    $tabs=[['Bulan']];
    //menambahkan header data sesuai dengan tahun yang ditemukan
    foreach($keys as $row)
    {
        array_push($tabs[0],(string)$row);
    }
    //membuat data bulan dalam satu tahun
    $bulan=['Jan','Feb','Mar','Apr','Mei','Jun','Jul','Agu','Sep','Okt','Nop','Des'];
    //memasukkan data penjualan bulanan kedalam tabulasi
    for($i=1; $i<=12; $i++)
    {
        $dt=[$bulan[$i-1]];
        foreach($keys as $row)
        {
            array_push($dt,(int)$result[$row][$i]);
        }
        array_push($tabs,$dt);
    }
    return json_encode($tabs);   
}
```

Variabel `$result` yang dihasilkan dari program diatas memiliki struktur sebagai berikut:
```
{
	'2019':{'1':n, '2':n, ...},
	'2020':{'1':n, '2':n, ...},
	...
}
```
Bilangan ‘1' dan ‘2' merupakan bulan yang diperoleh dari data OrderDate. Struktur terebut belum sesuai dengan struktur yang diharapkan. Oleh sebab itu perlu dilakukan proses lebih lanjut untuk memperoleh struktur data yang diharapkan.

Selanjutnya, update juga file `views/visin.php:`
```
.
.
var bulanan=[];
bulanan['dataStr'] = '<?php echo $bulanan;?>';        
bulanan['dataArray'] = JSON.parse(bulanan['dataStr']);
//menggambar grafik
google.charts.setOnLoadCallback(function(){
    drawChart(region['dataArray'], 'pie','region');
    drawChart(sales['dataArray'],'bar','sales');
    drawChart(produk['dataArray'],'bar','produk');
    drawChart(bulanan['dataArray'],'bar','bulanan');
});
.
.
```
Hasilnya seperti gambar di bawah

![](https://github.com/herisps16/Visualisasi-data/blob/master/assets/gambar/layoput5.PNG)