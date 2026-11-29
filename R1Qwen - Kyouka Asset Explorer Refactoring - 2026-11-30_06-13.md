# Kyouka Asset Explorer Refactoring

**Source:** Qwen  
**Date:** 11/30/2026, 6:13:07 AM  
**Link:** [https://chat.qwen.ai/c/7adb825b-0857-4861-afab-1f8f50282961](https://chat.qwen.ai/c/7adb825b-0857-4861-afab-1f8f50282961)  
**Method:** API  

## Prompt:
ini adalah program untuk meng ekxtrak asset.

https://github.com/ImaterialC/Kyouka-Asset-Explorer
D:\Kyouka-Asset-Explorer
Kyouka adalah upgrade dari PAE

https://github.com/ImaterialC/priconne-asset-extractor
D:\priconne-asset-extractor
Kyouka dapat mendownload asset game sama seperti PAE.

tapi PAE harus meng edit code terlebih dahulu untuk mendownload asset yang kita mau.
dan kadang kita sendiri tidak tahu glossary yang dipakai developer itu apa.

ada catatan penting, yaitu fungsi extract dan convert

saya ingin ada yang tanpa convert, ada yang convert.

integrasikan dengan db.
dan buat agar bisa memeriksa versi db dan update db terbaru
situs update (https://roboninon.win/db/download)

setelah anda memeriksa dan memahami Repo Kyouka, saya mau Kyouka menjadi bersih, karena sebetulnya ada beberapa program disini yang saling tumpang tindih dan redundan.

kalau anda ragu, saya mengizinkan untuk membuat ulang dan meng arsipkan Kyouka lama.

saya juga mau konsultasi, apakah lebih baik menggunakan tampilan window sehingga terlihat pohon tree foldernya?

fitur utama yang saya mau adalah bisa memilih dari daftar folder pada cdn.
kalau tidak salah dalam db dan yang sudah di extract sudah ada penjelasannya.

semua ui dan komentar dalam program harus berbahasa inggris!


goal dari program ini adalah sebagai alat bantu datamine game yang kemudian akan di terjemahkan.
oleh karena itu target utamanya adalah apapun berbasis text dan texture.
tapi meski begitu ada juga opsi untuk mendownload movie,

salah satu fitur yang paling diinginkan adalah delta update.
jadi setelah update, mendapat informasi item apa saja yang baru dan bisa di download tanpa harus mencari atau datamine semua folder yang baru satu per satu.

tolong sebelum membuat, buatkan skema draft nya dalam block md dalam bahasa inggris yang akan dikomunikasikan oleh agent dan akan dibandingkan oleh ai lain dalam proposal anda.

