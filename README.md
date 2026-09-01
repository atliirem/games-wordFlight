# ✈️ OKA Word Flight

**Word Flight**, çocukların İngilizce kelimeleri eğlenerek öğrenmesi için hazırlanmış, tarayıcı tabanlı bir eğitici uçuş oyunudur. Oyuncu önce uçacağı dünyayı, ardından Gigi veya Bobo'yu pilot olarak seçer; uçağı farklı şeritlerde yönlendirir ve hedef kelimeyi tamamlamak için harfleri doğru sırayla toplar.

Oyun masaüstü, tablet ve telefon ekranlarına uyum sağlar. Klavye, fare ve dokunmatik kontrolleri destekler.

## 🎮 Nasıl oynanır?

Amaç; ekranda gösterilen İngilizce kelimenin harflerini doğru sırayla toplamaktır.

1. Görev tanıtımını görüntüleyin.
2. Uçmak istediğiniz arka plan dünyasını seçin.
3. Pilot olarak **Gigi** veya **Bobo**'yu seçin.
4. Uçağı yukarı ve aşağı hareket ettirerek doğru harfin bulunduğu şeride geçin.
5. Harfleri hedef kelimedeki sıraya göre yakalayın.
6. Sevimli bombalardan kaçının; bombaya çarpmak son topladığınız harfi geri alabilir.
7. Daha hızlı uçmak için **BOOST** düğmesini basılı tutun.
8. `APPLE`, `BANANA` ve `CHERRY` kelimelerini tamamlayarak görevi bitirin.

## 🌍 Uçuş dünyaları

Oyunda dört farklı, kesintisiz kayan uçuş rotası bulunur:

- **Fruit Islands:** Meyve bahçeleri, uçan adalar ve şelalelerle dolu güneşli rota
- **Twilight Valley:** Hilal, yıldızlar, göl ve sıcak ev ışıkları içeren sakin gece rotası
- **Pink Cloud Gardens:** Pembe bulutlar, çiçekli gök adaları ve gün batımı renkleri
- **Snowy Ocean:** Karlı kıyılar, turkuaz okyanus, buzullar ve donmuş şelaleler

Panoramik arka planlar görev ilerledikçe yatay olarak hareket eder ve rota boyunca manzara değişir. **Pink Cloud Gardens** seçildiğinde Gigi ve Bobo'nun uçakları otomatik olarak pembe, şeftali ve lavanta tonlarındaki özel kaplamaya geçer. Diğer dünyalarda standart uçak renkleri kullanılır.

### Kontroller

| İşlem | Klavye | Dokunmatik / Fare |
| --- | --- | --- |
| Yüksel | `↑` veya `W` | `▲` düğmesi / uçağın üstüne dokunma |
| Alçal | `↓` veya `S` | `▼` düğmesi / uçağın altına dokunma |
| Hızlan | `→`, `D` veya `Space` | **BOOST** düğmesini basılı tutma |
| Kelimeyi dinle | — | **Listen** düğmesi |

## 🌟 Özellikler

- Çocuklara uygun renkli ve hareketli oyun dünyası
- Dört farklı seçilebilir, uzun panoramik uçuş rotası
- İki farklı pilot seçeneği: Gigi ve Bobo
- Pembe bulut dünyasına özel pilot uçağı renkleri
- Üç aşamalı başlangıç akışı: görev, dünya ve pilot seçimi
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
git clone https://github.com/atliirem/games-wordFlight.git
cd games-wordFlight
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
games-wordFlight/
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
https://atliirem.github.io/games-wordFlight/
```

## 📄 Lisans

Bu proje OKA Online Kids Academy için hazırlanmıştır. Görsel ve marka varlıklarının kullanım hakları ilgili sahiplerine aittir.
