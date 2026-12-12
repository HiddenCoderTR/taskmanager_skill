# Etkileşim Kuralları

Bu dosya, kullanıcı eylemlerine karşılık arayüzün nasıl tepki vermesi gerektiğini tanımlar.

---

## 1. Sekme Geçişi (Gezinme Menüsü)
- **Kullanıcı eylemi:** Sol gezinme menüsünde farklı bir sekmeye tıklama.
- **Arayüz tepkisi:**
  1. Aktif vurgu (sol yeşil dikey çubuk + `#362A3B` arka plan + yeşil ikon) anında yeni sekmeye taşınır; belirgin bir geçiş animasyonu yoktur.
  2. Sağ içerik alanı ve komut çubuğu yeni sekmenin kalıbına göre güncellenir.
  3. **Bağlamsal arama kutusu kuralı:** Tablo/liste sekmelerinde üst arama kutusu görünür kalır; grafik/telemetri veya ayarlar sekmelerine geçildiğinde gizlenir.
  4. **Aşamalı tablo yüklemesi:** Çok sütunlu veya yüksek satır sayılı tablolarda önce sütun başlıkları ve komut çubuğu hemen çizilir, satır verileri hazır olduğunda tabloyu doldurur.

## 2. Canlı Arama ve Filtreleme
- **Kullanıcı eylemi:** Üst arama kutusuna tıklama ve metin yazma.
- **Arayüz tepkisi:**
  1. Arama kutusu koyulaşır (`#18131A`) ve alt kenarında `2px` yeşil odak çizgisi (`#4CC24E`) belirir.
  2. İlk karakter girildiğinde kutunun sağ içinde `✕` temizleme butonu ortaya çıkar.
  3. Tablo satırları ve grup sayaçları (`Grup Adı (N)`) yazılan metne göre canlı olarak filtrelenir; eşleşme olmayan gruplar `(0)` sayacıyla görünebilir.
- **Kullanıcı eylemi:** `✕` temizleme butonuna tıklama.
- **Arayüz tepkisi:** Arama metni temizlenir, yer tutucu metin geri gelir ve odak çizgisi kalkar. *(Not: Referans kayıtta `✕` tıklamasından sonra tablonun filtrelenmiş kaldığı gözlemlenmiştir; yeni uygulamalarda temizleme eyleminin filtreyi de anında sıfırlaması önerilir `(tahmin)`.)*

## 3. Hiyerarşik Satır Açma / Kapama
- **Kullanıcı eylemi:** Alt öğe içeren bir tablo satırının solundaki `>` okuna tıklama.
- **Arayüz tepkisi:** Ok aşağı (`v`) döner ve alt öğeler ana satırın hemen altında, bir seviye sağa girintili olarak anında listelenir.

## 4. Hover (Üzerine Gelme) Geri Bildirimi
- **Kullanıcı eylemi:** İmleci sol menü öğesi veya tablo satırı üzerine getirme.
- **Arayüz tepkisi:** Öğenin arka planında yumuşak bir aydınlanma (`#362A3B` veya `#2C282F`) oluşur. İmleç ayrıldığında anında normal duruma döner.

## 5. Kaydırma (Scroll) Davranışı
- **Tablo ekranlarında (Kalıp A):** Yalnızca satır gövdesi dikey kayar; üst komut çubuğu ve tablo sütun başlıkları sabit (sticky) kalır.
- **Grafik/telemetri ekranlarında (Kalıp B):** Sol kaynak listesi ve sağ detay paneli birbirinden bağımsız dikey kaydırılır. Sağ panel kaydırıldığında grafik başlığı ve üst grafikler yukarı çıkar, alt metrik ve teknik bilgi alanları görünür olur.
- **Ayar ekranlarında (Kalıp C):** Sayfa başlığı ve tüm ayar kartları tek bir dikey akış içinde birlikte kayar.
- **Kaydırma çubuğu:** İnce (`~4px–6px`), koyu temayla uyumlu gri dikey çubuk kullanılır.

## 6. Canlı Veri Güncellemesi
- **Sıklık:** Tablo üst toplamları, satır kaynak kullanımları ve performans grafikleri düzenli aralıklarla (yaklaşık saniyede bir) anlık olarak güncellenir.
- **Grafik akışı:** Çizgi grafikler yeni veri eklendikçe sağdan sola doğru akar; sayısal etiketler eşzamanlı yenilenir.
- **Isı haritası tepkisi:** Hücre arka plan rengi, güncel sayısal değerin yoğunluk eşiğine göre dinamik olarak ton değiştirir.

---

## 7. Gözlemlenmeyen Etkileşimler

Aşağıdaki etkileşimler görsel referansta yer almamıştır; geliştirme sırasında ekip tarafından belirlenmelidir:

- **Satır seçimi ve komut çubuğu aktivasyonu:** Tekil/çoklu satır seçiminin rengi ve pasif komut butonlarının aktifleşme akışı.
- **Sağ tık bağlam menüleri ve `•••` taşma menüsü:** Menü yapısı, öğe sıralaması ve klavye kısayolları.
- **Sütun sıralama ve boyutlandırma:** Sütun başlığına tıklayarak artan (`^`) / azalan (`v`) geçişi ve sütun genişliği sürükleme davranışı.
- **Diyalog pencereleri:** Yeni görev çalıştırma, özellikler veya onay pencerelerinin yerleşimi.
- **Kenar çubuğu daraltma (`☰`) ve pencere boyutlandırma:** Dar ekranlarda responsive geçişler.
- **Arama sonuçsuz durumu:** Hiçbir satır eşleşmediğinde gösterilecek boş durum tasarımı.
- **Ayarlar form etkileşimleri:** Açılır liste menülerinin açılış biçimi, akordeon kapanma animasyonu ve buton hover durumları.
