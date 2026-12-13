# 🔄 Kelime Değiştirici

Metinler içerisindeki belirli kelimeleri veya karakterleri hızlıca bulup yenileriyle değiştirmenizi sağlayan, bulut tabanlı (Neon PostgreSQL) dinamik sürüm kontrolüne sahip masaüstü uygulamasıdır.

Proje, farklı kullanım alışkanlıklarına hitap edebilmek için **Modern (Arayüzlü)** ve **Terminal (Konsol)** olmak üzere iki ayrı sürüm halinde geliştirilmiştir.

---

## 🖥️ Sürümler

### 1. Kelime Değiştirici Modern (`Kelime Değiştirici Modern.exe`)
Tkinter ile tasarlanmış, koyu tema (Dark Mode) destekli grafiksel kullanıcı arayüzüne (GUI) sahip sürümdür.
* **Kullanıcı Dostu Arayüz:** Uzun metinleri rahatça yapıştırıp düzenleyebileceğiniz çok satırlı metin kutuları.
* **Tek Tıkla Kopyalama:** Düzenlenen yeni metni doğrudan panoya kopyalama butonu.
* **Dinamik Sürüm Etiketi:** Sağ üst köşede bulunan sürüm göstergesi üzerinden buluttaki güncel sürümü görüntüleme ve yönetici şifresiyle uzaktan güncelleme imkânı.
* **Arka Plan İşlemleri:** Veritabanı bağlantıları arayüzü dondurmadan arka planda (`threading`) gerçekleştirilir.

### 2. Kelime Değiştirici Terminal (`Kelime Değiştirici Terminal.exe`)
Hızlı işlemler ve düşük kaynak tüketimi için tasarlanmış, komut satırı (CMD) tabanlı klasik sürümdür.
* **Hızlı ve Hafif:** Görsel arayüz yükü olmadan doğrudan klavye üzerinden seri işlem yapma imkânı.
* **Animasyonlu Akış:** Özel açılış ve kapanış ekranı animasyonları.
* **Gizli Yönetici Modu:** Metin giriş ekranında gizli komut girilerek şifre doğrulamasıyla bulut veritabanındaki sürüm bilgisini güncelleyebilme.

---

## ✨ Ortak Özellikler
* **Bulut Sürüm Kontrolü:** Uygulama açılışında Neon (PostgreSQL) veritabanına bağlanarak en güncel sürüm bilgisini otomatik olarak çeker.
* **Çevrimdışı Çalışma Desteği:** İnternet bağlantısı olmadığında program hata verip kapanmaz; otomatik olarak çevrimdışı moda geçerek çalışmaya devam eder.
* **Kurulum Gerektirmez (Portable):** Tek parça `.exe` dosyası olarak paketlenmiştir; Python veya ek kütüphane kurulumu gerektirmeden doğrudan çalıştırılabilir.

---

## 🚀 Kurulum ve Kullanım

1. Deponun **Releases** (Sürümler) bölümünden ihtiyacınıza uygun olan `.exe` dosyasını indirin:
   * Görsel arayüz için: `Kelime Değiştirici Modern.exe`
   * Komut satırı için: `Kelime Değiştirici Terminal.exe`
2. İndirdiğiniz dosyaya çift tıklayarak doğrudan çalıştırın.

---

## 🛠️ Kullanılan Teknolojiler
* **Python 3**
* **Tkinter** (Modern GUI sürümü için)
* **PostgreSQL / Neon** (Bulut veritabanı yönetimi için `psycopg2`)
* **PyInstaller** (Bağımsız `.exe` paketlemesi için)

---

© 2026 EfeTacev/TMO. Tüm hakları saklıdır.
