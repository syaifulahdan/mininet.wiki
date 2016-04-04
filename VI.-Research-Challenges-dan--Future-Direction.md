 Ada banyak tantangan SDN kedepannya yang akan menjadi bahan penilitan yang akan datang, seperti : (1) controller and switch design, (2) scalability and performance in SDNs, (3) controller-service interfacing, (4) virtualization and cloud service applications, (5) information centric networking, and (6) enabling heterogeneous network-ing with SDN.

**A. Controller dan Switch design **
Yang telah dijelaskan pada bab Forwading Device, dimana pada forwading rules nya terdapat DIFANE dan Devoflow. Pada DIFANE [35] aliran data yang masuk secara proactive ditekan ke switch dalam upaya untuk mengurangi jumlah permintaan ke controller. Devoflow [34] betujuan untuk menghandle aliran ‘short-lived’ pada switch dan ‘long-lived’ pada controller untuk mengurangi flow setup delay dan controller overhead.


FLARE [98] merupakan new network node model yang focus pada ‘deeply programmable network’ yang mnyediakan programibility pada data plane, control plane, dan hubungan antar keduanya. FLARE membahas aspek penting, seperti hierarchical central, data model, scalability dan ketahanan. 
Ada banyak pembahasan mengenai performance dan scalabilitas pada control device yang mengatur kecepatan aliran data per detiknya. Yang banyak dipelajari baru-baru ini adalah Beacon Controller. Mengenai kehandalan dan ketahanan control plane yang terdistribusi secara physically ada Onix[44] , Kando[47] dan Hyperflow[45].

Baru-baru ini, banyak studi membahas tentang distributed controller yang bersifat dinamis yang bertujuan untuk mengurangi dan meningkatkan pool controller berdasarkan estimasi dari beban controller, dimana mereka mengusulkan mekanisme untuk handover switch secara dinamis dari controller satu ke yang lainnya berdasarkan kebutuhan.

**B. Software-defined Internetworking **
Internet sudah sangat berkembang hingga mnyebabkan ‘flag day’ pada system addressing-nya. Walaupun IPv6 telah lama berkembang, namun IPv4 lebih menjadi internet trafik majority. Banyak pengerjaan saat ini SDN meneliti dan mengusulkan satu administrative domain secara logically terpusat dengan control model walaupun administration nya tidak terpusat ,seperti AS-autonomuous systems (secara logically terpusat dan possibly physically terdistribusi).

Baru-baru ini muncul ide Software-Defined Internet. Dimana ide tersebut diadopsi dari MPLS, pembeda antara jaringan edge dan core untuk memisahkan antara kompenen inter-domain dan intra-domain.

**C. Controller-Service Interaction **
Jika pengaturan hubungan antara controller dan switch (“southbound”) dilakukan OpenFlow dan ForCES, maka tidak ada standar untuk interaksi antara controller dan network service atau application (“northbound”). Ada banyak controller yang application interface-nya saling terpisah. Sedangkan network configuration language diatur oleh beberapa proposals , seperti Procera, Frenic, FML, Nettle.

Northbound API seharusnya mengikut sertakan application untuk menerapkan kebijakan berbeda pada flow yang sama (seperti forwading by destination dan monitoring by source IP).

**D. Virtualization dan Cloud Service **
Terdapat banyak SDN controller yang dapat digunakan pada network backend yang support virtualization pada cloud operating system, seperti Floodlight for OpenStack and NOX for Mirage. LIME[119] merupakan SDN-based solusi untuk live migration Virtual Machines. Netgraph menyediakan API bagi costumer untuk access vitua network fuctionnya, seperti real-time monitoring dan diagnostics.

Pada cloud computing menyediakan IaaS (Infrastructure as a Services), memberikan management framework untuk resources pada cloud data centre dan addresses multiplemanagement issue.

