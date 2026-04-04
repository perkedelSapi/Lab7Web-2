# Praktikum 1: PHP Framework (Codeigniter)

## Nama: Albhani Fadillah Haryady
## NIM: 312410130
## Kelas: I241A

### Langkah-langkah Praktikum


### 1. Aktifkan Ekstensi PHP di XAMPP

Buka:

```
XAMPP → Apache → Config → php.ini
```

Aktifkan ekstensi berikut dengan menghapus tanda `;`:

* php-json
* php-mysqlnd
* php-xml
* php-intl
* libcurl (opsional)

Lalu restart Apache.

---

##  Instalasi CodeIgniter 4

### 1. Download CodeIgniter

Download dari: https://codeigniter.com/download

### 2. Ekstrak File

Ekstrak ke:

```
htdocs/lab11_ci/
```

Rename folder:

```
framework-4.x.xx → ci4
```

### 3. Jalankan di Browser

```
http://localhost/lab11_ci/ci4/public/
```

![1](gambar/1.png)


##  Menjalankan CLI CodeIgniter
Masuk ke folder project:

```
cd xampp/htdocs/lab11_ci/ci4
```

Jalankan:

```
php spark
```
![2](gambar/2.png)
Semua jenis error akan ditampilkan sama. Untuk memudahkan mengetahui jenis errornya,
maka perlu diaktifkan mode debugging dengan mengubah nilai konfigurasi pada environment
variable CI_ENVIRINMENT menjadi development.
##  Mengaktifkan Mode Debugging

1. Rename file:

```
env → .env
```

2. Ubah:

```
CI_ENVIRONMENT = production
```

Menjadi:

```
CI_ENVIRONMENT = development
```



Edit file:

app/Config/Routes.php
## Membuat Route Baru
Tambahkan kode berikut di dalam Routes.php

```php
$routes->get('/about', 'Page::about');
$routes->get('/contact', 'Page::contact');
$routes->get('/faqs', 'Page::faqs');
```

Cek route:

```
php spark routes
```

![3](gambar/3.png)
Selanjutnya coba akses route yang telah dibuat dengan mengakses alamat url
```
http://localhost:8080/about
```
![4](gambar/4.png)
Ketika diakses akan mucul tampilan error 404 file not found, itu artinya file/page tersebut tidak
ada. Untuk dapat mengakses halaman tersebut, harus dibuat terlebih dahulu Contoller yang
sesuai dengan routing yang dibuat yaitu Contoller Page.

## Membuat Controller

Buat file:

```
app/Controllers/Page.php
```

```php
<?php

namespace App\Controllers;

class Page extends BaseController
{
    public function about()
    {
        echo "Ini halaman About";
    }

    public function contact()
    {
        echo "Ini halaman Contact";
    }

    public function faqs()
    {
        echo "Ini halaman FAQ";
    }
}
```
![5](gambar/5.png)
---

## Auto Routing

Tambahkan method:

```php
public function tos()
{
    echo "Ini halaman Term of Services";
}
```

Akses:

```
http://localhost:8080/page/tos
```

---

## Membuat View

Buat file:

```
app/Views/about.php
```

```php
<!DOCTYPE html>
<html>
<head>
    <title><?= $title; ?></title>
</head>
<body>
    <h1><?= $title; ?></h1>
    <p><?= $content; ?></p>
</body>
</html>
```

Update controller:

```php
public function about()
{
    return view('about', [
        'title' => 'Halaman About',
        'content' => 'Ini adalah halaman about'
    ]);
}
```
![6](gambar/6.png)
---

## Membuat Layout (Header & Footer)

### Header:

```
app/Views/template/header.php
```
```php
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title><?= $title ?? 'Website Sederhana' ?></title>
    <link rel="stylesheet" href="<?= base_url('/css/style.css') ?>">
</head>
<body>
    <div id="container">
    <header>
        <h1>Layout Sederhana</h1>
    </header>
    <nav>
        <a href="<?= base_url('/') ?>" class="active">Home</a>
        <a href="<?= base_url('/artikel') ?>">Artikel</a>
        <a href="<?= base_url('/about') ?>">About</a>
        <a href="<?= base_url('/contact') ?>">Kontak</a>
    </nav>
    <section id="wrapper">
        <section id="main">
```
### Footer:

```
app/Views/template/footer.php
```
```php
        </section>
        <aside id="sidebar">
            <div class="widget-box">
                <h3 class="title">Widget Header</h3>
                <ul>
                    <li><a href="#">Widget Link</a></li>
                    <li><a href="#">Widget Link</a></li>
                </ul>
            </div>
            <div class="widget-box">
                <h3 class="title">Widget Text</h3>
                <p>Vestibulum lorem elit, iaculis in nisl volutpat, 
                malesuada tincidunt arcu. Proin in leo fringilla, vestibulum mi porta, 
                faucibus felis. Integer pharetra est nunc, nec pretium nunc pretium ac.</p>
            </div>
        </aside>
    </section>
    <footer>
        <p>&copy; 2021 - Universitas Pelita Bangsa</p>
    </footer>
    </div>
</body>
</html>
```
Kemudian ubah file app/view/about.php seperti berikut
```php
<?= $this->include('template/header'); ?>
<h1><?= $title; ?></h1>
<hr>
<p><?= $content; ?></p>
<?= $this->include('template/footer'); ?>
```
Selanjutnya refresh tampilan pada alamat http://localhost:8080/about

![7](gambar/7.png)


## Pertanyaan dan Tugas
Lengkapi kode program untuk menu lainnya yang ada pada Controller Page, sehingga semua
link pada navigasi header dapat menampilkan tampilan dengan layout yang sama.
![8](gambar/8.png)
![9](gambar/9.png)