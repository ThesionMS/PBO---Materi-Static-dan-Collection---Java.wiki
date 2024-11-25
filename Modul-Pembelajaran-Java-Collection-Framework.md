### **Modul Pembelajaran Java: Collection Framework**

### **Pengantar Collection di Java**
Dalam pemrograman Java, **Collection** adalah kerangka kerja yang menyediakan arsitektur untuk menyimpan dan memanipulasi sekumpulan objek. Collection memungkinkan penyimpanan objek dalam sebuah wadah (container) yang memungkinkan pengelolaan data dengan lebih fleksibel.

Java Collection mendukung **polimorfisme**, sehingga dapat menyimpan objek dari kelas apa pun yang diturunkan dari `Object`. Dengan menggunakan **Generics**, Collection dapat mengetahui tipe data yang disimpannya, yang menjadikan program lebih aman dan mengurangi kesalahan runtime.

### **Dasar-Dasar Java Collection**
Beberapa operasi dasar yang dapat dilakukan pada Collection antara lain:

- **add(item)** - Menambahkan item ke Collection.
- **remove(item)** - Menghapus item dari Collection.
- **addAll(collection)** - Menambahkan semua elemen dari Collection lain.
- **removeAll(collection)** - Menghapus semua elemen dari Collection lain.
- **retainAll(collection)** - Menyimpan elemen yang ada di Collection lain.
- **contains(item)** - Mengecek apakah item ada dalam Collection.

### **Membuat Collection di Java**
Contoh implementasi dasar dari Collection di Java menggunakan `ArrayList`:

```java
import java.util.ArrayList;
import java.util.List;

public class Main {
    public static void main(String[] args) {
        List<String> list = new ArrayList<>();
        list.add("Java");
        list.add("Python");
        list.add("C++");
        
        // Iterasi dengan loop for biasa
        for (int i = 0; i < list.size(); i++) {
            String item = list.get(i);
            System.out.println(item);
        }

        // Iterasi dengan for-each
        for (String item : list) {
            System.out.println(item);
        }

        // Iterasi menggunakan Iterator
        Iterator<String> iterator = list.iterator();
        while (iterator.hasNext()) {
            System.out.println(iterator.next());
        }

        // Iterasi menggunakan Lambda Expression
        list.forEach(item -> System.out.println(item));

        // Iterasi menggunakan method reference
        list.forEach(System.out::println);
    }
}
```

### **Generic Collection**
Dengan menggunakan **Generics**, kita dapat menentukan tipe data spesifik yang disimpan di Collection:

```java
import java.util.HashSet;
import java.util.List;
import java.util.ArrayList;

public class Main {
    public static void main(String[] args) {
        Collection<String> strSet = new HashSet<>(); // Menyimpan tipe String
        strSet.add("A");
        strSet.add("B");

        List<Integer> arr_i = new ArrayList<>(); // Menyimpan tipe Integer
        arr_i.add(1);
        arr_i.add(2);

        ArrayList<Employee> empList = new ArrayList<>(); // Menyimpan objek Employee
        empList.add(new Employee("John", 5000));
        empList.add(new Employee("Jane", 7000));
    }
}
```

### **Pengurutan Collection dengan Comparable dan Comparator**

#### **1. Comparable Interface**
Jika kita ingin mengurutkan objek berdasarkan satu properti, kita bisa menggunakan **Comparable**. Implementasikan metode `compareTo()` di dalam kelas objek yang ingin diurutkan:

```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

class Employee implements Comparable<Employee> {
    private String name;
    private int salary;

    public Employee(String name, int salary) {
        this.name = name;
        this.salary = salary;
    }

    public String getName() { return name; }
    public int getSalary() { return salary; }

    @Override
    public int compareTo(Employee other) {
        return Integer.compare(this.salary, other.salary); // Mengurutkan berdasarkan gaji
    }
}

public class Main {
    public static void main(String[] args) {
        List<Employee> employees = new ArrayList<>();
        employees.add(new Employee("Alice", 4000));
        employees.add(new Employee("Bob", 3500));

        Collections.sort(employees);

        for (Employee e : employees) {
            System.out.println(e.getName() + " - " + e.getSalary());
        }
    }
}
```

#### **2. Comparator Interface**
Jika kita perlu mengurutkan berdasarkan lebih dari satu properti, gunakan **Comparator**:

```java
import java.util.Comparator;
import java.util.List;
import java.util.ArrayList;
import java.util.Collections;

class Employee {
    private String name;
    private int salary;

    public Employee(String name, int salary) {
        this.name = name;
        this.salary = salary;
    }

    public String getName() { return name; }
    public int getSalary() { return salary; }
}

class SalaryComparator implements Comparator<Employee> {
    @Override
    public int compare(Employee e1, Employee e2) {
        return Integer.compare(e1.getSalary(), e2.getSalary());
    }
}

public class Main {
    public static void main(String[] args) {
        List<Employee> employees = new ArrayList<>();
        employees.add(new Employee("Alice", 4000));
        employees.add(new Employee("Bob", 5000));

        employees.sort(new SalaryComparator());

        for (Employee e : employees) {
            System.out.println(e.getName() + " - " + e.getSalary());
        }
    }
}
```

### **Filter Elemen dari Collection**
Memfilter elemen dapat dilakukan dengan **Lambda** dan **Stream API**. Misalnya, mencari `Employee` dengan gaji di atas 5000:

```java
import java.util.ArrayList;
import java.util.List;
import java.util.stream.Collectors;

public class Main {
    public static void main(String[] args) {
        List<Employee> employees = new ArrayList<>();
        employees.add(new Employee("John", 5000));
        employees.add(new Employee("Jane", 7000));

        List<Employee> highPaid = employees.stream()
                                           .filter(e -> e.getSalary() > 5000)
                                           .collect(Collectors.toList());

        highPaid.forEach(e -> System.out.println(e.getName()));
    }
}
```

Menggunakan `findFirst()` untuk menemukan satu elemen yang sesuai:

```java
Employee result = employees.stream()
                           .filter(e -> e.getName().equals("Jane"))
                           .findFirst()
                           .orElse(null);

System.out.println(result != null ? result.getName() : "Employee not found");
```

### **Kesimpulan**
Modul ini memberikan panduan dasar mengenai penggunaan **Java Collection** beserta teknik pengurutan dan pemfilteran data. Dengan memanfaatkan **Generics** dan **Lambda Expressions**, kode menjadi lebih efisien dan mudah dibaca. Collection di Java sangat berguna untuk menyimpan dan memanipulasi data dinamis serta memberikan fleksibilitas yang tinggi bagi pengembang dalam bekerja dengan data dalam skala besar.