# Profiling Reflection

### Jmeter
#### /all-student
![Endpoint All Student](src/assets/all-student.png)
![JMeter Baseline All Student](src/assets/test-1-result.png)

#### /all-student-name
![JMeter Baseline All Student Name](src/assets/test-2-result.png)

#### /highest-gpa
![JMeter Baseline Highest GPA](src/assets/test-3-result.png)

### Profiling

#### /all-student
![Profiling Baseline 1](src/assets/profiling-1.png)

#### /all-student-name
![Profiling Baseline 2](src/assets/profiling-2.png)

#### /highest-gpa
![Profiling Baseline 3](src/assets/profiling-3.png)


### Jmeter Setelah Refactor
#### /all-student
![JMeter Baseline All Student](src/assets/test-1-result-optimized.png)

#### /all-student-name
![JMeter Baseline All Student Name](src/assets/test-2-result-optimized..png)

#### /highest-gpa
![JMeter Baseline Highest GPA](src/assets/test-3-result-optimized..png)
### Profiling Setelah Refactor

#### /all-student
![Profiling Refactor 1](src/assets/profiling-refactor-1.png)

#### /all-student-name
![Profiling Refactor 2](src/assets/profiling-refactor-2.png)

#### /highest-gpa
![Profiling Refactor 3](src/assets/profiling-refactor-3.png)


## Reflection

### 1) Apa perbedaan pendekatan performance testing dengan JMeter dan profiling dengan IntelliJ Profiler dalam konteks optimasi performa aplikasi?
JMeter berfokus pada performa dari sudut pandang user seperti response time, throughput, error rate dengan simulasi beban. IntelliJ Profiler berfokus pada performa dari sudut pandang kode seperti CPU time per method, call tree, dan flame graph.

### 2) Bagaimana proses profiling membantu mengidentifikasi dan memahami titik lemah aplikasi?
Profiling memperlihatkan method dengan resource usage tertinggi. Dari sana, bisa ditelusuri dari mana bottleneck berasal seperti query database berulang, proses looping berlebih, atau operasi string yang tidak efisien. Dengan data ini, optimasi menjadi terarah dan tidak blind.

### 3) Apakah IntelliJ Profiler efektif untuk membantu analisis dan identifikasi bottleneck kode?
Ya, sangat membantu. Mulai dari flame graph, method list, dan metrik CPU time mempermudah menemukan method prioritas optimasi. Tool ini juga mempermudah validasi setelah refactor karena perubahan performa bisa dibandingkan langsung antar sesi profiling.

### 4) Apa tantangan utama saat melakukan performance testing dan profiling, dan bagaimana mengatasinya?
Tantangan utama:
- Hasil bisa beda karena run pertama bisa beda dengan run run setelahnya.
- Sulit membedakan bottleneck aplikasi dengan bottleneck environment.

Cara mengatasi:
- Melakukan warm-up dengan menjalankan pengukuran lebih dari sekali.
- Menjaga skenario konsisten seperti dari datasetnya.
- Membandingkan before dan after pada kondisi yang sama.
- Menggunakan data dari JMeter dan Profiler secara bersama agar kesimpulan jelas.

### 5) Apa manfaat utama dari IntelliJ Profiler untuk profiling kode aplikasi?
Digunakan untuk menentukan prioritas optimasi berdasarkan data, bukan asumsi. Dengan mengetahui kontribusi waktu eksekusi tiap method, kita dapat memahami alur pemanggilan method yang mahal dan memvalidasi hasil refactor.

### 6) Bagaimana menangani hasil profiling IntelliJ Profiler yang tidak sepenuhnya konsisten dengan hasil performance testing JMeter?

Jika tidak konsisten, sebaiknya dilakukan cek ulang skenario apakah sudah konsisten, ulangi pengukuran, lalu gunakan rata-rata dari beberapa run. Keputusan optimasi diambil jika hasil konsisten muncul di keduanya.

### 7) Strategi apa yang diimplementasikan setelah analisis hasil testing/profiling? Bagaimana memastikan perubahan tidak merusak fungsionalitas?
Strategi optimasi yang digunakan yaitu:
- Mengurangi jumlah query database dengan mengganti N+1.
- Pindahkan operasi filter langsung ke database.
- Menghindari operasi string yang tidak efisien.
- Menambahkan read-only pada operasi read.

hal yang dilakukan untuk memastikan tidak ada kerusakan:
- Menjaga endpoint tetap sama dengan URL dan output tetap sesuai.
- Menjalankan pengujian endpoint yang sama sebelum dan sesudah refactor.
- Membandingkan hasil response dan memastikan tidak ada perubahan behavior yang tidak diinginkan.