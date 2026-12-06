# 🛫 Udemig Flight Radar

## 📌 Proje Hakkında

**Udemig Flight Radar**, dünya genelindeki uçuşları gerçek zamanlı olarak takip etmeyi sağlayan interaktif bir web uygulamasıdır.

React, Vite ve Leaflet kullanılarak geliştirilen proje, canlı uçuş verilerini harita üzerinde görselleştirirken aynı zamanda liste görünümüyle de sunar. Redux Toolkit ile merkezi state yönetimi sağlanarak kullanıcıların uçuş bilgilerine hızlı ve düzenli şekilde erişmesi hedeflenmiştir.

---

## 📸 Ekran Görüntüsü

![Udemig Flight Radar Demo](./Flight.gif)

## ✨ Öne Çıkan Özellikler

- **Gerçek Zamanlı Uçuş Takibi:** Canlı uçuş verilerini harita üzerinde görüntüleme.
- **İnteraktif Harita:** Leaflet ile uçuş konumlarını harita üzerinde görselleştirme.
- **Liste Görünümü:** Uçuş bilgilerini liste halinde inceleme.
- **Görünüm Değiştirme:** Harita ve liste görünümleri arasında geçiş yapabilme.
- **Global State Yönetimi:** Redux Toolkit ile uygulama genelindeki verileri merkezi olarak yönetme.
- **Uçuş Sayacı:** Toplam uçuş sayısını görüntüleme.
- **API Entegrasyonu:** Axios ile uçuş verilerini API üzerinden alma.
- **Hızlı Geliştirme Ortamı:** Vite ile optimize edilmiş geliştirme süreci.

## 🛠️ Kullanılan Teknolojiler

| Teknoloji | Kullanım Amacı |
|---|---|
| React | Kullanıcı arayüzü geliştirme |
| Vite | Geliştirme sunucusu ve build aracı |
| Leaflet | İnteraktif harita entegrasyonu |
| Redux Toolkit | Global state yönetimi |
| Axios | API istekleri ve veri iletişimi |
| Tailwind CSS (isteğe bağlı) | Stil yönetimi ve responsive tasarım |

## 🧱 Teknoloji Mimarisi

Proje, modern frontend teknolojileri ve merkezi state yönetimi yaklaşımıyla geliştirilmiştir.

- **Frontend:** React
- **Build Tool:** Vite
- **Map Integration:** Leaflet
- **State Management:** Redux Toolkit
- **HTTP Client:** Axios
- **Styling:** Tailwind CSS (kullanılmışsa)

Uçuş verileri API üzerinden Axios aracılığıyla alınarak Redux Toolkit ile yönetilir ve React bileşenleri üzerinden harita ve liste görünümlerinde sunulur.

## 🎨 Tasarım Yaklaşımı

Udemig Flight Radar, uçuş bilgilerinin kolay takip edilebilmesini sağlayan harita odaklı bir arayüz anlayışıyla geliştirilmiştir.

Tasarım sürecinde aşağıdaki unsurlara önem verilmiştir:

- Uçuş bilgilerinin harita üzerinde görsel olarak sunulması.
- Harita ve liste görünümleri arasında kolay geçiş.
- Uçuş verilerinin düzenli ve anlaşılır gösterimi.
- İnteraktif harita bileşenleri.
- Kullanıcı dostu navigasyon ve veri sunumu.

## 🚀 Kurulum ve Çalıştırma

Projeyi yerel ortamında çalıştırmak için aşağıdaki adımları takip edebilirsin.

### Gereksinimler

- [Node.js](https://nodejs.org/)
- npm
- [Git](https://git-scm.com/)

### 1. Projeyi klonla

```bash
git clone https://github.com/furkan-culha/flight-radar.git
```

### 2. Proje klasörüne gir

```bash
cd flight-radar
```

### 3. Bağımlılıkları yükle

```bash
npm install
```

### 4. Geliştirme sunucusunu başlat

```bash
npm run dev
```

Terminalde gösterilen yerel adresi tarayıcında açarak uygulamayı görüntüleyebilirsin.

## 📝 Geliştirme Notları

Udemig Flight Radar, uçuş verilerinin harita üzerinde görselleştirilmesine yönelik geliştirilmeye açık bir frontend altyapısına sahiptir.

Gelecekte değerlendirilebilecek geliştirmeler:

- Uçuş numarasına göre arama ve filtreleme.
- Kalkış ve varış noktalarının görüntülenmesi.
- Uçuş detayları için özel bilgi panelleri.
- Harita üzerinde gelişmiş yakınlaştırma ve filtreleme seçenekleri.
- Uçuş rotalarının harita üzerinde gösterilmesi.
- Uçuş verilerinin otomatik yenilenmesi.

## ⚖️ Lisans

Bu proje eğitim ve kişisel gelişim amacıyla geliştirilmiştir.
