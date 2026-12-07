# Veresiye Takip

Küçük işletmeler (bakkal, market, esnaf) için **borç ve tahsilat takip** programı. Kurulum gerektirmez: tek bir `.exe` dosyasıdır, veriler yanındaki yerel bir SQLite dosyasında tutulur. İnternet bağlantısı veya hesap gerekmez.

> Sürüm 1.0 · Windows 10/11 · Go + [Wails](https://wails.io) + SQLite

## Özellikler

- **Müşteri ve bakiye takibi:** Müşteri ekleme, düzenleme, silme. Borçlu müşteriler ve toplam alacak ana ekranda görünür.
- **Veresiye ve tahsilat kaydı:** Tutarlar kuruş hassasiyetinde (`int64`) saklanır, yuvarlama hatası olmaz.
- **Türkçe tutar girişi:** Binlik ayracı **nokta**, ondalık ayracı **virgül**: `1.250,50`. Belirsiz girişler (`125.50`) yanlış kaydedilmek yerine reddedilir.
- **Ayarlanabilir ondalık basamak:** *Ayarlar* ekranından 0, 1 veya 2 basamak seçilir.
- **Düzenleme ve silme:** Hareket düzenlenebilir; düzenlenen satırda "düzenlendi" etiketine tıklayınca eski değerler görülür.
- **Silinen Kayıtlar:** Silinen hareket bakiyeden düşer ama kaybolmaz; ayrı bir bölümde (üst çubuktaki *Silinen Kayıtlar*) saklanır ve değiştirilemez.
- **Müşteri hesap ekstresi:** Seçili müşterinin ekstresi yazdırılır veya PDF olarak kaydedilir (`Ctrl+P`).
- **PIN / parola kilidi (isteğe bağlı):** Uygulama açılışında ve `Ctrl+L` ile kilitlenir. Art arda hatalı denemede bekleme süresi uygulanır.
- **Yedekleme ve geri yükleme:** Tek tıkla `.zip` yedek; doğrulamalı, geri alınabilir geri yükleme.
- **Türkçe arama:** İ/ı, Ş, Ğ gibi harflere duyarlı müşteri araması.

## Kullanım

1. [Releases] bölümünden `veresiye-takip.zip` dosyasını indirin.
2. Dosyayı istediğiniz bir klasöre dosyayı çıkartın ve veresiye-takip.exe dosyasını çalıştırın. Veritabanı (veresiye.db) otomatik oluşturulur. Kurulum yoktur.
3. İlk açılışta veritabanı (`veresiye.db`) otomatik oluşturulur.

> **Windows uyarısı:** Dosya imzalı olmadığı için SmartScreen "Windows bilgisayarınızı korudu" uyarısı gösterebilir. *Ek bilgi → Yine de çalıştır* ile açabilirsiniz.
>
> Program Windows'un yerleşik **WebView2** bileşenini kullanır (Windows 10/11'de hazır gelir).

### Verilerim nerede?

- Veritabanı **exe ile aynı klasörde** `veresiye.db` adıyla tutulur (taşınabilir kullanım).
- Klasör yazılamıyorsa (ör. `C:\Program Files`) `%AppData%\VeresiyeTakip\` kullanılır.
- **Yedek almak için** programı değil, *Yedekleme → Yedek Al* menüsünü kullanın. Çalışırken `veresiye.db` dosyasını elle kopyalamayın.
- *Yedekleme → Veritabanı Klasörünü Aç* dosyanın yerini gösterir.

### Tutar nasıl girilir?

| Yazdığınız | Kaydedilen |
|---|---|
| `250` | 250,00 ₺ |
| `1.250` | 1.250,00 ₺ |
| `1.250,50` | 1.250,50 ₺ |
| `125.50` | reddedilir (nokta binlik ayracıdır) |

### Silme nasıl çalışır?

- **Hareketi sil:** Kayıt bakiyeden düşer ve *Silinen Kayıtlar* bölümüne taşınır; veritabanından kalıcı silinmez.
- **Müşteriyi sil:** Müşteri, tüm hareketleri ve düzenleme geçmişiyle onay sonrası **kalıcı** silinir.

## Kısayollar

| Kısayol | İşlev |
|---|---|
| `Ctrl+N` | Yeni müşteri |
| `Ctrl+F` | Müşteri ara |
| `F5` | Listeyi yenile |
| `Ctrl+P` | Seçili müşteri ekstresi |
| `Ctrl+S` | Yedek al |
| `Ctrl+L` | Uygulamayı kilitle |
| `F1` | Kullanım kılavuzu |
| `Ctrl+Q` | Çıkış |

## Güvenlik notları

- PIN, **PBKDF2-SHA256** (120.000 iterasyon) ile saklanır ve kilit uygulama içinde uygulanır.
- **Veritabanı dosyasının kendisi şifrelenmez.** Dosyaya erişimi olan biri içeriğini okuyabilir; bilgisayarınızı ve yedeklerinizi buna göre koruyun.
- Yedek dosyaları da şifresizdir.
- Veritabanı, defter bütünlüğünü korur: silinen kayıtlar değiştirilemez, hareketler doğrudan kalıcı silinemez, düzenlemeler geçmişe yazılır.
