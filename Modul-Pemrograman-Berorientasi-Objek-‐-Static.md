## 1. Modifier `Static`

Dalam Java, `static` adalah perintah khusus yang memungkinkan sebuah property atau method diakses langsung tanpa melalui object, tapi cukup menulis nama class saja. Ada dua jenis utama yang sering digunakan dengan `static`:

- **Variabel Static**
- **Metode Static**

---

### 1.1 Variabel Static

**Variabel static** atau disebut juga sebagai **variabel kelas** adalah variabel yang hanya memiliki satu salinan untuk semua instance dari kelas tersebut. Ini berarti nilai variabel ini akan sama untuk semua objek dari kelas yang sama. 

#### Sifat-Sifat Variabel Static:

- Hanya ada satu salinan variabel static di dalam memori, yang digunakan bersama oleh semua instance dari kelas.
- Tidak tergantung pada instance dari kelas, artinya variabel ini dapat diakses tanpa membuat objek kelas.
- Variabel lokal (dalam metode) tidak dapat dideklarasikan sebagai `static`.

#### Contoh:

```java
public class Produk {
    private String nama;
    private static int totalProduk = 0; // variabel static

    public Produk(String nama) {
        this.nama = nama;
        totalProduk++; // setiap kali objek dibuat, totalProduk bertambah
    }

    public String getNama() {
        return nama;
    }

    public static int getTotalProduk() {
        return totalProduk; // dapat diakses tanpa objek
    }
}

public class Main {
    public static void main(String[] args) {
        Produk p1 = new Produk("Laptop");
        Produk p2 = new Produk("Tablet");
        Produk p3 = new Produk("Smartphone");

        System.out.println("Total Produk: " + Produk.getTotalProduk()); // output: 3
    }
}
```

**Penjelasan:**

- `totalProduk` adalah variabel static, jadi jumlah produk yang dibuat akan tersimpan di satu tempat, dan tidak berubah meskipun instance berbeda dibuat.
- `getTotalProduk()` adalah metode static yang mengakses variabel static `totalProduk` tanpa memerlukan objek dari kelas `Produk`.

### 1.2 Metode Static

**Metode static** adalah metode yang tidak membutuhkan instance untuk dijalankan. Metode ini hanya dapat mengakses variabel static atau metode static lainnya.

#### Contoh:

```java
public class Kalkulator {
    public static int tambah(int a, int b) {
        return a + b;
    }

    public static int kali(int a, int b) {
        return a * b;
    }
}

public class Main {
    public static void main(String[] args) {
        int hasilTambah = Kalkulator.tambah(5, 10); // tidak perlu objek
        int hasilKali = Kalkulator.kali(5, 10);

        System.out.println("Hasil Tambah: " + hasilTambah); // output: 15
        System.out.println("Hasil Kali: " + hasilKali);     // output: 50
    }
}
```

**Penjelasan:**

- Metode `tambah` dan `kali` dapat diakses langsung menggunakan nama kelas `Kalkulator` karena keduanya merupakan metode static.

---

## 2. Perbedaan Antara Variabel dan Metode Static dengan Non-Static

| Kriteria | Static                                  | Non-Static                             |
| -------- | --------------------------------------- | -------------------------------------- |
| Akses    | Langsung melalui kelas                  | Melalui objek                          |
| Variabel | Berbagi satu nilai untuk semua instance | Nilai independen untuk setiap instance |
| Metode   | Hanya mengakses variabel static         | Dapat mengakses variabel instance      |

---

## 3. Contoh Kombinasi Variabel dan Metode Static

Berikut adalah contoh penggunaan kombinasi variabel dan metode static dalam sebuah kelas.

```java
public class MesinPenghitung {
    public static int hitung = 0; // variabel static

    public static void tambahHitung() { // metode static
        hitung++;
    }
}

public class Main {
    public static void main(String[] args) {
        for (int i = 0; i < 10; i++) {
            if (i % 2 == 0) {
                MesinPenghitung.tambahHitung();
            }
        }

        System.out.println("Nilai akhir hitung: " + MesinPenghitung.hitung); // output: 5
    }
}
```

**Penjelasan:**

- Variabel `hitung` akan terus bertambah setiap kali `tambahHitung()` dipanggil. Karena variabel ini `static`, hasil akhirnya akan mencerminkan total penghitungan dari semua pemanggilan.

---
