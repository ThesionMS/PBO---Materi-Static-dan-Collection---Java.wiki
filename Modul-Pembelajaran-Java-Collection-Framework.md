# **Modul Pembelajaran Java: Collection Framework**

## **Pengantar Collection di Java**
Dalam pemrograman Java, **Collection** adalah kerangka kerja yang menyediakan arsitektur untuk menyimpan dan memanipulasi sekumpulan objek. Collection memungkinkan penyimpanan objek dalam sebuah wadah (container) yang memungkinkan pengelolaan data dengan lebih fleksibel.

## **Dasar-Dasar Java Collection**
Beberapa operasi dasar yang dapat dilakukan pada Collection antara lain:

- **add(item)** - Menambahkan item ke Collection.
- **remove(item)** - Menghapus item dari Collection.
- **addAll(collection)** - Menambahkan semua elemen dari Collection lain.
- **removeAll(collection)** - Menghapus semua elemen dari Collection lain.
- **retainAll(collection)** - Menyimpan elemen yang ada di Collection lain.
- **contains(item)** - Mengecek apakah item ada dalam Collection.

## **Membuat Collection di Java**

### **Collection Framework**

#### **Pengertian**:  
Collection Framework adalah kumpulan antarmuka (interface) dan kelas di Java yang digunakan untuk menyimpan dan memanipulasi kelompok data. Ini mencakup struktur data seperti `List`, `Set`, `Queue`, dan `Map`.

Berikut adalah **keuntungan** dan **kerugian** menggunakan **Collection Framework** dalam Java:

---

### **Keuntungan**:

1. **Bisa Dipakai Lagi (Reusability)**  
   - Class dan interface dalam Collection Framework sudah siap pakai, sehingga menghemat waktu dan usaha.

2. **Beragam Struktur Data**  
   - Mendukung berbagai struktur data seperti `List`, `Set`, dan `Map`, yang dapat digunakan sesuai kebutuhan program.

3. **Mendukung Generics**  
   - Memungkinkan penyimpanan tipe data spesifik, sehingga kode lebih aman dan bebas dari kesalahan tipe data.

4. **Mudah Memanipulasi Data**  
   - Operasi seperti menambah, menghapus, atau mencari elemen dalam koleksi bisa dilakukan dengan cara yang sederhana.

---

### **Kerugian**:

1. **Kompleksitas Berlebih**  
   - Karena menawarkan banyak pilihan, pemilihan struktur data yang salah bisa menyebabkan performa program menurun.

2. **Overhead Memori**  
   - Beberapa implementasi (seperti `HashMap` atau `TreeSet`) dapat menggunakan lebih banyak memori dibanding struktur data sederhana seperti array.

3. **Tidak Cocok untuk Operasi Sederhana**  
   - Untuk data kecil dan operasi sederhana, menggunakan Collection Framework bisa dianggap terlalu berlebihan.

4. **Kurva Belajar**  
   - Bagi pemula, memahami berbagai class dan interface di Collection Framework (seperti `ArrayList`, `HashSet`, `LinkedHashMap`, dll.) bisa membingungkan.

---

### **List**

#### **Pengertian**:  
`List` adalah struktur data yang mendukung:
1. Elemen berurut berdasarkan indeks.
2. Duplikat elemen diperbolehkan.

#### **Implementasi: ArrayList**
- `ArrayList` adalah salah satu implementasi `List` yang menggunakan array dinamis.  

```java
import java.util.ArrayList;

public class Main {
    public static void main(String[] args) {
        // #1 Membuat ArrayList untuk menyimpan nama
        ArrayList<String> namaList = new ArrayList<>();

        // #2 Menambahkan elemen
        namaList.add("Andi");  // Tambah "Andi"
        namaList.add("Budi");  // Tambah "Budi"
        namaList.add("Andi");  // Duplikasi diperbolehkan

        // #3 Membaca elemen berdasarkan indeks
        System.out.println("Nama di indeks 0: " + namaList.get(0)); // Cetak: "Andi"

        // #4 Mengupdate elemen
        namaList.set(1, "Bayu"); // Ganti elemen indeks 1 jadi "Bayu"

        // #5 Menghapus elemen
        namaList.remove(2); // Hapus elemen di indeks 2

        // #6 Menampilkan semua elemen
        System.out.println("Daftar Nama: " + namaList); // Cetak: [Andi, Bayu]
    }
}
```

#### **Penjelasan Kode:**
1. **`ArrayList<String>`**: Membuat list yang menyimpan elemen tipe `String`.
2. **`add`**: Menambahkan elemen baru.
3. **`get`**: Mengakses elemen berdasarkan indeks.
4. **`set`**: Mengupdate elemen.
5. **`remove`**: Menghapus elemen.

---

### **Set**

#### **Pengertian**:  
`Set` menyimpan elemen yang **unik** tanpa duplikasi dan tidak mempertahankan urutan elemen.  

