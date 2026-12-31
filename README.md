# dosyalar

Dijital Öğretmen sitesinin (https://oogretmen1-tech.github.io) indirilebilir dosya deposu.
Ana depo GitHub Pages 1 GB sınırını aştığı için (5 Kasım 2026) PDF, Word ve diğer büyük dosyalar burada durur.

Yayın adresi: `https://oogretmen1-tech.github.io/dosyalar/<klasör>/<dosya-adı>`

## ÖNCE BUNU OKU — YENİ DOSYALAR `dosyalar4` DEPOSUNA (31 Aralık 2026, Hasan onayladı)

`dosyalar`, `dosyalar2` ve `dosyalar3` dolu ya da dolmak üzere (dosyalar3 889 MB, sınır 1 GB). **Üçüne de yeni dosya eklenmez.** Zamanlanmış görevlerin metninde "dosyalar3" (ya da "dosyalar", "dosyalar2") yazsa bile bu kural geçerlidir:

- Bütün yeni PDF, Word, PPTX ve sayfa görselleri **`oogretmen1-tech/dosyalar4`** deposuna yüklenir. Klasör adları aşağıdaki tabloyla aynıdır; klasör yoksa aç.
- Bağlamak için: `add_repo` (owner `oogretmen1-tech`, repo `dosyalar4`, access `push`), sonra klonla.
- HTML sayfalardaki, kartlardaki ve ön izlemelerdeki bağlantılar `https://dijitalogretmen.org/dosyalar4/<klasör>/<dosya-adı>` adresini gösterir.
- Haftalık değerlendirme sayfasındaki HAFTALAR listesinde yeni satırlara `dep:'dosyalar4'` yazılır; eski satırlar olduğu gibi kalır.
- **Kalıplar dosyalar3'te kaldı:** `dosyalar3/sablon/` (canli-set, dilimizin-zenginlikleri vb.) oradan OKUNUR, yani dosyalar3'ü de bağla. Bitmiş örnekler de orada.
- Yeni görseller `dosyalar4/gorseller/` klasörüne kaydedilir. Eski görsel arşivleri (`dosyalar/gorseller`, `dosyalar2/gorseller`, `dosyalar3/gorseller`) yerinde durur, görsel ararken dördüne de bakılır.
- Eski dosyalar yerinde kalır; taşınmaz, silinmez. Yalnızca var olan bir dosyanın düzeltilmiş hâli kendi yerinde yenilenir.
- Aşağıdaki kurallarda geçen "bu depo" sözü yeni yüklemelerde `dosyalar4` olarak okunur. Silme koruması aynen geçerlidir.

## YÜKLEME KURALLARI (zamanlanmış görevler dahil herkes için)

### Hangi dosya nereye

| Dosya | Depo |
|---|---|
| PDF, Word (.docx), PowerPoint (.pptx), video (.mp4), büyük görseller, zip olmayan diğer indirilebilir dosyalar | **dosyalar4** (31 Aralık 2026'dan itibaren) |
| HTML sayfalar, index.html, onizleme-kapaklar.js, istatistik dosyası, küçük ön izleme görselleri | **ana depo** (oogretmen1-tech.github.io) |

- Ana depoya bundan sonra hiçbir PDF, Word, PPTX veya MP4 eklenmez.
- HTML sayfalardaki indirme bağlantıları (Word / PDF düğmeleri, kart bağlantıları, ön izlemeler) tam adresle bu depoyu gösterir:
  `https://oogretmen1-tech.github.io/dosyalar/fasikul/o-sesi-fasikulu.pdf`
- Tek bir HTML sayfası 5 MB'ı geçmesin. İçine gömülen görselleri JPEG/WebP olarak sıkıştır.

### Klasörler

| Klasör | İçerik |
|---|---|
| `fasikul/` | Ses fasikülleri |
| `harf-atolyesi/` | Harf Atölyesi el işi setleri |
| `okuma-kitapcigi/` | Okuma Kitapçığım serisi |
| `degerlendirme/` | Öğrendiklerimizi Değerlendirelim paketleri (1-4. sınıf) |
| `kes-yapistir/` | Kes-Yapıştır Atölyesi etkinlikleri |
| `cedes/` | ÇEDES aylık paketleri |
| `dilimizin-zenginlikleri/` | Dilimizin Zenginlikleri setleri |
| `pano/` | Pano çalışmaları, belirli gün ve haftalar setleri |
| `ogretmen-dosyalari/` | Öğretmen evrakları, planlar, kapaklar |
| `tatil-odevleri/` | Ara tatil ve yaz tatili ödevleri |
| `diger/` | Hiçbirine uymayanlar |

Dosya adları küçük harf, Türkçe karaktersiz, boşluksuz: `n-sesi-fasikulu.pdf`, `1-sinif-degerlendirme-9-13-kasim-2026.docx`.

### Yükleme sırası

1. Depoyu ekle ve klonla: `add_repo` (owner `oogretmen1-tech`, repo `dosyalar`, access `push`), sonra `git clone --depth 1 https://github.com/oogretmen1-tech/dosyalar`.
2. Dosyaları doğru klasöre koy. Her dosya 25 MB'ın altında olsun (PDF'i Ghostscript ile 150 dpi'ye düşürmek yeterli).
3. `git fetch origin main` ve gerekirse rebase, sonra commit ve `main`e push. Büyük dosyaları birkaç commit'e böl. Commit mesajı Türkçe ve kısa.
4. **Önce bu depoya, sonra ana depoya** push et. Böylece sitedeki bağlantı açıldığında dosya hazır olur.
5. Push'tan sonra doğrula: `git log origin/main` ile iki depoda da commit'in olduğunu, ana depodaki her indirme bağlantısının gösterdiği dosya adının bu depoda birebir (büyük/küçük harf dahil) bulunduğunu kontrol et.

### Silme koruması (zorunlu, 7 Kasım 2026)

**Silme bekçisi (22 Kasım 2026):** `.github/workflows/silme-bekcisi.yml` her push'tan sonra silinen dosya var mı diye bakar ve varsa hepsini kendiliğinden geri koyar. Hasan açıkça istemedikçe hiçbir dosya silinmez. Bilerek silmek gerekirse (yalnızca Hasan isterse) commit mesajına `[silme-onayli]` yazılır.

Kısmi klon (`--no-checkout`, `--filter=blob:none`, sparse) kullanılırken commit yanlışlıkla diğer dosyaları "silinmiş" gösterebilir. Bu iki kez oldu. Her commit'ten sonra ve push'tan önce, **iki depoda da**:

```
git diff --stat --diff-filter=D origin/main HEAD
```

Çıktı boş değilse (yani silinen dosya varsa) **push etme**. Hasan açıkça bir dosyanın silinmesini istemediyse hiçbir dosya silinmez. Düzeltmek için: `git reset --soft origin/main && git read-tree origin/main`, sonra yalnızca yeni/değişen dosyaları `git add` ile ekle ve tekrar kontrol et. Push'tan sonra `git diff --stat origin/main~1 origin/main` ile yalnızca beklenen dosyaların değiştiğini doğrula.

### Yükledikten sonra (Hasan'ın kuralı, 7 Kasım 2026)

Yükleme işi tamamen Claude'undur; Hasan'a yükleme bırakılmaz. Sıra şöyle:

1. Dosyaları kendin yükle (yukarıdaki kurallar ve silme koruması).
2. Sonra Hasan'a gönder: sayfanın canlı adresi (https://oogretmen1-tech.github.io/...), birkaç sayfanın PNG ön izlemesi ve neyin nereye yüklendiğini kısa bir mesajla.
3. Hasan "şunu değiştir" ya da "şunu sil" derse aynı oturumda düzelt ve yeniden yükle; yine canlı adres ve ön izlemeyle haber ver. Silme yalnızca Hasan açıkça isteyince yapılır.

### Push olmazsa

- HTTP 429: 5 saniye bekle, bir kez daha dene. Döngüye sokma.
- HTTP 413: klon eskidir. `git fetch origin main`, rebase, tekrar push.
- Yine olmazsa: dosyaları sohbette **tek tek** gönder (zip yok). Her dosyanın yanına hangi depoya ve hangi klasöre yükleneceğini açıkça yaz, örneğin "dosyalar deposu → fasikul/" veya "ana depo". Nedeni bir satırla söyle.

Hasan yükleme işiyle uğraşmak istemiyor. Yüklemeyi elinden geldiğince kendin yap.
