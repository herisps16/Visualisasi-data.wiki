Proses pengolahan data untuk mengerjakan problem statement ini adalah seperti pada visualisasi sebelumnya. Pada bagian ini akan ditampilkan kode-kode yang berkaitan dengan visualisasi yang dimaksud.

Untuk membuat visualisasi penjualan berdasarkan sales, update file `controllers/Visin.php` sehigga menjadi seperti berikut:
```
...
public function index()
	{
        $dataUrl=base_url('assets/sales.json');
        $dataStringJson=file_get_contents($dataUrl);
        $dataJson=json_decode($dataStringJson);
        $data=$dataJson[2]->data;      
        $output['region']=$this->region($data);
        $output['sales']=$this->sales($data);        
        $this->load->view('visin',$output);        
    }
.
.
.
function sales($data)
    {
        $result=array();
        foreach($data as $row)
        {
            if(isset($result[$row->Rep]) == false)
            {
                $result[$row->Rep]=$row->Units;
            }else{
                $units=$result[$row->Rep];
                $result[$row->Rep]=$units + $row->Units;
            }
        };
        //sorting data berdasarkan value array secara menurun
        arsort($result);
        //konversi dalam format tabulasi
        $keys=array_keys($result);
        $tabs=[['Sales','Units']];
        foreach($keys as $row)
        {
            $dt=[$row,$result[$row]];
            array_push($tabs,$dt);
        }
        return json_encode($tabs);
    }
...
```
Update juga file view/visin.php menjadi seperti kode berikut:
```
.
.
var sales=[];
sales['dataStr'] = '<?php echo $sales;?>';        
sales['dataArray'] = JSON.parse(sales['dataStr']);
.
.
google.charts.setOnLoadCallback(function(){
	drawChart(region['dataArray'], 'pie','region');
	drawChart(sales['dataArray'],'bar','sales');        
});
...
```

Dan tampilannya akan menjadi seperti ini:

![](https://github.com/herisps16/Visualisasi-data/blob/master/assets/gambar/layout3.PNG)
