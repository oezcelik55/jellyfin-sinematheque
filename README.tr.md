# Sinematheque

[Kurulum](#kurulum) · [Gezinti](#gezinti) · [English](README.md)

Jellyfin'in web arayüzünü eski bir sinema salonuna çeviren özel CSS. Jellyfin'le gelen Purple Haze temasının üstüne kuruluyor. Tek bir CSS dosyası, eklenti ya da JavaScript yok.

![Ana sayfa](screenshots/home.jpg)

Film arşivimin klasör gibi görünmesinden sıkılmıştım. Ufak tefek değiştireyim derken buraya geldi.

## Kurulum

1. Kullanıcı ayarlarında Görünüm'e gir, tema olarak **Purple Haze**'i seç.
2. Yönetim Paneli > Genel sayfasında **Özel CSS kodu** alanını bul. Bazı sürümlerde Markalama altında.
3. Orada zaten bir şey varsa bir kopyasını sakla.
4. En üste şunu yapıştırıp kaydet:

```css
@import url("https://cdn.jsdelivr.net/gh/oezcelik55/jellyfin-sinematheque@v1.1.0/sinematek.css");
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
    --sn-yazi-sinema: "SENİN SİNEMAN";
}
```

Sonuncusu ekran koruyucudaki isim. İlk ikisi 16 harfi geçmesin, panoya sığmıyor. Renkler de aynı yolla değişiyor: `--sn-gold`, `--sn-pink`, `--sn-sheet`, `--sn-ink`.

## Ekran koruyucu

Kullanıcı ayarlarında Görünüm'e girip ekran koruyucuyu **Logo Ekran Koruyucu** yap. Düz Jellyfin logosunun yerine, sen uzaklaşınca kapanan bir perde geliyor. Fareyi oynatınca kayboluyor. Ayar tarayıcıya özel.

## Bilmen gerekenler

- Jellyfin 12.4 için yazıldı. Eski sürümlerde sayfa yapısı farklı, bozulma olur.
- Ben Windows'ta Chrome ile kullanıyorum. Firefox ve Safari'de denenmedi.
- Telefon ekranında da çalışıyor ama bazı ayrıntılar yalnızca masaüstünde var.
- Yönetim paneli özel CSS yüklemiyor, orada bir şey değişmez. TV düzeni için de bir şey yok.
- Sistemde hareketi azalt seçeneği açıksa animasyonlar kapanıyor.
- Yazı tipi (Sofia Sans Extra Condensed) Google Fonts'tan geliyor. İstemiyorsan dosyayı indir, ilk satırını sil, kalanını yapıştır. Bilgisayarındaki bir yazı tipine döner.

## Gezinti

Görüntülerdeki filmler ve kişiler uydurma.

### Ana sayfa

Kütüphanenin adı tabelada, ampuller sırayla yanıyor.

![Kütüphanenin adı tabelada, ampuller sırayla yanıyor](screenshots/marquee.gif)

Adın üstüne gelince hepsi birden yanıyor.

![Adın üstüne gelince hepsi birden yanıyor](screenshots/gala.jpg)

İzlemeye Devam Et bir film şeridi. Makara sayfa kaydıkça dönüyor.

![İzlemeye Devam Et bir film şeridi](screenshots/continue.jpg)

Son eklenenler.

![Son eklenenler](screenshots/latest.jpg)

Sayfalar art deco yelpazelerle bitiyor.

![Sayfalar art deco yelpazelerle bitiyor](screenshots/frieze.jpg)

### Kütüphane

Afiş duvarı. İzlenen filmlerin köşesi zımbalı.

![Afiş duvarı](screenshots/library.jpg)

Afişin üstüne gelince kenarında bir fitil dolaşıyor, sonra arkasından altın ışık sızıyor.

![Afişin üstüne gelince kenarında bir fitil dolaşıyor, sonra arkasından altın ışık sızıyor](screenshots/gold.gif)

| İmlecin altındaki harf büyüyor. | Menüler basılı program gibi. |
|---|---|
| ![İmlecin altındaki harf büyüyor](screenshots/lens.jpg) | ![Menüler basılı program gibi](screenshots/sort.jpg) |

Hepsini Oynat bir bilet.

![Hepsini Oynat bir bilet](screenshots/play-all.jpg)

### Film sayfası

Açılış. Oynat düğmesinin üstünde klaket var.

![Açılış](screenshots/film-top.jpg)

Kaydırınca görüntü şeritlere bölünüyor.

![Kaydırınca görüntü şeritlere bölünüyor](screenshots/slices.gif)

Afiş vitrinde, ses ve altyazı biletin üstünde.

![Afiş vitrinde, ses ve altyazı biletin üstünde](screenshots/film.jpg)

| İzlemediysen: BU AKŞAM. | İzlediysen: YENİDEN GÖSTERİM. |
|---|---|
| ![İzlemediysen: BU AKŞAM](screenshots/sign-unwatched.jpg) | ![İzlediysen: YENİDEN GÖSTERİM](screenshots/sign-watched.jpg) |

| Favoriye damga basılıyor. | İzlenince biletin ucu kopuyor. |
|---|---|
| ![Favoriye damga basılıyor](screenshots/ticket.jpg) | ![İzlenince biletin ucu kopuyor](screenshots/ticket-torn.jpg) |

Oyuncunun üstüne gelince spot iniyor, ayna ampulleri yanıyor.

![Oyuncunun üstüne gelince spot iniyor, ayna ampulleri yanıyor](screenshots/cast.jpg)

Yönetmenin adı kendi koltuğunun sırtında.

![Yönetmenin adı kendi koltuğunun sırtında](screenshots/crew.jpg)

Bölümlerin arasında kadife halat.

![Bölümlerin arasında kadife halat](screenshots/rope.jpg)

Sahneler film karesi gibi.

![Sahneler film karesi gibi](screenshots/scenes.jpg)

Benzer filmler.

![Benzer filmler](screenshots/similar.jpg)

Ve kapanış kartı.

![Ve kapanış kartı](screenshots/end.jpg)

### Kişiler, koleksiyonlar, diziler

Oyuncu sayfası. Açılırken ampuller tek tek yanıyor.

![Oyuncu sayfası](screenshots/person.jpg)

| Koleksiyon. | Dizi. |
|---|---|
| ![Koleksiyon](screenshots/collection.jpg) | ![Dizi](screenshots/series.jpg) |

### Oynatıcı

Zaman çizgisi film kareleri, imleç kesim çizgisi.

![Zaman çizgisi film kareleri, imleç kesim çizgisi](screenshots/player.jpg)

Duraklatınca ara veriliyor. Harflerin içinde görüntünün negatifi var.

![Duraklatınca ara veriliyor](screenshots/pause.jpg)

Yüklenirken film başı geri sayımı.

![Yüklenirken film başı geri sayımı](screenshots/loading.jpg)

### Geri kalanlar

Arama. Yer göstericinin feneri baktığın filmin adına tutuluyor.

![Arama](screenshots/search.jpg)

Arama sonuçları.

![Arama sonuçları](screenshots/results.jpg)

Favoriler ışıklı masada.

![Favoriler ışıklı masada](screenshots/favorites.jpg)

Giriş sayfası, perdelerin arasında.

![Giriş sayfası, perdelerin arasında](screenshots/login.jpg)

| Ayarlar fuaye panosunda. | Film menüsü. |
|---|---|
| ![Ayarlar fuaye panosunda](screenshots/settings.jpg) | ![Film menüsü](screenshots/menu.jpg) |

### Ekran koruyucu

Başından kalkınca perde kapanıyor.

![Ekran koruyucu](screenshots/screensaver.gif)

### Telefon

| Ana sayfa | Kütüphane | Film | Sahneler |
|---|---|---|---|
| ![Ana sayfa](screenshots/m-home.jpg) | ![Kütüphane](screenshots/m-library.jpg) | ![Film](screenshots/m-film.jpg) | ![Sahneler](screenshots/m-scenes.jpg) |

## Emeği geçenler

Claude adlı yapay zekâyla yaptım. CSS'i o yazdı, ayrıntıların çoğu da ondan çıktı. Yönü ben verdim, kendi sunucumda kullandım, neyin kalıp neyin gideceğine ben karar verdim.

Purple Haze, [Jellyfin](https://github.com/jellyfin/jellyfin-web)'in kendi teması. Bu projenin Jellyfin ile resmî bir bağı yok.

Bozuk bir şey görürsen ekran görüntüsü ve Jellyfin sürümünle birlikte issue aç.

[MIT](LICENSE)
