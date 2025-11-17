

# **Blueprint Arsitektur: Platform Helpdesk Ticketing 100% FOSS Berbasis Flutter Web**

Dokumen ini menyajikan *blueprint* arsitektur teknis terperinci untuk membangun sistem *helpdesk ticketing* internal setingkat perusahaan. Arsitektur ini dirancang untuk memenuhi dua mandat utama:

1. **Frontend Utama:** Portal pengguna dan konsol agen harus dibangun menggunakan **Flutter Web**.  
2. **Tumpukan Teknologi (Tech Stack):** Keseluruhan arsitektur, mulai dari *frontend* hingga *database* dan *workflow*, harus menggunakan komponen yang **100% Gratis (Free) dan Open-Source (FOSS)**, dengan kemampuan *self-hosted* penuh untuk kedaulatan data.

Daftar fitur yang disyaratkan (Omnichannel, Chatbot NLP, Manajemen Tiket, SSO/RBAC, Otomasi SLA, dan Analitika) setara dengan solusi SaaS komersial. Tidak ada satu pun proyek FOSS monolitik yang dapat memenuhi semua persyaratan canggih ini secara bersamaan. Oleh karena itu, *blueprint* ini mengusulkan **arsitektur *microservices* hibrida yang terdistribusi**.

Tantangan utama dari proyek ini bukanlah membangun fungsionalitas *helpdesk* (yang merupakan komoditas), melainkan pada **integrasi** strategis dari 7 hingga 8 platform FOSS *best-in-class* yang independen (Serverpod, Keycloak, Botpress, jBPM, Metabase, dll.) menjadi satu sistem yang kohesif. Laporan ini berfokus pada *API*, *alur data*, dan *protokol* di antara layanan-layanan *self-hosted* ini.

## **Diagram Arsitektur Sistem (High-Level)**

Diagram berikut mengilustrasikan arsitektur *microservices* FOSS yang diusulkan.

\[Pengguna Akhir/End-User\]  
|  
|-- (Web/Mobile) \--\> \--\>  
|  
|-- (WhatsApp) \----\> \[Evolution API Gateway\] \----\>  
|  
|-- (MS Teams) \----\> \---\>  
|  
     '-- (Intranet) \----\>

\[Agen/Admin Helpdesk\]  
|  
     '-- (Web) \---------\>  
|  
| (Real-time WebSocket)  
                                V

    
     \- Core Ticket API (REST/RPC)  
     \- Real-time Streams (WebSockets)  
     \- Orkestrasi Microservice  
|  
     \+-- (Auth) \----\> \<-- (Federasi) \--  
|  
     \+-- (Data) \----\>  
|  
     \+-- (Logs) \----\>  
|  
     \+-- (Workflow) \-\>  
|  
     \+-- (Reports) \--\>  
|  
     '-- (Bot Task) \<-  
|  
                         '-- (KB Search) \--\>

\[-----------------------------------------------------------------------------\]

## **Tinjauan Tumpukan Teknologi (Tech Stack) FOSS Pilihan**

Tabel berikut merangkum setiap komponen dalam arsitektur, lisensinya (kritis untuk validasi legal FOSS), dan justifikasi pemilihannya.

| Domain Fungsional | Teknologi FOSS Pilihan | Lisensi FOSS (Self-Hosted) | Justifikasi Pemilihan Strategis |
| :---- | :---- | :---- | :---- |
| **Frontend Portal & Konsol** | **Flutter Web** | BSD 3-Clause | Sesuai permintaan; basis kode tunggal untuk Web & Mobile. |
| **Backend Inti & BFF** | **Serverpod** | MIT | *Full-stack* Dart murni; *Type-safety end-to-end* (Dart-ke-Dart) 1; Auto-generasi klien/server; Mengeliminasi *boilerplate* API/JSON.2 |
| **Otentikasi & IAM** | **Keycloak** | Apache 2.0 | Standar industri FOSS untuk SSO, OAuth2/OIDC, dan RBAC 4; Dukungan bawaan untuk federasi AD/LDAP.5 |
| **Database Transaksional** | **PostgreSQL** | PostgreSQL License | *Database of record* untuk Serverpod 7; Performa, keandalan, dan fitur relasional yang matang untuk data tiket terstruktur. |
| **Database Log & Chat** | **MongoDB** | SSPL v1 | Performa tulis tinggi dan skema fleksibel 9; Ideal untuk menyimpan transkrip obrolan dan jejak audit bervolume tinggi.11 |
| **NLP & Chatbot** | **Botpress v12** | AGPL-3.0 | *Self-hosted* FOSS 12; Keseimbangan terbaik antara *visual builder* (untuk alur dialog) dan kustomisasi kode (untuk integrasi API).13 |
| **Gateway WhatsApp** | **Evolution API** | Apache 2.0 (mod) | Menyediakan *gateway* REST API FOSS yang stabil dan *self-hosted* untuk *library* Baileys (WhatsApp Web).15 |
| **Otomasi & Alur Kerja** | **jBPM** | Apache 2.0 | Mesin *workflow* BPMN 2.0 FOSS yang matang 17; Krusial untuk *approval* manusia (Fitur 6.3) yang melampaui *rule engine* sederhana.19 |
| **Basis Pengetahuan (KB)** | **BookStack** | MIT | Struktur "Book/Chapter/Page" yang intuitif 20; Memiliki REST API yang matang dengan *endpoint* pencarian.22 |
| **Analitika & BI** | **Metabase** | AGPL-3.0 | Platform BI FOSS *self-service* 25; Lebih unggul dari Grafana untuk kasus penggunaan analitik bisnis (non-ops).27 |

---

## **Komponen Inti: Serverpod dan Flutter Web**

Fokus bagian ini adalah pada aplikasi utama yang dilihat oleh pengguna dan agen, serta *Backend-for-Frontend* (BFF) yang menggerakkannya.

### **Frontend: Flutter Web untuk Portal Pengguna & Konsol Agen**

Sesuai permintaan, *frontend* akan dibangun menggunakan Flutter. Ini memungkinkan basis kode tunggal jika aplikasi *native mobile* (iOS/Android) diperlukan di masa depan.

Namun, performa Flutter Web secara historis memerlukan perhatian khusus. Untuk memastikan aplikasi yang responsif dan ringan, tim pengembang harus secara ketat mematuhi praktik terbaik performa 28:

* **Optimalkan Widget Tree:** Menjaga *widget tree* tetap ramping dan menggunakan const di mana pun memungkinkan untuk menghindari *rebuild* yang tidak perlu.29  
* **Lazy Loading:** Menerapkan *lazy loading* dan *pagination* tak terbatas (infinite scrolling) untuk semua daftar data bervolume tinggi, terutama daftar tiket di konsol agen.28  
* **Offload Tasks:** Meskipun lebih terbatas di Web, gunakan *Isolates* (atau *Web Workers*) untuk tugas-tugas komputasi berat apa pun agar UI *thread* tetap bebas.29

Untuk Fitur 1.2 (Widget chat di portal internal), ada dua skenario:

1. **Menyematkan Flutter ke Web Eksternal:** Jika portal intranet perusahaan adalah situs HTML/React/Angular, *widget chat* Flutter dapat dikompilasi secara terpisah dan disematkan menggunakan fitur *Element Embedding* Flutter.31 Ini memungkinkan *widget* Flutter untuk "hidup" di dalam \<div\> pada halaman web non-Flutter.  
2. **Menyematkan Web Eksternal ke Flutter:** Jika portal *helpdesk* Flutter adalah aplikasi utama, dan kita perlu menampilkan konten non-Flutter di dalamnya (misal: *dashboard* Metabase), kita akan menggunakan *widget* HtmlElementView.33

