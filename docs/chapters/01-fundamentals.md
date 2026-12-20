# Chapter 01: Fundamentals of Testing

<p class="section-note">Based on ISTQB® Certified Tester Foundation Level Syllabus v4.0.1</p>

Chapter ini menjelaskan dasar-dasar software testing: apa itu testing, mengapa testing dibutuhkan, prinsip-prinsip yang menjadi pedoman, aktivitas dan peran dalam testing, serta keterampilan yang dibutuhkan tester.

## 1.1 What is Testing

Software testing adalah proses mengevaluasi software untuk menemukan defect dan memastikan bahwa perilakunya sesuai dengan requirement yang ditentukan.

Testing dapat dilakukan:

- **Secara manual** oleh tester, atau **dengan automation tools**.
- Mencakup **functional requirements** (apa yang dilakukan sistem) dan **non-functional requirements** (seberapa baik sistem melakukannya, misalnya performance, security, dan usability).
- Dilakukan sepanjang **SDLC**, bukan hanya di akhir.

!!! note "Testing bukan sekadar menjalankan test"
    Testing juga mencakup perencanaan, desain test, review requirement dan code, analisis hasil, dan pelaporan. Eksekusi test hanya salah satu bagiannya.

### Tujuan testing

- Menemukan defect sebelum software sampai ke pengguna.
- Mendapatkan informasi tentang kualitas software untuk pengambilan keputusan.
- Memverifikasi bahwa requirement terpenuhi.
- Memvalidasi bahwa software sesuai dengan kebutuhan pengguna.
- Mencegah defect muncul di masa depan dengan memberi masukan ke proses pengembangan.

## 1.2 Why is Testing Necessary

Testing diperlukan karena defect dapat menimbulkan kerugian nyata, seperti:

- Kerugian finansial, misalnya transaksi yang salah hitung.
- Kerugian reputasi dan kepercayaan pengguna.
- Risiko keselamatan, misalnya pada sistem medis atau otomotif.
- Pelanggaran hukum atau regulasi, misalnya kebocoran data pribadi.

!!! example "Contoh"
    Pada aplikasi perbankan, bug kecil pada perhitungan bunga dapat menyebabkan jutaan rupiah salah hitung setiap hari. Testing yang baik mencegah hal ini sebelum rilis.

### Hubungan testing dengan kualitas

Testing adalah salah satu cara menjaga kualitas, tetapi bukan satu-satunya. Kualitas juga dijaga melalui review requirement, desain yang baik, dan proses pengembangan yang rapi.

## 1.3 Seven Testing Principles

Tujuh prinsip berikut berlaku di hampir semua konteks testing:

1. **Testing shows the presence of defects, not their absence.** Testing dapat menunjukkan bahwa defect ada, tetapi tidak dapat membuktikan bahwa tidak ada defect sama sekali.
2. **Exhaustive testing is impossible.** Menguji semua kemungkinan input dan kombinasi hampir selalu tidak realistis, sehingga testing harus difokuskan pada risiko dan prioritas.
3. **Early testing saves time and money.** Defect yang ditemukan lebih awal (misalnya saat review requirement) jauh lebih murah untuk diperbaiki.
4. **Defects cluster together.** Sebagian kecil modul sering menyimpan sebagian besar defect.
5. **Beware of the pesticide paradox.** Test yang sama berulang kali lama-kelamaan tidak lagi menemukan defect baru. Test perlu ditinjau dan diperbarui.
6. **Testing is context dependent.** Pendekatan testing untuk aplikasi e-commerce berbeda dengan sistem medis atau game.
7. **Absence-of-errors is a fallacy.** Software yang bebas bug belum tentu berguna jika tidak memenuhi kebutuhan pengguna.

!!! tip "Cara mengingat"
    Prinsip 1 sampai 3 menjelaskan **batas dan waktu** testing. Prinsip 4 dan 5 menjelaskan **pola** defect dan test. Prinsip 6 dan 7 menjelaskan **tujuan** testing.

## 1.4 New Activities, Testware & Test Roles

### Test activities

Aktivitas testing biasanya mencakup:

- **Test planning**: menentukan tujuan, scope, pendekatan, dan jadwal.
- **Test monitoring and control**: memantau progres dan mengambil tindakan jika ada deviasi.
- **Test analysis**: menentukan apa yang akan diuji berdasarkan requirement.
- **Test design**: membuat test case, test data, dan kondisi test.
- **Test implementation**: menyiapkan test environment dan test script.
- **Test execution**: menjalankan test dan mencatat hasilnya.
- **Test completion**: merangkum hasil, menutup aktivitas, dan mengarsipkan testware.

### Testware

Testware adalah semua artefak yang dihasilkan selama testing, misalnya:

- Test plan
- Test case dan test script
- Test data
- Test environment setup
- Defect report
- Test summary report

### Test roles

- **Test manager**: bertanggung jawab atas perencanaan, koordinasi, dan pelaporan testing.
- **Tester**: merancang, menyiapkan, dan mengeksekusi test, lalu melaporkan hasilnya.

Pada tim kecil, satu orang bisa memegang kedua peran.

## 1.5 Essential Skills & Good Practices in Testing

### Skills

- **Critical thinking**: mempertanyakan asumsi dan mencari kasus yang belum terpikirkan.
- **Attention to detail**: menangkap perbedaan kecil antara hasil dan ekspektasi.
- **Communication**: menjelaskan defect dengan jelas kepada developer, product owner, dan manajemen.
- **Domain knowledge**: memahami bisnis dan kebutuhan pengguna.
- **Technical skills**: memahami sistem, database, API, dan tools automation.
- **Curiosity**: keinginan untuk memahami bagaimana sistem bekerja dan bagaimana sistem bisa gagal.

### Good practices

- **Libatkan tester sejak awal**, misalnya saat review requirement.
- **Bangun kolaborasi** dengan developer dan business analyst, bukan hubungan saling menyalahkan.
- **Tulis defect report yang jelas**: langkah reproduksi, hasil aktual, hasil yang diharapkan, dan bukti (screenshot atau log).
- **Prioritaskan berdasarkan risiko**: fokus pada area yang paling berdampak jika gagal.
- **Perbarui test secara berkala** agar tetap efektif terhadap pesticide paradox.
- **Dokumentasikan secukupnya**: cukup untuk dipahami dan diulang, tidak berlebihan.

!!! success "Ringkasan"
    Testing adalah proses berkelanjutan untuk menemukan defect dan memberi informasi kualitas. Prinsip, aktivitas, dan skill di atas membantu tester bekerja secara efektif dalam konteks apa pun.
