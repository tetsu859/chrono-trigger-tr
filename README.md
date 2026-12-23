# Chrono Trigger Türkçe Yama

Nintendo DS oyunu **Chrono Trigger** (ABD) için ticari olmayan, tam Türkçe hayran çevirisi.

**Sürüm:** v0.9.1 (test sürümü), 23.12.2026

Bu depo **yalnızca yama dosyasını** içerir. Oyunun kendisi (ROM) yoktur ve paylaşılmaz. Yamayı kendi oyun kopyanıza uygulamanız gerekir.

> **v0.9.1 bir test sürümüdür.** Çeviri tamamdır, ama oyun içinde şimdilik yalnız başlangıç bölümü oynandı. Ayrıntılar [Test](#test) bölümünde.

| | |
|---|---|
| ![Chrono Trigger: Kılıç ustası Melchior, emrinde!](img/ekran-1.webp) | ![Chrono Trigger: annenin Bin Yıl Fuarı konuşması](img/ekran-2.webp) |
| ![Chrono Trigger: Bu krallık zor günler gördü](img/ekran-3.webp) | ![Chrono Trigger: Marle ile tanışma](img/ekran-4.webp) |

## Uyumlu sürüm

| | |
|---|---|
| Oyun | Chrono Trigger (USA) (En,Fr) |
| Oyun kodu | YQUE |
| Dosya boyutu | 134.217.728 bayt (128 MB) |
| SHA-1 | `11f9e8204e484eab42181b210c9f214584be75bf` |

Yama **yalnızca bu sürümde** çalışır. Avrupa ya da Japonya baskısı ve önceden değiştirilmiş kopyalar farklı dosyalardır, yama bunlara uygulanamaz.

Yamalandıktan sonra çıkan dosyanın SHA-1 değeri: `6e3b77a387a9c45540ad20a9088117ed3c9df8a7`

**Dil:** Türkçe metin İngilizcenin yerine yazıldı. Konsolun ya da emülatörün dil ayarı Fransızca ise oyun Fransızca açılır; dil ayarını İngilizce yapın.

## İndirme

[Releases](../../releases) sayfasından en son sürümü indirin ya da doğrudan [`patch/`](patch) klasöründeki `.xdelta` dosyasını alın.

## Nasıl uygulanır

### Tarayıcıdan (önerilen, program kurmadan)
1. https://tetsu859.com/chrono-trigger/ adresini açın.
2. **Ayrıntılar** düğmesine basın (klavyede L).
3. **Tarayıcıda yamala** bölümünde **ROM'unu seç** ile kendi `Chrono Trigger (USA) (En,Fr).nds` dosyanızı seçin.
4. Site ROM'u tanır: doğru sürümse yamalar; yanlış sürümse, başka bir oyunsa ya da zaten Türkçe sürümse bunu söyler ve yamalamaz.
5. **Yamalı ROM'u indir** düğmesine basın; dosya `Chrono Trigger (TR).nds` adıyla iner. Site çıkan dosyanın SHA-1 değerini de denetler.

ROM'unuz cihazınızdan çıkmaz: yama tarayıcının içinde uygulanır, hiçbir sunucuya gönderilmez. Chromium tabanlı tarayıcıda denendi; Safari ve Firefox'ta denenmedi. Telefonda büyük oyunlarda bellek yetmeyebilir; o zaman aşağıdaki araçlardan birini kullanın.

### Başka araçlarla
- **Windows:** [Delta Patcher](https://github.com/marco-calautti/DeltaPatcher) ile *Original file* olarak ROM'u, *XDelta patch* olarak yama dosyasını seçip **Apply patch**'e basın. Önce ROM'unuzun yedeğini alın.
- **Android:** UniPatcher uygulamasıyla ROM'u ve yama dosyasını seçip uygulayın.
- **Linux / macOS:** şu komutla:

```
xdelta3 -d -s "Chrono Trigger (USA) (En,Fr).nds" "Chrono Trigger TR v0.9.1.xdelta" "Chrono Trigger (TR).nds"
```

## Neler çevrildi

- Bütün konuşmalar, menüler, savaş yazıları, eşya, teknik ve canavar adları, harita yer adları, Ekstralar bölümü
- Yazılı grafikler: ekipman etiketleri, saha düğmeleri (EYLEM, IŞINLAN), başlık menüsü, dünya haritasındaki dönem tabelası (MS 1000, MÖ 65.000.000 ...), Johnny yarışının bayrakları ve göstergeleri, "Son" ekranı
- Anime ara sahnelerinin Türkçe altyazısı alt ekranda çıkar
- Ad girme ekranına ğ, Ğ, ı, İ, ş, Ş eklendi: karakterlere Türkçe ad verebilirsiniz

## Nerede çalışır

| Ortam | Durum |
|---|---|
| melonDS | denendi, başlangıç bölümü |
| DeSmuME | denenmedi |
| Flaş kart | denenmedi |
| DSi | denenmedi |
| 3DS | çalıştığı bildirildi (oyuncu bildirimi, 16.12.2026) |

3DS satırı bir oyuncunun bildirimidir; biz 3DS'te denemedik.

Tablo sitedeki Ayrıntılar penceresiyle aynıdır. "denenmedi" çalışmaz demek değil, bizim denemediğimiz demektir; denediyseniz [Issues](../../issues) bölümünden bildirin.

## Bilinen eksikler

- Anime videolarının içine gömülü İngilizce yazı üst ekranda kalır; Türkçesi alt ekrandadır.
- START, SELECT, HP ve MP bilerek İngilizce bırakıldı.

## Test

melonDS ile başlangıçtan Gato savaşına kadar oynandı: açılış, ad girme, Crono'nun evi, Bin Yıl Fuarı, Melchior'un dükkânı, Marle ile tanışma, bütün menüler, savaş ekranı ve savaş sonu.

Oyun içinde henüz görülmeyenler: sonraki bölümler, anime ara sahneleri (altyazı ayrı bir denemede çalıştı), Arena ve bitiş. Robot yarışı ve jenerik yalnız doğrudan açılarak görüldü, hikâyeden oynanarak gelinmedi. Gerçek konsolda (flaş kart) denenmedi.

## Kayıt dosyası

İngilizce sürümde başladığınız oyuna devam edebilirsiniz. `.sav` dosyasının adını yamalı ROM'un adıyla aynı yapın (ör. `Chrono Trigger (TR).sav`). Emülatör kayıt anları (save state) sürümler arasında taşınmaz; oyunun kendi kaydını kullanın.

Bu, melonDS'te iki yönde denendi: İngilizce ROM'un oyun içinde aldığı kayıt Türkçe ROM'da aynı yerden yüklenir (karakter, seviye, altın ve süre aynıdır, konuşmalar Türkçe akar); Türkçe ROM'un aldığı kayıt da İngilizce ROM'da aynı biçimde açılır. Kayıt listesindeki bölüm adı kayıtta değil oyunda durur: aynı kayıt Türkçe ROM'da "Kraliçe Dönüyor", İngilizce ROM'da "The Queen Returns" görünür.

Kayıt anları (melonDS'te .ml1-.ml8) ne İngilizce ve Türkçe ROM arasında ne de iki Türkçe sürüm arasında taşınır: yüklenince kara ekran ya da donma olur. Yamadan ya da güncellemeden önce oyunun içinden kaydedin (dünya haritasında menü > Kaydet).

**Güncelleme:** Yeni sürümün tam yaması yine **temiz (orijinal) ROM'a** uygulanır, eski Türkçe ROM'a değil. Adında "güncelleme" olan küçük bir yama çıkarsa o yalnız bir önceki Türkçe sürüme uygulanır. Yamalayıcı hata verdiyse çıkan dosyayı silin, kullanmayın: hata verse bile yarım, bozuk bir dosya bırakabilir. Doğru sonucun SHA-1 değeri [Uyumlu sürüm](#uyumlu-sürüm) bölümünde ve `OKUBENI.txt` dosyasında yazar. Güncellemeden önce oyunun içinden kaydedin; yeni ROM'a eskisinin adını verin ya da `.sav` dosyasının adını yeni ROM'un adına çevirin.

## Hata bildirimi

Yazım hatası, taşan ya da kesilen satır, İngilizce kalan bir yer ya da donma görürseniz [Issues](../../issues) bölümüne ekran görüntüsüyle ve oyunun neresinde olduğunu belirterek yazın. İlerleyen bölümlerden gelen bildirimler özellikle değerli.

Bildirim formu yama sürümünü, nerede oynadığınızı (emülatör ya da konsol), oyunun neresinde olduğunu ve ne gördüğünüzü sorar.

## Sürüm notları

- **v0.9.1** (23.12.2026): jenerikte ı ş ğ, yarış göstergesi Türkçe
- **v0.9** (10.12.2026): ilk sürüm (test)

Ayrıntılar [SURUM_NOTLARI.md](SURUM_NOTLARI.md) dosyasında.

## Yasal not

Bu ticari olmayan bir hayran çevirisidir. Chrono Trigger Square Enix'e aittir. Yama ve ROM satılamaz.

## Öbür çeviriler

Bütün yamalar, ekran görüntüleri ve tarayıcıda yamalama: **[https://tetsu859.com/](https://tetsu859.com/)**

| Oyun | Sürüm | Depo |
|---|---|---|
| Trace Memory | v1.0 | [trace-memory-tr](https://github.com/tetsu859/trace-memory-tr) |
| Professor Layton and the Curious Village | v1.0 | [professor-layton-tr](https://github.com/tetsu859/professor-layton-tr) |
| Tomodachi Collection | v1.0 | [tomodachi-collection-tr](https://github.com/tetsu859/tomodachi-collection-tr) |
| Hotel Dusk: Room 215 | v1.0 | [hotel-dusk-tr](https://github.com/tetsu859/hotel-dusk-tr) |
| Chrono Trigger | v0.9.1 (test sürümü) | [chrono-trigger-tr](https://github.com/tetsu859/chrono-trigger-tr) |
| Phoenix Wright: Ace Attorney | v0.4 (test sürümü) | [ace-attorney-tr](https://github.com/tetsu859/ace-attorney-tr) |
