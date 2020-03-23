# Overview
Di bawah ini merupakan global architecture dari sistem yang dibuat. Secara umum, terdapat 4 subsistem yang menyusun sistem besar ini.

1. Subsistem Crawl: melakukan scrapping atau crawling following list dari akun instagram.
2. Subsistem Queue: menggunakan message queuing protocol untuk menyimpan data masuk dan keluar, serta visualisasi menggunakan dashboard.
3. Subsistem Redis: menyimpan data user instagram yang telah melalui tahap crawl beserta daftar following-nya.
4. Subsistem Grap: menampilkan graph yang menunjukkan following-chain dari akun-akun instagram.

# Diagram Sistem
![](https://github.com/rahard/kuliah-pemrograman/blob/documentation/images/0_global_architecture.jpg)

