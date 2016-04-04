Pada awalnya SDN dibangun untuk memfasilitasi inovasi dan program kontrol sederhana dari suatu data network. Seperti pada gambar 1, pemisahan antara forwarding hardware dari control logic memungkinkan suatu deployment yang lebih mudah antara protocol dan aplikasi, network visualization dan manajemen, konsolidasi dari berbagai middleboxes (seperti firewall, Network Address Translator, Intrusion Detection Systems, dll) ke dalam software control

![](https://github.com/syaifulahdan/mininet/blob/master/image/fig1.JPG)

A. SDN Arsitektur saat ini

 Terdapat 2 macam arsitektur SDN, diantaranya : ForCES (Forwarding Control Element Separation) dan OpenFlow. Baik ForCES dan OpenFlow merupakan prinsip dasar SDN yang mengatur pemisahan antara control plane dan data plane, dan keduanya menstandarisasi pertukaran informasi diantara control dan data plane.

ForCES: Pada ForCES ada 2 entitas logic yang mengimplementasikan protokol ForCES untuk berkomunikasi, yaitu Forwarding Element (FE) dan Control Element (CE). FE bertanggung jawab dalam memberikan penanganan per paket menggunakan hardware utama. Sedangkan CE bertanggung jawab untuk mengeksekusi fungsi kontrol dan signaling serta memanfaatkan protokol ForCES untuk memerintahkan FE dalam meng-handle paket. Protokol ini bekerja berdasarkan model master-slave, dimana FE berperan sebagai slave (yang diperintahkan) dan CE sebagai master (yang memerintahkan).
Blok terpenting dari suatu arsitektur ForCES adalah LFB (Logical Function Block) yaitu sebuah blok fungsional yang berada pada FE dan dikontrol oleh CE melalui protokol ForCES. LFB memungkinkan CE untuk mengontrol konfigurasi yang dibangun oleh FE dan bagaimana FE memproses paket-paket.

OpenFlow: Seperti ForCES, OpenFlow juga menstandarisasi pertukaran informasi antara control dan data plane. Di dalam arsitektur OpenFlow, Forwarding device atau yang lebih sering disebut OpenFlow Switch terdiri dari satu atau lebih flow table dan sebuah layer abstrak yang digunakan untuk berkomunikasi dengan sebuah controller melalui protokol OpenFlow. Flow table berisi flow entries, dimana masing-masing flow entries ini menentukan bagaimana paket-paket diubah menjadi suatu aliran (flow) yang akan diproses dan kemudian diteruskan. Flow entries terdiri dari :

• Match fields (matching rules), berfungsi untuk mencocokkan paket yang masuk dan biasanya berisi informasi header paket, ingress port (jalan masuk), dan metadata. 
• Counters, berfungsi untuk mengumpulkan data yang digunakan untuk aliran (flow) khusus seperti jumlah paket yang diterima, kapasitas dan durasi dari suatu aliran (flow). 
• Suatu set yang berisi instruksi atau tindakan, yang kemudian akan diterapkan pada sebuah match dan juga mengatur bagaimana cara mencocokkan paket-paket tersebut.

![](https://github.com/syaifulahdan/mininet/blob/master/image/fig2.JPG)