# React Projelerim

[![CI](https://github.com/Ssnrgz/react-projelerim/actions/workflows/ci.yml/badge.svg)](https://github.com/Ssnrgz/react-projelerim/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

Bu depo, React, Vite ve Tailwind CSS kullanılarak geliştirilmiş kişisel takip uygulamalarını içermektedir. Projeler, verileri tarayıcının yerel depolama alanında (LocalStorage) tutarak oturumlar arası veri kalıcılığı sağlar.

## İçindeki Projeler

### 1. 📚 Dijital Kütüphanem (`book-tracker-app`)
Okuduğunuz veya okumayı planladığınız kitapları takip edebileceğiniz bir dijital kütüphane uygulaması.

**🔗 Canlı Demo:** https://react-projelerim.vercel.app/

<img width="1850" height="954" alt="Screenshot from 2026-10-16 00-50-17" src="https://github.com/user-attachments/assets/e3793c2b-166e-404e-97e0-24733ec8c510" />
<img width="1850" height="954" alt="Screenshot from 2026-10-16 00-50-24" src="https://github.com/user-attachments/assets/ff924bd9-070e-4da9-817e-fd46074fbfa5" />

- **Özellikler:**
  - **Sekmeli Arayüz:** "📚 Kütüphanem" ve "👤 Profilim" sekmeleri arasında kolay geçiş.
  - **Kütüphanem Sekmesi:** Yeni kitap ekleme, liste üzerinden kitap arama, düzenleme, silme ve okuma durumu güncelleme.
  - **Profilim Sekmesi:**
    - Okunan kitap sayısı, aktif okunan kitaplar ve toplam okunan sayfa istatistikleri.
    - Özelleştirilebilir profil adı.
  - **Beğenilen Alıntılar Alanı:**
    - Kitaplardan unutulmaz cümleleri ve alıntıları kaydetme.
    - Kütüphanedeki kitaplardan veya serbest kitap/yazar ismiyle alıntı ekleme, sayfa ve kategori belirtme.
    - Alıntılar arasında arama yapma ve tek tıkla panoya kopyalama.
  - **Okuma Dağılımı Grafiği:** Kitapların durumuna göre dinamik pasta grafik.
---

### 2. 💼 İş Başvurusu Takip Sistemi (`job-tracker`)
İş arama sürecinizi kolaylaştırmak ve yaptığınız başvuruları düzenli bir şekilde takip edebilmek için tasarlanmış uygulama.

**🔗 Canlı Demo:** https://react-projelerim-28qp.vercel.app/

<img width="1847" height="967" alt="screenshot" src="https://github.com/user-attachments/assets/499cdd99-9613-4027-9204-6a988794f1ec" />


- **Özellikler:**
  - Yeni iş başvurusu ekleme (Şirket, Pozisyon, Başvuru Tarihi).
  - Başvuru durumlarını anlık güncelleme (Bekliyor, Mülakat Sürecinde, Reddedildi, Kabul Edildi).
  - Şirket veya pozisyon bazlı arama yapma yeteneği.
  - Başvuru sonuçlarının pasta grafik üzerinde istatistiksel dağılımı.
  - Hızlı ekleme ve silme işlemleri.

---

## Teknolojiler

Her iki proje de modern web geliştirme standartlarına uygun olarak aşağıdaki teknolojilerle oluşturulmuştur:

- **[React](https://react.dev/)**: Kullanıcı arayüzü kütüphanesi.
- **[Vite](https://vitejs.dev/)**: Hızlı ve modern frontend derleme aracı.
- **[Tailwind CSS](https://tailwindcss.com/)**: Hızlı ve esnek stil yazımı için utility-first CSS framework'ü.
- **LocalStorage API**: Veritabanı gerektirmeden verilerin tarayıcı üzerinde kalıcı olarak saklanması.

---

## Kurulum ve Çalıştırma

Projeleri kendi bilgisayarınızda çalıştırmak için aşağıdaki adımları izleyebilirsiniz.

1. Depoyu bilgisayarınıza indirin veya klonlayın.
2. Terminal üzerinden çalıştırmak istediğiniz projenin klasörüne girin:
   ```bash
   # Dijital Kütüphane için:
   cd book-tracker-app
   
   # veya İş Başvurusu Takip Sistemi için:
   cd job-tracker
   ```
3. Gerekli bağımlılıkları yükleyin:
   ```bash
   npm install
   ```
4. Geliştirme sunucusunu başlatın:
   ```bash
   npm run dev
   ```
5. Terminalde beliren yerel bağlantı adresine (genellikle `http://localhost:5173`) tıklayarak uygulamayı tarayıcınızda açın.

---

## Veri Gizliliği ve Güvenliği

Bu uygulamalar, **tamamen yerel çalışacak şekilde** tasarlanmıştır. Verilerinizin gizliliği ve güvenliği şu prensiplere dayanır:
- **Yerel Depolama (Local Storage):** Eklediğiniz tüm kitaplar ve iş başvuruları yalnızca kendi cihazınızın (telefon veya bilgisayar) tarayıcı belleğinde saklanır.
- **Sunucu Bağlantısı Yoktur:** Verileriniz hiçbir şekilde uzak bir sunucuya, veritabanına veya üçüncü parti bir bulut hizmetine aktarılmaz. 
- **Tam Kontrol:** Tarayıcı geçmişinizi veya site verilerinizi temizlediğinizde, uygulamaya girdiğiniz veriler de tamamen silinir.
- **Güvenlik:** Veriler sadece cihazınıza fiziksel erişimi olan ve aynı tarayıcıyı kullanan kişiler tarafından görüntülünebilir. Kişisel verilerinizin başkaları tarafından internet üzerinden erişilmesi mümkün değildir.

---

---

## Geliştirme

Her uygulama kendi klasöründe bağımsızdır:

```bash
cd book-tracker-app   # veya job-tracker
npm ci
npm run dev           # geliştirme sunucusu
npm run lint          # oxlint
npm run build         # üretim derlemesi (dist/)
```

Her PR'da GitHub Actions iki uygulama için de `lint` ve `build` çalıştırır.

## Lisans

[MIT](LICENSE)
