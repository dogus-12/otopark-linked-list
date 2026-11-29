# Otopark Takip ve Ücret Hesaplama Sistemi

Çift yönlü dairesel bağlı liste (`Doubly Circular Linked List`) veri yapısı kullanılarak geliştirilmiş konsol tabanlı Java otopark uygulaması.

## Özellikler

- **Araç Girişi (`aracEkle`):** Kapasite kontrolü, boş/mükerrer plaka kontrolü ve saat doğrulaması (`HH:mm`).
- **Araç Çıkışı ve Ücret Hesabı (`aracCikis`):** Giriş-çıkış arasındaki süreyi dakika cinsinden hesaplama (gece yarısını aşan çıkışlar dahil) ve toplam gelire ekleme.
- **Araç Arama (`aracAra`):** Plakaya göre otoparktaki aracı sorgulama.
- **Araç Listeleme (`listele`):** Mevcut araçları ve doluluk oranını yazdırma.
- **Çıkış Geçmişi ve Gelir (`gecmisiYazdir`, `getToplamGelir`):** Çıkış yapan araç kayıtlarını ve toplam geliri görüntüleme.

## Kullanılan Veri Yapısı ve Zaman Karmaşıklığı

Aktif araçlar `head` ve `tail` referanslarına sahip **çift yönlü dairesel bağlı liste** üzerinde tutulur:

| İşlem | Zaman Karmaşıklığı | Açıklama |
| :--- | :--- | :--- |
| Başa araç ekleme (`basaEkle`) | `O(1)` | `head` ve `tail` bağlantıları doğrudan güncellenir. |
| Plakaya göre arama (`dugumBul`) | `O(n)` | En kötü durumda tüm düğümler gezilir. |
| Araç silme (`dugumSil`) | `O(n)` | Önce hedef düğüm bulunur (`O(n)`), ardından `prev`/`next` bağlantıları koparılır (`O(1)`). |
| Mevcut araçları listeleme (`listele`) | `O(n)` | Listedeki tüm düğümler sırayla yazdırılır. |

## Sınıflar

- `otoNode.java`: Araç bilgilerini ve `prev`/`next` düğüm referanslarını tutar.
- `bagliListe.java`: Çift yönlü dairesel bağlı liste operasyonlarını, saat/ücret hesabını, kapasite ve geçmiş yönetimini içerir.
- `uygulama.java`: Menü ve kullanıcı girdilerini yöneten çalıştırılabilir sınıf.
