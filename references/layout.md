# Yerleşim Kuralları ve Şemalar

Tüm arayüz, sabit bir pencere kabuğu (başlık çubuğu + sol gezinme menüsü) ve sekme türüne göre değişen üç ana içerik kalıbından oluşur.

---

## 1. Ana Pencere Kabuğu

```text
+-----------------------------------------------------------------------------------+
| [Icon] Uygulama Adı        [ 🔍 Arama kutusu (yalnızca liste sekmelerinde) ] — ☐ ✕ | ~44px
+-------------------+---------------------------------------------------------------+
| [☰]               |  Sayfa Başlığı                   [+ Birincil] [Pasif...] [•••]| ~52px
+-------------------+---------------------------------------------------------------+
| | [■] Aktif Sekme |                                                               |
|   [~] Sekme 2     |                                                               |
|   [↺] Sekme 3     |                     Ana İçerik Alanı                          |
|   ...             |            (Kalıp A, Kalıp B veya Kalıp C)                    |
|                   |                                                               |
|   (esnek boşluk)  |                                                               |
|   [⚙] Ayarlar     |                                                               |
+-------------------+---------------------------------------------------------------+
      ~224px                                   Kalan genişlik
```

### Bölge Kuralları
1. **Başlık çubuğu (`~44px` yükseklik):**
   - Sol: `16×16px` uygulama ikonu + `8px` boşluk + uygulama adı.
   - Orta: Arama kutusu (`~380px` genişlik, `~32px` yükseklik). **Kural:** Yalnızca Kalıp A (tablo/liste) ekranlarında görünür; Kalıp B (grafik/telemetri) ve Kalıp C (ayarlar) ekranlarında gizlenir.
   - Sağ: Standart pencere kontrol düğmeleri (`—`, `☐`, `✕`; her biri `~46×32px`).
2. **Sol gezinme menüsü (`~224px` sabit genişlik, açık hâlde):**
   - En üstte daraltma/genişletme butonu (`☰`). *(Daraltılmış genişlik ve davranış `gözlemlenmedi`.)*
   - Ana sekmeler dikey olarak sıralanır (`~38px` satır yüksekliği).
   - `Ayarlar` (veya eşdeğer yapılandırma sekmesi) esnek dikey boşlukla en alta sabitlenir.
3. **Komut çubuğu (`~52px` yükseklik):**
   - Kalıp A ve Kalıp B ekranlarında içerik alanının en üstünde yer alır.
   - Sol: Aktif sekme başlığı (`20px–22px` SemiBold).
   - Sağ: Yatay dizilmiş ikon + etiket aksiyon butonları ve en sağda `•••` taşma menüsü.
   - Kalıp C (Ayarlar) ekranında sağdaki aksiyon butonları ve `•••` menüsü yer almaz; yalnızca sayfa başlığı gösterilir.

---

## 2. İçerik Kalıbı A: Veri Yoğun Tablo

Kaynak listeleri, geçmiş kayıtları, başlangıç listeleri, hizmetler veya ayrıntılı sistem tabloları için kullanılır.

```text
+-------------------------------------------------------------------+
|  Sayfa Başlığı              [+ Yeni...] [Eylem 1] [Eylem 2] [•••] |
|  (Opsiyonel) Üst bilgi satırı / sağa hizalı özet metni            |
+-------------------------------------------------------------------+
|  Ad ^            | Durum   | %3 CPU  | %50 Bellek | %1 Disk       |  <- Sabit (sticky)
+------------------+---------+---------+------------+---------------+
|  Grup Başlığı (N)                                                 |
|  > [ic] Öğe Adı (K) | [🌿]  |    %0   |     %1,8   |   0 MB/sn     |
|  v [ic] Açık Öğe (2)|       |   %0,1  |     %3,1   |   0 MB/sn     |
|      [ic] Alt Öğe 1 |       |    %0   |     %0,3   |   0 MB/sn     |
|      [ic] Alt Öğe 2 | [🌿]  |    %0   |     %0,1   |   0 MB/sn     |
+-------------------------------------------------------------------+
```

### Kurallar
- **Opsiyonel üst bilgi bandı:** Komut çubuğu ile tablo arasında yer alabilir. İki varyasyonu vardır:
  - Sol hizalı açıklama + hemen altında yeşil eylem bağlantısı (ör. tarih aralığı bilgisi + geçmişi temizle).
  - Sağ hizalı tek satır özet metrik (ör. önyükleme süresi bilgisi).
- **Sabit sütun başlıkları:** İçerik dikey kaydırılırken sütun başlıkları üstte sabit kalır.
- **Sütun başlığı varyasyonları:**
  - *Basit başlık:* Tek satır metin + sıralama oku (`^`).
  - *Özetli sayısal başlık:* Üstte büyük punto canlı toplam (`%3`, `%50`), altında küçük punto sütun adı (`CPU`, `Bellek`).
- **Gruplama:** İsteğe bağlı olarak satırlar `Grup Adı (Sayı)` başlıkları altında ayrılır. Grup başlıklarının açma/kapama oku yoktur.
- **Hiyerarşik satırlar:** Alt öğe içeren satırlar solda `>` / `v` oku ve ad sonunda `(K)` alt öğe sayacı taşır; alt öğeler bir seviye sağa girintilenir.
- **Hizalama ve taşma:** Metin sütunları sola, sayısal sütunlar sağa hizalanır; sığmayan metinler `...` ile kırpılır.

