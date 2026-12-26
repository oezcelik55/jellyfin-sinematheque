# Sinematek

[English](README.md)

Jellyfin'in web arayüzünü eski bir sinema salonuna çeviren özel CSS. Jellyfin'le gelen Purple Haze temasının üstüne kuruluyor. Tek bir CSS dosyası, eklenti ya da JavaScript yok.

!\[Ana sayfa](screenshots/home.jpg)

Film arşivimin klasör gibi görünmesinden sıkılmıştım. Ufak tefek değiştireyim derken buraya geldi.

## Neler var

Ana sayfada kütüphanenin adı, ampulleri sırayla yanan bir tabelada duruyor. İzlemeye Devam Et bölümü film şeridi, yanındaki makara sayfa kaydıkça dönüyor. Bir afişin üstüne gelince salon kararıyor, afişin arkasından altın ışık sızıyor.

!\[Film sayfası](screenshots/film.jpg)

Film sayfasında afiş ışıklı bir vitrinde. İzlemediğin filmde panoda BU AKŞAM, izlediğinde YENİDEN GÖSTERİM yazıyor. Ses ve altyazı seçimi bir biletin üstünde. Filmi izlendi yapınca biletin ucu kopuyor, favoriye alınca damga basılıyor.

!\[Oyuncular](screenshots/cast.jpg)

Oyuncular kulis aynasının önünde. Sahneler film karesi gibi diziliyor, her film sayfası da sessiz film kartıyla bitiyor.

|||
|-|-|
|!\[Kütüphane](screenshots/library.jpg)|!\[Oyuncu sayfası](screenshots/person.jpg)|
|!\[Arama](screenshots/search.jpg)|!\[Son](screenshots/end.jpg)|

Görüntülerdeki filmler ve kişiler uydurma.

## Kurulum

1. Kullanıcı ayarlarında Görünüm'e gir, tema olarak **Purple Haze**'i seç.
2. Yönetim Paneli > Genel sayfasında **Özel CSS kodu** alanını bul. Bazı sürümlerde Markalama altında.
3. Orada zaten bir şey varsa bir kopyasını sakla.
4. En üste şunu yapıştırıp kaydet:

```css
@import url("https://cdn.jsdelivr.net/gh/oezcelik55/jellyfin-sinematek@v1.0.0/sinematek.css");
```

5. Sayfayı Ctrl+Shift+R ile yenile.

İstersen bunun yerine `sinematek.css` dosyasının tamamını da yapıştırabilirsin. Kaldırmak için alanı boşaltıp kaydetmen yeterli.

## Yazıları ve renkleri değiştirmek

Tabeladaki yazıları beğenmezsen import satırının altına şunu ekleyip tırnak içlerini değiştir:

```css
:root {
    --sn-yazi-izlenmedi: "BU AKŞAM";
    --sn-yazi-izlendi: "YENİDEN GÖSTERİM";
    --sn-yazi-favori: "FAVORİ";
    --sn-yazi-ara: "ARA";
    --sn-yazi-son: "SON";
}
```

İlk ikisi 16 harfi geçmesin, panoya sığmıyor. Renkler de aynı yolla değişiyor: `--sn-gold`, `--sn-pink`, `--sn-sheet`, `--sn-ink`.

## Bilmen gerekenler

* Jellyfin 12.4 için yazıldı. Eski sürümlerde sayfa yapısı farklı, bozulma olur.
* Ben Windows'ta Chrome ile kullanıyorum. Firefox ve Safari'de denenmedi.
* Telefon ekranında da çalışıyor ama bazı ayrıntılar yalnızca masaüstünde var.
* Yönetim paneli özel CSS yüklemiyor, orada bir şey değişmez. TV düzeni için de bir şey yok.
* Sistemde hareketi azalt seçeneği açıksa animasyonlar kapanıyor.
* Yazı tipi (Sofia Sans Extra Condensed) Google Fonts'tan geliyor. İstemiyorsan dosyayı indir, ilk satırını sil, kalanını yapıştır. Bilgisayarındaki bir yazı tipine döner.

## Emeği geçenler

Claude adlı yapay zekâyla yaptım. CSS'i o yazdı, ayrıntıların çoğu da ondan çıktı. Yönü ben verdim, kendi sunucumda kullandım, neyin kalıp neyin gideceğine ben karar verdim.

Purple Haze, [Jellyfin](https://github.com/jellyfin/jellyfin-web)'in kendi teması. Bu projenin Jellyfin ile resmî bir bağı yok.

Bozuk bir şey görürsen ekran görüntüsü ve Jellyfin sürümünle birlikte issue aç.

[MIT](LICENSE)