### **Backend: Serverpod sebagai "Sistem Saraf Pusat"**

Pemilihan *backend* adalah keputusan arsitektural paling kritis. Meskipun *backend* FOSS umum seperti FastAPI (Python) 34, Node.js 35, atau Go 36 adalah opsi yang valid, mereka semua menciptakan friksi pengembangan: tim harus secara manual mengelola API (REST/gRPC), serialisasi JSON, dan sinkronisasi *Data Transfer Objects* (DTO) di dua bahasa yang berbeda.

Untuk ekosistem yang berpusat pada Flutter, **Serverpod** adalah pilihan arsitektural yang superior.1

* **Justifikasi:** Serverpod adalah *server app* skalabel *open-source* yang ditulis dalam Dart untuk komunitas Flutter.3 Manfaat utamanya adalah **type-safety end-to-end**.1  
* **Alur Kerja:**  
  1. Pengembang mendefinisikan model data (misal: Ticket, User) *sekali* dalam file YAML.39  
  2. Serverpod *command-line tool* dijalankan.  
  3. Secara otomatis menghasilkan:  
     * Kode *server* Dart (ORM, *endpoints*).39  
     * Kode *klien* Dart (Flutter) untuk memanggil *endpoint* tersebut.2  
* Ini secara drastis mengurangi *boilerplate*, mengeliminasi seluruh kelas *bug* serialisasi JSON, dan memaksimalkan produktivitas tim Dart.1 Dalam arsitektur ini, Serverpod bertindak sebagai *Backend-for-Frontend* (BFF) utama, *System of Record* untuk tiket, dan *API Gateway* yang mengorkestrasi semua layanan FOSS lainnya (Keycloak, jBPM, Botpress).

### **Streaming Real-time: Konsol Agen via Serverpod Streams (Fitur 4.1)**

Fitur 4.1 ("Agent Console... Realtime view tiket baru") memerlukan data *push* dari server, bukan *polling* HTTP. Arsitektur ini akan mengadaptasi pola dari tutorial komunikasi *real-time* Serverpod.41

Serverpod menyederhanakan WebSockets yang kompleks menjadi konsep yang mudah digunakan yang disebut **Streaming Methods**.41

1. **Koneksi Klien:** Saat agen *login* ke Konsol Agen Flutter Web, alih-alih memanggil *endpoint* REST getTickets(), klien Flutter akan berlangganan (*subscribe*) ke *stream* Serverpod: var ticketStream \= client.ticket.subscribeToQueue(agentQueueId);.42  
2. **Logika Server:** Di *backend* Serverpod, *endpoint* subscribeToQueue akan menjadi metode *streaming* (async\*). Metode ini akan menggunakan *messaging system* bawaan Serverpod 3 untuk mendengarkan pesan di *channel* tertentu (misal: "queue\_network\_team").  
3. **Broadcast:** Ketika tiket baru dibuat (misal, dari Botpress yang memanggil *endpoint* createTicket), *endpoint* createTicket tersebut akan mem-posting pesan ke *channel* yang sesuai.41  
4. **Penerimaan Real-time:** Klien Flutter yang berlangganan 42 akan *langsung* menerima objek Ticket baru di *listener* ticketStream.listen(...). UI kemudian diperbarui secara *real-time* tanpa *refresh* halaman.

---

## **Pilar Keamanan & Identitas: Keycloak**

Komponen ini menangani semua aspek autentikasi, otorisasi, dan federasi identitas.

### **Justifikasi Pilihan: Keycloak**

Keycloak adalah standar industri FOSS *de facto* untuk Manajemen Identitas dan Akses (IAM).4 Ini adalah satu-satunya platform *self-hosted* yang mampu memenuhi Fitur 1.3 (SSO dengan AD/LDAP) 5 dan Fitur 8.1 (Role-Based Access Control) 46 secara terintegrasi.

### **Implementasi Alur Single Sign-On (SSO) (Fitur 1.3)**

Dalam arsitektur ini, Serverpod **tidak** akan mengelola *password*. Keycloak akan menjadi *Identity Provider* (IdP) tunggal.

1. **Konfigurasi Admin:** Administrator mengkonfigurasi Keycloak untuk *User Federation* dengan server Active Directory (AD) atau LDAP internal perusahaan.5 Keycloak menyinkronkan (atau melakukan *pass-through*) pengguna dari AD.  
2. **Login Klien Flutter:** Pengguna membuka aplikasi Flutter Web. Aplikasi akan mengarahkan (redirect) *browser* ke halaman *login* Keycloak (menggunakan OIDC *Authorization Code Flow*).  
3. **Autentikasi:** Pengguna memasukkan kredensial perusahaan mereka. Keycloak memvalidasi kredensial ini terhadap AD/LDAP.5  
4. **Penerbitan Token:** Keycloak mengarahkan kembali ke aplikasi Flutter dengan *auth code*. Klien Flutter (secara rahasia di *backend* atau menggunakan *PKCE* di *frontend*) menukar *code* ini dengan *ID Token* dan *Access Token* (JWT).48  
5. **Penyimpanan Klien:** Klien Flutter menyimpan JWT ini dengan aman.  
6. **Sinkronisasi Profil:** Saat *login* pertama, Serverpod akan dipanggil. Serverpod akan membaca *claims* dari JWT (seperti email, department, job\_title yang di-map dari AD) dan menyimpannya di tabel User lokal di PostgreSQL untuk digunakan dalam *auto-routing* tiket.

### **Integrasi Backend: Validasi Token Serverpod (Fitur 8.1)**

Serverpod, sebagai *Resource Server*, harus memvalidasi JWT yang dikeluarkan oleh Keycloak pada *setiap* panggilan API. Ini dicapai dengan menggunakan *hook* autentikasi kustom Serverpod.50

Di file server.dart Serverpod, *handler* kustom akan didaftarkan:

Dart

// pseudocode untuk server.dart  
pod \= Serverpod(...,  
  authenticationHandler: (Session session, String token) async {  
    // 'token' adalah JWT 'Bearer' dari Authorization header \[51, 52\]  
      
    // myKeycloakTokenValidator adalah fungsi kustom yang:  
    // 1\. Mengambil JWKS (public key) dari Keycloak \[53\]  
    // 2\. Memvalidasi tanda tangan, issuer, dan audience JWT \[51\]  
    // 3\. Mengekstrak claims (sub, email, roles)  
    var (isValid, userId, roles) \= await myKeycloakTokenValidator(token);  
      
    if (\!isValid) return null; // Autentikasi gagal

    // 'userId' adalah 'sub' dari JWT (ID unik Keycloak)  
    // 'roles' adalah daftar peran dari JWT (misal: \['helpdesk-agent'\])  
    return AuthenticationInfo(userId, roles);  
  },  
);

### **Implementasi Role-Based Access Control (RBAC) (Fitur 8.1)**

Otorisasi tidak di-*hardcode*. Otorisasi didorong oleh Keycloak.

1. **Definisi Peran:** Admin membuat *Realm Roles* di Keycloak: helpdesk-user, helpdesk-agent, helpdesk-supervisor, helpdesk-admin.46  
2. **Penetapan Peran:** Peran-peran ini ditetapkan ke pengguna atau grup yang disinkronkan dari AD.55  
3. **Ekstraksi Token:** Saat *login*, peran pengguna dimasukkan ke dalam JWT. authenticationHandler Serverpod (dari langkah sebelumnya) mengekstrak peran-peran ini dan menyimpannya di AuthenticationInfo.50  
4. **Penegakan Endpoint:** Di dalam *endpoint* Serverpod, logika otorisasi menjadi trivial:  
   Dart  
   // pseudocode untuk endpoint Serverpod  
   Future\<void\> deleteTicket(Session session, int ticketId) async {  
     // Memeriksa apakah pengguna memiliki peran 'helpdesk-admin'  
     // session.scopes diisi oleh authenticationHandler  
     if (\!session.scopes.contains('helpdesk-admin')) {  
       throw Exception('Unauthorized');  
     }

     //... logika penghapusan...  
   }

