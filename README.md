# Odak

Gerçek doğa videoları ve ortam sesleriyle çalışan, sade bir Pomodoro uygulaması. Tek bir HTML sayfası; kurulum gerekmez.

## Çalıştırma

`index.html` dosyasını tarayıcıda aç. Videolar, fotoğraflar ve sesler `assets/` klasöründen yüklenir, bu yüzden klasör yapısını koru. Gerçek ses kayıtları tarayıcının dosya kısıtlamaları yüzünden en iyi bir web sunucusu üzerinden çalışır (ör. `python3 -m http.server`); doğrudan dosyadan açıldığında uygulama tarayıcıda üretilen sese geçer.

## Özellikler

- **Zamanlayıcı kartı:** İnce çizgili, parlayan kadranın ucunu sürükleyerek süreyi ayarla. Her tam tur bir saat ekler. Ortadaki sayıya dokununca saat ve dakika çarklı süre seçici açılır (en fazla 100 saat, hazır seçeneklerle). Üç mod var: Kronometre, Pomodoro ve Uyku.
- **Odak notu:** "Bu seansta neye odaklanıyorsun?" alanına yazdığın not, seans geçmişine kaydedilir.
- **Pomodoro döngüleri:** Döngü sayısı, odak, mola ve uzun mola süreleri ayarlanabilir. Odak ve mola için ayrı ortam seçilebilir. Molalarda kadranın arkasında yavaş bir nefes rehberi belirir.
- **8 manzara:** Şelale, kuzey ışıkları, dalgalar, şömine ve karlı orman döngüye alınmış gerçek videolardır. Yağmur ormanı, sisli orman ve dağ gölü fotoğraf ve hava efektleriyle (yağmur, sis) gelir.
- **Gerçek doğa sesleri:** Manzaraya eşlik eden ses kayıtları kesintisiz döngü olarak çalar. Kaydı olmayan sesler tarayıcıda üretilir.
- **Ses karışımı:** Manzaranın üstüne şömine, dalga, dere, gece sesleri ya da kahverengi/pembe gürültü katmanları ekle; her birinin kendi seviyesi var.
- **Liquid Glass arayüz:** Işığı kenarlarında kıran cam paneller, imleçle hareket eden parıltı ve yaylı animasyonlar.
- **Görüntü ve Ses panelleri:** Karartma, saati gösterme ve kontrolleri gizleme seçim ekranlarından ayarlanır. Ayrıca hareket, ekran kilidini önleme, ses seviyesi, sesli uyarılar ve bildirimler.
- **İstatistikler:** Bugün ve bu hafta odaklanılan süre, günlük hedef, seri, haftalık grafik ve bugünkü seanslar. Veriler tarayıcıda (`localStorage`) saklanır.

## Kısayollar

| Tuş | İşlev |
|---|---|
| `Boşluk` | Başlat / duraklat |
| `R` | Sıfırla |
| `T` | Zamanlayıcıyı göster/gizle |
| `L` | Ortamlar |
| `I` | İstatistikler |
| `M` | Ortam sesini aç/kapat |
| `F` | Tam ekran |
| `Esc` | Açık paneli kapat |

Kadranın üzerinde fare tekerleği süreyi birer dakika değiştirir (`Shift` ile 15 dakika).

## Kaynaklar

Tüm videolar, fotoğraflar ve ses kayıtları Wikimedia Commons'tan, özgür lisanslarla alınmıştır. Yazar ve lisans bilgileri [CREDITS.md](CREDITS.md) dosyasında ve uygulamadaki her manzaranın detay sayfasında yer alır.
