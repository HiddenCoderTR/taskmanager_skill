# Bileşen Kataloğu ve Durumları

Aşağıdaki bileşenler arayüz genelinde tekrar kullanılır. `gözlemlenmedi` olarak işaretlenen durumlar görsel referansta yer almadığı için uydurulmamalı, projenin kendi tasarım kurallarıyla netleştirilmelidir.

---

## 1. Gezinme Menüsü Öğesi (Nav Item)
- **Yapı:** Tam satır genişliğinde (`~38px` yükseklik, `4px` köşe), solda `16×16px` çizgisel ikon + `~12px` boşluk + tek satır etiket.
- **Normal:** Şeffaf arka plan, `#F3F3F3` ikon ve metin.
- **Hover:** `#362A3B` arka plan dolgusu.
- **Seçili:** `#362A3B` arka plan, sol iç kenarda ortalanmış `3×16px` yuvarlatılmış yeşil çubuk (`#4CC24E`), yeşil tonlu ikon, beyaz metin.
- **Pasif:** `gözlemlenmedi`.

## 2. Başlık Çubuğu Arama Kutusu (Search Input)
- **Yapı:** `~380×32px`, `4px` köşe, sol içte `16×16px` büyüteç ikonu, metin alanı, metin girildiğinde sağ içte `✕` temizleme butonu.
- **Normal:** `#201823` arka plan, `1px` ince kenarlık (`#38303A`), `#A69FA8` yer tutucu metin.
- **Hover:** `gözlemlenmedi`.
- **Odaklı / Yazarken:** `#18131A` arka plan, alt kenarda `2px solid #4CC24E` vurgu çizgisi, beyaz metin ve sağda `✕` butonu. Kısa süreli koyu araç ipucu (tooltip) desteklenir.
- **Pasif:** `gözlemlenmedi`.

## 3. Komut Çubuğu Butonu (Command Bar Action)
- **Yapı:** Yatay ikon (`16×16px`) + `~6px–8px` boşluk + etiket. İkon-only taşma varyantı `•••` biçimindedir.
- **Normal (Aktif):** Şeffaf arka plan, `#F3F3F3` ikon ve metin.
- **Hover:** `gözlemlenmedi`.
- **Seçili / Basılı:** `gözlemlenmedi`.
- **Pasif (Disabled):** `#6E6A70` ikon ve metin (seçili tablo satırı yokken seçim gerektiren tüm eylemler bu durumdadır).

## 4. Veri Tablosu Satırı (Data Row)
- **Yapı:** `~28px–30px` yükseklik; opsiyonel açma/kapama oku (`>` / `v`), `16×16px` öğe ikonu, metin ve sayısal hücreler. Alt satırlar sola girintilenir.
- **Normal:** `#1B1A1D` zemin; ısı haritası aktif olan sayısal sütunlarda yoğunluğa göre `#1A281C` → `#1F4F24` → `#235D28` hücre dolgusu.
- **Hover:** `#2C282F` satır vurgusu.
- **Seçili:** `gözlemlenmedi`.
- **Pasif:** `gözlemlenmedi`.

## 5. Durum Rozeti / İkonu (Status Indicator)
- **Yapı:** Tablonun `Durum` sütununda kısa metin (`...` ile kırpılabilir) ve/veya `16×16px` semantik ikon.
- **Varyantlar:**
  - *Verimlilik / tasarruf modu:* Yeşil yaprak ikonu (`#57C85B`) + opsiyonel durum metni.
  - *Askıya alındı:* Sarı/amber çember duraklatma ikonu (`#D8AE30`).
  - *Metin tabanlı durum:* İkonsuz düz metin (ör. etkin/devre dışı, çalışıyor/durduruldu).

## 6. Performans Kaynak Kartı (Resource Selector Item)
- **Yapı:** Sol panelde tam genişlik; solda `~56×36px` keskin köşeli (`0px`) mini canlı grafik, sağda kaynak adı ve 1–2 satır canlı metrik özeti.
- **Normal:** Şeffaf arka plan, kaynak kategorisine özel renkte mini grafik çizgisi.
- **Hover:** `gözlemlenmedi`.
- **Seçili:** Vurgulu arka plan ve seçili kategori renginde çerçeveli mini grafik.
- **Pasif:** `gözlemlenmedi`.

## 7. Canlı Grafik Kartı (Live Chart Box)
- **Yapı:** Üstte sol etiket (opsiyonel açılır ok `v`) + sağda anlık yüzde veya kapasite üst sınırı; altında keskin köşeli (`0px`) dikdörtgen ızgara alanı (`#362F38` ızgara çizgileri, kategori renginde kenarlık, çizgi ve yarı saydam alan dolgusu).
- **Durumlar:** Sürekli canlı güncellenen görünüm. Açılır ok (`v`) menüsünün açık hâli `gözlemlenmedi`.

## 8. Ayar Kartı ve Akordeon (Settings Card / Expander)
- **Yapı:** `#2D232C` yüzey, `1px solid #38303A` kenarlık, `6px–8px` köşe, `~14px–16px` iç boşluk. Solda `16×16px` ikon, ortada başlık (`13px`) + alt açıklama (`11px–12px`, `#A69FA8`), sağda kontrol (açılır liste veya `^`/`v` oku).
- **Normal / Açık:** Akordeon açıkken sağda `^` oku görünür; alt satırlar kart içinde `1px solid #38303A` yatay çizgilerle ayrılır.
- **Kapalı / Hover:** `gözlemlenmedi`.

## 9. Açılır Liste (Dropdown / Select)
- **Yapı:** `~180px–200px` genişlik, `~32px` yükseklik, `4px` köşe, `#362C35` arka plan, `1px solid #4A4049` kenarlık, solda seçili metin, sağda `v` oku.
- **Normal:** Yukarıdaki standart görünüm.
- **Hover / Açık Menü / Pasif:** `gözlemlenmedi`.

## 10. Onay Kutusu (Checkbox)
- **Yapı:** `~18×18px` kutu (`4px` köşe) + `~10px` boşluk + `13px` etiket.
- **Seçili Değil (Normal):** Koyu şeffaf iç dolgu, ince açık gri kenarlık.
- **Seçili:** `#4CC24E` yeşil dolgu, `#111111` onay işareti (`✓`).
- **Hover:** `gözlemlenmedi`.
- **Pasif (Disabled):** Sönük gri kenarlık ve `#6E6A70` etiket metni.

## 11. İkincil Buton (Secondary Button)
- **Yapı:** İçeriğe göre genişlik (`~150px–220px`), `~32px` yükseklik, `4px` köşe, `#362C35` arka plan, `1px solid #4A4049` kenarlık, `#F3F3F3` metin (`13px`).
- **Normal:** Yukarıdaki standart görünüm.
- **Hover / Basılı / Pasif:** `gözlemlenmedi`.

## 12. Metin Bağlantısı (Inline Link)
- **Yapı:** `11px–12px`, `#6CCB6F` yeşil metin (alt çizgisiz normal durum).
- **Hover / Ziyaret Edilmiş:** `gözlemlenmedi`.
