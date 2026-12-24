# Chapter 02: Testing Throughout the Software Development Lifecycle

<p class="section-note">Basic draft · Based on ISTQB® Certified Tester Foundation Level Syllabus v4.0.1</p>

Chapter ini membahas bagaimana testing berjalan di dalam proses pengembangan software. Testing tidak hanya dilakukan di akhir, tetapi mengikuti setiap tahap SDLC sesuai model yang dipakai tim.

## 2.1 Learning Objectives for Testing Throughout the Software

Setelah mempelajari bagian ini, Anda diharapkan mampu:

- Menjelaskan hubungan antara software development dan software testing.
- Membandingkan model SDLC dan posisi testing di dalamnya.
- Menjelaskan level, tipe, dan tujuan testing.
- Menjelaskan peran maintenance testing dan impact analysis.

### 2.1.1 Software Development and Software Testing

Software development menghasilkan produk, sedangkan software testing memeriksa produk tersebut. Keduanya harus berjalan beriringan.

- Testing yang dimulai lebih awal membantu menemukan defect ketika biaya perbaikannya masih rendah.
- Setiap aktivitas development (requirement, desain, coding) memiliki aktivitas testing yang sesuai.
- Basis test (requirement, user story, desain, kode) harus tersedia agar test dapat dirancang.

!!! note "Ingat"
    Semakin lambat defect ditemukan, semakin mahal biaya perbaikannya.

### 2.1.2 Software Development Lifecycle Models in Context

Model SDLC menentukan kapan dan bagaimana testing dilakukan. Beberapa model yang umum:

| Model | Karakteristik | Peran testing |
|---|---|---|
| **Sequential** (Waterfall) | Tahap berurutan, satu tahap selesai sebelum tahap berikutnya | Testing dilakukan setelah tahap development selesai |
| **V-Model** | Setiap tahap development punya pasangan tahap testing | Test level dirancang sejak tahap analisis |
| **Iterative / Incremental** | Software dibangun bertahap dalam siklus berulang | Testing dilakukan di setiap iterasi |
| **Agile** (Scrum, Kanban) | Siklus pendek, kolaborasi erat, perubahan requirement diterima | Testing berjalan bersama development, sering otomatis |
| **DevOps / CI/CD** | Build, test, dan deploy berjalan otomatis dan sering | Automated testing menjadi gerbang kualitas di pipeline |

!!! example "Contoh di tim Anda"
    Pada tim Sales Tools yang menggunakan Jenkins, regression test otomatis berjalan di pipeline setiap kali ada perubahan. Ini adalah contoh testing yang terintegrasi dengan model iteratif dan CI/CD.

## 2.2 Test Levels

Test level adalah kelompok aktivitas testing yang difokuskan pada tingkat tertentu dari sistem. Setiap level memiliki tujuan, basis test, dan pihak yang bertanggung jawab yang berbeda.

| Test level | Fokus | Basis test umum | Dilakukan oleh |
|---|---|---|---|
| Component (unit) | Unit kode terkecil | Desain dan kode | Developer, sering dibantu tester |
| Integration | Interaksi antar komponen | Desain arsitektur, interface | Developer dan tester |
| System | Sistem secara utuh | Requirement, spesifikasi sistem | Tester (independen) |
| Acceptance | Kesiapan rilis dari sisi bisnis | Kebutuhan pengguna, kontrak | Pengguna, business, dan tim QA |

### 2.2.1 Component / Unit Testing

Menguji bagian terkecil yang dapat diuji secara terpisah, misalnya satu fungsi, method, atau class.

- Dilakukan dekat dengan kode, biasanya oleh developer.
- Sering menggunakan **mock** atau **stub** untuk menggantikan dependensi.
- Cepat dijalankan dan mudah diotomasi.

### 2.2.2 Integration Testing

Menguji interaksi antar komponen atau sistem, misalnya API yang memanggil database, atau dua service yang saling bertukar data.

- Fokus pada interface dan alur data antar bagian.
- Defect yang sering ditemukan: format data tidak cocok, urutan panggilan salah, atau timeout.

