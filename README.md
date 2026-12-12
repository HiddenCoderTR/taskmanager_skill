# task-manager-design-skill

Koyu temalı, sol kenar çubuklu, veri yoğun sistem izleme ve yönetim arayüzleri oluşturmak için hazırlanmış, programlama dilinden bağımsız bir AI tasarım skill'idir.

## Ne İşe Yarar?

Bu skill'i okuyan bir yapay zekâ ajanı, herhangi bir ekran görüntüsü veya analiz raporu görmeden şu kalıplarda tutarlı arayüzler üretebilir:

- **Kalıp A:** Sabit başlıklı, gruplanabilir, ısı haritalı ve canlı filtrelenebilir veri tabloları
- **Kalıp B:** Sol mini-grafik listesi + sağ canlı grafik ve metrik detay panelleri
- **Kalıp C:** Bölüm başlıkları altında yuvarlatılmış kartlar ve akordeon ayar ekranları

## Dosya Yapısı

```text
task-manager-design-skill/
├── SKILL.md                   # Ana talimatlar, ilkeler, yap/yapma örnekleri ve kontrol listesi
├── references/
│   ├── tokens.md              # Renkler (HEX), tipografi, boşluk ve köşe değerleri
│   ├── layout.md              # Pencere kabuğu, 3 içerik kalıbı ve ASCII şemalar
│   ├── components.md          # Tekrar kullanılan bileşenler ve durumları
│   └── interactions.md        # Tıklama, arama, kaydırma ve canlı güncelleme kuralları
├── .gitignore
└── README.md
```

## Nasıl Kurulur ve Kullanılır?

### 1. Proje Bazlı Kullanım (Önerilen)
Bu klasörü projenizin skill dizinine kopyalayın (kullandığınız AI aracına göre ör. `.agents/skills/task-manager-design-skill/` veya `.claude/skills/task-manager-design-skill/`).

### 2. Global Kullanım
Tüm projelerde erişilebilir olması için kullanıcı seviyesindeki skills klasörüne yerleştirin (ör. `~/.gemini/antigravity/skills/task-manager-design-skill/` veya kullandığınız aracın global skill dizini).

### 3. Doğrudan Prompt ile Kullanım
Herhangi bir AI ajanına `SKILL.md` dosyasını bağlam olarak verip şu şekilde yönlendirebilirsiniz:

> "`task-manager-design-skill` kurallarını kullanarak bir sunucu kaynak izleme ekranı tasarla."

## Notlar

- Görsel ölçümden tahmin edilen değerler `(tahmin)` olarak işaretlenmiştir.
- Referans kayıtta görünmeyen durumlar (açık tema, sağ tık menüleri, responsive kırılımlar vb.) uydurulmamış, açıkça `gözlemlenmedi` olarak belirtilmiştir.
