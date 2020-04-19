Layout visualisasi kita susun berdasarkan problem statemen yang sudah dibuat. Studi kasus ini menggunakan 5 problem statement sehingga akan menghasilkan 5 grafik visualisasi. Kita akan menentukan 5 grafik tersebut dalam layout berikut:

![](https://github.com/herisps16/Visualisasi-data/blob/master/assets/gambar/layout.PNG)

Nomer pada layout tersebut mendandakan nomer visualisasi untuk problem statemen terkait. Kita perlu menyusun layout dalam Codeigniter yang kita buat. Update file `visin.php` menjadi seperti kode berikut:
```
<nav class="uk-navbar-container uk-margin" uk-navbar>
    <div class="uk-navbar-left">
        <a class="uk-navbar-item uk-logo" href="#">Analisis Penjualan</a>
    </div>
</nav>
<div class="uk-container">
    <div class="uk-child-width-1-2@s" uk-grid uk-height-match="target: > div > .uk-card">    
        <div>
            <div class="uk-card uk-card-default uk-card-small uk-card-body" >
                <h3 class="uk-card-title">Penjualan Berdasarkan Region</h3>
                <div id="region" style="height:350px;"></div>
            </div>
        </div>
        <div>
            <div class="uk-card uk-card-default uk-card-small uk-card-body" >
                <h3 class="uk-card-title">Hasil Penjualan Oleh Sales</h3>
                <div id="sales" style="height:350px;"></div>
            </div>
        </div>
        <div>
            <div class="uk-card uk-card-default uk-card-small uk-card-body" >
                <h3 class="uk-card-title">Produk Terlaris</h3>
                <div id="produk" style="height:350px;"></div>
            </div>
        </div>
        <div>
            <div class="uk-card uk-card-default uk-card-small uk-card-body" >
                <h3 class="uk-card-title">Penjualan Bulanan</h3>
                <div id="bulanan" style="height:350px;"></div>
            </div>
        </div>
    </div>
</div>
```
Selanjutnya layout tersebut akan diisi dengan grafik visualisasi data.