### 2.2.3 System Testing

Menguji sistem secara utuh terhadap requirement, termasuk behavior end-to-end.

- Dilakukan di environment yang mendekati production.
- Mencakup functional dan non-functional testing.

### 2.2.4 Acceptance Testing

Memastikan sistem siap digunakan oleh pengguna dan memenuhi kebutuhan bisnis.

- Contoh: **User Acceptance Testing (UAT)**, operational acceptance, dan contract acceptance.
- Keputusan rilis sering bergantung pada hasil acceptance testing.

## 2.3 Test Types

Test type adalah kelompok test yang berfokus pada tujuan tertentu, bukan pada level tertentu.

### 2.3.1 Functional Testing

Menguji **apa yang dilakukan** sistem, yaitu fungsi dan kebutuhan bisnis.

- Contoh: login berhasil dengan kredensial benar, transaksi tersimpan setelah konfirmasi.
- Teknik umum: equivalence partitioning, boundary value analysis, decision table.

### 2.3.2 Non-functional Testing

Menguji **seberapa baik** sistem melakukan fungsinya.

- **Performance**: waktu respons dan throughput.
- **Load dan stress**: perilaku di beban normal dan ekstrem.
- **Security**: perlindungan data dan akses.
- **Usability**: kemudahan penggunaan.
- **Reliability**: kemampuan bertahan dalam kondisi tertentu.

!!! tip "Contoh"
    Tim Anda menjalankan load test dengan JMeter sebelum rilis. Itu termasuk non-functional testing.

### 2.3.3 White-box Testing

Menguji struktur internal kode, misalnya jalur eksekusi, percabangan, dan coverage.

- Teknik umum: statement coverage, branch coverage, decision coverage.
- Biasanya dilakukan di component testing.

### 2.3.4 Change-related Testing

Menguji perubahan pada sistem yang sudah ada. Dibagi menjadi dua:

- **Confirmation testing (retest)**: memastikan defect yang sudah diperbaiki benar-benar hilang.
- **Regression testing**: memastikan perubahan tidak merusak fungsi lain yang sudah berjalan.

### 2.3.5 Test Types and Test Levels

Test type dan test level saling melengkapi, bukan saling menggantikan. Contohnya:

- Functional testing bisa dilakukan di level **component**, **integration**, **system**, maupun **acceptance**.
- White-box testing umumnya lebih banyak di level **component**.
- Non-functional testing sering dilakukan di level **system**.

## 2.4 Maintenance Testing

Maintenance testing dilakukan pada sistem yang sudah rilis, untuk memastikan perubahan atau perbaikan tidak menimbulkan masalah baru.

### 2.4.1 Triggers and Maintenance

Maintenance testing dipicu oleh:

- **Perubahan terencana**: fitur baru, peningkatan (enhancement), atau perubahan regulasi.
- **Perubahan reaktif**: perbaikan bug, hotfix, atau patch keamanan.
- **Perubahan lingkungan**: upgrade OS, database, atau library.
- **Retirement**: penghentian sistem atau migrasi data.

### 2.4.2 Impact Analysis and Maintenance

**Impact analysis** adalah proses menentukan bagian sistem mana yang terpengaruh oleh suatu perubahan, sehingga test yang tepat dapat dipilih.

Langkah dasarnya:

1. Identifikasi perubahan yang dilakukan.
2. Telusuri fitur, modul, dan integrasi yang terkait.
3. Tentukan test yang perlu dijalankan ulang (regression) dan test baru (confirmation).
4. Prioritaskan berdasarkan risiko dan dampak ke pengguna.

!!! warning "Perhatian"
    Impact analysis yang buruk dapat membuat regression test terlalu sedikit (ada yang terlewat) atau terlalu banyak (membuang waktu). Keduanya harus dihindari.

!!! success "Ringkasan"
    Testing mengikuti seluruh SDLC. Model development menentukan waktu dan cara testing. Test level dan test type membantu memilih fokus test. Maintenance testing dan impact analysis menjaga kualitas setelah software rilis.