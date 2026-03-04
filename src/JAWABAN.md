**LATIHAN 1**

**EKSPERIMEN 1: @Controller vs @RestController**
Buka /test/view  → Apa yang muncul?  muncul "Ini dari @Controller"
Buka /test/text  → Apa yang muncul?  muncul "Ini dari @Controller + @ResponseBody → text langsung"
Apa perbedaannya? →Perbedaannya adalah /test/view  menggunakan @Controller tanpa @responseBody, sehingga nilai yang dikembalikan dianggap sebagai nama file tamplate yang ada di folder templates. Sedangkan /test/text menampilkan teks  langsung di browser karena menggunakan @ResponseBody, sehingga tidak merenser tamplate.
Kesimpuolan:
@Controller tanpa @ResponseBody → retur nama template
@ResponseBody → return data langsung

**EKSPERIMEN 2**
Apakah berhasil? Tidak v c
HTTP Status code: 500
Error message: Internal Server Error
(Template not found / Error resolving template)
Kesimpulan:
Jika Controller return nama view yang tidak ada, Spring akan mengembalikan error 500 (Internal  Server Erorr) karena tamplate/view yang diminta tidak ditemukan sehingga gagal dirender oleh view.

**EKSPERIMEN 3**
1. /greet
   →Selamat Pagi, Mahasiswa!
2. /greet?name=Budi
   →Selamat Pagi, Budi!
3. /greet?name=Budi&waktu=Siang
   →Selamat Siang, Budi!
4. /greet/Ani
   →Halo, Ani!
5. /greet/Ani/detail
   →Halo, Ani!
6. /greet/Ani/detail?lang=EN
   →Hello, Ani!

**PERTANYAAN REFLEKSI**
1. Apa perbedaan antara @Controller dan @RestController? Dalam kasus apa kamu pakai masing-masing?
- @Controller: return nama template (HTML)
- @RestController: return data lansung (JSON/text)
2. Perhatikan bahwa template product/list.html dipakai oleh 3 endpoint berbeda (list all, filter by category, search). Apa keuntungannya membuat template yang reusable seperti ini?
- Tidak duplikat file
- Mudah maintenance
- Lebih rapi
3.Kenapa Controller inject ProductService (bukan langsung akses data di ArrayList)? Apa yang terjadi kalau Controller langsung manage data?
- Biar tugas terpisah
- Lebih rapi dan scalable
4. Apa perbedaan model.addAttribute("products", products) dengan return products langsung seperti di @RestController?
- addAtribute: kirim ke HTML
- return langsung: kirim ke JSON/data
5. Jika kamu buka http://localhost:8080/products/abc (ID bukan angka), apa yang terjadi? Kenapa?
- Error 400 karena "abc" tidak bisa diubah ke long
6. Apa keuntungan pakai @RequestMapping("/products") di level class dibanding menulis full path di setiap @GetMapping?
- Tidak perlu tulis /products berulang
- Lebih bersih
7. Dalam lab ini, kata "Model" muncul dalam beberapa konteks berbeda. Sebutkan minimal 2 arti yang berbeda dan jelaskan perbedaannya.
- Model parameter: kirim data ke view
- Model/product: class data


**LATIHAN 2**

**EKSPERIMEN 1**
Apakah error? YA
Error message: TemplateInputException / Could not resolve fragment    
Kesimpulan:
Jika nama fragment salah, Thymeleaf akan gagal menemukan fragment dan tidak bisa merender halaman.

**EKSPERIMEN 2**
CSS masih bekerja? Ya

Apakah halaman error? tidak     
Apakah CSS diterapkan? tidak
Kesimpulan:
th:href="@{}" lebih baik karena otomatis menyesuaikan context path aplikasi. Jika file CSS tidak ada, browser hanya tidak akan membuat css tersebut, tetapihalaman tetap dapat diakses.

**PERTANYAAN REFLEKSI**
1. Kalau kita pakai fragment, navbar dan footer cukup dibuat satu kali saja, misalnya di file fragments/navbar.
   html dan fragments/footer.html.Lalu di halaman lain tinggal dipanggil.
   Kenapa ini enak?
   - Tidak perlu copy–paste navbar di setiap halaman
   - Kalau mau ubah menu, cukup ubah di satu tempat
   - Kode jadi lebih rapi dan tidak berulang-ulang
   - Lebih mudah dirawat (maintenance)
2.  - Folder templates/ itu untuk file HTML yang diproses oleh Thymeleaf. Jadi biasanya dipakai untuk halaman yang ada datanya dari Controller.
- Sedangkan folder static/ itu untuk file biasa seperti CSS, JavaScript, dan gambar. File di dalam static/ bisa langsung dibaca oleh browser.
- CSS ada di static/ karena CSS itu cuma file tampilan biasa, tidak perlu diproses oleh Thymeleaf
3.  - th:replace itu artinya mengganti tag yang ada dengan isi fragment. Jadi tag lama hilang, diganti isi yang baru.
- th:insert itu artinya memasukkan isi fragment ke dalam tag yang sudah ada. Jadi tag lamanya tetap ada.
  Sederhananya:
  th:replace → diganti total
  th:insert → dimasukkan ke dalam
4. Karena @{} itu otomatis menyesuaikan dengan alamat aplikasi (context path).
   Kalau nanti alamat aplikasi berubah, URL tetap aman dan tidak error.
   Jadi lebih fleksibel dan lebih aman dibanding tulis langsung /products misalnya.
5. Kalau langsung pakai new, memang bisa jalan, tapi itu bukan cara yang benar di Spring.
   Kalau pakai Dependency Injection (DI), Spring yang akan mengatur dan membuat object-nya. Itu lebih rapi, lebih mudah diatur, dan lebih mudah untuk testing.
   Jadi lebih baik pakai DI daripada buat object sendiri di dalam Controller.
  


