# Enchanted Labyrinth Odyssey EN / TR

(Scroll down for the Turkish version / Türkçe sürüm için aşağı kaydırın)

## EN - English Version

An interactive 2D puzzle game designed to enhance cognitive skills, problem-solving and spatial awareness. This project was developed as a comprehensive assignment for the Computer Programming II (BM102) course at Gazi University. Players are challenged to navigate a mystical maze, overcoming puzzles to reach the exit before time runs out.

### ✨ Key Features & Technologies

*   **Progressive Difficulty:** The game features three uniquely themed worlds (Hogwarts, Asgard and Avatar) that span six distinct levels, ranging from easy to hard.
*   **User Authentication:** Includes fully functional registration and login screens. For enhanced security, user passwords are hashed and salted.
*   **Custom Mechanics:** Utilizes Unity's `BoxCollider2D` to prevent players from moving out of bounds and `Rigidbody2D` with a zero gravity scale for controlled, top-down movement.
*   **Tech Stack:** Developed using the Unity engine and C# for the frontend. The backend is powered by PHP, MySQL and MAMP for local server management.

### 🚀 Setup & Installation

To run this project locally, you must set up the backend environment:
1.  Install MAMP to configure a local Apache and MySQL server environment.
2.  In MAMP preferences, configure the Apache and Nginx ports to `80` to ensure standard routing.
3.  Open phpMyAdmin via MAMP and create a new database named `unityaccess`. Inside this database, create a table named `gameplayers` to store user credentials (id, username, hash, salt).
4.  Navigate to your MAMP directory, find the `htdocs` folder, and create a folder named `sqlconnect`. Place the `register.php` and `login.php` scripts inside this folder.
5.  Open the project in Unity and run the game.

### 👥 Team & Roles

*   **Dafina Peci:** Backend Developer & Database Manager
*   **Ecenur Sarıkaya:** UI Developer
*   **Roujina Ghasemi:** Game Developer & Designer
*   **Sama Orujova:** Game Developer & Designer

### 🔗 Media & Links
*   [Gameplay Demo Video](https://youtu.be/8R4VBheaVVo)

## TR - Türkçe Sürüm

Bilişsel becerileri, problem çözme yeteneğini ve mekânsal farkındalığı geliştirmek için tasarlanmış 2D etkileşimli bir bulmaca oyunudur. Bu proje, Gazi Üniversitesi Bilgisayar Programlama II (BM102) dersi kapsamında kapsamlı bir ödev olarak geliştirilmiştir. Oyuncular, süre dolmadan çıkışa ulaşmak için mistik bir labirentte gezinmeli ve bulmacaları aşmalıdır.

### ✨ Temel Özellikler ve Teknolojiler

*   **Artan Zorluk Seviyeleri:** Oyun, kolaydan zora doğru sıralanan altı farklı seviyeye yayılan üç farklı temalı dünya (Hogwarts, Asgard ve Avatar) içerir.
*   **Kullanıcı Kimlik Doğrulaması:** Tamamen işlevsel kayıt olma (Sign Up) ve giriş yapma (Login) ekranları içerir. Gelişmiş güvenlik için kullanıcı şifreleri tuzlanmış (salted) ve karma (hashed) hale getirilmiştir.
*   **Özel Mekanikler:** Karakterin oyun alanı dışına çıkmasını önlemek için Unity'nin `BoxCollider2D` özelliği ve kontrollü hareket sağlamak için yerçekimi (gravity scale) sıfır olarak ayarlanmış `Rigidbody2D` bileşeni kullanılmıştır.
*   **Kullanılan Teknolojiler:** Ön yüz (frontend) için Unity oyun motoru ve C# kullanılarak geliştirilmiştir. Arka plan (backend) ise PHP, MySQL ve yerel sunucu yönetimi için MAMP ile desteklenmektedir.

### 🚀 Kurulum ve Çalıştırma

Bu projeyi yerel ortamınızda çalıştırmak için arka plan (backend) ortamını kurmanız gerekir:
1.  Yerel bir Apache ve MySQL sunucu ortamı yapılandırmak için MAMP'ı kurun.
2.  MAMP tercihlerinden, standart yönlendirme sağlamak için Apache ve Nginx portlarını `80` olarak ayarlayın.
3.  MAMP üzerinden phpMyAdmin'i açın ve `unityaccess` adında yeni bir veritabanı oluşturun. Bu veritabanı içinde, kullanıcı kimlik bilgilerini (id, username, hash, salt) depolamak için `gameplayers` adında bir tablo oluşturun.
4.  MAMP dizininize gidin, `htdocs` klasörünü bulun ve içine `sqlconnect` adında bir klasör oluşturun. `register.php` ve `login.php` scriptlerini bu klasörün içine yerleştirin.
5.  Projeyi Unity'de açın ve oyunu çalıştırın.

### 👥 Ekip ve Roller

*   **Dafina Peci:** Backend Geliştiricisi ve Veritabanı Yöneticisi
*   **Ecenur Sarıkaya:** UI (Kullanıcı Arayüzü) Geliştiricisi
*   **Roujina Ghasemi:** Oyun Geliştiricisi ve Tasarımcısı
*   **Sama Orujova:** Oyun Geliştiricisi ve Tasarımcısı

### 🔗 Medya ve Bağlantılar
*   [Oyun İçi Oynanış Videosu](https://youtu.be/8R4VBheaVVo)
