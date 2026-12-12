---
name: task-manager-design-skill
description: Koyu temalı, sol kenar çubuklu, veri yoğun sistem izleme ve yönetim arayüzleri tasarlamak için uygulanabilir UI/UX kuralları sunar. Tablo tabanlı kaynak listeleri, canlı grafik panelleri veya kart tabanlı ayar ekranları içeren yeni masaüstü/web arayüzleri oluştururken bu skill'i kullan.
---

# Task Manager Design Skill

Bu skill, koyu modda çalışan, sol dikey gezinme çubuğuna sahip, yüksek veri yoğunluklu bir sistem izleme ve yönetim arayüzü tasarım dilini tanımlar. Teknoloji veya programlama dilinden bağımsızdır; amaç, görsel referans olmadan tutarlı yeni ekranlar üretebilmektir.

> **Önemli kural:** Bu skill'de `(tahmin)` olarak işaretlenen değerler görsel ölçümden tahmin edilmiştir. `belirsiz / gözlemlenmedi` olarak işaretlenen durumları uydurma; projenin kendi tasarım sistemine göre karar ver veya kullanıcıya sor.

---

## 1. Temel Tasarım İlkeleri

1. **Katmanlı Koyu Yüzey Hiyerarşisi:** Kabuk (başlık çubuğu ve sol kenar çubuğu) hafif renk tonlu, yarı saydam/bulanık koyu yüzeye sahiptir; ana içerik yüzeyi ise daha opak, nötr ve koyu tutulur. Gölgeler yerine yüzey tonu farkı ve `1px` ince kenarlıklar kullanılır.
2. **Tekil ve Ölçülü Vurgu Rengi:** Yeşil vurgu rengi (`#4CC24E`) yalnızca aktif sekme göstergesi, arama odağı, seçili onay kutuları, bağlantılar ve veri yoğunluğu (ısı haritası) için kullanılır. Dekoratif amaçla dağıtılmaz.
3. **Veri Yoğunluğu ve Okunabilirlik Dengesi:** Sayısal sütunlar sağa, metin sütunları sola hizalanır. Yoğun tablolarda satır yüksekliği kompakt (`~28px–30px`) tutulur; yoğunluk farkı kademeli ısı haritası tonlarıyla hızlı taranabilir hâle getirilir.
4. **Bağlamsal Üst Araçlar:** Üst başlık çubuğundaki arama kutusu yalnızca filtrelenebilir liste/tablo görünümlerinde gösterilir; grafik/telemetri ve ayar görünümlerinde gizlenir.
5. **Üç Net İçerik Kalıbı:** Tüm ekranlar üç ana kalıptan birine oturur:
   - **Kalıp A:** Sabit başlıklı, gruplanabilir ve filtrelenebilir veri tablosu.
   - **Kalıp B:** Sol mini-grafikli özet liste + sağda canlı grafik ve metrik detay paneli.
   - **Kalıp C:** Bölüm başlıkları altında gruplanmış, yuvarlatılmış ayar kartları ve akordeon listeleri.

---

## 2. Adım Adım Kullanım

Yeni bir ekran veya bileşen üretirken şu sırayı izle:

1. **Ekran kalıbını seç:** Üreteceğin ekranın Kalıp A (tablo), Kalıp B (grafik/telemetri) veya Kalıp C (ayarlar) olduğuna karar ver.
2. **İskeleti kur:** `references/layout.md` dosyasını oku; başlık çubuğu, sol kenar çubuğu, komut çubuğu ve içerik alanı oranlarını yerleştir. Arama kutusunun bu ekranda görünür olup olmayacağını belirle.
3. **Görsel token'ları uygula:** `references/tokens.md` dosyasını oku; yüzey renkleri, metin hiyerarşisi, vurgu rengi, tipografi, köşe yuvarlaklığı ve boşluk sistemini uygula.
4. **Bileşenleri yerleştir:** `references/components.md` dosyasını oku; buton, tablo satırı, ısı haritası hücresi, açılır liste, onay kutusu ve kart durumlarını (normal, hover, seçili, pasif) tanımla.
5. **Etkileşim kurallarını bağla:** `references/interactions.md` dosyasını oku; sekme geçişi, canlı filtreleme, satır açma/kapama, sabit başlıkla kaydırma ve canlı veri yenileme davranışlarını ekle.
6. **Kontrol listesinden geçir:** Teslim etmeden önce Bölüm 5'teki kontrol listesini doğrula.

---

## 3. Referans Dosyaları Haritası