Arsitektur ini memenuhi Fitur 8.1 (RBAC) dan 8.2 (Audit Trail, karena session.userId selalu tersedia untuk *logging*).

---

## **Arsitektur Data: Pendekatan Hibrida SQL & NoSQL**

Strategi penyimpanan data harus dioptimalkan untuk berbagai jenis data: transaksional (tiket) dan semi-terstruktur (log obrolan).

### **Database Relasional: PostgreSQL (Sistem Transaksi)**

* **Justifikasi:** Serverpod dirancang *khusus* untuk PostgreSQL.7 Seluruh ORM *type-safe* 3, manajemen koneksi 7, dan sistem migrasi 39 bergantung padanya.  
* **Peran:** Menyimpan semua data *terstruktur* dan *relasional*.  
* **Skema Inti (Dikelola oleh ORM Serverpod):**  
  * Ticket: (ID, judul, deskripsi, status, prioritas, user\_id, agent\_id, dll.)  
  * User: (Profil pengguna, departemen, lokasi, link ke Keycloak sub)  
  * Category: (Struktur pohon untuk Kategori/Sub-kategori)  
  * SLA: (Definisi SLA per kategori/prioritas)  
  * KnowledgeBaseArticle: (Entri dasar, disinkronkan dari BookStack)  
  * TicketChatLink: (Tabel pemetaan sederhana: ticket\_id \-\> chat\_transcript\_id)

### **Database Dokumen: MongoDB (Sistem Log & Engagement)**

* **Justifikasi:** Fitur 3.6 ("History chat... ter-attach ke tiket") dan 8.2 ("Log semua perubahan") adalah kasus penggunaan *append-only* bervolume tinggi. Menyimpan data JSON yang besar dan fleksibel ini di PostgreSQL (bahkan dengan JSONB) itu bisa, tetapi MongoDB unggul dalam fleksibilitas skema, skalabilitas horizontal, dan performa tulis untuk log.9 PostgreSQL adalah *OLTP* (transaksional) 56, sedangkan MongoDB adalah *document store* (fleksibel).57 Arsitektur *hybrid* adalah yang terbaik.  
* **Peran:** Menyimpan data *semi-terstruktur* bervolume tinggi.  
* Skema Inti 9:  
  * **Collection ChatTranscripts:** { \_id:..., ticket\_id:..., messages: \[ {timestamp, sender, type, content},... \] }  
  * **Collection AuditLogs:** { \_id:..., timestamp, user\_id, action, entity\_type, entity\_id, old\_value, new\_value }  
* **Integrasi:** Ketika Serverpod memuat tiket untuk agen, ia akan mengambil Ticket dari PostgreSQL, kemudian menggunakan ticket.chat\_transcript\_id untuk mengambil dokumen ChatTranscript terkait dari MongoDB 11, menggabungkannya, dan mengirimkannya ke klien Flutter.

---

## **Otak Percakapan: Botpress & BookStack**

Bagian ini membongkar arsitektur di balik chatbot cerdas (Fitur 2\) dan manajemen pengetahuan (Fitur 5).

### **Platform NLP Chatbot: Botpress v12 (Self-Hosted FOSS)**

* **Justifikasi:** Botpress 58 dipilih di atas Rasa 60 karena menawarkan keseimbangan yang lebih baik antara *visual builder* (untuk alur dialog Fitur 2.3) dan kustomisasi kode (JavaScript/TypeScript).13 Ini penting untuk integrasi API kustom yang akan kita lakukan.  
* **Peringatan Kritis:** Arsitektur ini menggunakan **Botpress v12** 62, versi FOSS *self-hosted* terakhir. Versi ini **TIDAK** memiliki fitur *Knowledge Base (RAG)* bawaan yang canggih seperti versi *cloud* komersial terbaru.63  
* **Implikasi:** Fitur 2.2 (Integrasi FAQ & KB) harus dibangun **secara manual**. *Blueprint* ini menjelaskan caranya di bagian 5.3.

### **Platform Knowledge Base (KB): BookStack (Self-Hosted FOSS)**

* **Justifikasi:** Dipilih di atas Wiki.js 68 karena struktur "Book-Chapter-Page" 20 sangat ideal untuk FAQ dan panduan *troubleshooting* (Fitur 5.1). Yang terpenting, BookStack memiliki **REST API yang matang dan terdokumentasi** 70 yang secara eksplisit menyertakan **endpoint pencarian**.22 Ini adalah komponen kunci untuk integrasi RAG manual kita.

### **Arsitektur Integrasi RAG (Retrieval-Augmented Generation) Kustom (Fitur 2.2)**

Ini adalah alur kerja manual untuk memenuhi Fitur 2.2 menggunakan Botpress v12 dan BookStack:

1. **Input:** Pengguna bertanya kepada Botpress (melalui WhatsApp, dll.): "Bagaimana cara saya mereset *password* email?"  
2. **Botpress (NLU):** Mengidentifikasi *intent* sebagai search\_faq dan mengekstrak *entity* query: "reset password email" (Fitur 2.1).  
3. **Botpress (Dialog Flow):** Memicu *custom action* (node kode JavaScript) 59 (Fitur 2.3).  
4. **Custom Action (Code):** Kode JavaScript di dalam Botpress ini mengeksekusi panggilan HTTP (axios) ke *endpoint* REST API *BookStack* yang kita *self-host*: GET /api/search?search="reset password email".22  
5. **BookStack (KB):** Menerima permintaan API, melakukan pencarian *full-text* pada kontennya, dan mengembalikan array JSON berisi artikel yang cocok.24  
6. **Botpress (Code):** Menerima respons JSON, mengambil artikel teratas, dan memformatnya untuk pengguna.  
7. **Botpress (Response):** Menjawab pengguna: "Saya menemukan artikel yang mungkin membantu: 'Panduan Reset Password Email' (link). Apakah ini menyelesaikan masalah Anda?" (Fitur 2.2, 5.2).

### **Alur Kerja Eskalasi & Pembuatan Tiket (Fitur 1.4, 2.4)**

Ini adalah alur kerja jika bot gagal atau pengguna meminta agen:

1. **Input:** Melanjutkan dari atas, pengguna menjawab: "Tidak, ini tidak membantu. Bicara dengan CS."  
2. **Botpress (NLU/Dialog):** Mengidentifikasi *intent* escalate\_to\_human (Fitur 2.4).  
3. **Botpress (Context):** Mengumpulkan konteks percakapan: transkrip obrolan, query awal, dan user\_id (Fitur 2.3).  
4. **Botpress (Action):** Memicu *custom action* kedua: panggilan HTTP (axios) ke *endpoint* **Serverpod**: POST /api/ticket/create-from-bot.  
5. **Payload POST:** Mengirimkan objek JSON terstruktur: { "title": "Masalah dari Chatbot: reset password email", "description": "...", "category": "Email", "priority": "Low", "source": "Chatbot", "chat\_transcript": "..." } (Fitur 1.4).  
6. **Serverpod:** Menerima data, membuat entri Ticket di PostgreSQL dan entri ChatTranscript di MongoDB, lalu mem-broadcast tiket baru ini ke *stream* agen (lihat Bagian 2.3).  
7. **Botpress (Response):** Menjawab pengguna: "Baik, tiket Anda (TICK-12345) telah dibuat. Seorang agen akan segera menghubungi Anda." (Fitur 1.5).

---