#### **Implementasi: HashSet**
- `HashSet` adalah implementasi `Set` yang menggunakan hashing untuk menyimpan elemen.  

```java
import java.util.HashSet;

public class Main {
    public static void main(String[] args) {
        // #1 Membuat HashSet untuk nama kota
        HashSet<String> kotaSet = new HashSet<>();

        // #2 Menambahkan elemen
        kotaSet.add("Jakarta");  // Tambah "Jakarta"
        kotaSet.add("Bandung");  // Tambah "Bandung"
        kotaSet.add("Jakarta");  // Duplikasi diabaikan

        // #3 Menampilkan elemen
        System.out.println("Daftar Kota: " + kotaSet); // Cetak: [Jakarta, Bandung]

        // #4 Menghapus elemen
        kotaSet.remove("Jakarta"); // Hapus "Jakarta"

        // #5 Mengecek keberadaan elemen
        System.out.println("Apakah Bandung ada? " + kotaSet.contains("Bandung")); // Cetak: true
    }
}
```

#### **Penjelasan Kode:**
1. **`HashSet<String>`**: Menyimpan elemen string unik.
2. **`add`**: Menambahkan elemen baru (tidak menyimpan duplikat).
3. **`remove`**: Menghapus elemen.
4. **`contains`**: Mengecek apakah elemen ada di `Set`.

---

### **Queue**

#### **Pengertian**:  
`Queue` adalah struktur data dengan konsep FIFO (*First In, First Out*), di mana elemen pertama yang masuk akan menjadi elemen pertama yang keluar.

#### **Implementasi: PriorityQueue**
- `PriorityQueue` menyimpan elemen dengan prioritas tertentu.  

```java
import java.util.PriorityQueue;

public class Main {
    public static void main(String[] args) {
        // #1 Membuat PriorityQueue
        PriorityQueue<Integer> angkaQueue = new PriorityQueue<>();

        // #2 Menambahkan elemen
        angkaQueue.add(10); // Tambah 10
        angkaQueue.add(5);  // Tambah 5
        angkaQueue.add(8);  // Tambah 8

        // #3 Menampilkan elemen teratas
        System.out.println("Elemen pertama: " + angkaQueue.peek()); // Cetak: 5

        // #4 Menghapus elemen teratas
        angkaQueue.poll(); // Menghapus elemen 5

        // #5 Menampilkan elemen
        System.out.println("Isi Queue: " + angkaQueue); // Cetak: [8, 10]
    }
}
```
### **Penjelasan Kode: Queue (PriorityQueue)**

1. Membuat objek `angkaQueue` dari class `PriorityQueue`. Objek ini akan menyimpan elemen bertipe `Integer`.

2. **`peek()`**: Mengambil elemen teratas (elemen dengan prioritas tertinggi), yaitu `5`, tanpa menghapusnya dari queue.

3. **`poll()`**: Menghapus elemen teratas (prioritas tertinggi) dari queue. Setelah proses ini, queue akan berisi `[8, 10]`.


---

### **Map**

#### **Pengertian**:  
`Map` menyimpan data dalam pasangan *key-value*. Setiap `key` harus unik, tetapi `value` dapat duplikat.  

#### **Implementasi: HashMap**
```java
import java.util.HashMap;

public class Main {
    public static void main(String[] args) {
        // #1 Membuat HashMap
        HashMap<Integer, String> mahasiswaMap = new HashMap<>();

        // #2 Menambahkan pasangan key-value
        mahasiswaMap.put(1, "Andi");   // Key: 1, Value: "Andi"
        mahasiswaMap.put(2, "Budi");   // Key: 2, Value: "Budi"

        // #3 Membaca value berdasarkan key
        System.out.println("Nama Mahasiswa (Key=2): " + mahasiswaMap.get(2)); // Cetak: Budi

        // #4 Menghapus pasangan key-value
        mahasiswaMap.remove(1); // Hapus pasangan dengan key 1

        // #5 Menampilkan semua pasangan key-value
        System.out.println("Data Mahasiswa: " + mahasiswaMap); // Cetak: {2=Budi}
    }
}
```
---

### **Penjelasan Kode: Map (HashMap)**

1. Membuat objek `mahasiswaMap` dari class `HashMap`. Objek ini akan menyimpan key bertipe `Integer` dan value bertipe `String`.

2. **`put(key, value)`**: Menambahkan pasangan key-value ke dalam map. Contohnya:
   - Key `1` memiliki value `"Andi"`.
   - Key `2` memiliki value `"Budi"`.

3. **`get(key)`**: Mengambil value berdasarkan key. Jika key `2` ada, maka akan mengembalikan `"Budi"`.

4. **`remove(key)`**: Menghapus pasangan key-value yang memiliki key `1`. Setelah ini, pasangan `{1="Andi"}` dihapus dari map.
---
