# Chrono Trigger Türkçe Yama

Nintendo DS oyunu **Chrono Trigger** (ABD) için ticari olmayan, tam Türkçe hayran çevirisi.

Bu depo **yalnızca yama dosyasını** içerir. Oyunun kendisi (ROM) yoktur ve paylaşılmaz. Yamayı kendi oyun kopyanıza uygulamanız gerekir.

> **v0.9 bir test sürümüdür.** Çeviri tamamdır, ama oyun içinde şimdilik yalnız başlangıç bölümü oynandı. Ayrıntılar [Test](#test) bölümünde.

![Oyun içinden ekranlar: Melchior'un dükkânı, dünya haritası, ekipman ekranı, ad girme](ekranlar.png)

## Uyumlu sürüm

| | |
|---|---|
| Oyun | Chrono Trigger (USA) (En,Fr) |
| Oyun kodu | YQUE |
| Dosya boyutu | 134.217.728 bayt (128 MB) |
| SHA-1 | `11f9e8204e484eab42181b210c9f214584be75bf` |

Yama **yalnızca bu sürümde** çalışır. Avrupa ya da Japonya baskısı ve önceden değiştirilmiş kopyalar farklı dosyalardır, yama bunlara uygulanamaz.

Yamalandıktan sonra çıkan dosyanın SHA-1 değeri: `718e75938796eff05fa0a3e3dec9f5824912a575`

**Dil:** Türkçe metin İngilizcenin yerine yazıldı. Konsolun ya da emülatörün dil ayarı Fransızca ise oyun Fransızca açılır; dil ayarını İngilizce yapın.

## İndirme

[Releases](../../releases) sayfasından en son sürümü indirin ya da doğrudan [`patch/`](patch) klasöründeki `.xdelta` dosyasını alın.

## Nasıl uygulanır

### Tarayıcıdan (program kurmadan)
1. [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/) sayfasını açın.
2. **ROM file:** `Chrono Trigger (USA) (En,Fr).nds`
3. **Patch file:** `Chrono Trigger TR v0.9.xdelta`
4. **Apply patch** düğmesine basın ve çıkan dosyayı kaydedin.

İşlem tamamen tarayıcınızda yapılır, dosyanız hiçbir sunucuya yüklenmez.

### Windows
[Delta Patcher](https://github.com/marco-calautti/DeltaPatcher) ile: *Original file* olarak ROM'u, *XDelta patch* olarak yama dosyasını seçip **Apply patch**'e basın. İşlemden önce ROM'unuzun bir yedeğini alın.

### Android
UniPatcher uygulamasıyla ROM'u ve yama dosyasını seçip uygulayın.

### Linux / macOS
```
xdelta3 -d -s "Chrono Trigger (USA) (En,Fr).nds" "Chrono Trigger TR v0.9.xdelta" "Chrono Trigger (TR).nds"
```

## Neler çevrildi

- Bütün konuşmalar, menüler, savaş yazıları, eşya, teknik ve canavar adları, harita yer adları, Ekstralar bölümü
- Yazılı grafikler: ekipman etiketleri, saha düğmeleri (EYLEM, IŞINLAN), başlık menüsü, dünya haritasındaki dönem tabelası (MS 1000, MÖ 65.000.000 ...), Johnny yarışı bayrakları, "Son" ekranı
- Anime ara sahnelerinin Türkçe altyazısı alt ekranda çıkar
- Ad girme ekranına ğ, Ğ, ı, İ, ş, Ş eklendi: karakterlere Türkçe ad verebilirsiniz

## Bilinen eksikler

- Anime videolarının içine gömülü İngilizce yazı üst ekranda kalır; Türkçesi alt ekrandadır.
- Jenerik yazı tipinde Türkçe harf olmadığı için jenerikte ı ş ğ yerine i s g kullanıldı.
- Johnny yarışındaki REST, W.P., LEFT göstergeleri ile START, SELECT, HP, MP İngilizce bırakıldı.

## Kayıt dosyası

İngilizce sürümde başladığınız oyuna devam edebilirsiniz. `.sav` dosyasının adını yamalı ROM'un adıyla aynı yapın (ör. `Chrono Trigger (TR).sav`). Emülatör kayıt anları (save state) sürümler arasında taşınmaz; oyunun kendi kaydını kullanın.

## Test

melonDS ile başlangıçtan Gato savaşına kadar oynandı: açılış, ad girme, Crono'nun evi, Bin Yıl Fuarı, Melchior'un dükkânı, Marle ile tanışma, bütün menüler, savaş ekranı ve savaş sonu.

Oyun içinde henüz görülmeyenler: sonraki bölümler, anime ara sahneleri (altyazı ayrı bir denemede çalıştı), robot yarışı, Arena, jenerik ve bitiş. Gerçek konsolda (flaş kart) denenmedi.

## Hata bildirimi

Yazım hatası, taşan ya da kesilen satır, İngilizce kalan bir yer ya da donma görürseniz [Issues](../../issues) bölümüne ekran görüntüsüyle ve oyunun neresinde olduğunu belirterek yazın. İlerleyen bölümlerden gelen bildirimler özellikle değerli.

## Sürüm notları

- **v0.9**: ilk sürüm (test)

---

Bu ticari olmayan bir hayran çevirisidir. Chrono Trigger Square Enix'e aittir. Yama ve ROM satılamaz.
