<div align="center">

# ⚖️ Tasnif

### Belgeler yerini bulsun.

**UYAP’tan indirdiğiniz belgeleri tek tek klasörlemekle uğraşmayın.**  
Tasnif; mahkeme/kurum, dosya numarası, belge türü ve dava dosyası ilişkisini bilgisayarınızda analiz eder, doğru klasörü önerir ve **yalnız siz onaylarsanız** düzenler.

![Version](https://img.shields.io/badge/version-v0.7.2%20Beta-555?style=flat-square)
![macOS](https://img.shields.io/badge/macOS-Apple%20Silicon-000?style=flat-square&logo=apple&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-x64-0078D4?style=flat-square&logo=windows&logoColor=white)
![Local](https://img.shields.io/badge/çalışma-yerel-success?style=flat-square)

</div>

---

## ⬇️ İndir

| 🪟 Windows | 🍎 macOS |
|---|---|
| **Windows x64** | **Apple Silicon (M1/M2/M3/M4 ve sonrası)** |
| [**Tasnif v0.7.2 Beta — Windows'u İndir**](https://github.com/raciyuksekbas-hub/Tasnif-Releases/releases/download/v0.7.2/Tasnif.Setup.0.7.2.exe) | [**Tasnif v0.7.2 Beta — macOS'u İndir**](https://github.com/raciyuksekbas-hub/Tasnif-Releases/releases/download/v0.7.2/Tasnif-0.7.2-arm64.dmg) |

> **Beta sürümüdür.** Önemli belgelerde işlem öncesinde Tasnif’in önerdiği hedefi kontrol etmenizi rica ederim.

---

## Tasnif ne yapar?

Gün içinde UYAP’tan onlarca belge indiriyoruz. Bir süre sonra masaüstü ve İndirilenler klasörü; dava dilekçeleri, tensip zaptları, kararlar, bilirkişi raporları, UDF’ler, PDF’ler ve taranmış belgelerle doluyor.

**Tasnif bu işi mümkün olduğunca otomatikleştirir:**

- 📂 Mahkeme veya kurumu tespit eder.
- 🔎 Esas/dosya numarasını belirler.
- 📄 Belge türünü anlamaya çalışır.
- 🧩 Aynı dava dosyasına ait belgeleri ilişkilendirir.
- 🗃️ Mevcut dava klasörünü bulur veya güvenliyse yenisini önerir.
- ⚖️ İstinaf/temyiz belgelerini mümkün olduğunda ana dava dosyasıyla ilişkilendirir.
- ✅ Dosyaları **siz onaylamadan taşımaz**.
- ↩️ Yapılan düzenleme işlemleri geri alınabilir.

---

## Nasıl çalışır?

### 1. Belgeleri ekleyin
PDF, UDF, DOCX, DOC, TIF/TIFF, JPG/JPEG belgelerinizi Tasnif’e bırakın.

### 2. Tasnif analiz etsin
Mahkeme/kurum, dosya numarası, belge türü ve ilgili dava dosyası için elindeki güvenilir bilgileri birlikte değerlendirir.

### 3. Öneriyi kontrol edin
Tasnif size hedef klasörü ve yapılacak işlemi gösterir. Gerçek bir belirsizlik varsa karar vermenizi ister.

### 4. Siz onaylayın, Tasnif uygulasın
Fiziksel dosya taşıma işlemi yalnız kullanıcı onayından sonra yapılır. Gerekirse işlem geri alınabilir.

> **Temel yaklaşım:** Algıla → Öner → İnsan onaylasın → Uygula.

---

## 🔐 Belgeleriniz sizde kalır

Tasnif’in özellikle hukuk pratiği için tasarlanmasının temel nedenlerinden biri **yerel çalışma** ilkesidir.

- 🤖 Yapay zekâ servisi kullanılmaz.
- 🔌 Harici API gerekmez.
- ☁️ Belgeler cloud’a yüklenmez.
- 🌐 Belge içeriği uzak bir sunucuya gönderilmez.
- 💻 Analiz bilgisayarınızda gerçekleştirilir.

**Dosyalarınız bilgisayarınızdan çıkmadan tasnif edilir.**

---

## Desteklenen belge türleri

`UDF` · `PDF` · `DOCX` · `DOC` · `TIF` · `TIFF` · `JPG` · `JPEG`

Bazı taranmış veya bozuk belgelerde içerik okunamayabilir. Tasnif, güvenilir biçimde karar veremediği durumlarda otomatik varsayım yapmak yerine kullanıcı kontrolünü tercih eder.

---

## 🧪 v0.7.2 Beta

> **Windows kullanıcıları v0.7.2 kullanmalıdır.** v0.7.0 ve v0.7.1 Windows paketlerinde uygulama açılmıyordu; ayrıca v0.7.1 kurulumu bazı bilgisayarlarda hiç tamamlanmıyordu. v0.7.2 her ikisini de giderir.

Bu sürüm, Tasnif'in **belge içeriğinden dosya kimliği çıkarma** yeteneğini ve **yerel OCR**'ı belirgin biçimde güçlendirir.

**v0.7.0 ile gelen başlıca değişiklikler:**
- Mahkeme/kurum, dosya numarası, taraflar, belge türü ve tarih belgenin **içeriğinden** çok daha güvenilir çıkarılır.
- **Farklı açık esas numaraları ayrı dosyalardır** (ör. 2019/1454, 2022/987, 2024/321) ve ayrı klasörlerde tutulur; aynı taraf adı bunları birleştirmez.
- **Taranmış (yalnız görüntü) PDF** sayfaları cihazınızda OCR'dan geçirilir; **TIF/TIFF ve JPG/JPEG** belgeler yerel OCR ile okunur. Türkçe model uygulamayla birlikte gelir, **internet gerekmez**.
- `evrak_*` gibi anlamsız UYAP adlarında, içerikten güvenilir tür/tarih bulunduğunda **anlamlı dosya adı** önerilir.
- Belirsiz belgeler yanlış yönlendirilmek yerine **incelemeye** bırakılır; okunamayanlar **İşlenemedi** olarak işaretlenir.
- 950 belgelik kabul testi: **920 otomatik · 20 inceleme · 10 işlenemedi · 0 yanlış yönlendirme.**

### macOS
- Apple Silicon / arm64 içindir.
- Intel Mac sürümü bu pakete dahil değildir.
- Paket Apple Developer ID ile imzalanmış/notarize edilmiş **değildir** (ücretsiz dağıtım). İlk açılışta macOS Gatekeeper “geliştirici doğrulanamadı” uyarısı görülebilir — bu normaldir.
- DMG’yi açıp `Tasnif.app` dosyasını **Uygulamalar** klasörüne sürükleyin.
- İlk açılışta uygulamaya **sağ tık → Aç** deyip bir kez onaylayın.

### Windows
- Windows x64 içindir.
- Kurulum paketi henüz code-signed değildir. Microsoft SmartScreen uyarısı görülebilir.
- Uyarı halinde **Ek bilgi → Yine de çalıştır** seçeneği kullanılabilir.

Dosya bütünlüğünü doğrulamak isteyenler için: [**SHA256SUMS.txt**](https://github.com/raciyuksekbas-hub/Tasnif-Releases/releases/download/v0.7.2/SHA256SUMS.txt)

---

## Meslektaşlarımdan Bir Ricam Var

Kıymetli meslektaşlarım,

Ben yazılımcı değilim. Yalnızca yapay zekâ kullanmayı seven; vibe coding (sezgisel yazılım/yazılımsama) yöntemiyle, yani geliştiricilerin tek tek kod satırları yazmak yerine kendi anadillerinde ne yapmak istediklerini yapay zekâya anlatarak yazılım geliştirdiği yeni nesil yaklaşımdan yararlanıp kendimin ve meslektaşlarımın işine yarayacak araçlar üretmeye çalışan bir hukukçuyum.

Bu nedenle Tasnif'in hataları, eksikleri veya geliştirilmesi gereken yönleri olabilir. Uygulamayı kullandıkça karşılaştığınız sorunları, dileklerinizi, önerilerinizi ve eleştirilerinizi benimle paylaşırsanız, Tasnif'i birlikte daha iyi bir hale getirebiliriz.

Uygulamayı sizlere ücretsiz olarak sunuyorum. Bunun karşılığında tek beklentim; beni yetiştiren müteveffa anneannem Cemile Salman’ın aziz ruhu ve hatırası için, kendi inancınız çerçevesinde bir dua etmenizdir.

Sevgiler,  
Raci

---

## Uygulamanın Temel Prensiplerinden Bir Tanesi

**Geliştirdiğim uygulamalar yerel olarak çalışan masaüstü uygulamalarıdır. Kullanım verileri, telemetri, analitik veriler, belge içerikleri veya diğer kullanıcı verileri bana ya da üçüncü kişilere gönderilmez; merkezi olarak toplanmaz, saklanmaz veya işlenmez. Uygulamaların temel işlevleri ve veri işleme süreçleri kullanıcının kendi cihazında gerçekleşir.**

---

## 💬 Geri bildirim

📧 **raci@yuksekbas.av.tr**

Olumlu veya olumsuz, birkaç cümlelik geri bildirim bile uygulamanın gelişmesine ciddi katkı sağlar.

---

<div align="center">

### ⚖️ Tasnif
**UYAP’tan indirin. Tasnif etsin. Belgeler yerini bulsun.**

</div>
