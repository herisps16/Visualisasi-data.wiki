langkahnya sama dengan yang sebelumnya lalukan update pada file `controller/Visin.php` tambahkan kode `function produk()` di bawah:
```
public function index()
	{
        $dataUrl=base_url('assets/sales.json');
        $dataStringJson=file_get_contents($dataUrl);
        $dataJson=json_decode($dataStringJson);
        $data=$dataJson[2]->data;      
        $output['region']=$this->region($data);
        $output['sales']=$this->sales($data);
        $output['produk']=$this->produk($data);        
        $this->load->view('visin',$output);        
    }
.
.
.
function produk($data)
    {
        $result=array();
        foreach($data as $row)
        {
            if(isset($result[$row->Item]) == false)
            {
                $result[$row->Item]=$row->Units;
            }else{
                $units=$result[$row->Item];
                $result[$row->Item]=$units + $row->Units;
            }
        };
        //sorting data berdasarkan value array secara menurun
        arsort($result);
        //konversi dalam format tabulasi
        $keys=array_keys($result);
        $tabs=[['Produk','Units']];
        foreach($keys as $row)
        {
            $dt=[$row,$result[$row]];
            array_push($tabs,$dt);
        }
        return json_encode($tabs);
    }
...
```
Jangan lupa untuk Menambahkan kode di `views/visin.php` untuk menampilkan `function produk() dari controller`

```
.
.
var produk=[];
produk['dataStr'] = '<?php echo $produk;?>';        
produk['dataArray'] = JSON.parse(produk['dataStr']);    
//menggambar grafik
google.charts.setOnLoadCallback(function(){
    drawChart(region['dataArray'], 'pie','region');
    drawChart(sales['dataArray'],'bar','sales');
    drawChart(produk['dataArray'],'bar','produk');        
});
.
.
```
Hasilnya akan seperti gambar di bawah

![](https://github.com/herisps16/Visualisasi-data/blob/master/assets/gambar/layout4.PNG)
