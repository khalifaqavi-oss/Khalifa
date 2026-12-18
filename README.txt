KHALIFA WEBSITE (Login Firebase + Dashboard)

ISI FILE
- index.html  -> seluruh website (login, daftar, dashboard, logo, animasi)

LANGKAH PASANG FIREBASE
1. Buka https://console.firebase.google.com lalu buat project.
2. Project settings -> Your apps -> tambah app Web (</>) -> salin config.
3. Buka index.html, cari "const firebaseConfig" lalu tempel isi config kamu di sana.
4. Build -> Authentication -> Sign-in method -> aktifkan Email/Password.
5. Build -> Firestore Database -> Create database.
   Rules yang disarankan (tab Rules):
   rules_version = '2';
   service cloud.firestore { match /databases/{d}/documents {
     match /users/{uid} { allow read, write: if request.auth != null && request.auth.uid == uid; }
   } }

CARA MENJALANKAN (JANGAN klik dua kali index.html)
Firebase Auth butuh alamat http, bukan file. Pilih salah satu:
- VS Code: pasang ekstensi "Live Server" -> klik kanan index.html -> Open with Live Server
- Python: buka terminal di folder ini lalu jalankan:  python -m http.server 8000
  kemudian buka http://localhost:8000
- Firebase Hosting: firebase init hosting -> firebase deploy

Pastikan internet aktif (library Firebase dimuat dari server Google).
