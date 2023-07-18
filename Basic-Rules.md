Ketentuan Backend:
- Implementasi menggunakan inject model, tidak disarankan menggunakan repositoryPattren
- Variable, function, url, class dll menggunakan bahasa inggris
- Response message menggunakan bahasa indonesia yang mudah dibaca
- Setiap response 200 menggunakan Resourse `php artisan make:resource [name]`
- Validasi menggunakan Form Request `php artisan make:request [name]`
- Wajib membuat test (ex: unit test / pest)
- Wajib menggunakan DB transaction
- Filesystem menggunakan public dengan dengan path sesuai model dan tanggal timestamp. contoh /users/13848425/, /products/8248285/