Travelora 🌍  
Dünyayı Keşfet, Her Yolculukta Yeni Bir Hikâye

Öğrenci Bilgileri

- Soyadı: FIZAZI
- Adı: Khalid Ag Abdourahamane
- Ders: Web Teknolojileri Bilgisayar Mühendisliğe giriş 
- Öğretmen: Ishak DÖLEK
- Öğrenci numarası: 25120205108

Proje Hakkında

Travelora, seyahat ve turizm konulu bir web sitesidir. Ziyaretçilere dünyayı keşfetmeleri için ilham vermeyi, güzel destinasyonları tanıtmayı ve seyahat planlaması için faydalı tavsiyeler sunmayı amaçlar.

Bu proje, Web Teknolojileri dersi kapsamında hazırlanmıştır. HTML5 ve CSS3 bilgilerimi uygulamamı, düzenli, kullanımı kolay ve küçük ekranlara uyum sağlayan bir web sitesi oluşturmamı sağlamıştır.

Projenin Amaçları

- Dünyanın farklı yerlerinden ilgi çekici destinasyonları tanıtmak.
- Gelecekteki seyahatler için fikir ve ilham vermek.
- Faydalı seyahat tavsiyeleri ve bilgiler sunmak.
- Kolay gezilebilen ve mobil cihazlara uygun bir web sitesi oluşturmak.

Web Sitesinin Sayfaları

- Ana Sayfa (home.html): Travelora’yı tanıtır, popüler destinasyonları gösterir ve seyahat tavsiyeleri sunar.
- Destinasyonlar (destinations.html): İstanbul, Kapadokya, Tokyo, Paris, Marakeş ve Agadez’i tanıtır.
- Gezi Rehberi (travelguide.html): Seyahat hazırlığı önerileri, mevsimlere göre tavsiyeler ve gerekli eşyaların listesini içerir.
- Hakkımızda (aboutus.html): Travelora’nın hikâyesini, misyonunu ve amaçlarını açıklar.
- İletişim (contact.html): Ad, e-posta, telefon numarası ve mesaj alanlarından oluşan bir form içerir.

Kod Açıklaması

HTML

Farklı sayfaların içeriğini ve yapısını düzenlemek için HTML kullandım.

- `<header>` logo ve gezinme menüsünü içerir.
- `<nav>` ziyaretçilerin sayfalar arasında geçiş yapmasını sağlayan bağlantıları gruplar.
- `<main>` her sayfanın ana içeriğini içerir.
- `<section>` aynı konuyla ilgili öğeleri bir araya getirir.
- `<article>` bir destinasyon veya seyahat tavsiyesi kartının içeriğini gruplar.
- `<h1>`, `<h2>` ve `<h3>` başlıkları bilgileri önem sırasına göre düzenler.
- `<img>` görselleri gösterir. alt özelliği her görsel için metin açıklaması sağlar.
- Listeler tavsiyeleri, hazırlık adımlarını ve gerekli eşyaları düzenli biçimde sunar.
- İletişim formunda etiketler, giriş alanları, metin kutusu ve sıfırlama ile gönderme düğmeleri bulunur.
- Gezinme bağlantıları HTML sayfalarını birbirine bağlar.
- İletişim formu HTML ile oluşturulmuştur. Ziyaretçilerin bilgilerini ve mesajlarını girmelerine olanak tanır. Formun action özelliği action_page.php dosyasını       gösterir ve form POST yöntemini kullanır. Gönderilen verileri işlemek için projede bir PHP dosyası bulunmadığından form gönderimi çalışmaz ve hata gösterebilir.    Bu proje kapsamında PHP işlenmediği için sunucu tarafındaki veri işleme bölümü yapılmamıştır.

CSS

Sayfaların görünümünü belirlemek için tüm sayfalarda kullanılan style.css dosyasını hazırladım.

- Sıfırlama kuralı, varsayılan kenar boşluklarını kaldırır ve öğelerin boyutlarını daha kolay kontrol etmeyi sağlar.
- Flexbox, başlıktaki logoyu ve menüyü hizalar.
- CSS Grid, kartları kullanılabilir ekran genişliğine göre sütunlara yerleştirir.
- `.card`, `.btn`, `.center` ve `.info-list` gibi tekrar kullanılabilir sınıflar benzer öğelere tutarlı bir görünüm verir.
- Görsel kuralları resimlerin boyutlarını ayarlar. object-fit: cover, görseli bozmadan ayrılan alanı doldurur.
- `:hover` efektleri, imleç kartların veya düğmelerin üzerine geldiğinde görünümü değiştirir.
- `@media` kuralı, 700 pikselden dar ekranlarda sayfa düzeninin bazı bölümlerini değiştirir.

Kullanılan Teknolojiler

- HTML5
- CSS3

Proje Dosya Yapısı

Travelora/
├── home.html
├── destinations.html
├── travelguide.html
├── aboutus.html
├── contact.html
├── style.css
└── images/
  

images/ klasöründe web sitesinin farklı sayfalarında kullanılan destinasyon fotoğrafları ve sayfa görselleri bulunur.

Web Sitesini Açma

1. HTML dosyalarını, style.css dosyasını ve images/ klasörünü aynı proje klasöründe tut.
2. home.html dosyasını bir web tarayıcısında aç.
3. Diğer sayfalara geçmek için gezinme menüsünü kullan.


Travelora’yı hazırlamak, HTML ile web sayfaları oluşturma ve CSS ile bu sayfaları biçimlendirme konusunda pratik yapmamı sağladı. Birden fazla sayfayı birbirine bağlamayı, CSS sınıflarını tekrar kullanmayı, görselleri düzenlemeyi ve sayfa düzenini küçük ekranlara uyarlamayı öğrendim.
