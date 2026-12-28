# Chrono Trigger Türkçe Yama

Nintendo DS oyunu **Chrono Trigger** (ABD) için ticari olmayan, tam Türkçe hayran çevirisi.

**Sürüm:** v1.0, 28.12.2026

Bu depo **yalnızca yama dosyasını** içerir. Oyunun kendisi (ROM) yoktur ve paylaşılmaz. Yamayı kendi oyun kopyanıza uygulamanız gerekir.

Metnin tamamı çevrildi ve bütün konuşmalar oyunun kendi kutusunda açılıp taşan ya da kesilen satır var mı diye bakıldı. Hikâyenin ana durakları sahnelere doğrudan atlanarak görüldü; oyun baştan sona elle oynanmadı. Ayrıntı: [Test](#test) ve [Bilinen eksikler](#bilinen-eksikler).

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

Yamalandıktan sonra çıkan dosyanın SHA-1 değeri: `5cc63d4e3d270e634d620893bf6f3e7996f3c640`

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
xdelta3 -d -s "Chrono Trigger (USA) (En,Fr).nds" "Chrono Trigger TR v1.0.xdelta" "Chrono Trigger (TR).nds"
```

### v0.9.1'den güncelleme
v0.9.1'i kurduysanız küçük güncelleme yaması `Chrono Trigger TR v0.9.1 - v1.0 (güncelleme).xdelta` dosyasını o ROM'a uygulayabilirsiniz (v0.9.1 ROM'unun SHA-1 değeri: `91043809b07d89c67701927c8c390c8f9744911a`). Çıkan dosya temiz ROM'a tam yama uygulamakla aynıdır. Tarayıcıda yalnız temiz ROM'a tam yama uygulanır.

v0.9 kullanıyorsanız ya da emin değilseniz temiz ROM'a tam yamayı uygulayın.

## Neler çevrildi

- Bütün konuşmalar, menüler, savaş yazıları, eşya ve teknik adları, harita yer adları, Ekstralar bölümü
- Yazılı grafikler: ekipman etiketleri, saha düğmeleri (EYLEM, IŞINLAN), başlık menüsü, dünya haritasındaki dönem tabelası (MS 1000, MÖ 65.000.000 ...), Johnny yarışının bayrakları ve göstergeleri, "Son" ekranı
- Jenerikteki görev unvanları ve yenilince çıkan yazı
- Anime ara sahnelerindeki yazılar, videonun içinde
- Ad girme ekranına ğ, Ğ, ı, İ, ş, Ş eklendi: karakterlere Türkçe ad verebilirsiniz

Bilerek İngilizce bırakılanlar: canavar adları (Reptite, Nu...), START, SELECT, HP ve MP.

## Nerede çalışır

| Ortam | Durum |
|---|---|
| melonDS | denendi, sahnelere atlanarak |
| DeSmuME | denenmedi |
| Flaş kart | denenmedi |
| DSi | denenmedi |
| 3DS | v0.9'un çalıştığı bildirildi (oyuncu bildirimi, 16.12.2026) |

3DS satırı bir oyuncunun bildirimidir; biz 3DS'te denemedik.

Tablo sitedeki Ayrıntılar penceresiyle aynıdır. "denenmedi" çalışmaz demek değil, bizim denemediğimiz demektir; denediyseniz [Issues](../../issues) bölümünden bildirin.

## Bilinen eksikler

- Oyun baştan sona elle oynanmadı; sahnelere doğrudan atlanarak bakıldı.
- "Yeniden Buluşma", "Guardia'nın Varisi" ve "Rüyanın Sonsözü" sonları ile ilk sonun kapanışı kendi sahnesinde görülmedi. Metinleri konuşma kutusunda açılıp bakıldı.
- Epoch'la uçuş görülmedi.
- Biz gerçek konsolda denemedik.
- İki konsol isteyen kablosuz Arena karşılaşması denenmedi, yalnız menüleri açıldı.
- Videolarda kapanıştaki "fin", oyunun adı ve açılıştaki tarih sayacı (B.C. / A.D.) özgün hâliyle durur.

## Test

melonDS ile, sahnelere doğrudan atlanarak:

- Bütün konuşmalar (5.377 ileti) oyunun kendi kutusunda açıldı, satırların sığdığı ölçüldü.
- Her çağın ana durakları, yan görevler, Kayıp Mabet ve Boyut Girdabı: 258 durak.
- On üç sonun dokuzu jeneriğe kadar.
- Ana menü, envanter, dükkân, ad girme, kayıt, savaş, canavar ve eşya ansiklopedileri, Ekstralar, Arena menüleri ve robot yarışının iki modu.
- Yazılı iki anime videosu baştan sona.

Başlangıçtan Gato savaşına kadar olan bölüm v0.9 ile elle oynandı.

## Kayıt dosyası

Eski Türkçe sürümde aldığınız oyun kaydı (`.sav`) v1.0'da da açılır.

İngilizce sürümde başladığınız oyuna devam edebilirsiniz. `.sav` dosyasının adını yamalı ROM'un adıyla aynı yapın (ör. `Chrono Trigger (TR).sav`). Emülatör kayıt anları (save state) sürümler arasında taşınmaz; oyunun kendi kaydını kullanın.

Bu, melonDS'te iki yönde denendi: İngilizce ROM'un oyun içinde aldığı kayıt Türkçe ROM'da aynı yerden yüklenir (karakter, seviye, altın ve süre aynıdır, konuşmalar Türkçe akar); Türkçe ROM'un aldığı kayıt da İngilizce ROM'da aynı biçimde açılır. Kayıt listesindeki bölüm adı kayıtta değil oyunda durur: aynı kayıt Türkçe ROM'da "Kraliçe Dönüyor", İngilizce ROM'da "The Queen Returns" görünür.

Kayıt anları (melonDS'te .ml1-.ml8) ne İngilizce ve Türkçe ROM arasında ne de iki Türkçe sürüm arasında taşınır: yüklenince kara ekran ya da donma olur. Yamadan ya da güncellemeden önce oyunun içinden kaydedin (dünya haritasında menü > Kaydet).

**Güncelleme:** Yeni sürümün tam yaması yine **temiz (orijinal) ROM'a** uygulanır, eski Türkçe ROM'a değil. Adında "güncelleme" olan küçük yama yalnız bir önceki Türkçe sürüme uygulanır. Yamalayıcı hata verdiyse çıkan dosyayı silin, kullanmayın: hata verse bile yarım, bozuk bir dosya bırakabilir. Doğru sonucun SHA-1 değeri [Uyumlu sürüm](#uyumlu-sürüm) bölümünde ve `OKUBENI.txt` dosyasında yazar. Güncellemeden önce oyunun içinden kaydedin; yeni ROM'a eskisinin adını verin ya da `.sav` dosyasının adını yeni ROM'un adına çevirin.

## Hata bildirimi

Yazım hatası, taşan ya da kesilen satır, İngilizce kalan bir yer ya da donma görürseniz [Issues](../../issues) bölümüne ekran görüntüsüyle ve oyunun neresinde olduğunu belirterek yazın. İlerleyen bölümlerden gelen bildirimler özellikle değerli.

Bildirim formu yama sürümünü, nerede oynadığınızı (emülatör ya da konsol), oyunun neresinde olduğunu ve ne gördüğünüzü sorar.

## Sürüm notları

- **v1.0** (28.12.2026): anime videolarındaki yazılar, jenerik unvanları ve yenilgi yazısı Türkçe; kesilen iki satır düzeltildi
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
| Professor Layton and the Curious Village | v1.1 | [professor-layton-tr](https://github.com/tetsu859/professor-layton-tr) |
| Tomodachi Collection | v1.1 | [tomodachi-collection-tr](https://github.com/tetsu859/tomodachi-collection-tr) |
| Hotel Dusk: Room 215 | v1.0 | [hotel-dusk-tr](https://github.com/tetsu859/hotel-dusk-tr) |
| Chrono Trigger | v1.0 | [chrono-trigger-tr](https://github.com/tetsu859/chrono-trigger-tr) |
| Pokémon Black | v1.0 | [pokemon-black-tr](https://github.com/tetsu859/pokemon-black-tr) |
| Phoenix Wright: Ace Attorney | v1.0 | [ace-attorney-tr](https://github.com/tetsu859/ace-attorney-tr) |
| Inazuma Eleven | v1.0.1 | [inazuma-eleven-tr](https://github.com/tetsu859/inazuma-eleven-tr) |
| The World Ends With You | v1.0 | [the-world-ends-with-you-tr](https://github.com/tetsu859/the-world-ends-with-you-tr) |
