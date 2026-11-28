BlurKayıt: KVKK Uyumlu ve Çevrimdışı Çalışan Yapay Zeka Destekli Gerçek Zamanlı Fotoğraf ve Video Yüz Maskeleme Mobil Kamera Uygulaması

Bu proje, TÜBİTAK 2204-A Lise Öğrencileri Araştırma Projeleri Yarışması kapsamında geliştirilmiştir.

🟢 CANLI DEMO (Uygulamayı Dene)

Uygulamanın çalışan haline ve çevrimdışı (offline) testine aşağıdaki linkten ulaşabilirsiniz:
👉 https://blurkayt.netlify.app

🎯 Projenin Amacı

Sosyal medya ve dijital iletişim platformlarında yapılan fotoğraf ve video paylaşımlarında arka planda kalan üçüncü şahısların mahremiyetini korumak amacıyla; kullanıcının tanımladığı güvenilir yüzleri net bırakan, tanınmayan kişilerin yüzlerini ise gerçek zamanlı olarak maskeleyen (bulanıklaştıran) yapay zeka destekli ve çevrimdışı çalışan bir mobil kamera uygulamasıdır.

🚀 Özellikler

Gerçek Zamanlı Fotoğraf ve Video Maskeleme: Hem fotoğraf çekiminde hem de canlı video kaydında tanınmayan yüzleri anlık olarak gizler.

Tamamen Çevrimdışı (Offline): İlk kurulumdan sonra internet bağlantısı gerektirmez; Service Worker önbellekleme mimarisiyle uçak modunda dahi çalışır.

KVKK Uyumlu (İstemci Tabanlı): Görüntüler ve biyometrik yüz vektörleri hiçbir bulut sunucusuna gönderilmez, %100 cihaz içinde işlenir (On-Device).

Hibrit Yapay Zeka & Çok Açılı Tanıma: SSD MobileNet V1 + Tiny Face Detector hibrit yüz tespiti, 68 noktalı yüz hizalama ve FaceNet (ResNet-34) 128 boyutlu çok açılı kimlik eşleştirme kullanılmıştır.

Çift Katmanlı Temiz Kayıt: Canlı ekranda yardımcı bilgilendirme çerçeveleri gösterilirken, indirilen fotoğraf ve videolarda yalnızca maskeleme efekti yer alır.

PWA Teknolojisi: Uygulama mağazasına gerek kalmadan tarayıcı üzerinden "Ana Ekrana Ekle" seçeneğiyle mobil uygulama olarak kurulabilir.

📂 Dosya Yapısı

index.html: Tüm HTML, CSS ve JavaScript (kamera, yapay zekâ, takip ve maskeleme) kodlarını içerir.

/models: Önceden eğitilmiş yapay zeka ağırlık dosyaları.

sw.js: Çevrimdışı çalışma (Service Worker) önbellekleme kodları.

face-api.min.js: İstemci tabanlı yüz tespit ve tanıma kütüphanesi.

manifest.json: Mobil PWA yapılandırma dosyası.

⚠️ Yasal Uyarı

Bu proje eğitim ve bilimsel araştırma amaçlı geliştirilmiştir.