| Ne Zaman Okunmalı? | Dosya | İçerik |
| :--- | :--- | :--- |
| Renk paleti, ısı haritası kademeleri, grafik renkleri, yazı tipi boyutları, köşe ve boşluk ölçülerine bakarken | [references/tokens.md](references/tokens.md) | HEX renkler, tipografi ölçeği, `px` boşluk ve köşe değerleri |
| Sayfa iskeleti, 3 ana ekran kalıbı, arama kutusu görünürlüğü veya panel oranlarını kurarken | [references/layout.md](references/layout.md) | Bölge ölçüleri, yerleşim kuralları ve ASCII şemalar |
| Tekrar kullanılan UI öğelerini ve durumlarını (normal / hover / seçili / pasif) tasarlarken | [references/components.md](references/components.md) | Gezinme öğesi, arama, komut çubuğu, tablo, kart, form kontrolleri |
| Tıklama, arama, kaydırma, satır genişletme ve canlı güncelleme mantığını kurgularken | [references/interactions.md](references/interactions.md) | Kullanıcı eylemi → arayüz tepkisi kuralları ve belirsiz etkileşimler |

---

## 4. Yap / Yapma Örnekleri

### Yap
- **Yap:** Tablo görünümünde sayısal sütunları sağa, metin sütunlarını sola hizala; üst toplam yüzdesini sütun adının hemen üzerinde daha büyük puntoyla (`~18px–20px`) göster.
- **Yap:** Sol gezinme menüsünde aktif öğeyi sol kenardaki ince yeşil çubuk (`3×16px`), hafif aydınlık arka plan ve yeşil ikonla birlikte vurgula.
- **Yap:** Grafik/telemetri ekranında her kaynak kategorisine (işlemci, bellek, disk, ağ, GPU gibi) tutarlı ve ayırt edilebilir ayrı bir çizgi rengi ata; grafik kutularını keskin köşeli (`0px`) tut.
- **Yap:** Seçim gerektiren komut çubuğu eylemlerini, aktif bir satır seçili değilken pasif (`#6E6A70`) durumda tut.
- **Yap:** Ayar ekranında başlık + açıklayıcı alt metin + sağa hizalı kontrol (açılır liste veya akordeon oku) yapısını yuvarlatılmış kartlar (`6px–8px`) içinde sun.

### Yapma
- **Yapma:** Grafik/telemetri veya ayar sayfalarında üst başlık çubuğunda arama kutusu gösterme.
- **Yapma:** Kartlar veya paneller arasında derin gölge (drop-shadow) kullanarak ayrım yapmaya çalışma; bunun yerine ton farkı ve `1px` kenarlık kullan.
- **Yapma:** Tüm tablo sekmelerine ısı haritası uygulama; ısı haritasını yalnızca kaynak kullanım yoğunluğu karşılaştırılan sayısal sütunlarda kullan.
- **Yapma:** Ayarlar sekmesinde sağ üst komut çubuğu veya `•••` taşma menüsü ekleme.
- **Yapma:** Referansta gözlemlenmeyen durumları (ör. sağ tık menüsü düzeni, açık tema paleti, daraltılmış kenar çubuğu genişliği) kesin kuralmış gibi dayatma; belirsiz olduğunu belirt.

---

## 5. Teslim Öncesi Kontrol Listesi

- [ ] Pencere kabuğu (başlık çubuğu + sol kenar çubuğu) ile ana içerik yüzeyi arasında renk tonu ve opaklık ayrımı var mı?
- [ ] Arama kutusu yalnızca tablo/liste görünümlerinde mi gösteriliyor; grafik ve ayar ekranlarında gizli mi?
- [ ] Sol kenar çubuğunda aktif öğe yeşil dikey çubuk + hafif arka plan + yeşil ikon ile belirtiliyor mu; `Ayarlar` (veya eşdeğeri) en alta sabitlenmiş mi?
- [ ] Tablolarda sütun başlıkları dikey kaydırma sırasında üstte sabit (sticky) kalıyor mu?
- [ ] Sayısal sütunlar sağa, ad/metin sütunları sola hizalı mı; uzun metinler kırpılarak (`...`) taşma önleniyor mu?
- [ ] Seçim gerektiren üst komut butonları, seçim yokken pasif durumda mı?
- [ ] Grafik çerçeveleri keskin köşeli (`0px`), form kontrolleri `4px`, ayar kartları `6px–8px` köşe yuvarlaklığına sahip mi?
- [ ] Gözlemlenmeyen durumlar (açık tema, sağ tık menüsü, responsive kırılım vb.) uydurulmadan açıkça not edildi mi?
