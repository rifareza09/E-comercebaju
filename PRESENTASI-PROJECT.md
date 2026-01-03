# Panduan Presentasi Project E-Commerce

Dokumen ini disusun sebagai alur cerita (script) untuk mempresentasikan project ini kepada dosen. Ikuti urutan poin-poin di bawah ini agar presentasi Anda terstruktur, mulai dari gambaran umum hingga detail teknis yang penting.

---

## 1. Pendahuluan: Struktur Project
*Mulai dengan menjelaskan bagaimana Anda mengatur file dan folder agar rapi dan mudah dikelola.*

"Project ini dibangun menggunakan PHP Native dengan struktur folder yang terorganisir untuk memisahkan logika, tampilan, dan konfigurasi."

*   **Root Directory (`/`)**: Halaman utama yang diakses user (`index.php`, `products.php`, `cart.php`, `checkout.php`).
*   **`config/`**: "Jantung" aplikasi. Berisi file koneksi database dan fungsi-fungsi inti.
*   **`admin/`**: Halaman khusus administrator (CMS) untuk kelola produk.
*   **`includes/`**: Potongan layout (Header & Footer) agar tidak perlu menulis ulang kode menu di setiap halaman.
*   **`assets/`**: File pendukung seperti CSS, JS, dan gambar produk.

---

## 2. Penjelasan Kode Inti (Backend Logic)
*Setelah struktur, masuk ke bagian teknis paling dasar: bagaimana aplikasi hidup.*

### A. Koneksi Database (`config/database.php`)
"Pertama, saya membuat fungsi koneksi yang aman menggunakan `mysqli`."

```php
function getConnection() {
    try {
        // Membuat objek koneksi baru ke MySQL
        $conn = new mysqli(DB_HOST, DB_USER, DB_PASS, DB_NAME);
        
        // Error handling: Jika gagal, aplikasi berhenti dan lapor error
        if ($conn->connect_error) {
            die("Koneksi gagal: " . $conn->connect_error);
        }
        return $conn;
    } catch (Exception $e) {
        die("Error: " . $e->getMessage());
    }
}
```
**Poin Penting:** Jelaskan adanya *Error Handling* (`try-catch` dan `die`) untuk menangani jika database mati.

### B. Fungsi Bantuan (`config/helpers.php`)
"Saya membuat file khusus berisi fungsi-fungsi kecil yang sering dipakai berulang kali (DRY - Don't Repeat Yourself)."

```php
// 1. Format Rupiah: Mengubah angka 50000 jadi "Rp 50.000"
function formatRupiah($angka) {
    return 'Rp ' . number_format($angka, 0, ',', '.');
}

// 2. Security: Membersihkan input user dari kode berbahaya (XSS)
function clean($data) {
    $data = trim($data);              // Hapus spasi
    $data = htmlspecialchars($data);  // Ubah karakter HTML
    return $data;
}
```
**Poin Penting:** Tekankan pada fungsi `clean()` sebagai fitur keamanan dasar.

### C. Keamanan & Sesi (`config/session.php`)
"Untuk keamanan akses, saya menggunakan Session untuk membedakan Admin dan Customer."

```php
// Middleware sederhana untuk proteksi halaman
function requireLogin() {
    if (!isLoggedIn()) {
        header('Location: /e-comers/login.php'); // Redirect jika belum login
        exit();
    }
}

function requireAdmin() {
    requireLogin();
    if (!isAdmin()) {
        header('Location: /e-comers/index.php'); // Tendang user biasa yang coba masuk admin
        exit();
    }
}
```
**Poin Penting:** Jelaskan konsep *Middleware* sederhana ini yang melindungi halaman `cart.php` (harus login) dan folder `admin/` (harus admin).

---

## 3. Fitur Utama & Logika Bisnis
*Bagian ini adalah nilai jual utama aplikasi Anda.*

### A. Logika Ongkir Gratis (`cart.php`)
"Aplikasi ini memiliki fitur promosi otomatis: Gratis Ongkir untuk pembelian di atas 200 ribu."

```php
// Logika Ternary Operator
// Jika total >= 200.000, ongkir 0. Jika tidak, ongkir 20.000
$shipping_fee = $total >= 200000 ? 0 : 20000;

$grand_total = $total + $shipping_fee;
```

### B. Checkout & Transaksi Aman (`checkout.php`)
"Ini adalah fitur teknis terpenting: **Database Transaction**. Fungsinya menjamin data stok dan pesanan selalu sinkron."

```php
// Mulai transaksi: "Tahan dulu, jangan simpan permanen"
$conn->begin_transaction();

try {
    // 1. Simpan data pesanan
    // ... (insert order) ...

    // 2. Loop barang belanjaan
    foreach ($cart_items as $item) {
        // Validasi Stok Terakhir: Cek lagi sebelum mengurangi
        if ($item['stock'] < $item['quantity']) {
            throw new Exception('Stok habis!'); // Lempar error manual
        }
        
        // 3. Kurangi stok di database
        $new_stock = $item['stock'] - $item['quantity'];
        // ... (update query) ...
    }
    
    // Jika langkah 1, 2, 3 sukses semua -> SIMPAN PERMANEN
    $conn->commit();
    
} catch (Exception $e) {
    // Jika ada SATU saja error -> BATALKAN SEMUA
    $conn->rollback();
}
```
**Poin Penting:** Jelaskan skenario "Apa yang terjadi jika mati lampu saat proses checkout?". Jawabannya: `rollback()` akan mengembalikan stok seperti semula, sehingga data tidak rusak.

---

## 4. Penutup
Tutup presentasi dengan menyimpulkan bahwa aplikasi ini sudah mencakup fitur standar E-Commerce:
1.  Manajemen Produk & Stok.
2.  Keamanan User & Admin.
3.  Validasi Data Input.
4.  Integritas Data Transaksi (Commit/Rollback).
