 SDN telah diusulkan untuk memfasilitasi innovasi dan evolusi jaringan dengan menyediakan service dan protokol baru yang dapat berkembang dengan cepat. Pada bagian ini akan lebih dijelaskan tentang perangkat dan hal-hal yang berhubungan dengan pengembangan SDN berdasarkan service dan protokolnya.

A. Emulator dan Simulation Tools 
Mininet adalah tahap awal penyederhanaan dalam proses pengembangan yang menampilkan jaringan OpenFlow dalam sebuah perangkat. Service, aplikasi dan protokol pertama-tama dkembangkan dan diuji sebelum dipindahkan ke dalam sebuah hardware. Dengan mininet yang mendukung OpenFlow v1.0, memungkinkan pengguna untuk melakukan perubahan yang mendukung penggantian software dengan tampilan terbaru.


B. Ketersediaan Platforms Software Switch 
Saat ini ada beberapa SDN Software Switches yang dapat digunakan, sebagai contoh, untuk menjalankan SDN testbed atau ketika pengembangan layanan pada SDN. Tabel 1 menampilkan daftar penjelasan singkat tentang implementasi software switch termasuk implementasi bahasa dan OpenFlow versi standar.


C. Asal SDN Switches 
Saat ini, salah satu teknologi SDN yang diimplementasikan dalam komoditas jaringan perangkat keras adalah OpenFlow standard. Pada bagian ini, akan lebih dijelaskan tentang daftar SDN switches yang saat ini tersedia di pasaran beserta penjelasannya, termasuk versi OpenFlow yang telah diimplementasikan. 
Salah satu bukti nyata perkembangan SDN dalam dunia industri adalah tersedianya komoditas jaringan hardware yang menyediakan OpenFlow. Tabel 2 adalah daftar Commercial Switches yang saat ini tersedia beserta pabrik dan versi OpenFlow yang dipakai.


D. Ketersediaan Controller Platforms 
Implementasi dari controller, ditampilkan pada tabel 3, yang menunjukan hingga saat ini semua controller mendukung OpenFlow v1.0.


Pada tabel 3 juga disajikan 2 implementasi controller yang mempunyai tujuan khusus, yaitu Flowvisor [48] dan RouteFlow [66]. Keduanya berfungsi sebagai proxy transparan antara OpenFlow Switches dan Multiple OpenFlow Controller yang dapat membuat pembagian jaringan dan mewakilkan control tiap bagian ke controller lainnya, dan juga mendukung pemisahan antar bagian. Di sisi lain, RouteFlow adalah sebuah proyek open source yang memberikan layanan virtualisasi IP routing pada hardware yang mendukung OpenFlow. 

![](https://github.com/syaifulahdan/mininet/blob/master/image/tab3.JPG)

 Terdiri dari OpenFlow Controller Application, sebuah server yang independent dan juga jaringan virtual untuk menambah sambungan infrastrukur dan menjalankan IP Routing Engines. Routing engines menghasilkan Forwarding Information Base (FIB) kedalam IP tabel Linux sesuai dengan routing protokol yang telah diatur (ex: OSPF,BGP). Extension RouteFlow ditampilkan pada [67], yang mendiskusikan tentang Routing Control Platform (RCP) di dalam SDN/OpenFlow. Mereka mengusulkan sebuah model jaringan terpusat (controller) dengan implementasi layanan routing dari autonomous-system-wide abstract BGP.

E. Verifikasi Kode dan Debugging 
Verifikasi dan debugging tools adalah hal penting dalam pengembang software dan begitu pula dengan SDN. Kesuksesan dari sebuah aplikasi jaringan yang bersifat portable tergantung dari hasil verifikasinya.


NICE [68] adalah sebuah alat pegujian otomatis yang digunakan untuk membantu menemukan bug pada OpenFlow dengan metode model checking dan symbolic execution. 
Anteater [69] menggunakan cara lain untuk mendeteksi jaringan invariant yang ada pada data plane. Keuntungan utama dari cara ini adalah protokol agnostic, yang menangkap error dari hasil switch firmware yang rusak atau dari ketidakstabilan komunikasi dengan Control Plane. VeriFlow [70] mempunyai tujuan yang sama, tapi lebih kepada verifikasi secara real-time antara controller dan forwarding element. Cara ini lebih berpotensial untuk menghentikan serangan sebelum mencapai jaringan.

Tujuan lain dari debugging tools adalah menambahkan informasi dari Control Plane Traffic. OFRewind [71] mengijinkan segala kejadian yang terjadi pada jaringan (control dan data) untuk disimpan pada pecahan yang berbeda dan kemudian diolah kembali dengan menambahkan skenario tertentu, untuk dikelola dan diperbaiki apabila terdapat keganjilan. Ndb [72] mengimplementasikan breakpoints dan packet-backtraces untuk SDN. Sama seperti software debugger gdb, pengguna dapat menentukan atau menemukan kejadian/event yang menyebabkan error dengan mem”pause” pada breakpoint/checkpoint tertentu, atau melakukan paket backtrace, untuk menampilkan urutan pengiriman tiap paket. STS [73] adalah salah satu simulator troubleshooting pada SDN, menggunakan bahasa Phyton dan tergantung pada POX. Mensimulasikan perangkat pada jaringan untuk dilakukan pengujian pada suatu kasus dan kemudian diidentifikasi masukan yang menyebabkan error tersebut.
