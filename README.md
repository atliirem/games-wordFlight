# ✈️ OKA Word Flight

![OKA Online Kids Academy](assets/oka-logo.png)

**OKA Word Flight**, çocukların İngilizce kelimeleri eğlenerek öğrenmesi için hazırlanmış, tarayıcı tabanlı bir eğitici uçuş oyunudur. Oyuncu, Gigi veya Bobo'yu pilot olarak seçer; uçağı farklı şeritlerde yönlendirir ve hedef kelimeyi tamamlamak için harfleri doğru sırayla toplar.

Oyun masaüstü, tablet ve telefon ekranlarına uyum sağlar. Klavye, fare ve dokunmatik kontrolleri destekler.

## 🎮 Nasıl oynanır?

Amaç; ekranda gösterilen İngilizce kelimenin harflerini doğru sırayla toplamaktır.

1. Pilot olarak **Gigi** veya **Bobo**'yu seçin.
2. Uçağı yukarı ve aşağı hareket ettirerek doğru harfin bulunduğu şeride geçin.
3. Harfleri hedef kelimedeki sıraya göre yakalayın.
4. Sevimli bombalardan kaçının; bombaya çarpmak son topladığınız harfi geri alabilir.
5. Daha hızlı uçmak için **BOOST** düğmesini basılı tutun.
6. `APPLE`, `BANANA` ve `CHERRY` kelimelerini tamamlayarak görevi bitirin.

### Kontroller

| İşlem | Klavye | Dokunmatik / Fare |
| --- | --- | --- |
| Yüksel | `↑` veya `W` | `▲` düğmesi / uçağın üstüne dokunma |
| Alçal | `↓` veya `S` | `▼` düğmesi / uçağın altına dokunma |
| Hızlan | `→`, `D` veya `Space` | **BOOST** düğmesini basılı tutma |
| Kelimeyi dinle | — | **Listen** düğmesi |

## 🌟 Özellikler

- Çocuklara uygun renkli ve hareketli oyun dünyası
- İki farklı pilot seçeneği: Gigi ve Bobo
- Doğru sırayla harf toplama mekaniği
- Kelimelerin İngilizce telaffuzunu dinleme
- Puan ve görev ilerleme sistemi
- Hızlanma, engel ve ödül efektleri
- Oyun sırasında açılıp kapatılabilen sesler
- Klavye, fare ve dokunmatik ekran desteği
- Dikey ve yatay ekran yönlerine uyumlu responsive tasarım
- Herhangi bir framework veya kurulum gerektirmeyen sade yapı

## 🚀 Yerelde çalıştırma

Projeyi klonlayın:

```bash
git clone https://github.com/atliirem/oka-wordFlight.git
cd oka-wordFlight
```

Ardından basit bir yerel sunucu başlatın:

```bash
python3 -m http.server 8000
```

Oyunu tarayıcıda açın:

```text
http://localhost:8000
```

> Ses, konuşma ve bazı tarayıcı özelliklerinin sorunsuz çalışması için projeyi HTML dosyasına doğrudan çift tıklamak yerine yerel sunucu üzerinden açmanız önerilir.

## 🗂️ Proje yapısı

```text
oka-wordFlight/
├── index.html          # Oyunun HTML yapısı
├── style.css           # Tasarım, animasyon ve responsive kurallar
├── game.js             # Oyun mekaniği, kontroller ve sesler
├── assets/             # Karakter, uçak ve arka plan görselleri
└── glow-and-find/      # Ayrı Glow and Find oyun çalışması
```

## 🛠️ Kullanılan teknolojiler

- HTML5
- CSS3
- Vanilla JavaScript
- Web Audio API
- Web Speech API

Harici bir JavaScript kütüphanesi veya derleme aracı kullanılmamıştır.

## 🌐 GitHub Pages ile yayınlama

Projeyi ücretsiz olarak GitHub Pages üzerinde yayınlamak için:

1. GitHub deposunda **Settings → Pages** bölümüne gidin.
2. **Build and deployment** altında kaynak olarak **Deploy from a branch** seçin.
3. Branch olarak `main`, klasör olarak `/ (root)` seçip kaydedin.

Yayın tamamlandığında oyun şu adresten erişilebilir olur:

```text
https://atliirem.github.io/oka-wordFlight/
```

## 📄 Lisans

Bu proje OKA Online Kids Academy için hazırlanmıştır. Görsel ve marka varlıklarının kullanım hakları ilgili sahiplerine aittir.
