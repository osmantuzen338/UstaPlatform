# Proje: UstaPlatform - Şehrin Uzmanlık Platformu

[cite_start]Bu proje, Nesne Yönelimli Programlama (NYP) ve İleri C# dersi kapsamında geliştirilmiştir[cite: 2]. [cite_start]Arcadia şehrindeki uzmanları (tesisatçı, elektrikçi vb.) vatandaşların talepleriyle eşleştiren dinamik ve genişletilebilir bir platform simülasyonudur[cite: 3, 5, 6].

## 1. Kurulum ve Çalıştırma

Proje, Visual Studio 2022 ve .NET 8.0 ortamında geliştirilmiştir. Çalıştırmak için aşağıdaki adımlar izlenmelidir:

1.  **Projeyi Derleme:** Visual Studio'da çözümü açtıktan sonra üst menüden **Build -> Build Solution** (Oluştur -> Çözümü Derle) seçeneği ile tüm projeleri derleyin.
2.  **Eklenti DLL'ini Kopyalama:**
    * `UstaPlatform.Pricing.Rules/bin/Debug/net8.0` klasörü altındaki `UstaPlatform.Pricing.Rules.dll` dosyasını kopyalayın.
    * `UstaPlatform.App/bin/Debug/net8.0` klasörü altına gidin. Burada `plugins` adında bir klasör oluşturun (eğer yoksa).
    * Kopyaladığınız `.dll` dosyasını bu `plugins` klasörünün içine yapıştırın.
3.  **Uygulamayı Çalıştırma:** Visual Studio'da `UstaPlatform.App` projesini başlangıç projesi olarak ayarlayın ve `F5` tuşu veya yeşil 'Play' butonu ile çalıştırın.

## 2. Tasarım Kararları ve Mimari

Proje, SOLID prensiplerine uygun, esnek ve genişletilebilir bir mimari hedefiyle tasarlanmıştır.

### A. SOLID Prensipleri

* [cite_start]**Tek Sorumluluk Prensibi (SRP):** Sorumluluklar farklı projelere ve sınıflara ayrılmıştır[cite: 18].
    * `UstaPlatform.Domain`: Sadece temel varlıkları (Usta, Talep vb.) içerir.
    * `UstaPlatform.Infrastructure`: Fiyatlama motoru gibi altyapısal servisleri barındırır.
    * `UstaPlatform.Pricing.Contracts`: Eklenti mimarisinin sözleşmesi olan `IPricingRule` arayüzünü tanımlar.
    * `UstaPlatform.Pricing.Rules`: Somut fiyat kurallarını içerir.
    * `UstaPlatform.App`: Ana uygulamayı ve iş akışını yönetir.

* **Açık/Kapalı Prensibi (OCP) - EN KRİTİK PRENSİP:** Projenin en temel tasarım kararı bu prensibe dayanır. [cite_start]Fiyatlama mekanizması, yeni kurallar eklendiğinde ana kodun değiştirilmesine kapalı, ancak yeni kurallarla genişletilmeye açıktır[cite: 17]. Bu, aşağıda açıklanan Plug-in Mimarisi ile sağlanmıştır.

* **Bağımlılıkların Tersine Çevrilmesi (DIP):** Üst seviye modül olan `PricingEngine`, somut kural sınıflarına (`HaftasonuEkUcretiKurali` vb.) doğrudan bağımlı değildir. [cite_start]Bunun yerine, soyut bir `IPricingRule` arayüzüne bağımlıdır[cite: 19]. Bu, motorun, hangi kuralın geldiğini bilmeden tüm kuralları çalıştırabilmesini sağlar.

### B. Plug-in (Eklenti) Mimarisi

[cite_start]Projenin en teknik kısmı olan dinamik fiyatlama, bir eklenti mimarisi üzerine kurulmuştur[cite: 28]. [cite_start]Bu mimari, sisteme yeni fiyat kurallarının, ana uygulama yeniden derlenmeden, sadece yeni bir `.dll` dosyası eklenerek dahil edilmesine olanak tanır[cite: 17, 29].

**Çalışma Mantığı:**

1.  [cite_start]**Kontrat (`IPricingRule`):** `UstaPlatform.Pricing.Contracts` projesinde yer alan `IPricingRule` arayüzü, sisteme eklenecek tüm fiyat kurallarının uyması gereken bir sözleşme tanımlar[cite: 31]. [cite_start]Her kural bu arayüzü uygulamak zorundadır[cite: 32].
2.  [cite_start]**Motor (`PricingEngine`):** `UstaPlatform.App` başladığında, `PricingEngine` sınıfı kendisine belirtilen `plugins` klasörünü tarar[cite: 33].
3.  **Yansıma (Reflection):** Motor, bu klasördeki tüm `.dll` dosyalarını C#'ın `Reflection` yeteneği ile çalışma zamanında yükler.
4.  [cite_start]**Kural Tespiti:** Yüklenen her `.dll`'in içinde `IPricingRule` arayüzünü uygulayan sınıfları arar[cite: 33].
5.  **Kural Aktivasyonu:** Bulduğu her kural sınıfından bir nesne oluşturur (`Activator.CreateInstance`) ve bunları kendi içindeki listeye ekler.
6.  [cite_start]**Hesaplama:** Fiyat hesaplama zamanı geldiğinde, motor bu listedeki tüm kuralları sırayla çalıştırarak toplam fiyatı oluşturur[cite: 34].

Bu tasarım sayesinde, "Sadık Müşteri İndirimi" gibi yepyeni bir kural eklemek için tek yapmamız gereken, `IPricingRule`'u uygulayan yeni bir sınıf yazmak, bunu kendi projesinde derlemek ve ortaya çıkan `.dll`'i `plugins` klasörüne bırakmaktır.

## 3. Kısa Demo Akışı (Konsol Çıktısı)

Aşağıdaki çıktı, hafta sonuna denk gelen acil bir talep senaryosunun çalıştırılmasıyla elde edilmiştir. [cite_start]Uygulama, `plugins` klasörüne bırakılan `UstaPlatform.Pricing.Rules.dll` içindeki iki kuralı (`Hafta Sonu Ek Ücreti` ve `Acil Çağrı Ücreti`) otomatik olarak bulmuş ve fiyat hesaplamasına dahil etmiştir[cite: 43].

```
UstaPlatform Simulasyonu Başladı!
=================================
Eklenti kuralları şu klasörden okunacak: C:\...\UstaPlatform.App\bin\Debug\net8.0\plugins

LÜTFEN USTA PLATFORM.PRICING.RULES.DLL DOSYASINI BU KLASÖRE KOPYALAYIN!
Kopyaladıktan sonra devam etmek için bir tuşa basın...

-> Kural yüklendi: Hafta Sonu Ek Ücreti
-> Kural yüklendi: Acil Çağrı Ücreti

--- Fiyat Hesaplanıyor: 1a2b3c4d-.... ---
Temel Fiyat: 250,00 ₺
- Uygulanan Kural: 'Hafta Sonu Ek Ücreti', Etki: 75,00 ₺
- Uygulanan Kural: 'Acil Çağrı Ücreti', Etki: 150,00 ₺
Nihai Fiyat: 475,00 ₺
------------------------------------

İş Emri Son Fiyatı: 475,00 ₺

Simulasyon bitti. Çıkmak için bir tuşa basın.
```