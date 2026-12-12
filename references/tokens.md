# Tasarım Token'ları

Bu dosyadaki HEX renkler ve `px` değerleri ekran kaydından görsel olarak ölçülmüş yaklaşık değerlerdir. Kesin sistem sabiti olduğu doğrulanamayanlar `(tahmin)` ile işaretlenmiştir.

---

## 1. Yüzey ve Tema Katmanları

- **Mod:** Koyu tema (varsayılan sistem ayarına bağlı). Açık tema paleti `gözlemlenmedi`.
- **Kabuk efekti:** Başlık çubuğu ve sol kenar çubuğunda arka plan renginden hafif mor/bordo ton alan bulanık yarı saydam yüzey kullanılır. İçerik alanı daha opak ve nötr koyu renktedir.
- **Gölge politikası:** Kart ve panellerde belirgin gölge yoktur; katman ayrımı yüzey tonu + `1px` kenarlık ile sağlanır. Yalnızca yüzen araç ipuçlarında (tooltip) hafif gölge kullanılır.

### Yüzey Renkleri

| Token Adı | Yaklaşık HEX | Kullanım Alanı |
| :--- | :--- | :--- |
| `surface.shell.top` | `#241628` → `#1E1821` | Başlık çubuğu (soldan sağa hafif geçişli koyu morumsu ton) |
| `surface.sidebar` | `#251629` | Sol gezinme menüsü arka planı |
| `surface.content` | `#1B1A1D` | Tablo ve performans ana içerik alanı |
| `surface.settings.bg` | `#231922` | Ayarlar sayfası arka planı |
| `surface.settings.card` | `#2D232C` | Ayarlar kartı ve akordeon gövdesi |
| `surface.input` | `#201823` | Arama kutusu (normal durum) |
| `surface.input.focus` | `#18131A` | Arama kutusu (odaklı durum) |
| `surface.control` | `#362C35` | Açılır liste (dropdown) ve ikincil buton arka planı |
| `surface.hover.sidebar` | `#362A3B` | Gezinme öğesi hover / seçili arka planı (`rgba(255,255,255,0.06)` `(tahmin)`) |
| `surface.hover.row` | `#2C282F` | Tablo satırı hover arka planı |

### Kenarlık ve Ayırıcılar

| Token Adı | Değer | Kullanım Alanı |
| :--- | :--- | :--- |
| `border.subtle` | `1px solid #38303A` | Panel ayırıcıları, kart kenarlıkları, akordeon içi yatay çizgiler |
| `border.control` | `1px solid #4A4049` | Açılır liste ve ikincil buton kenarlıkları |
| `border.focus.bottom` | `2px solid #4CC24E` | Odaklı arama kutusunun alt vurgu çizgisi |

---

## 2. Metin ve Vurgu Renkleri

| Token Adı | Yaklaşık HEX | Kullanım Alanı |
| :--- | :--- | :--- |
| `text.primary` | `#FFFFFF` / `#F3F3F3` | Sayfa başlıkları, satır adları, büyük metrik değerleri |
| `text.secondary` | `#A69FA8` | Alt açıklamalar, yer tutucu (placeholder), sütun ve metrik etiketleri |
| `text.disabled` | `#6E6A70` | Pasif komut çubuğu butonları ve pasif onay kutusu etiketleri |
| `accent.primary` | `#4CC24E` | Aktif sekme dikey çubuğu, arama odak çizgisi, seçili onay kutusu dolgusu |
| `accent.link` | `#6CCB6F` | Metin içi eylem ve yardım bağlantıları |
| `accent.on-fill` | `#111111` | Yeşil onay kutusu içindeki onay işareti (`✓`) |

---

## 3. Semantik Durum ve Veri Görselleştirme Renkleri

### Durum İkonları

| Anlam | Yaklaşık HEX | Görsel Biçim |
| :--- | :--- | :--- |
| Tasarruf / düşük öncelik durumu | `#57C85B` | İnce çizgili yeşil yaprak ikonu |
| Askıya alındı / duraklatıldı durumu | `#D8AE30` | Sarı/amber çember içinde duraklatma ikonu |

### Tablo Isı Haritası (Kaynak Yoğunluğu)

