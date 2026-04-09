# 🏢 Personel Giriş-Çıkış ve Yoklama Takip Otomasyonu

Bu proje, C# ve .NET altyapısı kullanılarak geliştirilmiş, şirket içi personel hareketlerini, mesai başlangıç/bitiş sürelerini ve kullanıcı yetkilendirmelerini yöneten kapsamlı bir masaüstü (WinForms) uygulamasıdır. 

## 🚀 Öne Çıkan Özellikler

* **Rol Bazlı Yetkilendirme (Role-Based Access Control):** Sistem, veritabanından alınan verilere göre kullanıcıları `Admin` veya `Personel` olarak ayırır ve her role özel farklı paneller sunar.
* **Dinamik Mesai Kontrolü:** Personelin işe giriş saatleri otomatik analiz edilir. Saat 08:45'ten sonra yapılan girişler DataGridView üzerinde anında kırmızı renkle vurgulanarak gecikmelerin tespiti kolaylaştırılır.
* **İş Kuralları (Business Logic):** Sisteme "İşe Giriş" kaydı yapılmadan "İşten Çıkış" kaydı yapılamaz. Aynı gün içindeki mükerrer giriş/çıkış kayıtları `CTE (Common Table Expressions)` SQL sorguları ile engellenerek veri güvenliği sağlanmıştır.

## 🛠️ Kullanılan Teknolojiler

* **Dil:** C#
* **Framework:** .NET Framework (Windows Forms)
* **Veritabanı:** MS SQL Server
* **Veri Erişimi:** ADO.NET (`SqlConnection`, `SqlCommand`, `SqlDataAdapter`)

## ⚙️ Kurulum ve Çalıştırma

Projeyi yerel ortamınızda test etmek için:

1. Projeyi bilgisayarınıza indirin veya klonlayın.
2. SQL Server Management Studio (SSMS) üzerinde `Kullanıcı` adında yeni bir veritabanı oluşturun.
3. Proje dizininde bulunan `.sql` uzantılı veritabanı yedeğini SSMS üzerinde çalıştırarak tabloları ve test verilerini içeri aktarın.
4. Kaynak kodlarındaki `conn` (Connection String) yolunu kendi yerel SQL sunucu adınıza göre (örn: `localhost\SQLEXPRESS`) güncelleyin ve projeyi derleyin.

## 🔑 Test Hesapları

Sistemi test etmek için veritabanında yer alan şu örnek hesapları kullanabilirsiniz:

* **Admin Yetkili Hesap:** TC: `123` | Şifre: `123`
* **Standart Personel:** TC: `321` | Şifre: `321`