**E. Information-Centric Networking **
Informasi-Centric Networking (ICN) adalah paradigma baru yang diusulkan untuk arsitektur masa depan Internet, yang bertujuan untuk meningkatkan efisiensi pengiriman konten dan ketersediaan konten Informasi-Centric Networking (ICN) adalah paradigma baru yang diusulkan untuk arsitektur masa depan internet, yang bertujuan untuk meningkatkan efisiensi pengiriman konten dan ketersediaan konten.

Konsep baru ini telah dipopulerkan baru-baru ini oleh sejumlah proposal arsitektur, seperti Content-Centric Networking (CCN), juga dikenal sebagai Named Data Networking (NDN) proyek [122]. Motivasi mereka adalah bahwa internet saat ini adalah informasi-driven, namun jaringan technology masih terfokus pada gagasan berbasis lokasi pengalamatan dan host-to-host communication. Dengan mengusulkan arsitektur named data daripada named host, distribusi konten diimplementasikan langsung ke network fabric daripada mengandalkan mekanisme pemetaan, ketersediaan, dan keamanan yang rumit saat ini digunakan untuk memetakan konten ke satu lokasi.
Pemisahan antara processing dan forwading-di ICN sejajar dengan decoupling dari data plane dan control plane di SDN. Pertanyaannya kemudian menjadi bagaimana menggabungkan ICN dengan SDN menuju “Software-Defined Informasi-Centric Networks”. Sejumlah proyek [123], [124], [125], [126], [127], [128] telah mengusulkan menggunakan konsep SDN untuk melaksanakan ICNS.

**F. Heterogeneous Network Support **
Future network kedepannya akan meningakat dan semakin beragam, interkoneksi user dan application over networking mulai dari kabel, infrastrukstur-based wireless e.g. mobile ad-hoc net-works, vehicular networks).

Tantangan utama yang dihadapi jaringan masa depan adalah pemanfaatan sumber daya yang efisien; ini terutama terjadi dalam jaringan nirkabel multi-hop ad-hoc sebagai kapasitas nirkabel yang tersedia secara inheren terbatas. Hal ini disebabkan sejumlah faktor termasuk penggunaan medium fisik bersama diperparah, gangguan saluran nirkabel, dan tidak adanya infrastruktur yang dikelola. Meskipun jaringan mengorganisir diri ini dapat digunakan untuk menambah atau “mengisi kesenjangan” dalam infrastruktur terbebani [130], kurangnya sumber daya yang berdedikasi dan konektivitas pergeseran membuat berbagi kapasitas yang sulit. Karakteristik heterogen dari jaringan yang mendasari (misalnya, media fisik, topologi, stabilitas) dan node (misalnya, ukuran buffer, keterbatasan listrik, mobilitas) juga menambahkan faktor penting ketika mempertimbangkan routing dan alokasi sumber daya.
SDN memiliki potensi untuk memfasilitasi penyebaran dan pengelolaan aplikasi jaringan dan layanan dengan efisiensi yang lebih besar. Namun, teknik SDN to-date, seperti Open-Flow, sebagian besar menargetkan jaringan berbasis infrastruktur. Mereka pro-mote mekanisme kontrol terpusat yang tidak cocok dengan tingkat desentralisasi, gangguan, dan keterlambatan hadir dalam lingkungan infrastruktur kurang.
Sementara pekerjaan sebelumnya telah memeriksa penggunaan SDN di lingkungan nirkabel, ruang lingkup telah terutama difokuskan pada penyebaran berbasis infrastruktur (akses poin misalnya, WiMAX, Wi-Fi). Sebuah contoh penting adalah proyek OpenRoads [83], yang membayangkan sebuah dunia di mana pengguna bebas bisa bergerak infrastruktur nirkabel be-tween sementara juga memberikan dukungan kepada penyedia jaringan. Penelitian lain seperti [128], [131], [132] telah meneliti OpenFlow dalam lingkungan wireless mesh.