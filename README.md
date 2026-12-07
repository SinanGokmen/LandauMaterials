<p align="center">
  <img src="gorseller/logo_koyu.png" alt="LandauMaterials" width="560">
</p>

# LandauMaterials

**Savunma ve havacılık malzemeleri için yapay zekâ destekli formülasyon platformu.**

Daha az deneyle doğru malzemeye ulaşmak istiyoruz. Mühendis ihtiyacını düz cümleyle yazıyor ("120 °C'ye dayanan, alüminyuma yapışan epoksi" gibi), sistem denenmeye değer birkaç formülasyon öneriyor, laboratuvar sonucu da tekrar sisteme dönüyor.

İTÜ'de iki öğrenci olarak bu fikirle TÜBİTAK BiGG (1812) programına başvurduk. Bu repo fikrin kendisini, ilk denememizi ve sunum dosyalarımızı bir arada tutmak için açıldı.

<p align="center">
  <img src="gorseller/tek_sayfa_ozet.png" alt="Tek sayfa özet" width="900">
</p>

---

## Problem

- **Ar-Ge uzun ve pahalı.** Her aday için numune hazırlanıyor, kürleniyor, test ediliyor. Tek bir ürün aylarca sürebiliyor.
- **Bilgi kişilere bağlı.** Hangi bileşenin hangi oranda kullanılacağı çoğu zaman tecrübeyle seçiliyor. Eski deney verisi dağınık dosyalarda kalıyor.
- **Dışa bağımlılık var.** Kritik malzemelerin bir kısmı ithal. Mevcut yazılımlar çoğunlukla bulutta çalışıyor; savunma firmaları formülasyon verisini dışarı yükleyemiyor.

## Ne yapıyoruz

Platformu dört adımlı bir döngü olarak düşünüyoruz:

1. **Hedef** – Mühendis istediği özellikleri yazar (sıcaklık, yapışma, viskozite, iletkenlik vb.).
2. **Ajanlar + modeller** – Formülasyon ajanları isteği parçalara ayırır. Sayıları dil modeli tahmin etmez; ölçülmüş veri ve simülasyonla eğitilmiş modeller tahmin eder.
3. **Öneri** – Tahmini özellikleri ve güven aralığıyla 5–10 aday çıkar.
4. **Test** – Laboratuvar sonucu sisteme geri döner, modeller güncellenir.

### Formülasyon ajanları

| Ajan | Görevi |
|---|---|
| Bileşen seçimi | Reçine, sertleştirici, dolgu, katkı adaylarını belirler |
| Oran optimizasyonu | Çok amaçlı / Bayesçi optimizasyonla oranları ayarlar |
| Proses | Kürleme sıcaklığı, süre gibi proses koşullarını önerir |
| Eleştirmen | Önerileri kurallara, güvenlik ve uyumluluk açısından kontrol eder |
| Deney planlama | Sonraki turda hangi deneyin en çok bilgi kazandıracağını seçer |

Hepsini yerel çalışan bir yönetici dil modeli koordine ediyor. Dil modelinin işi isteği anlamak, görevleri dağıtmak ve sonucu açıklamak. Sayısal tahmin ayrı modellerde.

## Neden yerel ve açık model

Savunma tarafında veri dışarı çıkmıyor. Bu yüzden Qwen gibi açık ağırlıklı modelleri firmanın kendi sunucusunda çalıştırmayı hedefliyoruz. Modeli alana uydurmak için tek bir yöntemle sınırlı kalmayacağız:

- **RAG** – firmanın kendi dokümanları ve deney kayıtlarından bilgi çekme
- **LoRA / QLoRA** – küçük adaptörlerle ince ayar
- **Görev adaptörleri** – her ajan için ayrı adaptör
- **DPO** – mühendis tercihlerine göre hizalama
- **RL (GRPO)** – doğrulanabilir hedeflerle pekiştirme
- **Sürekli ön eğitim** – malzeme literatürüyle ek ön eğitim

LoRA'nın fikri basit: ana ağırlık matrisini dondurup yanına küçük iki matris ekliyoruz.

```
W = W₀ + (α / r) · B · A        r = 16, α = 32
```

