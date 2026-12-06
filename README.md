<div align="center">

# ⚖️ Tasnif

### Belgeler yerini bulsun.

**UYAP’tan indirdiğiniz belgeleri tek tek klasörlemekle uğraşmayın.**  
Tasnif; mahkeme/kurum, dosya numarası, belge türü ve dava dosyası ilişkisini bilgisayarınızda analiz eder, doğru klasörü önerir ve **yalnız siz onaylarsanız** düzenler.

![Dağıtım](https://img.shields.io/badge/dağıtım-geçici%20olarak%20durduruldu-b60205?style=flat-square)
![macOS](https://img.shields.io/badge/macOS-Apple%20Silicon-000?style=flat-square&logo=apple&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-x64-0078D4?style=flat-square&logo=windows&logoColor=white)
![Local](https://img.shields.io/badge/çalışma-yerel-success?style=flat-square)

</div>

---

## ⚠️ Dağıtım geçici olarak durduruldu

**Tasnif'in tüm sürümlerinin indirilmesi geçici olarak durdurulmuştur.**

Bağımsız bir kod incelemesinde, bazı belgelerin yanlış dava klasörüne önerilmesine yol açabilecek kritik sınıflandırma hataları ve yerel kayıt dosyalarıyla ilgili bir gizlilik riski tespit edildi. Düzeltmeler tamamlanıp doğrulanana kadar indirme sunulmayacaktır. **Düzeltilmiş bir sürüm henüz yayımlanmamıştır;** yayımlandığında bu sayfada duyurulacaktır.

### Yerel kayıt dosyaları hakkında

Tasnif'in bazı sürümleri bilgisayarınızda, yalnız yerel olarak, belge dosya yollarını ve dosya adlarını içerebilen kayıt dosyaları oluşturdu:

- **Tüm sürümler:** `error.log` (beklenmeyen hata kayıtları; hata ayrıntısında dosya yolu bulunabilir)
- **Yalnız v0.9.1-beta.1:** ek olarak `approval-trace.log` ve `diagnostics-local` klasörü

İncelenen kaynak kodda bu kayıtları bilgisayarınızdan dışarı gönderen bir işlev bulunmadı ve üçüncü kişilere aktarıldığına dair bir bulgu tespit edilmedi. Bu, dosyaların hiçbir şekilde kopyalanmadığının kesin kanıtı değildir; örneğin kullandığınız yedekleme veya eşitleme araçları bu klasörü kopyalamış olabilir.

### Mevcut kullanıcılar için öneri

1. Önemli belgelerde Tasnif'in önerdiği hedef klasörü işlemden önce mutlaka kendiniz kontrol edin ya da kullanmayı geçici olarak bırakın.
2. Kayıtları silmek isterseniz önce Tasnif'i kapatın, ardından şu klasörü açın:
   - macOS: Finder'da **Git → Klasöre Git** (⇧⌘G) ile `~/Library/Application Support/Tasnif`
   - Windows: Dosya Gezgini adres çubuğuna `%APPDATA%\Tasnif`
3. Bu klasörde **yalnız** şu öğeleri silin: `error.log`, `approval-trace.log`, `diagnostics-local` klasörü.
   Diğer dosyalara (ör. `matters.json`, `matter-targets.json`, `operation-history.jsonl`) **dokunmayın**; bunlar dava eşleştirmeleriniz ve işlem geçmişinizdir.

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