Yalnızca kaynak kullanım yoğunluğunu gösteren tablo sütunlarında kullanılır:

| Yoğunluk Kademesi | Yaklaşık HEX | Kullanım |
| :--- | :--- | :--- |
| Düşük / sıfır kullanım | `#1A281C` | Çok düşük veya `%0` değer içeren hücreler |
| Orta kullanım | `#1F4F24` | Belirgin tüketim gösteren tekil satır hücreleri |
| Yüksek kullanım / toplam | `#235D28` | Yüksek toplam yüzde gösteren sütun başlığı veya yoğun hücreler |

### Canlı Grafik Renkleri (Kaynak Kategorisine Göre)

| Kategori | Çizgi Rengi (HEX) | Dolgu / Çerçeve Notu |
| :--- | :--- | :--- |
| İşlemci (CPU) | `#4DA6FF` | Mavi çizgi + yarı saydam mavi dolgu |
| Bellek | `#B565D8` | Mor çizgi + yarı saydam mor dolgu |
| Depolama / Disk | `#4CAF50` | Yeşil çizgi + yarı saydam yeşil dolgu |
| Ağ (Kablolu / Kablosuz) | `#B57A50` | Bronz/turuncu-kahve çizgi |
| GPU (Detay grafikleri) | `#B855B8` | Dolgu `#3E2042`, çerçeve `#734078`, ızgara `#362F38` |

---

## 4. Tipografi

- **Yazı tipi ailesi:** Modern, nötr, yüksek okunabilirlikli sans-serif sistem yazı tipi (Segoe UI Variable benzeri `(tahmin)`).
- **Sayısal hizalama:** Tablo değerleri ve canlı güncellenen sayaçlarda kaymayı önlemek için sabit genişlikli rakamlar (`tabular-nums`) önerilir `(tahmin)`.

| Rol | Boyut (yaklaşık) | Kalınlık |
| :--- | :--- | :--- |
| Pencere başlığı | `12px` | Regular (400) |
| Sayfa ana başlığı / Detay panel başlığı | `20px–22px` | SemiBold (600) |
| Büyük metrik değeri / Sütun üstü toplam yüzde | `18px–20px` | Regular (400) – Medium (500) |
| Bölüm başlığı / Tablo grup başlığı | `14px` | SemiBold (600) |
| Gezinme öğesi / Komut butonu | `13px–14px` | Regular (400) |
| Tablo satır metni / Kart başlığı / Form etiketi | `13px` | Regular (400) |
| Alt açıklama / Sütun etiketi / Grafik etiketi | `11px–12px` | Regular (400) |

---

## 5. İkonlar, Köşe Yuvarlaklığı ve Boşluk Sistemi

### İkonlar
- **Sistem ikonları:** `16×16px`, tek renkli, ince çizgili (`~1px–1.5px` stroke).
- **Öğe ikonları:** Tablo satırlarında `16×16px` renkli uygulama/öğe ikonu veya jenerik sistem ikonu.

### Köşe Yuvarlaklığı (Border Radius)

| Öğe | Değer |
| :--- | :--- |
| Canlı grafik çerçeveleri | `0px` (keskin köşe) |
| Gezinme öğesi, arama kutusu, açılır liste, ikincil buton, onay kutusu | `4px` |
| Ayar kartları ve akordeon kapsayıcıları | `6px–8px` |
| Aktif sekme sol gösterge çubuğu | `2px` (tam yuvarlatılmış uçlar) |

### Boşluk Ölçeği (`4px` / `8px` tabanlı `(tahmin)`)

| Kullanım | Yaklaşık Değer |
| :--- | :--- |
| Kenar çubuğu dış yatay boşluk | `4px–8px` |
| İçerik alanı yatay kenar boşluğu | `20px–24px` |
| Tablo satır yüksekliği | `28px–30px` |
| Gezinme öğesi yüksekliği | `36px–40px` |
| Komut çubuğu butonları arası boşluk | `12px–16px` |
| Ayar kartı iç boşluğu (padding) | `14px–16px` |
| Aynı bölümdeki ayar kartları arası boşluk | `4px` |
| Ayar bölümleri arası dikey boşluk | `20px–24px` |
| İnce dikey kaydırma çubuğu genişliği | `4px–6px` |