## **Gateway Omnichannel & Otomasi Alur Kerja**

Bagian ini menjelaskan bagaimana sistem terhubung ke dunia luar (WA, Teams) dan bagaimana ia mengotomatisasi proses internal (SLA, Approval).

### **Gateway Omnichannel (Fitur 1.1)**

*Hub* untuk semua *channel* percakapan adalah **Botpress**, yang bertindak sebagai "Pintu Depan Percakapan".

* **Integrasi WhatsApp:**  
  * Kita akan men-*deploy* **Evolution API** 15 sebagai layanan *self-hosted*. Ini adalah *gateway* FOSS yang menyediakan *endpoint* RESTful dan *webhooks* di atas *library* Baileys (WhatsApp Web).15  
  * *Webhook* "pesan masuk" dari Evolution API akan dikonfigurasi untuk mengirim semua pesan ke *endpoint* *webhook* Botpress.  
* **Integrasi Telegram:**  
  * Menggunakan *connector* Botpress bawaan atau *library* FOSS seperti python-telegram-bot 74 untuk membuat *bridge* sederhana antara Telegram Bot API 75 dan Botpress.  
* **Integrasi Microsoft Teams:**  
  * Menggunakan **Microsoft Bot Framework SDK** (tersedia FOSS untuk Node.js, Python, C\#).76 Sebuah *bot* Teams sederhana akan dibuat yang bertindak sebagai *proxy*, meneruskan pesan bolak-balik antara Teams dan *endpoint* API Botpress.

### **Mesin Otomasi & SLA: jBPM (Fitur 6\)**

Ini adalah salah satu bagian paling kompleks dari arsitektur. Kebutuhan akan "Workflow Otomatis" untuk *approval* (Fitur 6.3) jauh melampaui kemampuan *rule engine* sederhana 80 atau *cron job* Serverpod.

* **Justifikasi:**  
  * Fitur 6.1 (SLA Monitoring) & 6.2 (SLA Escalation) adalah *timer* berbasis status. Ini bisa ditangani oleh *rule engine* seperti Drools.82  
  * Namun, Fitur 6.3 ("trigger approval flow") adalah proses *multi-langkah, multi-aktor, dan berdurasi panjang* (misal: "Permintaan Laptop Baru" memerlukan persetujuan Manajer, lalu persetujuan Keuangan). Ini adalah kasus penggunaan klasik untuk **Business Process Management (BPM)**.  
  * Oleh karena itu, arsitektur ini menggunakan **jBPM**.17 Ini adalah mesin *workflow* FOSS yang matang, berbasis Java, dan mengimplementasikan standar BPMN 2.0.19 Ini memungkinkan alur kerja didefinisikan secara visual sebagai diagram BPMN oleh analis bisnis.  
* **Alur Kerja SLA & Approval (Fitur 6.1, 6.2, 6.3):**  
  1. **Pemicu:** Pengguna membuat tiket "Permintaan Laptop Baru" (Service Request) melalui Serverpod.  
  2. **Serverpod \-\> jBPM:** Serverpod mendeteksi bahwa kategori tiket ini memerlukan *workflow*. Serverpod melakukan panggilan API ke *server* jBPM yang di-*self-host*: POST /api/jbpm/process/start/laptop-approval dengan ticket\_id dan user\_id.  
  3. **jBPM (Manajemen Status):** jBPM mengambil alih *status* alur kerja.  
     * **Langkah 1 (SLA):** jBPM memulai *timer* SLA (misal: 48 jam untuk *approval* P3) \[Fitur 6.1\].  
     * **Langkah 2 (Approval Manajer):** jBPM mengirim email ke manajer pengguna (data manajer diambil dari Serverpod via API).  
     * **Langkah 3 (Human Task):** Manajer mengklik link ke halaman *approval* khusus di portal Flutter Web. Halaman ini memanggil API jBPM (POST /api/jbpm/task/complete) untuk menyetujui/menolak.  
     * **Langkah 4 (Escalation):** Jika *timer* SLA (Langkah 1\) terlampaui sebelum Langkah 3 selesai, jBPM secara otomatis mengirimkan *reminder* (Fitur 6.2) atau melakukan eskalasi ke manajer level-2, sesuai definisi model BPMN.  
  4. **jBPM \-\> Serverpod (Callback):** Setelah alur kerja BPMN selesai (disetujui/ditolak), jBPM melakukan panggilan *callback* (*webhook*) ke *endpoint* Serverpod: POST /api/ticket/update-workflow-status dengan ticket\_id dan hasil *approval*.  
  5. **Serverpod:** Memperbarui status tiket di PostgreSQL dan memberi tahu pengguna.  
* **Pemisahan Tanggung Jawab:** Serverpod mengelola *data* tiket; jBPM mengelola *status alur kerja approval & SLA* yang kompleks.

---

## **Pelaporan & Analitika: Metabase (Fitur 7\)**

Mendetailkan solusi *self-hosted* untuk analitik, dashboard, dan CSAT.

### **Justifikasi Platform BI: Metabase**

* Arsitektur ini memilih **Metabase** 25 di atas Grafana.85  
* Grafana sangat baik untuk *monitoring operasional* (log, metrik server, data *time-series*).85  
* Kebutuhan pengguna (Fitur 7.1: "Breakdown per kategori", "SLA met vs breached"; Fitur 7.2: "Deflection rate"; Fitur 7.3: "CSAT per agent") adalah **Business Intelligence (BI)** klasik, bukan *monitoring*.  
* Metabase 25 dirancang untuk BI *self-service*, memungkinkan pengguna non-teknis (seperti *supervisor helpdesk*) untuk "mengajukan pertanyaan" dan membuat *dashboard* yang kaya tanpa SQL.27

### **Arsitektur Data Pelaporan**

Metabase akan dikonfigurasi untuk terhubung langsung ke dua sumber:

1. **Read-replica** dari *database* **PostgreSQL** (untuk data tiket, pengguna, kategori).  
2. *Database* **MongoDB** (untuk data transkrip obrolan dan log audit).

Ini memungkinkan Metabase membuat laporan gabungan, seperti "Analitik Intent Chatbot" (Fitur 7.2) dengan menggabungkan data dari kedua *database*.

### **Implementasi Dashboard Tertanam (Embedded)**

*Supervisor* harus dapat melihat *dashboard* (Fitur 7.1) di dalam *Konsol Agen Flutter Web*, bukan di aplikasi terpisah. Ini akan diimplementasikan menggunakan **Signed Embedding** Metabase.86

1. **Pembuatan:** Admin membuat *dashboard* di *server* Metabase *self-hosted*.  
2. **Permintaan Klien:** *Supervisor* mengklik *tab* "Laporan" di aplikasi Flutter Web.  
3. **Permintaan Backend:** Klien Flutter memanggil *endpoint* Serverpod: GET /api/reporting/get-dashboard-url.  
4. **Penandatanganan Backend:** **Serverpod** (di *backend*) menggunakan *secret key* Metabase untuk membuat URL *embedding* yang *ditandatangani* (signed). URL ini berisi *payload* JWT yang mengamankan *dashboard* dan menerapkan filter (misal: team\_id: 'network').86  
5. **Respons Backend:** Serverpod mengembalikan URL yang aman dan telah ditandatangani ini ke klien Flutter.  
6. **Render Frontend:** Klien **Flutter** menggunakan *widget* HtmlElementView 33 untuk merender \<iframe\> 86 yang menunjuk ke URL Metabase yang telah ditandatangani tersebut.  
7. **Hasil:** *Dashboard* Metabase FOSS yang interaktif, aman, dan terfilter, tertanam secara mulus di dalam aplikasi FOSS Flutter.

---

## **Rangkuman Alur Data (End-to-End) dan Pemetaan Fitur**

Bagian ini mengikat semua komponen menjadi satu, menunjukkan bagaimana sistem bekerja secara holistik.

### **Studi Kasus Alur Tiket (End-to-End)**

Berikut adalah perjalanan satu permintaan dari awal hingga akhir:

1. **Input:** Pengguna mengirim pesan WhatsApp: "Internet saya lambat." (Fitur 1.1)  
2. **Gateway:** **Evolution API** 15 menerima pesan dan meneruskannya ke *webhook* **Botpress**.16  
3. **NLP (Bot):** **Botpress** 13 mengidentifikasi *intent* problem\_jaringan (Fitur 2.1). Botpress bertanya: "Di lokasi mana?" (Fitur 2.3). Pengguna menjawab.  
4. **Eskalasi:** Botpress mengumpulkan data dan memanggil API **Serverpod**: POST /api/ticket/create-from-bot (Fitur 1.4).  
5. **Sistem Inti:** **Serverpod** membuat entri Ticket di **PostgreSQL** 39 dan ChatTranscript di **MongoDB**.9  
6. **Workflow:** Serverpod mendeteksi kategori "Jaringan P1" dan memanggil API **jBPM**: POST /api/jbpm/process/start/sla-p1 (Fitur 6.3).  
7. **SLA:** **jBPM** memulai *timer* 4 jam (Fitur 6.1).  
8. **Real-time:** **Serverpod** mem-broadcast tiket baru ke *stream* "queue\_network".41  
9. **Agen:** **Konsol Agen Flutter Web** 29 (yang sedang *listen* ke *stream* tersebut) menerima tiket baru secara *real-time* dan menampilkannya di UI (Fitur 4.1).  
10. **Pelaporan:** **Metabase** 25 (melalui *query* terjadwal) meng-query *database* dan memperbarui *dashboard* "Tiket Baru Hari Ini" (Fitur 7.1).  
11. **Autentikasi:** Seluruh proses diamankan oleh **Keycloak**, yang memvalidasi *token* dari Botpress (menggunakan *service account* 87) dan Agen (menggunakan *user account* OIDC 50).

### **Tabel Pemetaan Fitur ke Komponen Arsitektur**

Tabel ini berfungsi sebagai bukti akhir, memetakan setiap fitur yang diminta ke komponen FOSS spesifik dalam arsitektur yang diusulkan.

| ID Fitur | Nama Fitur | Komponen FOSS Utama | Komponen Integrasi | Catatan Implementasi Singkat |
| :---- | :---- | :---- | :---- | :---- |
| **1\. User/Pemohon** |  |  |  |  |
| 1.1 | Omnichannel (WA/Teams) | Evolution API, MS Bot SDK | Botpress | Gateway FOSS (Evolution 15) meneruskan pesan ke *webhook* Botpress. |
| 1.2 | Widget Chat (Intranet) | Flutter Web | (External HTML) | Flutter dikompilasi sebagai *element embedding* 31 untuk disisipkan di \<div\> intranet. |
| 1.3 | Single Sign-On (AD/LDAP) | Keycloak | Serverpod, Flutter | Keycloak bertindak sebagai IdP & federator AD 5; Flutter menangani OIDC *redirect*; Serverpod memvalidasi JWT. |
| 1.4 | Pembuatan Tiket dari Chatbot | Botpress v12 | Serverpod | *Custom action* Botpress memanggil *endpoint* createTicket milik Serverpod dengan *payload* JSON. |
| 1.5 | Tracking Status via Chatbot | Botpress v12 | Serverpod | *Custom action* Botpress memanggil *endpoint* getTicketStatus milik Serverpod. |
| **2\. Chatbot (Otak)** |  |  |  |  |
| 2.1 | NLP / Intent Recognition | Botpress v12 | \- | Mesin NLU bawaan Botpress 13 menangani deteksi *intent* dan *entity*. |
| 2.2 | FAQ & KB Integration | Botpress v12 | BookStack | **RAG Manual:** *Custom action* Botpress memanggil API pencarian BookStack.22 |
| 2.3 | Dialog Flow & Context | Botpress v12 | \- | Dikelola oleh *visual flow builder* dan manajemen *state* bawaan Botpress. |
| 2.4 | Escalation ke Human Agent | Botpress v12 | Serverpod | *Intent* escalate\_to\_human memicu *action* untuk memanggil createTicket Serverpod (lihat 1.4). |
| 2.5 | Fallback & Continuous Learning | MongoDB | Metabase | Botpress mencatat *unresolved questions* ke MongoDB; Metabase memvisualisasikannya. |
| **3\. Manajemen Tiket** |  |  |  |  |
| 3.1 | Lifecycle Tiket Lengkap | Serverpod | PostgreSQL | Status (New, In Progress, dll.) dikelola di tabel Ticket di PostgreSQL oleh ORM Serverpod. |
| 3.2 | Klasifikasi & Kategorisasi | Serverpod | PostgreSQL | Dikelola sebagai tabel relasional (misal: Category, SubCategory) di PostgreSQL. |
| 3.3 | Routing & Assignment Otomatis | Serverpod | Keycloak | Logika *endpoint* Serverpod menggunakan data profil pengguna (dari *claims* JWT Keycloak 50) untuk *routing*. |
| 3.6 | History Lengkap (Chat) | Serverpod | MongoDB | Serverpod menyimpan transkrip obrolan (dari Botpress) sebagai dokumen di MongoDB.9 |
| **4\. Agent / Admin** |  |  |  |  |
| 4.1 | Agent Console / Inbox Realtime | Flutter Web | Serverpod (Streams) | Flutter *subscribe* ke *stream* Serverpod 42; Serverpod mem-*broadcast* tiket baru via WebSocket.41 |
| 4.2 | Agent Assist (Suggested Reply) | Serverpod | BookStack | *Endpoint* Serverpod (dipanggil oleh Flutter) meniru logika RAG (lihat 2.2) untuk menyarankan artikel KB. |
| 4.4 | View Percakapan Chatbot | Flutter Web | Serverpod, MongoDB | Flutter mengambil data tiket dari Serverpod, yang juga mengambil transkrip terkait dari MongoDB.11 |
| **5\. Knowledge Base** |  |  |  |  |
| 5.1 | Artikel Solusi & FAQ | BookStack | \- | Platform FOSS inti untuk penulisan dan manajemen artikel KB.20 |
| 5.2 | Self Service Portal | BookStack | (Flutter Web) | BookStack menyediakan UI-nya sendiri, atau API-nya 71 dapat digunakan untuk membangun portal *custom* di Flutter. |
| **6\. Otomasi & SLA** |  |  |  |  |
| 6.1 | SLA Definition & Monitoring | jBPM | Serverpod, PostgreSQL | Definisi SLA di PostgreSQL; *Timer* dan *monitoring* dikelola oleh *process instance* jBPM.17 |
| 6.2 | Reminder & Escalation Otomatis | jBPM | \- | Logika eskalasi dan *reminder* didefinisikan secara visual dalam model BPMN 2.0 di jBPM.19 |
| 6.3 | Workflow Otomatis (Approval) | jBPM | Serverpod, Flutter | *Workflow* *approval* (Fitur 6.3) adalah kasus penggunaan utama untuk jBPM.18 Serverpod mendelegasikannya ke jBPM. |
| **7\. Reporting & Analytics** |  |  |  |  |
| 7.1 | Dashboard Operasional | Metabase | Flutter Web, Serverpod | Metabase di-*embed* di Flutter 33 menggunakan URL *signed embedding* yang aman 86 yang dibuat oleh Serverpod. |
| 7.2 | Bot Analytics | Metabase | MongoDB | Metabase membuat *dashboard* "Deflection Rate" dengan menganalisis data *intent* di MongoDB. |
| 7.3 | Customer Satisfaction (CSAT) | Serverpod | PostgreSQL, Metabase | *Endpoint* Serverpod menyimpan skor CSAT ke PostgreSQL; Metabase memvisualisasikannya. |
| **8\. Security & Audit** |  |  |  |  |
| 8.1 | RBAC (Role-Based) | Keycloak | Serverpod | Peran (Roles) didefinisikan di Keycloak 46; diekstrak dari JWT di Serverpod 50; ditegakkan di *endpoint*. |
| 8.2 | Audit Trail | Serverpod | MongoDB | *Endpoint* Serverpod mencatat semua perubahan (buat, edit, hapus) ke *collection* AuditLogs di MongoDB.10 |
| 8.3 | Data Protection (Masking) | Serverpod | \- | Logika *masking* data sensitif diterapkan di dalam *endpoint* Serverpod sebelum disimpan ke *database*. |

#### **Karya yang dikutip**

1. What's the best backend for Flutter? : r/FlutterDev \- Reddit, diakses November 17, 2025, [https://www.reddit.com/r/FlutterDev/comments/1od4vw2/whats\_the\_best\_backend\_for\_flutter/](https://www.reddit.com/r/FlutterDev/comments/1od4vw2/whats_the_best_backend_for_flutter/)  
2. Wonderful Dart Full-Stack Experience: Serverpod Framework Designed Specifically for Flutter | by Yii Chen \- Medium, diakses November 17, 2025, [https://medium.com/flutter-community/wonderful-dart-full-stack-experience-serverpod-framework-designed-specifically-for-flutter-ee486df28025](https://medium.com/flutter-community/wonderful-dart-full-stack-experience-serverpod-framework-designed-specifically-for-flutter-ee486df28025)  
3. Serverpod – The Flutter Backend, diakses November 17, 2025, [https://serverpod.dev/](https://serverpod.dev/)  
4. Server Administration Guide \- Keycloak, diakses November 17, 2025, [https://www.keycloak.org/docs/latest/server\_admin/index.html](https://www.keycloak.org/docs/latest/server_admin/index.html)  
5. Chapter 4\. Using external storage | Server Administration Guide | Red Hat build of Keycloak, diakses November 17, 2025, [https://docs.redhat.com/en/documentation/red\_hat\_build\_of\_keycloak/22.0/html/server\_administration\_guide/user-storage-federation](https://docs.redhat.com/en/documentation/red_hat_build_of_keycloak/22.0/html/server_administration_guide/user-storage-federation)  
6. Linking Keycloak to Microsoft Active Directory and its Nuances | by Dale Bingham \- Medium, diakses November 17, 2025, [https://dale-bingham-soteriasoftware.medium.com/linking-keycloak-to-microsoft-active-directory-and-its-nuances-c145857710ca](https://dale-bingham-soteriasoftware.medium.com/linking-keycloak-to-microsoft-active-directory-and-its-nuances-c145857710ca)  
7. Connection \- Installation | Serverpod, diakses November 17, 2025, [https://docs.serverpod.dev/concepts/database/connection](https://docs.serverpod.dev/concepts/database/connection)  
8. Installation | Serverpod, diakses November 17, 2025, [https://docs.serverpod.dev/](https://docs.serverpod.dev/)  
9. Why MongoDB Became the Perfect Fit for My Serverpod Project, diakses November 17, 2025, [https://ms3byoussef.medium.com/why-mongodb-became-the-perfect-fit-for-my-serverpod-project-bf00b4cf7301](https://ms3byoussef.medium.com/why-mongodb-became-the-perfect-fit-for-my-serverpod-project-bf00b4cf7301)  
10. Choosing the Right Database: PostgreSQL vs MongoDB for Log Storage, Semi-Structured Data, Read-Heavy, and Write-Heavy Workloads \- Aditya Yadav, diakses November 17, 2025, [https://dev-aditya.medium.com/choosing-the-right-database-postgresql-vs-mongodb-for-log-storage-semi-structured-data-74d7f487e18b](https://dev-aditya.medium.com/choosing-the-right-database-postgresql-vs-mongodb-for-log-storage-semi-structured-data-74d7f487e18b)  
11. Chat schema for PostgreSQL and MongoDB \- Database Administrators Stack Exchange, diakses November 17, 2025, [https://dba.stackexchange.com/questions/306757/chat-schema-for-postgresql-and-mongodb](https://dba.stackexchange.com/questions/306757/chat-schema-for-postgresql-and-mongodb)  
12. Self-hosted chatbot builder, no-code and AI integration : r/selfhosted \- Reddit, diakses November 17, 2025, [https://www.reddit.com/r/selfhosted/comments/1f1e0pm/selfhosted\_chatbot\_builder\_nocode\_and\_ai/](https://www.reddit.com/r/selfhosted/comments/1f1e0pm/selfhosted_chatbot_builder_nocode_and_ai/)  
13. The Ultimate Botpress Comparison Guide: Open-Source vs. No-Code Chatbots \- Quidget AI, diakses November 17, 2025, [https://quidget.ai/blog/ai-automation/the-ultimate-botpress-comparison-guide-open-source-vs-no-code-chatbots/](https://quidget.ai/blog/ai-automation/the-ultimate-botpress-comparison-guide-open-source-vs-no-code-chatbots/)  
14. Compare Botpress vs. Rasa \- G2, diakses November 17, 2025, [https://www.g2.com/compare/botpress-vs-rasa](https://www.g2.com/compare/botpress-vs-rasa)  
15. EvolutionAPI/evolution-api: Evolution API is an open ... \- GitHub, diakses November 17, 2025, [https://github.com/EvolutionAPI/evolution-api](https://github.com/EvolutionAPI/evolution-api)  
16. Any good free whatsapp http api? : r/selfhosted \- Reddit, diakses November 17, 2025, [https://www.reddit.com/r/selfhosted/comments/1imy3n6/any\_good\_free\_whatsapp\_http\_api/](https://www.reddit.com/r/selfhosted/comments/1imy3n6/any_good_free_whatsapp_http_api/)  
17. Process Engines for BPMN 2.0 \- Stack Overflow, diakses November 17, 2025, [https://stackoverflow.com/questions/11538278/process-engines-for-bpmn-2-0](https://stackoverflow.com/questions/11538278/process-engines-for-bpmn-2-0)  
18. Drools vs. jBPM Comparison \- SourceForge, diakses November 17, 2025, [https://sourceforge.net/software/compare/Drools-vs-jBPM/](https://sourceforge.net/software/compare/Drools-vs-jBPM/)  
19. Comparison of JBoss JBPM and Imixs-Workflow, diakses November 17, 2025, [https://blog.imixs.org/2009/12/08/comparsion-of-jbpm-and-imixs-workflow/](https://blog.imixs.org/2009/12/08/comparsion-of-jbpm-and-imixs-workflow/)  
20. BookStack vs. Wiki.js Comparison \- SourceForge, diakses November 17, 2025, [https://sourceforge.net/software/compare/BookStack-vs-Wiki.js/](https://sourceforge.net/software/compare/BookStack-vs-Wiki.js/)  
21. Compare BookStack vs. Wiki.js in 2025 \- Slashdot, diakses November 17, 2025, [https://slashdot.org/software/comparison/BookStack-vs-Wiki.js/](https://slashdot.org/software/comparison/BookStack-vs-Wiki.js/)  
22. Searching Content \- BookStack, diakses November 17, 2025, [https://www.bookstackapp.com/docs/user/searching/](https://www.bookstackapp.com/docs/user/searching/)  
23. How do I train my chatbot on content from my Bookstack wiki? \- SiteSpeakAI, diakses November 17, 2025, [https://sitespeak.ai/help-center/training-your-chatbot/training-your-custom-gpt-on-bookstack-wiki](https://sitespeak.ai/help-center/training-your-chatbot/training-your-custom-gpt-on-bookstack-wiki)  
24. BookStack, diakses November 17, 2025, [https://www.bookstackapp.com/](https://www.bookstackapp.com/)  
25. Grafana vs Metabase in 2025: Which Open-Source Data Tool Should You Choose?, diakses November 17, 2025, [https://www.houseoffoss.com/post/grafana-vs-metabase-in-2025-which-open-source-data-tool-should-you-choose](https://www.houseoffoss.com/post/grafana-vs-metabase-in-2025-which-open-source-data-tool-should-you-choose)  
26. 10 Best Open Source Analytics Platforms 2024 \- Daily.dev, diakses November 17, 2025, [https://daily.dev/blog/10-best-open-source-analytics-platforms-2024](https://daily.dev/blog/10-best-open-source-analytics-platforms-2024)  
27. Comparison of Open Source visualization tools \- Grafana vs Superset vs Metabase vs Redash : r/dataengineering \- Reddit, diakses November 17, 2025, [https://www.reddit.com/r/dataengineering/comments/1cxbnd7/comparison\_of\_open\_source\_visualization\_tools/](https://www.reddit.com/r/dataengineering/comments/1cxbnd7/comparison_of_open_source_visualization_tools/)  
28. Build High-Performance Flutter Apps in 2025 | Best Practices \- Immersive Infotech, diakses November 17, 2025, [https://immersiveinfotech.com/blog/how-to-build-high-performance-apps-with-flutter-in-2025-best-practices-tools/](https://immersiveinfotech.com/blog/how-to-build-high-performance-apps-with-flutter-in-2025-best-practices-tools/)  
29. Flutter App Development: Best Practices to Follow in 2025 \- Miquido, diakses November 17, 2025, [https://www.miquido.com/blog/flutter-app-best-practices/](https://www.miquido.com/blog/flutter-app-best-practices/)  
30. Performance best practices \- Flutter documentation, diakses November 17, 2025, [https://docs.flutter.dev/perf/best-practices](https://docs.flutter.dev/perf/best-practices)  
31. Adding Flutter to any web application, diakses November 17, 2025, [https://docs.flutter.dev/platform-integration/web/embedding-flutter-web](https://docs.flutter.dev/platform-integration/web/embedding-flutter-web)  
32. Flutter Element Embedding in 3rd party websites \- Stack Overflow, diakses November 17, 2025, [https://stackoverflow.com/questions/76667130/flutter-element-embedding-in-3rd-party-websites](https://stackoverflow.com/questions/76667130/flutter-element-embedding-in-3rd-party-websites)  
33. Embedding web content into a Flutter web app \- Flutter documentation, diakses November 17, 2025, [https://docs.flutter.dev/platform-integration/web/web-content-in-flutter](https://docs.flutter.dev/platform-integration/web/web-content-in-flutter)  
34. FastAPI vs. Fastify vs. Spring Boot vs. Gin Benchmark \- YouTube, diakses November 17, 2025, [https://www.youtube.com/watch?v=WiP-h5L6YKs](https://www.youtube.com/watch?v=WiP-h5L6YKs)  
35. Back-end suggestion for flutter : r/FlutterDev \- Reddit, diakses November 17, 2025, [https://www.reddit.com/r/FlutterDev/comments/1o68jlz/backend\_suggestion\_for\_flutter/](https://www.reddit.com/r/FlutterDev/comments/1o68jlz/backend_suggestion_for_flutter/)  
36. Top Backend Choices for Flutter Devs with Tyler \- YouTube, diakses November 17, 2025, [https://www.youtube.com/watch?v=4ula6xAW\_0A](https://www.youtube.com/watch?v=4ula6xAW_0A)  
37. Opinions on Serverpod ? : r/FlutterDev \- Reddit, diakses November 17, 2025, [https://www.reddit.com/r/FlutterDev/comments/1jas1er/opinions\_on\_serverpod/](https://www.reddit.com/r/FlutterDev/comments/1jas1er/opinions_on_serverpod/)  
38. Serverpod: A FastAPI like app server written in Dart \- Hacker News, diakses November 17, 2025, [https://news.ycombinator.com/item?id=30989869](https://news.ycombinator.com/item?id=30989869)  
39. Working with the database \- Installation | Serverpod, diakses November 17, 2025, [https://docs.serverpod.dev/2.5.0/get-started/working-with-database](https://docs.serverpod.dev/2.5.0/get-started/working-with-database)  
40. Working with the database \- Installation | Serverpod, diakses November 17, 2025, [https://docs.serverpod.dev/get-started/working-with-the-database](https://docs.serverpod.dev/get-started/working-with-the-database)  
41. Real-time communication | Serverpod, diakses November 17, 2025, [https://docs.serverpod.dev/2.2.0/tutorials/real-time-communication](https://docs.serverpod.dev/2.2.0/tutorials/real-time-communication)  
42. Streams | Serverpod, diakses November 17, 2025, [https://docs.serverpod.dev/concepts/streams](https://docs.serverpod.dev/concepts/streams)  
43. Real-time communication \- Installation | Serverpod, diakses November 17, 2025, [https://docs.serverpod.dev/2.6.0/tutorials/real-time-communication](https://docs.serverpod.dev/2.6.0/tutorials/real-time-communication)  
44. Streams and messaging \- Installation | Serverpod, diakses November 17, 2025, [https://docs.serverpod.dev/2.0.0/concepts/streams](https://docs.serverpod.dev/2.0.0/concepts/streams)  
45. Keycloak, diakses November 17, 2025, [https://www.keycloak.org/](https://www.keycloak.org/)  
46. Authorization Services Guide \- Keycloak, diakses November 17, 2025, [https://www.keycloak.org/docs/latest/authorization\_services/index.html](https://www.keycloak.org/docs/latest/authorization_services/index.html)  
47. Chapter 1\. Authorization services overview \- Red Hat Documentation, diakses November 17, 2025, [https://docs.redhat.com/en/documentation/red\_hat\_build\_of\_keycloak/24.0/html/authorization\_services\_guide/overview](https://docs.redhat.com/en/documentation/red_hat_build_of_keycloak/24.0/html/authorization_services_guide/overview)  
48. Spring Boot 3: Implementing JWT Authentication with Keycloak \- Medium, diakses November 17, 2025, [https://medium.com/javarevisited/spring-boot-3-implementing-jwt-authentication-with-keycloak-a1dae49c18ae](https://medium.com/javarevisited/spring-boot-3-implementing-jwt-authentication-with-keycloak-a1dae49c18ae)  
49. API login and JWT token generation using Keycloak \- Red Hat Developer, diakses November 17, 2025, [https://developers.redhat.com/blog/2020/01/29/api-login-and-jwt-token-generation-using-keycloak](https://developers.redhat.com/blog/2020/01/29/api-login-and-jwt-token-generation-using-keycloak)  
50. Custom overrides \- Installation | Serverpod, diakses November 17, 2025, [https://docs.serverpod.dev/concepts/authentication/custom-overrides](https://docs.serverpod.dev/concepts/authentication/custom-overrides)  
51. Resources, scopes, permissions and policies in Keycloak \- Stack Overflow, diakses November 17, 2025, [https://stackoverflow.com/questions/42186537/resources-scopes-permissions-and-policies-in-keycloak](https://stackoverflow.com/questions/42186537/resources-scopes-permissions-and-policies-in-keycloak)  
52. How to Setup Role Based Access Control (RBAC) with Keycloak \- Permit.io, diakses November 17, 2025, [https://www.permit.io/blog/implementing-dynamic-keycloak-rbac-with-permitio](https://www.permit.io/blog/implementing-dynamic-keycloak-rbac-with-permitio)  
53. MongoDB vs PostgreSQL \- Difference Between Databases \- Amazon AWS, diakses November 17, 2025, [https://aws.amazon.com/compare/the-difference-between-mongodb-and-postgresql/](https://aws.amazon.com/compare/the-difference-between-mongodb-and-postgresql/)  
54. Comparing MongoDB vs PostgreSQL, diakses November 17, 2025, [https://www.mongodb.com/resources/compare/mongodb-postgresql](https://www.mongodb.com/resources/compare/mongodb-postgresql)  
55. 14 Best Open Source Chatbot Platforms to Use in 2025 \- Botpress, diakses November 17, 2025, [https://botpress.com/blog/open-source-chatbots](https://botpress.com/blog/open-source-chatbots)  
56. Guide to Top 10 Open Source Chatbots for Local Deployment \- IntuitionLabs, diakses November 17, 2025, [https://intuitionlabs.ai/articles/open-source-chatbots-local-deployment](https://intuitionlabs.ai/articles/open-source-chatbots-local-deployment)  
57. The 7 best open source chatbot platforms in 2025 (and a smarter alternative) \- eesel AI, diakses November 17, 2025, [https://www.eesel.ai/blog/open-source-chatbot-platforms](https://www.eesel.ai/blog/open-source-chatbot-platforms)  
58. Top Free NLP tools, APIs, and Open Source models \- Eden AI, diakses November 17, 2025, [https://www.edenai.co/post/top-free-nlp-tools-apis-and-open-source-models](https://www.edenai.co/post/top-free-nlp-tools-apis-and-open-source-models)  
59. botpress/v12: Botpress OSS – v12 \- GitHub, diakses November 17, 2025, [https://github.com/botpress/v12](https://github.com/botpress/v12)  
60. Botpress | The Complete AI Agent Platform, diakses November 17, 2025, [https://botpress.com/](https://botpress.com/)  
61. Getting Started with Botpress, diakses November 17, 2025, [https://botpress.com/blog/getting-started-with-botpress](https://botpress.com/blog/getting-started-with-botpress)  
62. Botpress Knowledge Bases: centralize your organizational knowledge, diakses November 17, 2025, [https://botpress.com/features/knowledge-bases](https://botpress.com/features/knowledge-bases)  
63. Botpress Knowledge Bases: centralize your organizational knowledge, diakses November 17, 2025, [https://www.botpress.com/features/knowledge-bases](https://www.botpress.com/features/knowledge-bases)  
64. Documentation \- Botpress, diakses November 17, 2025, [https://botpress.com/docs](https://botpress.com/docs)  
65. Bookstack vs Wiki.js | Which Knowledge Management Platform is Best in 2025? \- YouTube, diakses November 17, 2025, [https://www.youtube.com/watch?v=E58zTrZpCRA](https://www.youtube.com/watch?v=E58zTrZpCRA)  
66. Bookstack vs Otterwiki vs WikiJs : r/selfhosted \- Reddit, diakses November 17, 2025, [https://www.reddit.com/r/selfhosted/comments/18x0pum/bookstack\_vs\_otterwiki\_vs\_wikijs/](https://www.reddit.com/r/selfhosted/comments/18x0pum/bookstack_vs_otterwiki_vs_wikijs/)  
67. BookStack Release v25.11, diakses November 17, 2025, [https://www.bookstackapp.com/blog/bookstack-release-v25-11/](https://www.bookstackapp.com/blog/bookstack-release-v25-11/)  
68. API Documentation \- BookStack, diakses November 17, 2025, [https://bookstack.bassopaolo.com/api/docs](https://bookstack.bassopaolo.com/api/docs)  
69. Top 5 Wiki.js Alternatives \- Docmost, diakses November 17, 2025, [https://docmost.com/blog/wikijs-alternatives/](https://docmost.com/blog/wikijs-alternatives/)  
70. Show HN: BookStack – An open source wiki platform and alternative to Confluence | Hacker News, diakses November 17, 2025, [https://news.ycombinator.com/item?id=29851834](https://news.ycombinator.com/item?id=29851834)  
71. python-telegram-bot/python-telegram-bot: We have made you a wrapper you can't refuse \- GitHub, diakses November 17, 2025, [https://github.com/python-telegram-bot/python-telegram-bot](https://github.com/python-telegram-bot/python-telegram-bot)  
72. Telegram APIs, diakses November 17, 2025, [https://core.telegram.org/](https://core.telegram.org/)  
73. Microsoft Teams Bot in Node.js \- Code Samples, diakses November 17, 2025, [https://learn.microsoft.com/en-us/samples/officedev/microsoft-teams-samples/officedev-microsoft-teams-samples-app-complete-sample-nodejs/](https://learn.microsoft.com/en-us/samples/officedev/microsoft-teams-samples/officedev-microsoft-teams-samples-app-complete-sample-nodejs/)  
74. Teams bots overview \- Microsoft Learn, diakses November 17, 2025, [https://learn.microsoft.com/en-us/microsoftteams/platform/bots/overview](https://learn.microsoft.com/en-us/microsoftteams/platform/bots/overview)  
75. Bots in Teams \- Teams | Microsoft Learn, diakses November 17, 2025, [https://learn.microsoft.com/en-us/microsoftteams/platform/bots/build-a-bot](https://learn.microsoft.com/en-us/microsoftteams/platform/bots/build-a-bot)  
76. SDK focused on building AI based applications and extensions for Microsoft Teams and other Bot Framework channels \- GitHub, diakses November 17, 2025, [https://github.com/microsoft/teams-sdk](https://github.com/microsoft/teams-sdk)  
77. SLA and Help Desk Automation \- Jitbit, diakses November 17, 2025, [https://www.jitbit.com/saas-helpdesk/sla-automation/](https://www.jitbit.com/saas-helpdesk/sla-automation/)  
78. 9 steps to automate ticket escalation workflows using AI \- Atomicwork, diakses November 17, 2025, [https://www.atomicwork.com/blog/automate-ticket-escalation](https://www.atomicwork.com/blog/automate-ticket-escalation)  
79. Drools vs JBPM ? differences, pros and cons \- Stack Overflow, diakses November 17, 2025, [https://stackoverflow.com/questions/9736143/drools-vs-jbpm-differences-pros-and-cons](https://stackoverflow.com/questions/9736143/drools-vs-jbpm-differences-pros-and-cons)  
80. Top 10 Open-Source Workflow Automation Software in 2025 \- Activepieces, diakses November 17, 2025, [https://www.activepieces.com/blog/top-10-open-source-workflow-automation-tools-in-2024](https://www.activepieces.com/blog/top-10-open-source-workflow-automation-tools-in-2024)  
81. A curated list of awesome open source workflow engines \- GitHub, diakses November 17, 2025, [https://github.com/meirwah/awesome-workflow-engines](https://github.com/meirwah/awesome-workflow-engines)  
82. Grafana vs Metabase: A Detailed Comparison for Data Visualization Tools (2025) \- OpenAlternative, diakses November 17, 2025, [https://openalternative.co/compare/grafana/vs/metabase](https://openalternative.co/compare/grafana/vs/metabase)  
83. Embedding introduction | Metabase Documentation, diakses November 17, 2025, [https://www.metabase.com/docs/latest/embedding/introduction](https://www.metabase.com/docs/latest/embedding/introduction)  
84. Server Developer Guide \- Keycloak, diakses November 17, 2025, [https://www.keycloak.org/docs/latest/server\_development/index.html](https://www.keycloak.org/docs/latest/server_development/index.html)