Böylece parametrelerin yaklaşık %1'ini eğiterek modeli belirli bir göreve alıştırabiliyoruz.

## İlk deneme: NASA outgassing verisiyle QLoRA

Fikrin çalışıp çalışmadığını görmek için küçük bir deneme yaptık.

- **Model:** Qwen2.5-1.5B, QLoRA (r=16, α=32, eğitilen parametre oranı %1,18)
- **Veri:** NASA'nın açık outgassing (vakumda gaz salımı) veritabanı
- **Donanım:** tek RTX 4050 dizüstü GPU (6 GB), yaklaşık 52 dakika eğitim
- **Görev:** malzeme adı ve koşul verildiğinde TML / CVCM değerlerini ve uygunluk kararını doğru formatta üretmek

| Test | Temel model | LoRA sonrası |
|---|---|---|
| Yeni kalıplar (n=200), tam eşleşme | %7,5 | %72,5 |
| Elle yazılmış sorular (n=30) | – | %83,3 |

Küçük bir model ve sıradan bir dizüstü bilgisayarla bu farkı görmek bizi cesaretlendirdi. Asıl çalışmada daha büyük modelleri kiralık H100 GPU'larda eğitmeyi planlıyoruz.

## Odak malzemeler

İlk aşama:
- Yapısal yapıştırıcılar (epoksi, akrilik)
- Kompozit reçineleri (karbon/cam elyaf matrisleri)

İkinci aşama:
- Batarya elektrolitleri (iletkenlik, ısıl kararlılık)
- Radar soğurucu kaplamalar gibi fonksiyonel kaplamalar

Enerjik malzemeler (patlayıcı, itici yakıt) kapsam dışında.

## Rakipler ve farkımız

Citrine Informatics, Uncountable, Albert Invent, Polymerize ve ExoMatter bu alanda çalışan güçlü şirketler. Çoğu genel kimya ve tüketici ürünlerine odaklı ve bulut tabanlı çalışıyor.

Bizim farkımız:
- **Savunma ve havacılık odağı** – yüksek sıcaklık, yorulma, vakum gibi zorlu koşullar
- **Firmanın içinde çalışma** – kendi sunucusunda, veri dışarı çıkmadan
- **Fizik destekli tahmin** – az veriyle de güvenilir sonuç için simülasyon desteği
- **Yerli çözüm** – Türk savunma tedarik zincirine yakın

## İş modeli

1. **Pilot Ar-Ge projeleri** – ilk gelir ve gerçek deney verisi
2. **Yıllık yazılım lisansı** – yerel kurulum, kullanıcı başına
3. **Firmaya özel model** – firmanın kendi verisiyle eğitilmiş model

## 12 aylık plan

| Dönem | Odak |
|---|---|
| Ay 1–3 | Veri toplama ve ilk model: NASA açık verisi, literatür ajanı, firma görüşmeleri |
| Ay 4–8 | Laboratuvar döngüsü: formülasyon ajanları, iki deney turu, ilk pilot |
| Ay 9–12 | Ürünleşme: yerel sürüm, ilk lisans, batarya için ilk model |

## Dosyalar

- [`posterler/LandauMaterials_Sunum.pdf`](posterler/LandauMaterials_Sunum.pdf) – BiGG sunumu (10 slayt)
- [`posterler/LandauMaterials_Tek_Sayfa_Ozet.pdf`](posterler/LandauMaterials_Tek_Sayfa_Ozet.pdf) – tek sayfalık özet
- [`gorseller/`](gorseller/) – logo ve özet görselleri

## Ekip

**Sinan Gökmen** – Kurucu Ortak · İTÜ Kimya
Modelleme ve yapay zekâ. Yapıştırıcı Ar-Ge stajı, yapay zekâ + Monte Carlo simülasyonları, çizge teorisiyle kütle spektrumu tahmini ([ChemiGraph](https://github.com/SinanGokmen/chemigraph)).

**Efe Demirel** – Kurucu Ortak · İTÜ Uzay Mühendisliği
Platform gereksinimleri, test ve optimizasyon. Yapay zekâ ile tasarım ve optimizasyon, eklemeli imalatla üretilmiş kafes yapılı hücum kenarında kuş çarpması çalışmaları.

İletişim: gokmens23@itu.edu.tr