---

## 3. İçerik Kalıbı B: İki Panelli Canlı Grafik ve Telemetri

Gerçek zamanlı kaynak izleme ve donanım/servis metrikleri için kullanılır.

```text
+-------------------------------------------------------------------+
|  Performans                                     [+ Yeni...] [•••] |
+---------------------+---------------------------------------------+
| [Mini] Kaynak 1     |  Seçili Kaynak Başlığı        Donanım Modeli|
|        Özet 1       |  +------------------+  +------------------+ |
| [Mini] Kaynak 2     |  | Grafik 1 v   X%  |  | Grafik 2 v   Y%  | |
|        Özet 2       |  | ~~~~~~~~~~~~~~~~ |  | ~~~~~~~~~~~~~~~~ | |
| [Mini] Kaynak 3     |  +------------------+  +------------------+ |
|        Özet 3       |  +------------------+  +------------------+ |
|  ...                |  | Grafik 3 v   Z%  |  | Grafik 4 v   W%  | |
| [Mini] Seçili Kayn. |  +------------------+  +------------------+ |
|                     |  +----------------------------------------+ |
|                     |  | Tam Genişlik Grafik 1        Üst Sınır | |
|                     |  +----------------------------------------+ |
|                     |  +----------------------------------------+ |
|                     |  | Tam Genişlik Grafik 2        Üst Sınır | |
|                     |  +----------------------------------------+ |
|                     |  Metrik A    Metrik B   | Anahtar 1: Değer  |
|                     |  Büyük Val   Büyük Val  | Anahtar 2: Değer  |
+---------------------+---------------------------------------------+
       ~190px                           Kalan alan (kaydırılabilir)
```

### Kurallar
- **Sol kaynak listesi (`~190px` genişlik):** Bağımsız dikey kaydırılabilir. Her öğe solda `~56×36px` mini canlı grafik, sağda kaynak başlığı ve 1–2 satır canlı özet değer içerir.
- **Sağ detay paneli:** Dikey kaydırılabilir.
  - Üst başlıkta solda kaynak kategorisi (`20px–22px`), sağda teknik model/ad (`14px`).
  - Alt grafikler ihtiyaca göre **2×2 ızgara** (her grafikte sol üstte görünüm seçici ok `v`, sağ üstte anlık yüzde) ve/veya **tam genişlikli yığılmış grafikler** (sağ üstte maksimum kapasite etiketi) biçiminde dizilir.
  - Grafiklerin altında iki sütunlu özet bölgesi yer alır: solda büyük puntolu 2 sütunlu metrik ızgarası, sağda hizalanmış anahtar-değer teknik bilgi listesi.

---

## 4. İçerik Kalıbı C: Kart Tabanlı Ayarlar

Yapılandırma ve tercih ekranları için kullanılır.

```text
+-------------------------------------------------------------------+
|  Ayarlar                                                          |
|                                                                   |
|  Bölüm Başlığı 1                                                  |
|  +-------------------------------------------------------------+  |
|  | [ic] Ayar Başlığı                      [ Seçili Değer   v ] |  |
|  |      Kısa açıklayıcı alt metin                              |  |
|  +-------------------------------------------------------------+  |
|                                                                   |
|  Bölüm Başlığı 2                                                  |
|  +-------------------------------------------------------------+  |
|  | [ic] Akordeon Başlığı                                    ^  |  |
|  |      Kısa açıklayıcı alt metin                              |  |
|  |-------------------------------------------------------------|  |
|  |      [ ] Seçenek 1                                          |  |
|  |-------------------------------------------------------------|  |
|  |      [✓] Seçenek 2                                          |  |
|  +-------------------------------------------------------------+  |
|                                                                   |
|  Tekil Eylem Bölümü                                               |
|  [ İkincil Eylem Butonu ]                                         |
+-------------------------------------------------------------------+
```

### Kurallar
- Tek sütunlu, dikey kaydırılabilir kart akışı kullanılır.
- Her bölüm kalın (`14px` SemiBold) bir bölüm başlığıyla başlar; aynı bölümdeki kartlar arasında `~4px`, bölümler arasında `~20px–24px` boşluk bırakılır.
- Ayar kartları 3 tiptedir:
  1. **Seçimli kart:** Sol ikon + başlık/açıklama + sağda açılır liste (`~180px–200px`).
  2. **Akordeon kart:** Sol ikon + başlık/açıklama + sağda `^`/`v` oku; açıkken altında `1px` ayırıcı çizgilerle bölünmüş onay kutusu satırları yer alır.
  3. **Bilgi + liste kartı:** Başlık, açıklama, yeşil yardım bağlantısı ve doğrudan altında onay kutusu satırları.
- Yıkıcı olmayan veya yardımcı tekil eylemler (sıfırlama, geri bildirim vb.) tam genişlikli kart yerine bölüm başlığının hemen altında tekil ikincil buton olarak yer alır.

---

## 5. Belirsiz Yerleşim Noktaları

- **Duyarlı (responsive) kırılımlar:** Pencere daraltıldığında kenar çubuğunun otomatik daralıp daralmadığı ve komut butonlarının `•••` menüsüne hangi genişlikte taşındığı `gözlemlenmedi`.
- **Daraltılmış kenar çubuğu genişliği:** `☰` butonuna tıklandığındaki dar görünüm `gözlemlenmedi`.
