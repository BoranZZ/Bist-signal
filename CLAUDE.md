# BIST Sinyal Sistemi — Proje Notları (Claude Code için)

Bu depo, Borsa İstanbul (BIST) hisseleri için günlük teknik/temel sinyal panosu üretir.
Amaç: karar-destek aracı. **Yatırım tavsiyesi değildir**; kullanıcı kararı kendi verir.
Arayüz ve tüm metinler **Türkçe**. Kullanıcı kod bilmiyor — ona sade anlat, terminal
komutlarını tek tek ver.

## Nasıl çalışır
- GitHub Actions (`.github/workflows/tarama.yml`) hafta içi piyasa saatinde ~15 dk'da bir
  `python tarama.py` çalıştırır → `index.html` (pano), `gecmis.html` (canlı karne) üretir,
  yeni AL sinyallerini Telegram'a yollar, dosyaları repoya geri commit'ler.
- GitHub Pages `index.html`'i yayınlar: https://boranzz.github.io/Bist-signal/
- `backtest.yml` elle çalışır → gerçek 2 yıl veriyle `backtest.html`.
- Veri kaynağı: yfinance (`KOD.IS`), ~15 dk gecikmeli, ücretsiz.
- GitHub'ın cron'u saatlerce gecikiyor/atlıyor; asıl tetik cron-job.org → workflow_dispatch (README).
- Telegram: tüm hisselerde yeni AL; SAT sadece portföyde. NÖTR ara geçişleri sayılmaz
  (`durum.json` → `son`). Portföy repo'nun `PORTFOY` **variable**'ından gelir (kullanıcı onayıyla
  secret yerine variable: cihazlar arası eşitleme için). Pano, kullanıcının cihazındaki
  fine-grained anahtarla (Variables: R/W) her değişiklikte yazar. Anahtar localStorage'da
  olduğu için sayfaya üçüncü taraf script ekleme (TradingView tv.js bu yüzden kaldırıldı).
  **Actions logları herkese açık: portföy içeriğini/kodlarını asla print etme.**
  **durum.json da herkese açık:** portföyü ele verebilecek her anahtar `_gizli()` (TELEGRAM_TOKEN ile HMAC) ile
  saklanır (`sat_teyit_g`, `karar_kirilim_g`, alarm özetleri); portföy hissesine ait FİYAT da yazılmaz (fiyat
  hisseyi ele verir — karar çizgisi dünkü veriden yeniden hesaplanır). 2026-09-25/26'da `sat_teyit` düz kodla
  yazılmıştı (5 portföy kodu herkese açık göründü) — düzeltildi; git geçmişinde duruyor.

## Arkadaş kopyaları (fork)
Başkası kendi portföyü/Telegram'ı için repo'yu fork'lar (adımlar `KENDI-KOPYAN.md`). Bu yüzden depo adı sabit yazılmaz:
`pano.REPO` / `tarama.PANO_URL` Actions'ın `GITHUB_REPOSITORY`'sinden, panodaki `GH_REPO` adres çubuğundan (`<kullanıcı>.github.io/<repo>`)
türetilir; yerelde `BoranZZ/Bist-signal`. Fork'ta `tarama.yml` her taramada ana projeden `*.py`, `requirements.txt`, `*.md`'yi
alır (`KOD_GUNCELLE=hayir` variable'ı kapatır); veri dosyaları (durum/gecmis/index) fork'un kendisinin. Workflow dosyaları
GITHUB_TOKEN ile güncellenemez → workflow değişirse arkadaşa elle güncellemesini söyle. Yeni veri dosyası eklerken
`*.py`/`*.md` dışında bırak (aksi halde ana projeninki fork'unkini ezer).

## Dosyalar
- `sinyal.py` — gösterge + sinyal çekirdeği. **Tek kural seti** (canlı tarama + backtest ortak).
  SuperTrend, MACD, EMA20/50, RSI, Stochastic oy verir; ADX/Bollinger bağlam. `analiz_et(df)`
  son gün özetini döndürür (sinyal, uyum, detay, sinyal_gun, giris_stop, hedef, spark...).
- `tarama.py` — evren (BIST100 + EK_HISSELER + izleme listesi), oran önbelleği (F/K, PD/DD, FD-FAVÖK günde 1),
  yorum üretimi, sinyal geçmişi (gecmis.json), Telegram. Ayarlar dosyanın başında.
- `pano.py` — `index.html` ve `gecmis.html` üretir. Portföy istemci tarafında (localStorage),
  modalda kendi SVG grafiğimiz + TradingView butonu.
- `backtest.py` — ertesi-gün girişli, komisyonlu, al-tut kıyaslı simülasyon.
- `gunici.py` — ⏱️ gün içi görünüm (15 dk / 1 s / 4 s durum bilgisi; aşağıda 'Vadeler').

## Önemli ilkeler
- Sinyal kuralları tek yerde (`sinyal.py`); backtest ve canlı aynı motoru kullanmalı.
- Backtest'te look-ahead yasak; işleme ertesi gün girilir; maliyet `backtest.KOMISYON = 0.002` alışta VE satışta ayrı ayrı
  düşülür (`net = (1−K)·çıkış/giriş·(1−K) − 1` → gidiş-dönüş ≈ %0,4; eskiden burada yanlışlıkla 'çift yön %0,2' yazıyordu, kod hep
  böyleydi — 2026-10 kontrolü). Tüm geçmiş kararlar bu düzenekle alındı; değiştirme. Bazı scratchpad araştırmaları %0,1/yön kullandı.
- Dürüstlük: "daha çok gösterge = daha isabetli" değil; pusula backtest + canlı karne.
- Finansal tavsiye verme; stop/pozisyon büyüklüğü/risk vurgusu koru.

## TradingView notu (bilinen kısıt)
Ücretsiz TradingView gömülü widget'ı BIST sembollerini gösteremiyor ("sadece TradingView'de
bulunabilir" deyip Apple'a düşüyor). Bu yüzden modaldaki gömülü TradingView güvenilir değil.
Plan: kendi SVG grafiğimizi asıl grafik yap (eksen değerleri, daha uzun geçmiş, hover ile
tarih/fiyat), TradingView'i sadece "tam ekran aç" butonu olarak bırak.

## BEKLEYEN İŞLER (öncelik sırası)
1. **Grafik:** YAPILDI (eksenler, 6 ay, AL/SAT dönüş işaretleri, fare/dokunma ile değer). Eski not: kendi SVG grafiğini büyüt, fiyat/tarih
   eksen değerleri ekle, daha uzun geçmiş + hover tooltip. "Tam ekran aç" butonu kalsın.
2. **Hacim/likidite filtresi:** TEST EDİLDİ, GEREKMİYOR (2026-09-28, bt/likidite1.py: 586 hisse, 2022-26, ~2.000 v3
   işlemi; 60g medyan TL hacmine göre borsa içi sıra ya da nominal eşikte düşük likiditeli AL'ler kötü değil, farklar
   birkaç uç işlemden; en iyi 10 hariç gruplar benzer). Liste zaten <50 mn TL küçükleri almıyor.
3. **Destek/direnç + DİP mantığı:** YAPILDI (`sinyal.destek_direnc`): son 120 günün
   dip/tepelerinden "Destekten tepki" ve "Dirence yaklaşıyor" etiketleri, modalda seviye +
   tarih açıklaması. Eski RSI/Bollinger DİP etiketi kaldırıldı. Eksik kalan: düşen trend
   çizgisi kırılımı ile "olası dip".
3b. Modalda **DİP açıklaması**: YAPILDI (destek/direnç kutusu).
4. **FAVÖK açıklaması:** YAPILDI (açıklama kartı eklendi).
5. **KAP/haber akışı:** hisse başına son bildirim/haber (ücretsiz kaynak); yorumlamayı
   abartma (haber çoğu zaman fiyata yansımıştır).
6. Sektör dağılımı + yoğunlaşma uyarısı, haftalık Telegram özeti ve fiyat alarmı YAPILDI.

## Kullanıcının okumayı bilmediği şeyler (öğretilecek)
RSI, MACD ve hacim panellerinin nasıl okunacağını sade anlat (grafik dersi).

## Periyodik bakım
`tarama.py`'deki `BIST100` listesi 1 Ekim – 31 Aralık 2026 dönemine göre. Borsa İstanbul bileşimi
3 ayda bir değiştirir (sonraki: Ocak 2027). Endeksten çıkanları silme, `EK_HISSELER`'e taşı
(portföy ve sinyal geçmişi kopmasın). Yeni kodları yfinance'ta şirket adıyla doğrula.
`HALKA_ARZ` (son 12 ayın arzları: işlem başlangıcı + arz fiyatı, kaynak halkarz.com) ayda bir
güncellenmeli (güncelleyince `BIST100_GECERLI` / `HALKA_ARZ_GUNCEL` tarihlerini de değiştir: haftalık özet bunlara göre
🔧 bakım hatırlatması yapar); yfinance BIST bedelsiz/bölünme kaydı tutmuyor, arzdan beri getiri bölünmede yanılır.
Fon krizinde çöken şişirilmiş hisseler (TERA, SMRTG, GENIL, MIATK) listeden çıkarıldı; kullanıcı
isteğiyle faiz yüzünden düşen eski büyükler (KONTR vb.) KALDI — tüm çökenleri çıkarma.
**2026-10-20 `tarama.MANIPULE` (32 hisse):** kullanıcı isteğiyle fon krizi (Tera/Pusula/Hedef… fonlarının topladığı) hisseleri
TÜM analizlerden çıktı: `KODLAR`'dan düşülür → pano, İşlem Odası (canlı + oda_replay), backtest.py görmez. Ölçüt: 01.09.2026'dan
beri ≥10 kilitli taban (yfinance, scratchpad `manipule/tara.py` + `tablo.csv`) + haberlerde fon yoğunlaşması/soruşturmada geçen ISKPL, MIATK, GENIL, GESAN, A1CAP.
SMRTG kullanıcı isteğiyle listede KALDI. Çıkarıldığında
karnede/oda.json'da açık pozisyonları yoktu. Yeni araştırmalarda da bu hisseleri dışla.

## Tahtacı (şişir-çak) uyarısı — `sinyal.tahta_riski`
Olay çalışması (2022-26, tüm hisseler, bölünme düzeltmeli): 20 günde ≥%25 çakılma taban oranı %2,3. 🎈 şişme
(10g ≥5 tavan %19 / 20g ≥%100 %15 / 50g ort +%70 ve 20g std ≥%6 %16 / ≥3 tavan + hacim 5g/60g ≥3x %19) ve ⚠️ dağıtım
(hacim 5g/60g >2x iken 10g zirvenin %8+ altı, %9,5). Küçük tahta (düşük TL hacim) tek başına risk artırmıyor.
v3 girişlerinin sadece 1/417'si uyarılı günde (şablon + oynaklık filtresi zaten eliyor) → 🎈'de AL mesajı gitmez.
'Dipten kaldırma' tahmin edilemedi: tepeden %50+ çöken 75 olayda 60 gün sonrası −%65…+%189, hacim artışı ayırmıyor.
Pano rozeti + modal kutusu, portföy özetinde not. (scratchpad bt/tahta1.py)

## 🪤 Düşen trend kırılımı tuzağı — `sinyal.trend_tuzagi` (kullanıcının 'tahtacı' tarifi)
Düşük seviyedeki hisse (120g zirvesinin ≥%25 altı, < SMA50) iki tepeden çizilen düşen trendi ≥%4 yükselişle kırınca
küçük yatırımcı 'AL' okur. Tüm borsa (KAP'tan 586 hisse, 2022-26, 1.209 olay; bt/tahta2-3.py): %56'sı 15 günde kırılım
kapanışının %5+ altına döndü, %29'u +%20'ye ulaştı. Kırılımda alıp 60 gün tutmak aynı hisselerde rastgele günden kötü
(ort +%12,9 / medyan +%2 vs +%16 / +%3,7). Hacim, fitil, piyasa, hisse büyüklüğü tuzağı ayırmıyor (%55-68). Tuzak
sonrası 'dipten topla' sadece geriye bakınca iyi; gerçekçi limit emirle (kırılımın %5-15 altı) avantaj yok. → Sadece
uyarı rozeti (son 5 gün), sinyal değil. Canlı fonksiyon olayları birebir buluyor (150/150).

## Güç puanı, ayın güçlüleri, küçük hisseler, işaret sözlüğü (2026-09-26)
- 💪 Güç (`sinyal.guc_puani`, 0-7): şablon, Ichimoku (bulut üstü + tenkan>kijun), 55g zirveye ≤%3, CMF>0.05, ADX>25 & +DI>-DI,
  EMA10>EMA30, RSI>50. Test (bt/guc1.py; 125 ve 586 hisse): sonraki 20 günde endekse göre getiri puanla artıyor (iki faiz
  döneminde); 60 günde düşük faizde ters; v3 girişlerini seçmiyor → tablo sütunu + modal, Telegram'a GİRMEZ.
- 📈 Ayın güçlüleri (`tarama.momentum_listesi`): 6 ay getiri (son ay hariç) ilk %20, fiyat > SMA200, SADECE BIST100+EK
  (küçük hisseler dahil edilince tepeye +%1000-2000 şişirilmiş hisseler çıkıyordu). `durum.json` → `mom_ay`;
  ayın ilk kesin kapanış taramasında Telegram listesi (ilk çalışma sessiz). Bilgi; gece testi: v3 ile yarı yarıya iyi.
- `KUCUK_HISSELER`: BIST100/EK dışı, 60g medyan işlem ≥ 50 mn TL (163 hisse, KAP kod listesi) — tahtacı uyarıları görünsün diye.
- Pano altında 'İşaretler ne demek?' sözlüğü (tüm rozetler tek yerde); eski tekrar eden 3 açıklama kartı kaldırıldı.

## 📈 RS puanı · 📊 bilanço tepkisi · 🧾 zarardaki şirket (2026-10-20, dal `pano-bilgi`; hepsi BİLGİ — AL/SAT, Telegram, İşlem Odası DEĞİŞMEZ)
Kaynak araştırmalar scratchpad `ucretli/RAPOR.md` (RS) ve `strateji2/RAPOR.md` (bilanço tepkisi, zarar); testler `panobilgi/`.
- **RS (0-99), `sinyal.rs_puanlari` → `s["rs"]` (tam sayı, `rs_tam`):** ham = 0,4·r63 + 0,2·r126 + 0,2·r189 + 0,2·r252; takvim = tüm taranan
  hisselerin + XU100'ün günleri, seriler takvimde ileri doldurulur, n gün = n TAKVİM günü geriye; son gün kapanışı olmayan / <252 gün geçmişli
  hisse puanlanmaz ve sıraya girmez; RS = evren (taranan tüm hisseler, `KODLAR`) içinde `rank(pct=True)·99`. `ucretli/hazirla.ibd_rs()` ile
  birebir: 10y 286 hisse, 2.282 günün HER günü (439.879 hisse-gün) 0 fark; canlıdaki gibi kesilmiş veri + o veriyle bölünme düzeltmesi 17.488
  hisse-gün 0 fark (`t1_rs.py`). Pano: tablo 'RS' sütunu (Güç'ten sonra, sıralanabilir, ≥80 yeşil), 🚀 kutusunda 'RS 85 — son 1 yılda …
  hisselerin %85'inden güçlü' (JS `rsEk`: Türkçe ek) + araştırma notu (RS ≥80 🚀 alımları ort. +%30, diğerleri +%19; filtre değil).
- **📊 Bilanço tepkisi, `sinyal.bilanco_tepkisi` / `bt_olaylar` → `s["bt"]` (SADECE ana liste BIST100 + EK):** j = KAP'taki ilk 'Finansal
  Rapor' yayınının tepki günü (`bt_gun`: 18:00 öncesi ve işlem günüyse o gün, değilse sonraki işlem günü; takvim = XU100 ∪ hisse);
  tepki = K[j+1]/K[j−1] − XU[j+1]/XU[j−1] (j−1, j, j+1 kapanışı olmalı; hisse j'de ≥200 günlük geçmişli); ≥ +%5 güçlü ('g'), ≤ −%5 zayıf
  ('z'), arası 'n'. j+1'den sonra 60 işlem günü görünür (araştırmadaki `ffill(limit=60)`); birden çoksa en son olay. j+1 kesin kapanışı yoksa
  (seans içinde j+1 = bugün dahil) tepki yok, `b` = bekleyen yayın (≤7 takvim günü). Alanlar: y (yayın), d ('2Ç26'), j, j1, r (%), s, g
  (j+1'den beri gün), b. Tablo rozeti sadece g/z ('📊 güçlü/zayıf tepki', `pano.BT_NOT` başlıkta), pencerede `btHtml` kutusu (bilanço kutusunun
  üstünde; normal tepki ve 'bekleniyor' da yazar), `modalOzet`'te rozet. **Metindeki oranlar canlı tanımla yeniden ölçüldü** (`t2_bt.py`, ana
  liste 2017-26, KAP tarihli 3.483 olay, alış j+2 açılış → j+61 kapanış, BIST 100'e göre): güçlü %56 endeksi geçti (ort. +7,8 puan), normal
  %49, zayıf %46; küçüklerde sıra yok (%49/%50/%46). Kullanıcıya önerilen metindeki '%53 / %47' strateji2 RAPOR'unun eski (≥200 gün
  düzeltmesinden önceki, ±3/±8 dilimli) tablosundandı — sayılar `BT_NOT`'ta (Python) ve JS `BT_NOT`'ta aynı (test). Doğrulama: strateji2 olay
  çalışması ile 7.130 olayda tepki 0 fark; 3 olayda (ISGSY 2018-19, 1 Mayıs / 29 Ekim tatilleri) strateji2 tepki gününü başka hissenin tatil
  satırına koymuştu (birleşik takvim) → canlı doğru işlem gününü alıyor. 60 gün görünürlüğü kesilmiş veriyle 32.465 hisse-günde son_ear ile 0 fark.
- **KAP 'Finansal Rapor' takibi (`kap.py`):** mevcut 7 günlük FR sorgusundan konu tam 'Finansal Rapor' olanlar (kod, yıl, dönem 1-4, yayın)
  `kap.json` → `fr` = {kod: [[yıl, dönem, ilk yayın]]}; her (kod, yıl, dönem) için EN ERKEN yayın (`fr_birlestir`), 400 gün (`FR_SAKLA_GUN`;
  düzeltilmiş raporun yeniden yayını 'ilk' sayılmasın). İlk kurulumda geçmiş her taramada 4 × 15 günlük ek sorguyla (1 sn arayla, 2000
  sınırında ikiye bölünür) ~7 taramada dolar (`fr_bas`/`fr_son`); taramalar 7 günden uzun kesilirse geçmiş yeniden doldurulur. Dolmadan
  (`tam` false) 📊 gösterilmez. `kap_guncelle` artık 3'lü döner (hisse, yeni, fr). kap.json ~258 → ~294 KB. Yeni veri dosyası/workflow yok.
- **🧾 Zarardaki şirket, `bilanco.zarar_guncelle` → `s["zr"]` = dönem adı (son 4 çeyrek ana ortaklık net kârı ≤ 0):** kaynak İş Yatırım
  MaliTablo (strateji2 ile aynı kalem '3Z'; banka/finans UFRS). Yahoo (bilanco.json `veri`) YETERSİZ çıktı: 2Ç26'da 274 hissenin 96'sında son
  4 çeyrek ardışık değil, PGSUS ve ADESE'de zarar işareti ters. Dönem KAP'tan (`kap.fr_son_donem`); hisse başına TEK istek (bu dönem kümülatif,
  geçen yıl 12 ay, geçen yıl aynı dönem → `isy_ttm`; strateji2'nin 8.698 çeyreğinin 8.562'sinde değer aynı, zarar işareti 9'unda farklı: strateji2
  eksik çeyrekte ardışık olmayan 4 satırı topluyordu; canlı 30 hissede strateji2 ile 30/30 aynı). Önbellek `bilanco.json` → `isy` = {kod: {g,
  p: [yıl, dönem], n, t, a}}; sadece YENİ dönem yayınlanınca ya da 45 günde bir çekilir, hata/boş sonuçta o gün tekrar denenmez (`a`). Süre
  sınırı seans içi 8 sn, seans dışı 30 sn (İş Yatırım 0,1-8 sn/istek, ort. ~1,7; zaman aşımı (4, 10) sn; hata → o taramada dur). İlk kurulum
  (~320 hisse, önce ana liste) ~1-2 günde dolar; veri yoksa not çıkmaz. `bilancolari_al` artık dosyadaki diğer anahtarları (isy) korur.
  Not SADECE panoda: 🚀 kutusunda 'Son 4 çeyrekte zarar … ort. +%17, kârlılarda +%23; filtre değil' (Telegram AL satırına girmez).
- **Gizlilik:** durum.json/oda.json'a yeni anahtar yok; kap.json/bilanco.json'daki veriler herkese açık KAP/İş Yatırım verisi.
- **Ölçümler (Telegram'sız kopya, seans içi):** kararlı durumda tarama ~42 sn önce/sonra aynı (42,7/41,5 → 42,4/42,3); ilk kurulum taramaları
  +~10 sn (KAP geçmişi + İş Yatırım 8 sn). index.html 3.535 → 3.586 KB (+51 KB, %1,4; RS hücreleri, 121 ana hissenin `bt`'si, 114 `zr`).
  backtest.py aynı veriyle backtest.html byte byte aynı; kapanış yolu (oda + Telegram) çalıştı, durum.json aynı, oda kararları aynı (Telegram
  farkı sadece iki çalıştırma arası fiyat oynaması). `node --check` tamam; CDP 390/1280 px (tablo, BIMAS güçlü, ENJSA zayıf, GMTAS zarar+🚀,
  GLYHO normal + yapay 'bekleniyor', EKDMR RS yok, sözlük): JS hatası yok, sayfa taşması yok, 📊 rozet sayısı = DATA (43/43), RS hücresi =
  DATA (316/316). Birim testleri `t4_birim.py` 29/29 (bekleme, 60/61. gün, 18:00, hafta sonu, KAP doldurma/kesinti/erişilemez, İş Yatırım bütçe/hata).

## ⚠️ Manipülasyon rozeti (MANIP2) · dürüstlük notu (2026-10-29, dal `rozet-not`; BİLGİ — AL/SAT, Telegram AL, backtest, İşlem Odası DEĞİŞMEZ)
Testler scratchpad `rozet/` (RAPOR.md). 10.10.2026 araştırmasının dosyaları Temp'ten silinmişti → tanımlar karardaki 5 işaretten yeniden kuruldu.
- **Kural:** 5 işaretten ≥2'si (`sinyal.MANIP_ESIK`) → `s["mn"]` = {i: [[tür, tarih, değer], ...], n}. Fiyat işaretleri `sinyal.manip_fiyat` (analiz_et
  → `mf`, bölünme düzeltilmiş, işlem günü): **tv** son 120 günde biten 3+ art arda tavan (≥ +%9,5, tahta_riski ile aynı); **x3** son 120 günün bir
  günü kapanış 60 gün öncesinin ≥3 katı; **ts** son 250 günde hisseye özel taban serisi (15 günde ≥4 taban ≤ −%9; BIST 100'ün ≤ −%4 günleri
  sayılmaz, kilitli_taban_seri gibi). KAP işaretleri `kap.tedbir_son` (takvim günü): **vb** son 60 günde Borsa İstanbul VBTS kararı, **sp** son 365
  günde SPK tedbir kararı. Birleştirme `tarama.manip_rozet` (try/except; hata hisseyi düşürmez).
- **KAP tedbir verisi (`kap.tedbir_guncelle`):** aynı byCriteria sorgusu, memberType **DDK**, sınıf **DUY**; hisse kodu `relatedStocks`'ta. VBTS = konu
  'BISTECH Pay Piyasası Alım Satım Sistemi Duyurusu' + özet 'Volatilite Bazlı Tedbir'; SPK = konu 'Sermaye Piyasası Kurulu Tedbir Kararı'. 'SPK İşlem
  Yasağı Nedeniyle Pay Duyurusu' (MKK) ALINMAZ: yasaklı kişilerin hesabındaki tüm payları (AKBNK, THYAO...) listeler. Günde ~200-300 'Pay Bazında
  Devre Kesici' kaydı da gelir → 2000 sınırında aralık ikiye bölünür. kap.json → `td` = {kod: [[yayın, 'v'|'s', id]]} (370 gün, sadece taranan
  hisseler), `td_bas`/`td_son` (kapsam, fr ile aynı mantık: >7 gün kesintide kapsam yeniden başlar, kayıtlar korunur), `td_t`. Düzenli sorgu son 2
  gün, geçmiş dolduysa **en çok saatte bir**; ilk kurulumda her taramada ≤3 × 7 günlük geçmiş sorgusu (≤20 sn) → ~18 taramada dolar (yerelde tek
  seferde 132 sn). Dolmadan bulunamayan KAP işareti yok sayılır (rozet sadece bulunanlarla). `kap_guncelle` artık kap.json'daki `td*` anahtarlarını
  korur. Son 1 yılda taranan hisselerde 170 VBTS + 10 SPK kaydı (asıl SPK tedbirli hisselerin çoğu MANIPULE'de, taranmıyor).
- **Doğrulama:** `manip_fiyat` = vektörel tanım 300 rastgele kesilmiş hisse-günde 0 fark; birim testleri 44/44 (`t5_birim.py`: kesinti, erişilemez,
  saatlik kısma, pencereler). Bilinen manipülatif örnekler (MANIPULE 32 hisse, bugünkü veri + KAP): 30/32 rozet (A1CAP, MAGEN sadece taban serisi);
  temiz büyükler (THYAO, GARAN, ASELS, BIMAS, AKBNK, TUPRS, KCHOL, SISE, FROTO, EREGL, TCELL, MGROS) 0/12. Canlı evrende 29.10.2026'da 38/287 hisse
  (fon krizi sonrası; 2018-26'da hisse-günlerin ~%4-5'i). **Sağlık kontrolü** (`t2_fiyat.py`, 10y pkl, sadece 3 fiyat işareti): ≥2 işarette
  sonraki 60 işlem gününde kilitli taban görülme %11,3 (MANIPULE hariç; tümü %13,3) vs %2,3 → ~4,8 kat, 2018 dışında her yıl aynı yönde.
- **Gösterim:** tablo rozeti '⚠️ manipülasyon işareti' (title'da işaretler), pencerede kutu (`mnMetin` + `MN_NOT`, taban kutularının ardından),
  `modalOzet`/`bugunUyari` ('⚠️ manipülasyon işareti (n/5)', portföy + favori), sade anlat uyarı önceliği (🎈/⚠️ dağıtımdan sonra, 🪤'dan önce),
  sözlük. Telegram: SADECE akşam portföy özetinde not (`tarama.manip_metni`); AL mesajına girmez. Metin Python `pano.manip_isaret` = JS `mnIsaret`;
  `pano.MN_NOT` şablona gömülür (tek kaynak). durum.json/oda.json'a yeni anahtar YOK (özet zaten günde bir kez); log'da sadece rozet SAYISI.
- **Dürüstlük notu:** index.html en altında `.durust` kutusu (`pano.DURUST_NOT`). İstenen metin ('yarıdan fazlası küçük zararla kapanır') 🔐 kâr
  kilidinden sonra YANLIŞ olduğu için ölçülüp düzeltildi (`t0_durustluk.py`, backtest.py v3, 10y 286 hisse MANIPULE hariç 2.050 işlem): %30 zararla
  (2022-26 %34; %13'ü −%20'den kötü), %41'i 0…+%10 (kâr kilidi çıkışı %43), en iyi %10'luk işlemler toplam net kârın %85'i (2022-26 %93), geri
  kalanların ortalaması +%3,3. Kural değişirse sayıları yeniden ölç.
- **Süre/boyut:** Telegram'sız tarama main 98,8/98,6 sn ↔ rozet 100,0/98,5 sn (fark yok); ilk kurulumda KAP geçmişi ≤ +20 sn/tarama; index.html ~+%0,3, kap.json +~8 KB.

## Veri kalitesi: Yahoo günlük kapanışı yanlış / boş
Yahoo'nun BIST günlük barlarında kapanış çoğu zaman resmi kapanıştan farklı (Eylül 2026: günlerin ~%30'unda >%0,3; THYAO
24.09 günlük 288,5, resmi 289,5) ve son günün kapanışı NaN geliyor (dropna ile önceki gün gösteriliyordu: THYAO 288,5 vs
gerçek 290,75). Saatlik verinin gün sonu = resmi kapanış (fast_info.previous_close ile 16/16). `veri_cek`: son 3 günün
kapanışı gün içi veriden (2026-10'dan beri 15 dk'lık: 326 hissede 1.956 gün sonu kapanışı saatlikle birebir aynı; 15 dk alınamazsa
eski saatlik indirmeye düşer); kesin kapanış (18:30+/hafta sonu) sonrası son gün `fast_info.last_price` (kapanış seansı, 12 iş
parçacığı, ~10 sn). Günlük–saatlik farkı >%2 ise (temettü düzeltmesi) dokunulmaz. Eski backtest verisindeki bu küçük
rastgele hatalar (~%0,3) sonuçları yönlü etkilemez.

## Veri kalitesi: kaydedilmemiş bedelsiz/bölünme
yfinance BIST bölünmelerini çoğu zaman kaydetmiyor (5 yılda 125 hissede 12 olay: KONTR, FENER×3, CCOLA, HEKTS, TUKAS,
BSOKE, EUREN, CVKMD...). BIST günlük sınırı ±%10 olduğundan tek gün ≤−%25 / ≥+%35 kapanış değişimi bölünme sayılır:
`sinyal.bolunme_duzelt` önceki fiyatları düzeltir (analiz_et, backtest, karar çizgisi). Aksi halde göstergeler, iz stop
ve 'çöken hisse' sınıflaması bozulur, bedelsiz günü yanlış 'iz stop kırıldı' gelir. Düzeltilmiş veriyle v3/v2 kıyası
değişmedi. Son 30 günde bölünme olan portföy hissesinde 'maliyetini güncelle' notu (kullanıcının maliyeti eski fiyatla).

## Klasik grafik formasyonları — TEST EDİLDİ, EKLENMEDİ (2026-09-29)
3 paralel araştırma (125 + 586 hisse, 2022-09 → 2026-09, iki faiz dönemi, çökenler hariç; pivotlar `_pivotlar` ile, look-ahead
yok; aynı hisse/dönem/SMA200 trendindeki rastgele günlerle kıyas; sepet/portföy simülasyonu; parametre komşuları). Scriptler:
scratchpad `bt/formasyon/` (dip_ortak + dip1-5, tepe_ortak + tepe1-5, devam_ortak + devam1-4). Sonuç: **11 formasyonun hiçbiri
sinyal, filtre, etiket ya da çıkış olarak eklenmeye değmez.** Kullanıcı formasyon sorarsa bu sonucu anlat, baştan araştırma.
- **Dip (W, TOBO, üçlü dip) — yeni AL olarak:** rastgele günden ayrılmıyor (20g ±2 puan); hedef tutma taban oranıyla aynı
  (~%50). TOBO sadece 586'da zayıf + (60g rastgeleye göre +6/+4), 125'te yok; 60 gün tut sepeti rastgele günlerin aralığında
  (yüksek faiz +%195 vs rastgele 165..195), düşüşü daha derin. %45-67'si 15 günde tetik kapanışının %5+ altına indi (🪤 ile aynı tablo).
- **Tepe (OBO, ikili, üçlü tepe) — v3 çıkışı olarak:** %20 iz stop'u tutarlı yenmiyor. OBO çıkışı işlemlerin %67-86'sında iz
  stop'tan iyi ama büyük kazananları kesiyor (yüksek faizde ort. −5…−11 puan); sepet farkı komşu ayarlarda işaret değiştiriyor
  (586 yüksek faiz −25…0). Uyarı olarak: OBO/ikili sonrası 20g ~−1 puan göreli zayıflık, 60g kayboluyor; iz stop'a inme
  olasılığını artırmıyor, sadece biraz öne çekiyor. ("Erken çıkış yükselişte kazancı eritir" bulgusunun tekrarı.)
- **Devam (fincan-kulp, yükselen/simetrik üçgen, VCP, yatay kanal) — v3'e katkı:** olayların çoğu zaten v3 kırılımıyla aynı gün;
  formasyon etiketli v3 işlemleri etiketsizlerden 4 kıyasın 4'ünde KÖTÜ (586: +3,7 vs +8,0 / +1,2 vs +4,4) → etiket bile yanıltıcı.
  VCP'nin tek iyi sonucu (586, yüksek faiz sepet +311 vs v3 +239) en iyi 10 işlem çıkınca kayboluyor (197 vs 206), 125'te ve düşük
  faizde geride; komşu ayarlar dağınık. Bayrak (`bayrak_kirilimi`) ile aynı tablo: bilgiyi v3 şablonu zaten taşıyor.

## v3 — 🚀 trend kırılımı (2026-09 gece araştırması, canlı AL kuralı)
- AL mesajı artık gösterge oylamasından (SINYAL) DEĞİL: `sinyal.trend_kirilimi` — Minervini trend şablonu (fiyat > SMA50 >
  SMA150 > SMA200, SMA200 20 günde yükselmiş, 52h zirvesinin ≥%75'i, 52h dibinin ≥%30 üstü) iken önceki 20 günün en yüksek
  kapanışının ilk kez aşılması + XU100 > SMA50 + 60g oynaklık ≤ %5. Çıkış: girişten beri tepe kapanışın %20 altı (iz stop). **2026-10-19'dan beri + 🔐 kâr kilidi** (aşağıda).
  Pozisyon açıkken yeni kırılım sayılmaz. Canlı fonksiyon backtest işlemlerini birebir üretir (124 hisse, 467 işlem, 0 fark).
- Neden: 13 gösterge/strateji aynı düzenekle (sınırsız sepet, 3 evren × 2 faiz dönemi, 2022-09-26'dan) kıyaslandı
  (scratchpad bt/gece12-14). Minervini 6 hücrenin 6'sında v2'den iyi (çökenler hariç düşük/yüksek faiz +%83/+%263 vs
  +%73/+%215); komşu ayarlar (0.70-0.80, 1.2-1.5, 10-40g kırılım) neredeyse aynı; 200 rastgele yarım listede v2'yi
  %77-97, XU100'ü %88-100 yeniyor. Düşük faizde işlem isabeti %74 (v2 %47). backtest.py'de "düşük faiz" satırında v2
  işlem başı önde görünür: v3 250 günlük ısınma yüzünden Tem-Eyl 2022 rallisini kaçırıyor (adil değil).
- Örneklem dışı (2016-2021, 85 bugünkü hisse — hayatta kalan yanlılığı ikisine de eşit): sınırsız sepette v3 ≈ v2
  (+%46/+%50, +%232/+%232), 10 yuvalı portföyde v3 4 kıyasın 3'ünde önde (+%80 vs +%32, +%232 vs +%205); ikisi de
  BIST100'ü (+%29/+%109) yeniyor, eski canlı kurallar en kötü. v3 üstünlüğü son 4 yılda belirgin, eski dönemde küçük.
- Pratik: sınırsız sepette aynı anda ~35-45 pozisyon; 10 eşit yuva (dolunca atla) sonuçları çok bozmuyor.
- Aylık momentum rotasyonu (6 ay, üst %20): yüksek faizde çok güçlü, düşük faizde XU100 gerisinde; v3 ile yarı
  yarıya 4 yılda +%717 / maks düşüş −%21 (v3 +%562 / −%25) — uygulanmadı, kullanıcıya seçenek.
- Denenip v3'ten zayıf kalanlar: 55/100/250g zirve kırılımı, ADX/DI, Bollinger sıkışma, OBV, CMF, RSI 50, EMA10/30
  (yüksek faizde iyi, düşükte zayıf), Ichimoku (iyi ama Minervini'den geride), v2 VEYA Minervini birleşimi.
- Telegram: 17:30+ kırılımlar (`tk_gonderilen`, günde bir kez), 18:30 sonrası kapanışta tutmayan için "↩️ iptal".
  SINYAL AL'i artık mesaj değil (panoda gösterge bilgisi); SAT portföy bilgisi. Karne (gecmis.json, "kural": "v3")
  sadece kesin kapanışta kayıt açar. Portföy iz stop'u: en son giriş v3 kırılımıysa ondan (`analiz_et` iz override).
- Geç giriş (çökenler hariç, 2022-26): sinyalden 0/5/10/20/40 gün sonra (pozisyon hâlâ açıksa) girince ort +%20/+%19/
  +%18/+%15/+%8, isabet %52/51/50/47/35 → panoda ≤5 gün '🚀 AL Ng önce', sonrası 'trendde · Ng' (yeni alım değil).
- Pano: 🚀 KIRILIM (bugün) / 🚀 Ng (pozisyon) / 👀 kırılıma %x (şablonda, ≤%3) rozetleri; modalda tkHtml kutusu.
- **Veri penceresi (2026-10-19'dan beri 4 yıl, `tarama.VERI_DONEM`):** v3 zincirli durum makinesi (pozisyon açıkken yeni AL yok) +
  250 gün ısınma. Eskiden 2 yıl iniyordu → ilk yıl görünmüyor, daha önceden açık pozisyonlar grafikte/Sinyal geçmişinde 'hayalet'
  🚀 AL olarak çıkıyordu (denetim: son 1 yılda 41 fazladan + 78 eksik/farklı işlem, 77 hisse; TAVHL gerçek giriş 17.03.2025 sinyal /
  263,02 → grafikte 09.12.2025 287,45; GLYHO 03.03.2025 5,90 → 31.10.2025 11,67; ASELS 2024-04 → 2025-12). Ölçüm (scratchpad
  `veripencere/` p1-p6, 286 hisse, 10 yıllık veri = doğru kabul, grafikte görünen son 1 yıl: sinyali ya da çıkışı 16.10.2025+ veya açık):
  2y 41 hayalet / 78 eksik, 3y 3/3 (ASELS, ENKAI, ISKPL — 2+ yıl açık kalan pozisyonlar), **4y ve 5y 0 fark** (352/352); 4y'de açık
  pozisyonlar, iz stop, `tkg`, grafik `spark.tk/iz`, 🌱 durumu da 10y ile aynı — kalan farklar sadece 2,5+ yıl önce kapanmış işlemler
  (9 hissede `tk.durum` CIKTI 2022-23 ↔ yok, OTKAR'ın 2023 girişi, HEKTS 🌱 SAT 2023 ↔ yok) ve eski bölünme tarihi (`bolunme`).
  Diğer tüm `analiz_et` alanları (gösterge oyları, RSI/ADX/SuperTrend, güç puanı, vadeler, destek/direnç, hacim, 🔒, 🎈, 📏, 6A/1Y grafik
  serileri) 2y ile aynı (EWM ısınması 2 yılda zaten oturmuş). 2y → 4y geçişte değişenler: 4 açık pozisyonun giriş tarihi/fiyatı
  (BIMAS, GLYHO, RGYAS, TRGYO; iz stop aynı), 23 hissede son işlemin girişi, 51 hissede 'son 🚀 çıkış' bilgisi (2y'de yoktu), 21 hissede
  🌱 tarihi/durumu (16'sı yok → eski SAT; Telegram'a mesaj gitmez: `uv_son`'da önceki yoksa sessiz), EREGL/GSDDE/ULUUN grafik iz stop
  çizgisi. İşlem Odası `ozet_hazirla`: sadece `tk.durum` None→CIKTI (51) ve `uv.durum` None→SAT (16) — robot kararlarını değiştirmez
  (🌱 robotu elindeki hissede SAT'a bakar; o hisselerde durum aynı). Sayfa büyümesin diye: `tkg` sadece çıkışı son 2 yılda olan ya da
  açık işlemler (`sinyal.TKG_YIL`; 4y = 10y ile 0 fark), `spark.tk` pencerede işaret yoksa yazılmaz, `endeks_serisi` günlük kısmı
  yine son 2 yıl (`ENDEKS_GUNLUK_YIL`) → index.html 3.510 → 3.518 KB (+8 KB, %0,2; artış `tkg`/`tk`'deki doğru eski işlemler).
  Süre: yerel ölçümde indirme 2y ~5,8 sn → 4y ~6,2 sn, analiz ~6,0 → ~6,5 sn; Telegram'sız tam
  tarama.py (seans içi, 2'şer tur) 42-44 sn → 46-47 sn (~+3 sn, ~%7) → önbellek gerekmedi.
  Workflow değişmedi (fork'lar *.py ile otomatik alır). backtest.py (5y) ve oda_replay (5y + ısınma) ayrı indirir, etkilenmedi.
  **🔐 Kâr kilidiyle yeniden ölçüldü** (birleştirme 2026-10-19, scratchpad `birlesik/vp/`; canlı v3 artık kâr kilitli, aşağıdaki bölüm):
  son 1 yılın işlemleri 2y'de 49 hayalet / 68 eksik, 3y'de 1/1, **4y ve 5y'de 0 fark (401/401)**; `tkg` (son 2 yıl süzgeci) 4y = 10y 0 fark;
  açık pozisyonlar, iz stop (kilit seviyesi dahil) ve 🌱 aynı; kalan farklar yine 2+ yıl önce kapanmış işlemler (9 hissede `tk.durum`
  CIKTI ↔ yok, OTKAR, HEKTS 🌱) ve `bolunme`. Kilit zinciri kısaltır (erken çıkış): 10y'de en uzun tutuş 891 işlem günü (ANSGR
  2017-20, kilitsizle aynı), şu an açık en uzun 406 gün (GLYHO 03.03.2025) → 4 yıl yetiyor; ~3 yılı aşan tek pozisyon çıkarsa 4y'de fark doğabilir.

## 🔐 Kâr kilidi — v3 çıkışına ek (2026-10-19, dal `kar-kilidi`; scratchpad `cikis2/`, `finalcikis/`, `karkilidi/`)
- **Kural:** v3 girişi aynen; çıkış %20 iz stop (girişten beri tepe kapanış × 0,80) AYNEN, ama kapanışta en az bir kez giriş fiyatının
  ≥ +%8 üstü görüldüyse stop = max(tepe × 0,80, giriş × 1,05) (kilit bir kez açılınca kalıcı; tepe düşmez). Giriş = sinyalin ertesi
  açılışı, tepe başlangıcı = giriş, kapanış < stop → o kapanışta sat (kilitli tabanda `gercekci_cikis` aynen). Ayar TEK yerde:
  `sinyal.KAR_KILIT_ESIK = 0.08` ('A4'), `KAR_KILIT_SEVIYE = 0.05`; 'A1' = eşik 0.10; `KAR_KILIT_ESIK = 0` → eski v3 (kilitsiz).
  Metin sayıları `KAR_KILIT_ARASTIRMA`'dan (ayar değişirse eşleşen satır yoksa sayı yazılmaz; JS `KK` = [eşik %, seviye %] | null).
- **Araştırma (Ekim 2017 → 16.10.2026, 286 hisse: ana 123 + küçük 163; 200 rastgele yarım liste, 10 yuva, iki 'dengeli puan' tanımı):**
  ~400 kural (iz %10-30, kademeli iz, chandelier/ATR merdiveni, ilk zarar stopu, başarısız kırılım, zaman stopu, SMA/EMA/kijun, kısmi
  kâr, giriş filtreleri: uzama, geri test, hacim, piyasa, RS, yeniden giriş yasağı). Kâr kilidi içeren kurallar açık ara önde; A4 dengeli
  puanda 1. (iki tanımda da ilk 3), 2018-26'da ana 9/9, küçük 9/9 yıl v3'ten iyi; 2017-21'de seçilen ayar 2022-26'da da tutuyor (ve
  tersi); +%6-12 eşik / +%3-7 kilit geniş plato. İsabet %52 → %72 (ana) / %51 → %68 (küçük); kârdan zarara dönen işlem %22 → %4-6;
  tepeden geri verme %22 → %17; 10 yuva portföy kârı v3'ün %140 / %122'si; son 12 ayda (ana) isabet %28 → %63. ATR×3 merdiveni tek
  başına v3'ten belirgin iyi değil (isabet artmıyor, sepet %64-89, GLYHO'da büyük trendi kaçırıyor) → eklenmedi. Girişe filtre: fayda yok.
- **Bedeller (kullanıcıya açık söylendi):** her işleme eşit para koyan sınırsız sepette toplam kâr v3'ün %91 / %88'i (A1: %95 / %91) →
  **sepet kârı ~%5-15 düşer**; işlem başı ortalama +%30 → +%21 (backtest.py 10y: endekse göre +18,1 → +12,7 puan); **kilitle
  kapananların ~%23'ü (A1 %20) eski kuralla +%30'un üstünde biterdi** (büyük yükselişin başında +%5'te satış); işlem sayısı +%28;
  'satıp daha yukarıdan yeniden alım' %39 → %48; 2024 gibi kesintisiz yükselen yılda v3'ten az (ana +44 vs +58); 20 yuvada ana %90.
  İsabet artışı mekanik (rastgele hisseye aynı çıkış da ~%70 isabet) — 'daha iyi hisse seçimi' değil. TAVHL 334 → 268 değişmez (+%8
  hiç görülmedi); RYSAS 27,1 → 28,24 (+%4, eskiden 23,8), RYSAS 14 → 13,86 (−%1, eskiden 12,23), ALARK 103,2 → 106,6 (+%3, eskiden 86,8).
- **Kod (stop seviyesi TEK fonksiyonda):** `sinyal.iz_seviye(giris, tepe, kk)` → (stop, kilit) — ATR merdiveni ya da başka bileşen
  eklenecekse buraya bir max() daha; `iz_yuru` pozisyonu gün gün yürütür (`izs` = her günün stop'u, `kk_i`, `kk_cik`); `trend_kirilimi(...,
  kar_kilit=None|False|(eşik, seviye))`. Açık/kapanmış `tk`'ye `iz20`, `kk`, `kilit`, `kilit_seviye`, `kilit_esik_fiyat`, `kilit_tarih`,
  `kilit_cik` eklendi (analiz_et `iz` override'ına da). `tkg` 5. eleman artık BİT alanı: 1 = çıkış günü kilitli taban, 2 = 🔐 kâr kilidiyle
  çıkış, 4 = açık + kilit devrede. `spark.tk`'de 'K' = 🔐 çıkışı; `spark.iz` parçası [başlangıç, değerler(, kilidin devreye girdiği parça içi
  sıra)] — **çizgi değerleri Python'dan hazır gelir, JS hesaplamaz** (kural değişince pano kodu değişmez).
- **Nerelere girdi:** canlı 🚀 AL/SAT (AL sinyalleri de değişir: erken çıkıştan sonra yeni kırılım sayılır), grafik ▼ SAT (kilitle
  çıkışta 'SAT 🔐'), mor iz stop çizgisi (kilit devredeyse en az giriş × 1,05; devreye girdiği gün çizgi üstünde küçük 🔐; fare bilgisinde
  'İz stop X 🔐'), `tkSonHtml`, Sinyal geçmişi ('🔐 kâr kilidiyle çıktı'), Son roketler, `tkHtml`, `pozHtml`/`pozPlan` (`izNeden`),
  `sadeHtml`, sözlük + 'Sistemi nasıl kullanırım?' / 'Grafik nasıl okunur?' / 'Çıkış ve hedef' (yer tutucular `__KKSOZ__`, `__KKCUMLE__`,
  `__KKGRAFIK__`, `pano.kk_metinleri`), Telegram (`tarama.kk_metni`, `iz_aciklama`: AL satırı, portföy planı, '🔐 kâr kilidi
  seviyesinin altında' SAT başlığı), backtest.py (`v3` = kilitli; `v3_eski` = 'v3 (eski, kilitsiz)' kıyas kartı + dönem satırı + not;
  sebep '🔐 kâr kilidi', `kar_kilidi` sayısı).
- **Karne (gecmis.json) İLERİYE DÖNÜK:** geçmiş kayıtlar yeniden yazılmadı. Kural açıkken açılan yeni kayıtlar `kar_kilit` = [eşik,
  seviye] taşır; sadece KESİN kapanış taramasında fiyat ≥ kayıt fiyatı × 1,08 görülünce `kk` = o gün yazılır (gün içi fiyat saymaz), stop
  `iz_seviye` ile; sebep '🔐 kâr kilidi'. Bu alanı olmayan kayıtlar (o an açık olanlar dahil) eski %20 iz stop'la kapanır. gecmis.html
  notunda (`__KKKARNE__`) ve tabloda 🔐. (Karnenin giriş fiyatı kendi tanımı: sinyal günü kapanışı.)
- **İşlem Odası ETKİLENMEZ:** robotlar kilitsiz v3 ile araştırıldı. `analiz_et` → `tk_oda` (= `trend_kirilimi(kar_kilit=False)`);
  tarama oda'ya `tk` yerine `tk_oda`'yı geçirir (canlı kilitli `tk` → `tk_kk`); `oda_replay.ozellik` `kar_kilit=False`. Odadaki 🔐 robot
  (`kilitli_kirilimci`, İşlem Odası bölümündeki '💪 güç robotları + 🔐' maddesi) aynı A4 kuralını (+%8 → alış +%5) `oda.robot_karar` içinde
  kendi pozisyonuna uygular; girdisi yine kilitsiz `tk` (giriş sinyalleri Kırılımcı'yla aynı). 2026-10-20'den beri aynı kilit
  ☁️🔐 Bulutçu (iz stop'suz), 📐🔐 Şabloncu ve 🪜 Weinstein robotlarında da ('ÇIKIŞ DENEMESİ' köşesi); 2026-10-20'den beri 🔐📉 Daralan iz
  robotunda kilit + kâr büyüdükçe daralan iz ('K2', İşlem Odası bölümü).
- **Bilinen:** portföy iz stop'u son giriş v3 DEĞİLSE (gösterge AL'i daha yeni) eski gösterge iz'i (kilitsiz) — değişmedi.
- **Doğrulama (scratchpad `karkilidi/`):** canlı `trend_kirilimi` + `gercekci_cikis` = `finalcikis/motor2.py` işlem işlem, 10y 286 hisse:
  A4 2.280 / A1 2.096 / kilitsiz 1.783 işlem, **0 fark** (A4'te 982 kâr kilidi çıkışı; `cikis2/motor.py` A1 ile de 0 fark) (`t1_motor2.py`).
  `KAR_KILIT_ESIK = 0` iken `analiz_et` çıktısı main'deki eski kodla 286 hissede (2y ve 10y) tüm alanlarda birebir; kilit açıkken `tk_oda`
  = eski `tk`, `oda_replay.ozellik` 27 alanın hepsi 286 hissede eski kodla aynı (`t3_esit.py`, `t4_oda.py`). Örnekler `t2_ornek.py`, karne
  `t6_karne.py`, Telegram `t7_telegram.py`, backtest `t5_backtest.py`. Gerçek tarama (Telegram'sız kopya) → index.html: `node --check`
  tamam; headless Chrome CDP 390/1280 px (RYSAS, GLYHO, ALARK + sahte portföy + Son roketler): JS hatası yok, yatay taşma yok (`cdp_test.mjs`).
- **Birleştirme (2026-10-19, dal `birlesik-deneme` = `veri-pencere` + `kar-kilidi` + `guc-robot`; scratchpad `birlesik/`):** testler
  birleşik kodda yeniden: motor2 10y A4 2.280 / A1 2.096 / kilitsiz 1.783 işlem 0 fark (`a1_motor2.py`); kilit kapalıyken `analiz_et`
  = main 286 hissede 10y ve 4y veriyle birebir (beklenen farklar normalize: yeni `gh`/`tk_oda` anahtarları, `tkg` son 2 yıl süzgeci,
  boş `spark.tk` yazılmaması; `a2_esit.py`), kilit açıkken `tk_oda` = main `tk`; veri penceresi yukarıda; oda: `oda_oynat` = `calistir`
  20/20, yeniden üretilen oda_replay.json `guc-robot` dalındakiyle birebir (sadece `uretim` saati), eski 14 robot main'le aynı, canlı
  `canli_calistir` (tarama'nın `tk_oda` eşlemesiyle) `guc-robot` dalının çıktısıyla birebir. Telegram'sız tarama (gün içi + kapanış
  yolu), backtest.py, index/oda.html CDP 390/1280 (RYSAS, ALARK, GLYHO, TAVHL; oda canlı + tekrar oynatma) hatasız. Süre gün içi
  ~25,8 → ~27,6 sn (yerel, 3'er ölçüm), index.html 3.477 → 3.520 KB (gzip 588 → 603 KB).

## 🚀 Sinyal geçmişi · son AL/SAT grafikte · Son roketler filtresi (2026-10, hepsi BİLGİ)
- `sinyal.tk_gecmis` → `tkg`: son 6 v3 işlemi `[sinyal günü, giriş (ertesi açılış), çıkış günü|null, çıkış kapanışı|null(, bit alanı: 1 = çıkış günü kilitli taban, 2 = 🔐 kâr kilidiyle çıkış, 4 = açık + kilit devrede)]`
  (canlı `trend_kirilimi(ham=True)`, yani 🔐 kâr kilitli v3; komisyonsuz; sadece çıkışı son 2 yılda olan ya da açık işlemler — `TKG_YIL`, bkz. 'Veri penceresi (4 yıl)'). Portföyden bağımsız. `tk.kisa` = veri <250 gün (yeni arz: sinyal çıkamaz).
- Modal grafik: ▲ AL (yeşil, 🚀 girişi) / ▼ SAT (kırmızı, iz stop çıkışı), mor kesikli iz stop; üstte `tkSonHtml` özet satırı;
  '6 ay / 1 yıl' düğmesi — 1 yılda grafik penceresinden önceki ~6 ay HAFTALIK kapanış (`spark.w0` pazartesi + `spark.w`, x ekseni
  tarihe göre), eski işlemlerin işaretleri `tkg`'den. Kullanılmayan `spark.sg` (eski oylama dizisi) kaldırıldı. Altta `tkGecmisHtml`
  tablosu (getiri, aynı günlerde BIST 100'e göre fark — XU sinyal günü kapanışından; 6 aydan eski işlemler ≈ işaretli).
- Tablo filtresi '🚀 Son roketler' (5/20/60 işlem günü, `roketListe/roketOzet/roketHtml`): kapananlar DAHİL (seçim yanlılığı),
  sinyal gününe göre yeniden eskiye, üstte özet (sayı, artıda, ort/medyan, endekse göre), 20+ gün geç giriş notu. 'Bugün ne var?'
  kartında kısayol. `tkGun` = rozetlerdeki `tk.gun` (spark.t sırası). Python aynası testte (scratchpad sg/py_roket.py): 0 fark.
- Araştırma (2026-10-08, 5y veri): son 60 işlem gününün 50 sinyalinin 5'i artıda (ort −%11,8, medyan −%14,9; BIST 100'e göre
  medyan −8,8 puan; 37'si iz stop'la kapandı) — Ağustos kümesi piyasa düşüşüne denk geldi; AHGAZ (+%36) en iyisiydi, genel değil.
  Tarihsel 30 gün ufku (1.033 işlem): ort +%13, medyan +%6, %59 artıda; 34 aylık kohortun 6'sında artıda oranı ≤%20 (2023-04,
  2023-09/10/11, 2024-07, 2025-01) → kötü kohortlar olağan dışı değil.

## 🔒 Kilitli taban · gerçekçi iz stop çıkışı · aşırı uzama notu (2026-10, scratchpad bt/korn: 587 hisse, 2021-10…2026-10)
- **🔒 `sinyal.kilitli_taban`** (olay serisi `kilitli_taban_seri`): dün ve bugün taban (kapanış ≤ −%9, `TABAN_GETIRI`), bugün **kilitli**
  (`kilitli_gun`: Yüksek−Düşük ≤ %0,15 × kapanış = gün boyu işlem neredeyse yok), ilk tabandan önceki 10 günde taban yok, XU100 iki
  gün de > −%4. Sonuç: 15 günde 4+ tabana uzama ~%60 (n=218; canlı liste %66; tüm ilk tabanlarda ~%9), yıllara göre %49-71, iki faiz
  döneminde tutarlı; bugünkü 'taban serisi' uyarısından ~2 gün önce. Canlı fonksiyon araştırma olaylarıyla birebir (228/228, 0 fark;
  araştırma ilk 130 günü almıyordu) ve son-gün fonksiyonu olay serisiyle 3.710 hisse-günde 0 fark (scratchpad kilit/t1, t4).
  **Bilinen kör nokta:** piyasa çöküş gününde (XU100 ≤ −%4) başlayan serileri kaçırır — 16.09.2026'da (XU −%5,5) başlayan OZATD, ALKLC,
  IEYHO, MANAS, TRHOL'de 🔒 hiç yanmadı. Çöküş günündeki kilitli olaylar tutarsız: Eylül 2026 öncesi 80 olayda kesinlik %5 (78'i 2023'te),
  2026'da 16/16 → koşul gevşetilmedi.
  Rozet 1-2 gün görünür (olay günü + ertesi gün hâlâ tabansa); 15 günde 4+ taban olunca `analiz_et` `kt`'yi boşaltır, 'taban serisi'
  öncelikli (çift gösterim yok). Eşik ±%9,5 gün içi 'taban' mesajıyla değil, araştırma ve taban serisiyle aynı −%9 (BIST taban fiyatı
  önceki kapanış × 0,90'ın fiyat adımına yuvarlanmışı ≈ −%9,5…−%10; −%9 hepsini yakalar, adım hesabı gerekmiyor).
  **Zamanlama:** seans içinde Yahoo'nun gün içi Yüksek/Düşük'ü o ana kadarki işlemler → tarama `kt.kesin` ekler (18:30+ ya da son bar
  bugünün değilse kesin); kesin değilse metinde 'gün içi veri, kapanışta kesinleşir'. Telegram: portföy hissesinde gün içi olay
  `kilitli` (olay günü, fiyat hâlâ günün dibinde / tabanda ve aralık ≤ %0,15; 'taban'/'sert'i bastırır, gizli anahtarla günde bir kez)
  + akşam portföy özetinde en başta not. 🔒 olan hisseden 🚀 AL mesajı gitmez (`_riskli`, taban serisi/🎈 gibi). durum.json'a yeni
  anahtar yok. Pano: tablo rozeti, modal kutusu (taban serisi kutusuyla birlikte en üstte), sade anlat uyarısı en üstte (🔒 > taban
  serisi > 🎈), 'Bugün ne var?' (`bugunUyari` ilk sırada), sözlük. Metin Python `tarama.kilit_metni` = JS `ktMetin` (810/810 eşleşme).
- **Gerçekçi iz stop çıkışı (`sinyal.gercekci_cikis`, backtest.py v3 varsayılanı):** iz stop kilitli taban gününde tetiklenirse o gün
  satılamaz; ilk kilitsiz günün açılışında çıkılır, veri biterken hâlâ kilitliyse son kapanışla değerlenir. Canlı liste (1.208 işlem):
  endekse göre +%18,4 → +%16,7 (en iyi 10 hariç +13,3 → +11,7), en kötü işlem −%27 → −%81 (TRHOL/IEYHO 18.09.2026). Katı varyant
  ('her taban günü satılamaz', `v3_taban`) +%13,6 / en kötü −%82; backtest.html'de duyarlılık tablosu (kapanış / kilitli / katı).
  backtest.py korn verisiyle s4_kart.txt'yi birebir tekrarladı. v2/eski kurallarda bu düzeltme yok (kıyas v3 aleyhine hafif eğik).
  `tk_gecmis` 5. eleman `1` = çıkış günü kilitli tabandı → Sinyal geçmişi / grafik üstü satır / Son roketler'de '🔒 tabanda alıcı
  yoktu, bu fiyattan satılamamış olabilir' (OZATD 18 Eyl 3.632,5).
- **Aşırı uzamış 🚀 girişi (`sinyal.asiri_uzama` → `tk.uzama`, BİLGİ notu, AL engellenmez):** sinyal günü fiyat 52h (250g) dibinin ≥5
  katı ya da 126 gün öncesinin ≥3 katı. s1_kuyruk (OR birleşimi, canlı liste, 'her taban satılamaz' çıkışıyla): bu grubun %13,3'ü
  %30+ kayıpla kapandı, diğerleri %1,3 (sadece kilitli taban satılamazsa %5,7 / %0,2; kapanış varsayımıyla ikisi de %0); en büyük
  %5 kazananın 6/60'ı bu grupta. Düşük faizde çok az olay. Portföyde filtre (hariç/yarım) hücreden hücreye işaret değiştiriyor →
  sadece not: modal tkHtml kutusu (pozisyon açıkken) + Telegram 🚀 AL satırı. Python `uzama_metni` = JS `uzamaMetin` (173/173).
- **Test edilip GEREKMİYOR çıkanlar (tekrar araştırma):** aşırı uzama FİLTRESİ (hariç/yarım pozisyon; sepet farkı −160…+24 puan,
  tutarsız); 🔻 hacim kuruması (taban + hacim <0,5x: düşük faizde endeksi yenme %51 — ayırmıyor; 1. gün hacim <0,25x kesinlik %18,5,
  taban oranı %7,3, olay az); 1. gün taban/1. gün kilitli uyarısı (kesinlik %22-30, yanlış alarm çok); KAP VBTS tedbiri (kesinlik
  %13 vs %9 taban oranı) ve pay bazında devre kesici bildirimi (%8,4 vs %9 — hiç ayırmıyor).
- Not (değiştirilmedi): canlı karne kaydı (`gecmis_guncelle`) sadece taban serisini dışlar; Telegram AL ise 🎈 şişme ve 🔒'yi de
  dışlar → karne, mesajı gitmeyen birkaç 🎈 girişini de sayabilir (v3 girişlerinin ~1/417'si 🎈'li günde).

## 📏 Sıkı çizgi · uyarlamalı çıkış araştırması (2026-10-09, scratchpad `cikis/`; kullanıcı onayıyla sadece BİLGİ notu)
- Soru: paralı bir indikatör OZATD'den (27.08 🚀, 16.09'dan taban serisi, iz stop çıkışı kilitli tabanda −%81) erken çıkardı mı? **Tek örnekten
  kural çıkarılmaz** — 587 hisse 2022-09…2026-10, sepet + 10 yuva, iki faiz dönemi, çökenler dahil/hariç, 200 rastgele yarım liste ile test edildi.
- Düz çıkış araçları (c13, ~60 araç: SuperTrend, PSAR, chandelier, kijun, EMA/SMA, Donchian, Heikin-Ashi, RSI uyumsuzluğu, sıkı iz %8-15, zaman...):
  **30'u OZATD'yi kurtarıyor ama bu 30'un hiçbiri genel testte v3'ü (iz %20) sepet hücrelerinin 3/4'ünde bile geçmiyor** (erken çıkış büyük
  kazananları kesiyor; genelde iyi olan keltner_alt OZATD'yi kurtarmıyor).
- Uyarlamalı (sadece aşırı uzamış pozisyonda sıkı araç, c5/c6): en sağlamı uzama/hic/kijun sepette çoğu hücrede biraz önde, ama canlı listenin
  10 yuvasında yüksek faiz/çökenler hariç geride (+%178 vs +%213), 2026 çökenler hariç −%11 vs −%8; en büyük kazananları kesiyor
  (RAYSG +%2.132 → +%122, KTLEV +%1.734 → +%324); kijun-altı ilk kapanıştan sonra (c12, 306 olay) 20 günde %5'inde 4+ taban, %11'inde %25+ düşüş ama %20'sinde %25+ yükseliş, 60 gün sonra %41'i satış fiyatının üstünde.
  → **Canlı kural YAPILMADI** (v3 AL/SAT, iz stop, backtest değişmedi); kullanıcı onayıyla bilgi notu.
- **`sinyal.siki_cizgi` → `tk.sc`** (sadece açık 🚀 pozisyonda, `trend_kirilimi` içinde; backtest/islemler/ham yolları etkilenmez): sinyal gününden
  bugüne herhangi bir gün `asiri_uzama` (52h dibinin ≥5 katı ya da 6 ayda ≥3 kat; araştırmanın en sağlam ailesi 'uzama/hic' = girişten beri)
  ise bugünkü **kijun** (26 günün en yüksek + en düşük ortası, bugün dahil) = `s`; `alt` = son 5 işlem gününde kijun altı kapanışlar, `ilk` =
  pozisyondaki ilk kijun-altı kapanış (araştırmanın çıkış günü), `u` = uzama sinyal gününden sonra başladıysa ilk günü, `bugun`; tarama `kesin`
  ekler (seans içinde bugünkü 'altında' kesin sayılmaz: 'şu an altında, kapanışta kesinleşir'). Grafik için `spark.sc` = [başlangıç sırası, değerler].
- **Neden kijun (chandelier 3 ATR değil):** 200 rastgele yarım listede uzama/hic/kijun v3'ü 100/86/95/82 (düşük dahil/hariç, yüksek dahil/hariç),
  chand3 100/94/87/62 — yüksek faiz çökenler hariç hücrede kijun daha sağlam; c12'de daha az yanlış alarm (306 vs 399 tetik; %25+ yükselişi
  kaçırma %20 vs %25). İkisinden yüksek olanı seçmek (karışık tanım) test edilmedi ve c12 oranlarını geçersiz kılar. OZATD'de ikisi de 10.09.
- Doğrulama: canlı `ilk` ↔ araştırma motoru (`cikis/ortak_c.cikis_bul`, uzama/hic/kijun) 2.031 v3 işleminde 0 fark (421'inde çizgi gösterilir,
  369'unda iz stop'tan önce altında kapanış). OZATD 10.09 kapanış 4.450 < kijun 4.542,5 → 'altında kapandı (10.09)'. KTLEV: iz stop'tan (02.09) önce
  altına inmedi (araştırmayla aynı). Bilinen küçük fark: araştırma 52h dibini ≥120 günle de alıyordu, canlı `asiri_uzama` 250 gün ister.
- Pano: 🚀 kutusunda aşırı uzama notunun yanında (`scMetin`), grafikte ince pembe kesikli çizgi (#D6336C; iz stop mor), fare bilgisinde 'Sıkı çizgi',
  sözlük + 'Grafik nasıl okunur?'. Portföyde: 'Bugün ne var?' (`bugunUyari`, son 5 günde altında kapanış) ve akşam portföy özeti notu (özet zaten günde
  bir kez, kesin kapanıştan sonra; durum.json'a anahtar YOK). AL mesajına eklenmedi. Metin Python `tarama.siki_metni`/`siki_alt`/`_sayi_tr` =
  JS `scMetin`/`scAlt`/`sayiTr` (3.094/3.094). Sayılar c12'den (`SIKI_NOT`); değişirse ikisini birlikte güncelle.

## 📅 Vadeler · ⏱️ gün içi görünüm · 🚀 gün içi kırılım notu (2026-10, hepsi BİLGİ — scratchpad vade_uzun, vade_gunici, vade_impl)
- **Vadeler (`sinyal.vade_durum` → `vd` = [günlük, haftalık, aylık], +1/0/−1/None):** Günlük ↑ = kapanış > SMA50 ve SMA50 10 gün
  öncesinden yüksek, ↓ = altında ve yükselmiyor; Haftalık (Weinstein) = son TAMAMLANMIŞ haftanın (W-FRI) kapanışı > 30 haftalık ort.
  ve ort. 4 hafta öncesinden yüksek; Aylık = son tamamlanmış ay > 10 aylık ort. ve ort. bir önceki aydan yüksek; aksi →. Mumlar 4 yıllık
  günlükten türetilir; hafta/ay 'tamam' = son gün kesin (18:30+ ya da geçmiş gün) ve sonraki iş günü ya da bugün yeni dönemde
  (`analiz_et(bar_kesin, bugun)`). 11 aydan kısa geçmişte aylık —. Doğrulama (vade_impl/t_vade.py, 258 hisse × son 120 gün = 30.960
  hisse-gün): 2y pencere = 5y veri 0 fark; araştırma `durum.py` ile günlük/aylık 0, haftalık 33 fark (hepsi 30.04.2026: 1 Mayıs tatili,
  araştırma perşembe kapanışında haftayı tamam sayıyor, canlı ertesi günü bekliyor). Pano: tablo 'Vade' sütunu (G↑ H↑ A↓, istemcide
  `DATA.vd`'den çizilir, sıralanabilir), modal `vadeHtml` satırı, sözlük. Üçü ↓: 2016-2026'da sonraki 60/120 günde endeksi yenme
  ~%35-45 (tüm hisselerde ~%41-56; düşük faiz/çökenler hariç n=53 hücrede %49-53) → 'fark küçük, kesin değil'. Üçü ↑: 'tek başına
  alım sinyali değil'.
- **⏱️ Gün içi görünüm (`gunici.py` → panoda `const GI={g,t,tam,v:{kod:[15dk trend,RSI,kırılım, 1s…, 4s…]}}`):** trend ↑ = EMA20 >
  EMA50 ve fiyat > EMA50 (↓ tersi), RSI(14), son 3 mumda önceki 20 mumun zirve/dip kırılımı. 15 dk verisi `veri_cek`'in tek toplu
  indirmesinden (`start=` son 59 gün, threads=True; kapanış düzeltmesi de bundan); 1 s 10:00 hizalı, 4 s 10:00-14:00 / 14:00-18:00;
  bitişi 'şimdi − 15 dk'dan sonra olan yarım mum atılır; `bolunme_duzelt` uygulanır; <60 mum → o vade boş. 59 gün yeterliliği: 45
  güne kısaltınca 4 s trendi 325 hissenin 7'sinde değişiyor (EMA50 tam oturmuyor, Yahoo 15 dk en fazla 60 gün veriyor). Seans
  dışında (18:30+, hafta sonu, 10:00 öncesi) önceki index.html'deki `GI` son seansın tamamlanmış hâliyse (`tam`) yeniden kullanılır
  ve sadece 7 günlük 15 dk iner. İndirme/hesap hatasında `GI=null`, tarama bozulmaz (test: 15 dk yok → saatlik yedek; hepsi yok;
  hesap hatası). Süre: 15 dk 59 gün ≈ 15 sn (eski saatlik 7 gün ≈ 12-15 sn, yerine geçti) + hesap ~10 sn → Actions'a ~+10 sn.
  Araştırma (323 hisse 2023-11→2026-10): BIST100+EK'te 1 s trend/RSI/oylama sonraki 1-5 günde maliyetten küçük fark (±3-12 baz
  puan); RSI<30 sonraki 5 günde ort. hisseden −36 bp (tümü −100 bp) → modal notu.
- **🚀 gün içi kırılım:** kesin kapanış öncesi `tk.bugun` ise `tk.gk` = verinin saatine (şimdi − 15 dk) göre o saatte görünen
  kırılımların kapanışta tutma oranı (`tarama.GK_ORAN`: 10:30 %67, 11:30 %71, 12:30 %74, 13:30 %77, 14:30 %76, 15:30 %79, 16:30 %85,
  17:30 %88; v3_yanlis.py, 611 aday gün). Kutuda + Telegram 🚀 başlığında `GK_NOT` (kapanış seansında almak ertesi açılışa göre
  ort. +0,8 puan; ertesi gün VWAP geri çekilmesi −1,0, limit −%1/−%2 −6,8/−10,2 puan — en güçlüler dolmadan kaçıyor). Backtest'in
  ertesi açılış varsayımı DEĞİŞMEDİ. 17:30-18:30 mesajındaki eski '25/25 tuttu' cümlesi `gk_metni` ile değişti. Python `gk_metni` /
  `GK_NOT` = JS `gkMetin` / `GK_NOT` (9/9).
- **🚀 'seviyenin üstünde ama AL yok' (ENERY 2026-10-08):** kutu 'Kapanış 14 TL üstüne çıkarsa AL (%-1.1 yukarıda)' diyordu; fiyat
  zaten üstteydi ama (a) kırılım ilk gün değildi (dünkü kapanış da 20g zirvesinin üstünde, kural sadece ilk günü sayar) ve (b) BIST 100
  < SMA50 (piyasa filtresi). `trend_kirilimi` artık şablonda/pozisyonsuzken `eksik` = ['ilk','oynak','piyasa','cikis'] verir; kutu ve
  sade anlat eksik koşulu yazar. Aynı durumda HRKET (−%1,5) vardı.
- **Test edilip GEREKMİYOR çıkanlar (tekrar araştırma):** 1/5/15 dk sistemleri (oylama, SuperTrend, EMA kesişimi, kırılım; maliyet
  sonrası işlem başı −0,6…+0,4 puan, aynı tutuşlu rastgele girişe göre fark küçük; 1 dk'da hepsi eksi); 1 s / 4 s trend sistemleri (aynı tutuşlu rastgele girişten fark tutarsız, 4 s kırılım
  tümünde −2,7 puan); açılış aralığı kırılımı (ORB 30/60 dk), VWAP kesişimi, RSI<30 dip dönüşü (rastgeleden ayrılmıyor ya da kötü);
  haftalık/aylık v3 değişikliği (haftalık+aylık ↑ filtresi, cuma kapanışında iz stop, haftalık SAT'ta çık, haftalık v3: 200 yarım
  listede v3'ü yenme %16-90, düşük faizde fark yok → tutarsız); 'zayıf kapanış' etiketi (kapanış gün aralığının alt yarısı / tipik
  fiyat altı: yüksek faizde kötü, düşük faizde iyi; 10 yuvada atlamak 4 yılda +%478 → +%424).

## Canlı kurallar (5 yıllık backtest'e dayanarak, 2026-09)
- Piyasa filtresi: XU100 < SMA50 → "piyasa zayıf" bandı + Telegram notu (AL'ler engellenmez).
- Hacim: AL'e dönüş günü hacmi ≥ 1.5× önceki 20 gün → "📈 hacim" etiketi. Aynı işlemler etiketlenince (çökenler hariç) hacimli/hacimsiz farkı YOK; önceki "filtre" testindeki fark seçim yan etkisiydi → bilgi amaçlı tut, filtreye çevirme.
- Piyasa filtresi etiket testinde de sağlam (her iki faiz dönemi, çökenler dahil/hariç).
- Dirence <%3 yakınken gelen AL'ler backtest'te en iyi grup (kırılım) → "Dirence yaklaşıyor" yeni AL için "uzak dur" değil.
- AL eşiği (4/5) ve stop (%8+20g dip) zaten en dengeli; %10-15 stop farkı gürültü düzeyinde.
- Kısmi kâr alma (dirençte ya da 2R'de yarısını sat) backtest'te belirgin şekilde KÖTÜ (düşük faiz +9.3 → −1.3; yüksek +2.5 → +0.2-0.4 endekse göre). Hedefleri "satış emri" diye sunma; izleme noktası.
- Zamanlama: AL/SAT geçişleri 17:30'dan (`SINYAL_DAKIKA`) sonra değerlendirilir; gün içi daha erken taramada
  `durum.json` → `son` DEĞİŞMEZ. Saatlik veriyle: 17:00 civarı yeni AL'lerin ~%88'i kapanışta tutuyor (erken saatte
  ~%75); 17:00 fiyatıyla ertesi açılış arasında belirgin fark yok. 17:30–18:30 arası verilen sinyaller `on_sinyal`'de
  tutulur; 18:30 (`KAPANIS_DAKIKA`, kesin kapanış) sonrası tutmayanlar için "iptal" mesajı ve `son` geri alınır.
  Günlük/haftalık özet ve uzun vade kırılım kontrolü 18:30 sonrası.
- Uzun vade (`uzun: true` portföy kaydı): stop yerine karar çizgisi = fiyatın altındaki en yakın destek × (1−tol).
  Karar çizgisi hep fiyatın altından hesaplandığı için kırılım, bir önceki kapanışta kaydedilen çizgiyle
  (`karar_cizgisi`) kıyaslanır; aynı seviye için bir kez (`karar_kirilim`). Backtest: güçlü yükselişte büyük
  hisselerde al-tut, sinyale göre girip çıkmaktan belirgin iyi (19 hisseden 15'i).
- SAT + destekten tepki: SAT sürerken destek tepkilerinin ~%68'i 20 günde kırıldı → çelişki notu + karar çizgisi.
- **v2 (gece testleri 2026-09-26, `oneri/v2-iz-stop`):** sınırsız sepet simülasyonunda asıl sorun ÇIKIŞ: stop+SAT2
  yükseliş piyasasında kazancı eritiyor (düşük faiz +%9; 2023 −%6). %20 iz stop (AL'den beri tepe kapanışın %20 altı,
  SAT'ı yok say) + giriş filtresi (trend: fiyat>SMA200 ve SMA200 20 günde yükselmiş; 60g oynaklık ≤%5): düşük faiz
  +%67/+%70/+%52 (tüm/çökenler hariç/büyük), yüksek faiz +%224/+%215/+%174; hiçbir yıl eksi değil; %18/%22 komşu
  tutarlı; ort. tutuş ~4 ay. İşlem başı (backtest.py v2): düşük faiz isabet %71, endekse göre +%19.4 (top10 hariç +%8.5).
  İz stop manipülatif hisse etkisini de nötrlüyor (tüm ≈ çökenler hariç). Önceki per-trade testte iz stop kötü
  görünmüştü: ölçüt farkı (per-trade vs portföy) — kararları sepet simülasyonuyla ver.
- Kısa vade gerçeği: BIST'te <1 ay tutuşlu çıkışlar (SMA20 altı, SuperTrend dönüşü) her evrende en kötü.
- 🌱 Uzun vade sinyali (`sinyal.uzun_vade`): yükselen trendde (fiyat>SMA200, SMA200 20 günde yükselmiş) SMA50'ye
  %2 yakın geri çekilip yükselişle kapanış → AL; 2 gün SMA200 altı → SAT. Backtest (çökenler hariç): düşük faiz
  endekse göre +%10.7/isabet %65, yüksek faiz +%3.4 — günlük sinyalden iyi ama en iyi 10 işlem hariç hafif eksi.
  Alternatifler (altın kesişim: kırılgan; haftalık MACD: +8.5/+2.2) daha zayıf. SMA200 ve durum makinesi için tarama 4 yıl veri çeker (2y pencerede 21 hissede 🌱 tarihi/durumu yanlıştı).
  Telegram: kapanış sonrası (18:30+) `uv_son` ile geçişler; AL herkese, SAT portföye.
- 🚩 Bayrak kırılımı (`sinyal.bayrak_kirilimi`): isabet %46 (günlük %34) ama endekse göre fark günlükten düşük
  ve kırılımların %70-85'i zaten AL ile aynı gün → sadece bilgi etiketi, ayrı sinyal değil.
- **AL önceliği:** portföy simülasyonunda aynı gün birden çok AL varken son 20 (10/40) günde AZ yükselmiş olanı
  önce seçmek, çökenler hariç her iki faiz döneminde en iyi (yüksek faiz +%208 → +%290). Telegram AL listesi
  buna göre sıralı (`mom20`). Çökenler dahil edilince uç sonuç (+%1128) — güvenilmez, o yüzden sadece sıralama.
- **Portföy düzeyi gerçekçilik (2026-09):** 10 eşit parçalı portföy simülasyonunda canlı kurallar 4 yılda
  (Eyl 2022–Eyl 2026) XU100 al-tut'u YENEMEDİ: endeks +%295 (maks düşüş −%23); sistem nakit faizli +%277
  (−%28), faizsiz +%179 (−%33). Sadece yüksek faiz döneminde, nakit faizli ve çökenler hariç endeksin
  önünde (+%208 vs +%160). İşlem başı "endekse göre fark" pozitif olsa da nakitte bekleme + yoğunlaşma
  portföyü geri bırakıyor. Kullanıcıya "endeksi yener" deme; sistemin değeri risk uyarılarında. Yeni
  kural önerirken portföy simülasyonuyla da ölç (scratchpad bt/portfoy_sim.py mantığı).
- Sektör: Yahoo sector/industry günlük oran önbelleğinde (5 elemanlı liste); `ENDUSTRI_TR` Türkçe karşılıklar.
- Bilanço (`bilanco.py`, bilgi amaçlı): yfinance çeyreklik net kâr/satış (son ~6 çeyrek), geçen yılın aynı çeyreğine
  göre değişim, sonraki bilanço tarihi (Yahoo takvimi varsa, yoksa SPK konsolide son teslim: 3/9 ay 40, 6 ay 60, yıllık 70 gün).
  `bilanco.json` önbelleği 3 günde bir, seans dışında (18:30+) yenilenir. Veri geçmişi kısa → backtest edilemedi, sinyale
  GİRMEZ. Portföy özetinde 7 gün içindeki bilanço uyarısı; panoda 📅 rozet + modal çeyreklik grafik. THY gibi USD raporlayanlar var.
- Endeksle kıyas: portföy kaydında isteğe bağlı `tarih` (alış) ve `xu_birim` = adet×maliyet / o günkü BIST 100 (pano
  hesaplar; aynı hisseye eklemede birimler toplanır, tarihsiz alım kıyası o hisse için kapatır). Kıyas = Σ adet×fiyat vs
  Σ xu_birim×XU_son. `tarama.endeks_serisi` (son 2 yıl günlük + 10 yıla kadar haftalık) panoya `XU` olarak gömülür;
  `endeks_kiyas` (Python) ve `pfKiyas` (JS) aynı mantık. Portföy özetinde de satır. Temettü iki tarafta da yok.
- Temettü (`bilanco.temettu_ozet`, aynı önbellek): son 12 ay nakit temettü/hisse + verim (>%25 'şüpheli': yfinance
  bedelsizi bilmez), Yahoo'da varsa ileri hak kullanım günü (az hissede var, tahmini olabilir). 7 gün içindeyse 💰 rozet +
  portföy özeti notu (o sabah fiyat temettü kadar düşük açılır). Bilgi amaçlı.
- KAP (`kap.py`): kap.org.tr'nin kendi sitesinin kullandığı POST `api/disclosure/members/byCriteria` (ODA + FR,
  son 7 gün, tek istekte tüm şirketler; en çok 2000 kayıt). Gürültü konular ayıklanır; `kap.json` 45 gün hisse başı (+ `fr`: ilk
  'Finansal Rapor' yayınları 400 gün, bkz. '📈 RS puanı · 📊 bilanço tepkisi' bölümü).
  Modalda son 5 bildirim. Telegram: portföy hisselerinin yeni bildirimleri (geri alım hariç), `durum.json` → `kap_son`
  (genel bildirim sayacı, portföy bilgisi içermez); ilk çalışmada sessiz başlangıç. KAP'a ulaşılamazsa önbellekle devam.
- 📋 'Bugün ne var?' kartı (`bugunRender`, istemci): PIYASA (piyasa_durumu JSON), 🚀 AL son 5 gün, portföy uyarıları
  (`bugunUyari`: 🔒/taban serisi ilk sırada; iz stop kırıldı/%3'ten yakın sadece portföyde; 🎈/⚠️/🪤/bilanço/temettü ≤7 gün/bölünme ≤30 gün),
  favoriler (🚀, 👀 ≤%3, uyarılar). Üst sayılar artık v3: bugün 🚀 AL / son 5 günde 🚀 AL.
- Karne (gecmis.html): kartlar sadece `kural: v3` kayıtları; eski kayıtlar 'eski kural' etiketi + ayrı özet satırı (`ozet['eski']`).
- ⭐ Favoriler: istemci tarafı (`favoriler_v1` localStorage + `FAVORILER` variable, portföyle aynı anahtar). `tabloDuzen()`
  favorileri üste alır (sunucu sırası AL→NÖTR→SAT korunur), sütun sıralamasında da üstte tutar; arama kutusu + 'sadece
  favoriler'. Satırlarda `data-kod`; ilk sütun ⭐. AL+ işareti ★ yerine 'AL+' yazısı (favori yıldızıyla karışmasın).
- 📍 Portföy gün içi (`tarama.gunici_olaylar`, 10:15-18:10 hafta içi): destek/direnç DÜNKÜ kapanışa kadarki veriyle
  (`sd_dun`; bugün yeniden hesaplanan destek kırılınca alttaki dibe kayar),
  destek dün üstünde kapanılıp bugün karar çizgisi üstünde (hafif altında) kapanınca ertesi gün de korunur (`destek_direnc`,
  2026-09-29; eskiden %97'sinde kayboluyordu, 'yarın izle' izlenmiyordu; gün içi 'desteği kırdı' mesajı hisse-günlerin %4,9 → %8,1'i), olaylar d_yakin/d_sarkti/d_kirildi (karar
  çizgisi = S·(1−tol)), r_kirdi/r_dondu, iz_yakin (%2)/iz_alti, taban/tavan (±%9,5)/sert (−%5). Olay+seviye günde bir kez
  (`durum.gunici`, gizli anahtar); ağır olay hafifleri bastırır. Veri teyidi: olay `_son_fiyat` (fast_info) ile de tutmalı,
  iki fiyat >%1 farklıysa atlanır (THYAO 24.09 Yahoo günlük 288,5 / resmi 289,5, destek 289,25 → yanlış 'kırıldı' görünmüştü).
  Son bar bugünün değilse (hisse henüz işlem görmedi) olay yok. Kesin kapanışta `kapanis_sd` sonucu günlük portföy özetinin
  başında (ayrı mesaj değil; uzun vadede kırılım karar çizgisi mesajına bırakılır). `GUNICI_OLAYLAR`: d_sarkti/d_yakin
  kapalı (gürültü); r_dondu gün içi tepe dirence DEĞMELİ (bölge kenarı değil). bt/mesajsay*.py: 5 hisselik portföyde
  mesaj gelen gün %82 → %41. ☀️ Sabah (`seviye_satiri`, günün ilk taraması <12:00, `sabah_tarih`).
  Olay çalışması (bt/sd1-2.py, 125 hisse 2022-26): sarkmaların %41'i kapanışta geri alındı, %40 tolerans içi, %19 kırıldı;
  kırılım/dönüş/aşım sonrası 20g getiri, aynı trenddeki rastgele günden ±1-2 puan ve dönemden döneme yön değiştiriyor
  (düşük faizde kırılanlar daha İYİ gitti) → mesajlar bilgi, sinyal değil (`SD_NOT`).
  Ek gün içi olaylar: 🎈/⚠️ `tahta_riski` bugün yeni oluştuysa (dünkü veriyle aynıysa sadece günlük özette), BIST 100
  ±%2,5 (`PIYASA_SERT`) günde portföyün günlük K/Z satırı. iz_alti metni: v3 pozisyonlarında gün içi iz stop altına ilk
  sarkmaların %44'ü kapanışta geri alındı; kapanışa bakmak gün içi stop'ta satmaktan ort. +%3 (bt/izgunici.py).
- Portföy özeti: 🛡️ risk satırı (her pozisyon iz stop / karar çizgisine inerse kayıp, % portföy değeri); 📉 `trend_asagi`
  (fiyat < SMA200 ve SMA200 20 günde düşmüş) notu. bt/trend1.py (125 hisse + tüm borsa, 5 günde bir örnek): düşük faizde
  ASAGI'daki hisselerin 60g'de endeksi yenme oranı %24-38 (YUKARI %41-50), medyan −%9…−12; yüksek faizde fark küçük/karışık
  (tüm borsada ters). Pano portföy tablosunda Destek sütunu (`d.sd.destek`, bugünkü veriyle en yakın destek).
- Fiyat alarmı: panoda hisse penceresinden kurulur, `ALARMLAR` variable'ına (portföyle aynı anahtar) yazılır;
  her taramada (gün içi de) kontrol, her alarm bir kez çalar. durum.json herkese açık olduğundan sadece
  alarmın sha1 özeti (`alarm_tetik`) saklanır; silinen alarmın kaydı temizlenir. **Önerilen alarmlar** (`alOneriler`, JS):
  en yakın destek (fiyat desteğin hafif altındaysa karar çizgisi), direnç, 🚀 kırılım seviyesi (şablonda), portföydeyse iz stop /
  karar çizgisi (aşılmış seviye önerilmez); tek tek ya da 'Hepsini kur', aynı kod+yön+fiyata ikinci alarm kurulmaz (elle de).
  Kayıtta isteğe bağlı `not` ('destek', 'iz stop'...; ≤40 karakter, Telegram'da escape'li gösterilir). Anahtar hâlâ
  kod|yön|fiyat → eski alarmlar aynen çalışır.
- Taban serisi: son 15 günde ≥4 kez ≤ −%9 → "⚠ taban serisi"; bu hisselerden AL mesajı gitmez. Erken aşaması 🔒 kilitli taban (yukarıda).
- SAT: 1. gün "⏳" işaretiyle gösterilir/bildirilir, 2. gün "✅ teyit" mesajı (portföy).
- Portföy: çıkış = son AL başındaki sabit stop (`al_stop`), SAT'ta çıkış sebebi sinyal; hedefler
  küçükten büyüğe (en yakın direnç, 2R). Günlük portföy özeti 18:00 sonrası ilk taramada.
- Python (`tarama.pozisyon_plani`) ve JS (`pano.pozPlan`) aynı mantık — birini değiştirirsen ikisini de.
- Şablon (pano.py `_SABLON`) raw string içinde JS: tek tırnaklı JS dizelerinde kesme işareti `\'` olmalı;
  değişiklikten sonra şablon JS'ini `node --check` ile doğrula (bir kez sayfayı tamamen bozuyordu).

## 💬 Sade anlat · 🔎 Neden yükseldi/düştü? (2026-10, hisse penceresi, hepsi istemci JS — yapay zekâ yok)
- `sadeHtml`: (a) genel yön — `trend`/`trend_asagi` + SMA50 (📉 trend aşağı uyarısıyla aynı kural), ikisi de değilse 60g
  getiri ±%10; (b) kısa vade alıcı/satıcı — 💪 güç ≥5 (sinyal SAT değilse) / ≤2 (AL değilse), yoksa 'dengede' (oylama ile
  çelişmesin) + 5g hacim ≥1,5x notu; (c) tek seviye — portföydeyse iz stop / karar çizgisi (JS, localStorage), değilse 👀 kırılım
  seviyesi (≤%3) ya da en yakın destek/direnç (±%15'ten uzaksa 'yakında seviye yok'); (d) en önemli tek uyarı (🔒 > taban serisi >
  🎈 > ⚠️ > 🪤 > 🔻 > bilanço/temettü ≤7g > bölünme > ⚡). Sunucu tarafına portföy cümlesi YAZILMAZ.
- Metin düzeltmeleri (2026-10-08 vaka testi): (a) taban serisinde ya da 60 günde ≤ −%50'de genel yön '💥 çöküş' (DMRGD 7 tabanla
  'yükseliş' diyordu); (b) 🎈 tetiklendi ama 20g getiri eksiyse (çöküş sonrası tepki tavanları: HEDEF, PASEU, KLRHO, CRDFA, LYDHO)
  rozet/kutu/Telegram metni '🎈 sert dalgalanma / sert tavan-taban dalgalanması' (`thDalga` = `tarama._sisme_ad`; `tahta_riski` tetiği
  aynı); (c) 🌱 SAT kalmışken fiyat SMA200 üstüne döndüyse 'hâlâ SAT …, fiyat o zamandan beri üstüne döndü' (eskiden hem 'trend
  bozuk' hem 'trend yükselişte'); (d) neden kutusundaki iz stop satırı: portföy dışında sadece 🚀 v3 çıkışı (`tk.cikis_tarih`,
  Sinyal geçmişiyle aynı), portföyde portföyün kullandığı `d.iz` (eskiden gösterge iz stop'u: 313 hissenin 175'inde çelişki).
- `nedenHtml`/`hareket`: 1/5/20 gün hisse getirisi (grafik verisi `spark`), aynı tarihlerde BIST 100 (`XU`), kıyas grubundaki
  diğer hisselerin ortalaması, hacim oranı (`sinyal.hacim_oranlari` → `hv`: 1g/önceki 20g, 5g/önceki
  60g, 20g/önceki 60g), pencere içi tavan/taban, KAP (son 5 bildirimden pencere içindekiler, geri alım ayrı sayılır), bölünme,
  6 ay/20 gün zirve-dip, destek tepkisi/direnç, iz stop kırılımı. 'Aynı dönemde' der, sebep iddia etmez.
- Eşikler (scratchpad bt/hareket/dagilim.py, 299 hisse, Eki 2021–Eki 2026): endeksten ayrışma ≥ 4 / 10 / 20 puan (1/5/20 gün)
  → günlerin %12,9 / %11,6 / %12,8'i; hacim ≥1,5x → %12,5-12,7 (≥2,5x 'çok yüksek', <%5). Ayrışanların sadece %7-8'inde
  sektör de aynı yönde gitmiş ('sektörel': sektörden fark < T/2 ve sektör endeksten ≥ T/2 aynı yönde); gerisi 'hisseye özel'.
- Olay çalışması (bt/hareket/olay.py; aynı hissede 20 günde bir olay; sonraki 20g endekse göre, aynı hisselerin tüm günleri
  ort +%1,4 / medyan −%1,2 / endeksi yenme %46): hisseye özel + hacimli YÜKSELİŞ (5g) ort +%2,3 / medyan −%2,4 / %44 (2.421
  olay; 1g ve 20g benzer, hacimsizler biraz daha iyi) → belirgin değil, kutuda sadece 'farklı gitmedi' notu. Hisseye özel +
  hacimli DÜŞÜŞ ise her yıl endeksin gerisinde: 5g ort −%3,8 / medyan −%5,2 / yenme %36 (839 olay), 20g −%7,4 / %33 (284) —
  bugünkü hisselerle (hayatta kalan yanlılığı tersine çalışır).
- 🔻 **Hisseye özel hacimli düşüş** (`tarama.ozel_dusus`, kullanıcı onayıyla BİLGİ uyarısı — AL/SAT kuralı değil): 5 ya da 20 günde
  getiri ve endeksten fark ≤ −10 / −20 puan, tür 'hisseye özel' (benzer hisseler açıklamıyor), hacim ≥1,5x. Canlı tanımla
  sağlamlık (bt/hareket/olay2.py, 299 hisse, aynı hissede 20 günde bir olay, sonraki 20g endekse göre; parantezde tüm günler):
  tümü 1.052 olay medyan −%4,8 / endeksi yenme %38 (−%1,1 / %46); 2021-10/2022-09 %33 (%45), **düşük faiz 2022-09/2023-06 %46
  (%47) → fark YOK**, yüksek faiz 2023-07 sonrası %38 (%46); çökenler hariç (örneklemde taban serisi yaşamış 144 hisse çıkarılınca)
  345 olay %39 (%45), düşük faizde yine fark yok. Metinler buna göre yumuşak: "~%38'i endeksi geçti (normalde ~%46); 2022-23 düşük
  faizde fark yoktu; kesin değil". Canlı fonksiyon geçmiş olaylarla birebir: 25 rastgele gün × tüm hisse 6.152 hisse-gün, 5 fark
  (4'ü 15 Temmuz tatil günü karşılaştırma artefaktı, 1 yuvarlama). Pano: tablo rozeti '🔻 özel düşüş', sözlük, sade anlat uyarı
  önceliği (🪤'dan sonra), `bugunUyari` (sadece portföyde), neden kutusu notu; Telegram akşam portföy özetinde hisse notu.
- Python aynası: `tarama.hareket_hepsi` = JS `hareket` (aynı girdi: spark + XU + hv + kg, aynı eşikler `HR_ESIK`/`HR_HACIM`).
  Kontrol: 313 hissede 939 ufuk, 0 fark. Akşam portföy özetinde '🔎 Bugün hisseye özel hareket' satırı (`hareket_satiri`: 1 günde
  tür 'hisseye özel' ve dikkat çekici olanlar; yoksa satır yok).
- Sektör kıyas grubu (`tarama.kiyas_gruplari` → panoda `kg`): Yahoo endüstrileri çoğu hissede 2-3 hisse, ana sektör ise çok
  geniş ('Sanayi' 77: holding+havayolu+savunma). `KIYAS_GRUP` benzer küçük endüstrileri birleştirir (Elektrik/doğalgaz,
  Ulaştırma, Makine/metal, Gıda/içecek, Yazılım/BT, GYO, Sağlık...); grupta (kendisi dahil) <4 hisse varsa kıyas yok
  ("karşılaştırılacak yeterli benzer hisse yok", 313 hisseden 10'u). Ana sektöre düşülmez.
- Eskiyen önerilen alarm (`alEski`/`alGuncelle`, JS): notlu (önerilenden kurulmuş) alarmın aynı aile+yöndeki güncel önerisi
  farklı seviyedeyse ya da yoksa '⚠ bu seviye artık güncel değil' + 'Güncelle' (güncel seviye zaten kuruluysa eskisi silinir).
  Notsuz (elle) alarmlara dokunulmaz. Seviye değişince alarm anahtarı da değişir → yeni seviye için yeniden kurulmuş sayılır.

## 🏢 İşlem Odası (2026-10-09, sanal para — `oda.py`, `oda_replay.py`, `oda.html`, `oda.json`, `oda_replay.json`, `oda_replay_sans.json`)
- Arkadaş önerisi 'Hızlı İşlem Odası': panonun kurallarını 100.000 **sanal** TL ile deneyen KURAL robotları (yapay zekâ yok;
  sayfada '🧠 Yapay zekâ ekibi — yakında' boş bölüm). Pano başlığında '🏢 İşlem Odası' düğmesi → `oda.html` (ayrı sayfa; panonun
  geri kalanı değişmedi). Yatırım tavsiyesi değil; kullanıcı portföyüyle ilgisi yok; `oda.json` herkese açık, portföy bilgisi YOK.
- **Robotlar ve kurallar araştırmadan** (scratchpad `oda_arastirma/`: robotlar.py referans motoru birebir `oda.py`'ye alındı;
  2022-10 → 2026-10, iki faiz dönemi; ana_tablo.txt, bekci_oneri.txt, pencere.txt, kayma_kilit.txt, baslangic.txt): 🚀 Kırılımcı (v3),
  📏 Kırılımcı + sıkı çizgi, 👀 Erkenci (👀 ≤%3, %20 iz), 📈 Momentumcu (ayın ilk kararı, BIST 100 < SMA50 ise nakit), 🧲 Dip avcısı
  (SMA200 üstünde destekten tepki; destek altı / direnç / 20 gün — 4 yılda ~1.300 işlem, −%40: 'çok işlem = komisyon erir' ders
  robotu), 🌱 Uzun vadeci, ↩️ RSI dönüşçü (**TAHMİNİ**: arkadaşın AL kuralı, çıkış %20 iz varsayım), 🎲 Rastgele (o gün kaç 🚀 varsa o
  kadar rastgele hisse, tarih tohumlu → tekrarlanabilir), 🧭 Endeksçi (BIST 100 al-tut). 10 yuva; 🛡️ Bekçi (`BEKCI`): alımda tek hisse
  ≤%10, sonradan >%25 olanın fazlası satılır, günde −%5 → ertesi gün alım yok, zirveden −%25 → hepsini sat + 20 işlem günü dur
  (araştırmada 4 yılda robot başına 0-2 kez; kâr aracı değil, emniyet kemeri). Motor notu: mola/durdurma bitince düşüş zirvesi o günün
  kasasına sıfırlanır (araştırma kodu böyle; değiştirilmedi).
- **Zamanlama/maliyet:** karar günde bir kez kesin kapanış taramasında (18:30+); emirler ERTESİ işlem gününün AÇILIŞ fiyatıyla, o
  günün kesin kapanış taramasında yazılır (bütün günün mumu belli → 'gün boyu kilitli' kesin). Alış açılış + 1 fiyat adımı, satış −
  1 adım, her yönde %0,2 komisyon, lot tam sayı (endeks kesirli), kilitli tabanda satış ertesi güne kalır, kilitli tavanda alım iptal.
  Bedelsiz/bölünme gününde eldeki adet/fiyat düzeltilir (`bolunme_uygula`). Gün içi taramalar sadece `anlik` kasa değerini yazar.
- **Canlı = tekrar oynatma:** ikisi de `oda.gun_isle` (emir_uygula + robot_karar). Canlıda gözlem `tarama.py`'nin `sonuclar`'ından
  (`ozet_hazirla`; yeniden veri çekme yok; sadece bugün işlem görmüş hisseler; RSI 24-34 ve 📏 elindekiler için düzeltilmiş df'den
  rsi değişimi/kijun/uzama). `tarama.py` çağrısı try/except'li (hata taramayı bozmaz; test edildi), süresi ~0,2 sn. `oda.json`: `v`,
  `bas`, `son_tarih` (aynı gün ikinci kez işlenmez), `tg_tarih`, `xu`, `robot` {kasa: nakit, poz, bekleyen, defter (tümü), seri,
  mevduat, atla, atla_n, tem}, `olay` (son 300), `anlik`, `makro` {gram, usd, faiz, faiz_t, tufe, tcmb_t}. Başlangıç 09.10.2026 (ilk akşam sessiz; ilk alımlar 12.10 açılışında). `defter`/`seri` büyür (~yılda 100-150 KB).
- **Telegram:** kesin kapanıştan sonra günde TEK skor mesajı (`ozet_mesaji`; 2026-10-10'dan beri sade biçim, aşağıda); ilk gün
  yok, gönderilemezse sonraki taramada tekrar.
- **`oda_replay.py`** (elle, ayda bir; Actions'ta ÇALIŞMAZ; ~1 dk; `--veri x.pkl` indirilmiş veriyle, `--sans N` hızlı deneme):
  araştırmanın hazirla+sim+replay'i. **2026-10-10'dan beri TEK UZUN oynatma** (eskiden son 250 gün sıfırdan): Yahoo'dan
  `UZUN_YIL` (5) + ~2 yıl ısınma indirir (canlı tarama 4 yıl kullanıyor, 2026-10-19 öncesi 2 yıl; 🌱 durum makinesi, v3 'pozisyon açık', Wilder ATR gibi
  geçmişe bağlı alanlar oturur — 1 yıl ısınmayla 🌱 4 yılda +%641, 2 yılla +%1.162 çıktı; 6 ve 7 yıllık indirme aynı), oynatma
  en erken `ISINMA` (260) işlem günü sonra, en fazla 5 yıl geriden başlar (şu an 11.10.2021 → bugün, ~1.250 gün). Robotlar
  baştan 100.000 TL ile kesintisiz çalışır. Hazır dönemler `DONEMLER` (son 6 ay=125 / 1 yıl=250 / 2 yıl=500 / 4 yıl=1000 işlem
  günü / tümü; varsayılan 1 yıl) için: 🎲 şans bandı (Rastgele 200 zar, dönem başında 100.000'e ölçekli %5/%50/%95) ve robot
  başına 'ikiz' şans yüzdeliği (her alım aynı gün rastgele hisseyle, 200 deneme; ikizlerin TAM serisi tutulur, her dönemin
  getirisi ayrı sıralanır; ≥95 'şansla açıklanması zor', 50-95 'üst yarıda ama şans olabilir', <50 'rastgele seçimden iyi değil').
  `oda_replay.json` (v2: gun, xu, robot{d: günlük kasa, i: işlemler, dur, sans{dönem}}, donem[{id,ad,a}], bant{dönem}, olay,
  veri_bas, isinma) ~410 KB / sıkıştırılmış ~135 KB; `oda_replay_sans.json` Rastgele'nin ilk 100 zarının günlük getirisi
  (on binde bir) ~460 KB / ~180 KB — sayfa SADECE özel dönem seçilince indirir. Eski 'aynı kural 4 yılda' alanı (`uzun`) yok;
  sayfa aynı satırı tüm oynatmadan hesaplar ('Aynı kural ~5 yılda').
  Doğrulama (2026-10-10): yeni kod araştırma verisiyle (sg/veri5y.pkl) araştırmanın oda_replay.json'unu 9/9 robotta işlem işlem
  üretiyor; eski 250 günlük dosyanın penceresi sıfırdan oynatılınca 7/9 robot işlem işlem ve kuruşu kuruşuna aynı (🧲 744→744
  işlem ama birkaç fiyat farkı, 🎲 70→62: eski dosya 09.10 öğlen indirilen veriyle üretilmişti); canlı yol (`gun_isle`) = tek robot
  sim 5 yılda 9/9 aynı. **Uzun oyun KAOTİK:** aynı gün iki kez indirilen veride Yahoo'nun düzeltilmiş fiyatları ~1e-7 oranında
  farklı geliyor (temettü katsayısı yuvarlaması) → eşit fiyat karşılaştırmaları (destek testi, 20g zirve) birkaç hisse-günde
  değişiyor → 🧲 ve özellikle 🎲 Rastgele'nin 5 yıllık yolu tamamen değişebiliyor (tümü +%430 ↔ +%852). Diğer robotlar iki
  indirmede aynıydı. Bu yüzden tek zarın sonucu değil şans bandı esas. Uzun oyunun son 250 günü eski sıfırdan oynatmayla aynı
  DEĞİL (dönem başında elde pozisyon var, kasa büyüklüğü/yuva doluluğu farklı; ortak işlem 📈 %86, 🧲 %99, diğerleri %36-53,
  🎲 ~%0) — tasarım gereği.
- **Sayfa (`oda.html`):** `oda.py`'deki `_SABLON`'dan `html_yaz` ile (sadece değişince) yazılır → fork'larda da *.py ile gelir; veri
  gömülü değil, `fetch('oda.json')` / `fetch('oda_replay.json')` (fork'ta yoksa YA DA eski v1 biçimindeyse ana projenin GitHub
  Pages'inden; `oda_replay_sans.json` da aynı kaynaktan). Kendi SVG'miz: mor izometrik salon, masa + robot figürü + isim etiketi +
  durum rozeti, borsa tahtası, bağlantı çizgileri, işlem olunca robot tahtaya yürür; sağda skor (getiri asla tek başına: BIST 100
  farkı, en büyük düşüş, alım, isabet, gün, en iyi 3 işlem hariç, şans yüzdeliği, 'aynı kural ~5 yılda' satırı), olay akışı, robot
  kartı (kural, pozisyonlar, işlem geçmişi, kasa grafiği + şans bandı, komisyon+kayma TL). Canlı / Tekrar oynat (1x/5x/20x/60x,
  kaydırıcı). **Dönem seçici** (tekrar oynatmada): Son 6 ay / 1 yıl / 2 yıl / 4 yıl / Tümü / Özel… (iki tarih, en az 20 işlem
  günü). Seçilen dönem uzun oyunun DİLİMİ: dönem başındaki kasa 100.000 TL'ye ölçeklenir (o gün eldeki hisseler dahil); getiri,
  BIST 100 farkı, en büyük düşüş, alım/isabet (dönemdeki alım ve satışlar), komisyon, sıralama, şans bandı o döneme göre. Neden
  yeniden 100.000'den başlatma değil: her tarih aralığı tarayıcıda anında hesaplanır (yeniden başlatma tüm hisse verisini ister),
  dönemler birbiriyle tutarlı, 'hepsi ilk gün alındı' etkisi yok (baslangic.txt'deki aşırı başlangıç duyarlılığının kaynağı).
  Bedeli: dönem başında robotun önceki alımları elde; satış sonucu ilk alış fiyatına göre; Bekçi'nin zirve ölçümü öncesinden gelir.
  Şans yüzdeliği sadece hazır dönemlerde; özel dönemde şans bandı 100 zarla tarayıcıda hesaplanır. Sayfada dönem notu: tarih
  aralığı, oyunun başlangıcı, verinin başlangıcı + ısınma günü, 'başlangıç günü sonucu çok değiştirir (🎲 −%4…+%137)'.
  URL: `#rep=120` (seçili dönemin 120. günü; varsayılan dönem 1 yıl → eski bağlantılar aynı anlamda), `#rep&don=2y`,
  `#rep&don=ozel:2023-01-02:2024-06-28` (dönem değişince adres çubuğu güncellenir), `#kart=kirilimci`. Üçüncü taraf script YOK.
  Telefonda salon yatay kayar, panel alta iner, dönem satırı alt satıra sarar (390 px'te yatay taşma yok). Şablon JS değişince
  `node --check`.
- **2026-10-10 geliştirme (dal `oda-gelistir`):**
  - **Motor düzeltmeleri (tüm robotlar):** (a) Bekçi'nin kırpması (kısmi satış) yuva AÇMAZ; kilitli tabanda bekleyen tam satış
    (`p['kilit']` = kaç gün satılamadı) boş yuva sayılmaz; `emir_uygula` yuvalar doluyken alım yazmaz (`_red` → 'alınamadı: yuvalar
    dolu') → 10 yuvalı robot asla 11 pozisyon taşımaz (eski motor 5 yılda 7 robotta 1-159 gün 11-12 pozisyon taşımıştı). (b) Nakit yuva
    payının yarısından azsa (`KUCUK_ALIM` = 0,5; karar anında satışların tahmini geliri dahil, uygulamada gerçek nakit) alım yok —
    eskiden 'kırıntı' alımlar yapılıyordu. Önce/sonra: `YUVA_DUZELTME = False` + `KUCUK_ALIM = 0` eski motoru verir (aynı veriyle eski
    oda_replay.json'u 9/9 robotta işlem işlem üretti; scratchpad `w/karsilastir.py`, `kars.txt`). Uzun oyun kaotik olduğu için tek
    düzeltme bile 5 yıllık yolu değiştiriyor (tümü: 🚀 +%900→+%931, 📏 +%1.348→+%1.094, 👀 +%1.791→+%2.584, 🌱 +%1.482→+%1.933,
    ↩️ +%1.058→+%787, 🎲 +%852→+%725, 📈 +%398→+%413, 🧲 −%28→−%29; yön robottan robota değişiyor → 'düzeltme getiriyi artırır' denemez).
    (c) **Temettü:** canlıda `temettu_isle` hak kullanım (ex) günü elde tutulan hisseye NET temettü (brüt × %85) nakit ekler (kaynak
    tarama'nın `bilancolar`'ı = bilanco.json'daki Yahoo temettü listesi; 3 günde bir yenilendiği için kayıt birkaç gün geç gelebilir,
    son 30 gün taranır; alış ex gününden önce olmalı; her (hisse, ex) bir kez, `kasa['tem']`). Tekrar oynatmada eklenmedi: Yahoo
    düzeltmeli fiyatlar temettüyü brüt olarak fiyata yeniden yatırır. Neden düzeltilmemiş fiyat + net temettüye geçilmedi: sinyaller
    (v3, destek, RSI) canlıda/backtest'te düzeltilmiş fiyatla hesaplanıyor; replay'i değiştirmek 'canlı = replay' eşitliğini ve geçmiş
    doğrulamaları bozar; fark sadece %15 stopaj — bu evrende ortalama verim ~%1 → ~0,15 puan/yıl iyimserlik (`oda_replay.TEMETTU_NOT`,
    sayfa notu). Bilinen küçük fark: canlıda ex günü fiyat düşüşü iz stop tepesine göre ölçülür (replay'de düzeltilmiş).
  - **🚀 Kırılımcı · 20 yuva** (`kirilimci20`, yarışmacı, kıyas amaçlı): v3 kuralı, her hisseye %5.
  - **💰 Birikim köşesi** (kıyas, yarışmacı DEĞİL; `KIYAS_TUR`/`BIRIKIM_TUR`; Bekçi yok; Telegram sıralamasına girmez):
    🏦 Faizci (32 günlük TL mevduat, TCMB politika faizi = 1 hafta repo; brüt × 32/365, stopaj vadenin açıldığı/yenilendiği günün
    oranı `STOPAJ`: 30.09.2020 %5, 01.05.2024 %7,5, 01.11.2024 %10, 01.02.2025 %15, 09.07.2025 %17,5; yenilemede o günkü politika
    faizi; kasa değeri işlemiş net faizi içerir), 🥇 Altıncı (gram = GC=F × USDTRY=X ÷ 31,1035; makas her yönde %1, alışta %0,2 BSMV,
    kesirli; kasa değeri satış fiyatından), 💵 Dolarcı (USDTRY=X; makas her yönde %0,5, %0,2 BSMV), ⚖️ Dengeci (1/3 mevduat, 1/3
    altın, 1/3 BIST 100; son dengelemeden ≥90 gün sonraki ilk vade sonunda yeniden 1/3, %2'den küçük sapmada işlem yok). Kesirli
    kodlar `KESIRLI` (XU100/ALTIN/USD; eskiden `kod == "XU100"`), mevduat `kasa['mevduat']` = {ana, t, oran, st}; defter yeni
    türleri MEV / FAIZ / TEM; alışta `makas`/`bsmv`, satışta `makas` TL. Kartta stopaj/makas/BSMV TL. 5 yılda (2021-10 → 2026-10):
    Faizci +%286, Altıncı +%1.185, Dolarcı +%442, Dengeci +%735, Endeksçi +%769. Altın/dolar 'açılış' fiyatı = o günün Yahoo
    kapanışı (gün içi saat farkı yok sayıldı). Gerçek mevduat faizi politika faizinden farklı (2023-24'te üstündeydi) — kural metninde.
  - **Canlı makro** (`makro_guncelle`, sadece kesin kapanış işleminde): Yahoo GC=F + USDTRY=X son 10 gün; TCMB politika faizi ve
    TÜFE (`politika_faizi_tablo` / `tufe_tablo`, anahtarsız HTML sayfaları; EVDS kullanılmadı) günde bir kez; her biri ayrı
    try/except, hata → son bilinen (`oda.json` → `makro`), o da yoksa `oda_replay.json` → `makro`. Test: üçü de çökerken gün işlendi,
    Faizci faizi oda_replay.json'dan aldı, altın/dolar alımı ertesi güne kaldı; tarama.py'deki blok oda istisnasını yutuyor.
  - **Reel getiri** (her robot, canlı + dönem seçici): TÜFE dönemin başladığı aydan SON AÇIKLANAN aya kadar bileşik (başlangıç ayı tam
    sayılır); etiket 'TÜFE Eki 2025 – Eyl 2026 (son açıklanan aya kadar)'. Python `tufe_kum` = JS `tufeKum`.
  - **Geriye uyumluluk:** `oku` artık eksik robotu reddetmiyor; kesin kapanış işleminde `ROBOTLAR`'da olup oda.json'da olmayan robot
    o gün 100.000 TL ile eklenir (`baslangic` = o gün; skor/Telegram'da BIST 100 farkı kendi başlangıcından). `seri` öğeleri artık
    [tarih, değer, pozisyon sayısı] (eskiler 2 elemanlı, okunur). Test: 09.10 oda.json (9 robot, bekleyen emirler) → eski emirler
    yazıldı, 5 yeni robot eklendi.
  - **Kaçırılan roketler:** `robot_karar` alınamayan adayları kaydeder: kırılım robotlarında `kasa['atla']` = [tarih, kod, 'yuva'|'nakit'
    (+ canlıda `atla_guncelle` ile v3 sonucu %, kapandı)], diğerlerinde `atla_n` = [tarih, yuva, nakit] sayısı. Tekrar oynatmada robot
    çıktısı `k` = [gün, kod, 'y'|'n', v3'ün kendi sonucu %, çıkış günü|−1] (`kacan_listesi`; sayfa sadece o güne kadar kapanmışların
    sonucunu gösterir), `kn`, `p` (günlük pozisyon sayısı, base36). Kartta: N roket / M alındı / K yuva dolu / L nakit kalmadı,
    atlananların ortalaması vs robotun kapattıkları, yuvaların dolu olduğu gün oranı, en uzun 3 yuva işgalcisi, son kaçanlar; olay
    akışında '⛔ X roketi kaçtı'. Not: kaçışların çoğu 'nakit kalmadı' (para kazanan hisselerde; eskiden kırıntı alım yapılırdı).
  - **Neden notları:** alım emrinde `not` = [ölçü, o günkü aday sayısı, boş yuva, sıra] (ölçü: 🚀 kırılan 20g zirvesi = `tk.seviye`
    (canlıda `kirilim_seviye`, replay `hh20`), 👀 zirveye %, 🧲 destek, ↩️ RSI, 📈 6 ay %), satışta {tp tepe, iz seviyesi, k karar
    kapanışı, kb kilitli tabanda bekleme günü}. Replay işlem listesi: A [g,'A',kod,adet,fiyat,not|0,(makas,bsmv)], S [...,neden,not|0,
    (makas)], M [g,'M',ana,faiz%], F [g,'F',brüt,stopaj]; yeni neden kodu `dg` (Dengeci kısmi satış).
  - **Sayfa:** salon derinliği 14,4 (viewBox −700 −185 1500 940), 🚀·20 masası [9.1,5.4], 💰 Birikim köşesi ön sırada (bağlantı çizgisi
    yok), skor tablosunda yarışmacılar numaralı, birikim satırları ayrı başlık altında; reel satırı; robot kartında reel/stopaj/makas/
    BSMV/temettü kutuları, kaçan roket paneli, MEVDUAT/FAİZ/TEMETTÜ satırları; **aylık getiri ısı tablosu** (salon altında; robot × ay,
    + BIST 100 satırı, 'endeksi yendiği ay oranı'; JS günlük seriden hesaplar). Test (scratchpad `w/cdp.py`, CDP mobil öykünme):
    390 px ve 1280 px'te 9 senaryoda yatay taşma yok, JS hatası yok. Not: `chrome --window-size=390` masaüstü penceresi ~500 px'in
    altına inmez → taşma varmış gibi görünür; mobil testi CDP `Emulation.setDeviceMetricsOverride` ile yap.
  - **Telegram sade:** ilk 3 + son 3 (yarışmacı + Endeksçi/Rastgele; ≤6 ise hepsi), 'Bugün: 🚀 AL X · SAT Y …', '🚫 Kasa dolu,
    bugün N roket alınamadı' (yuva dolu + nakit kalmadı), BIST 100, '💰 Kıyas: Faiz · Altın · Dolar · TÜFE', Bekçi; şans notu sadece
    CUMA (ilk 6 ay).
  - **Boyutlar:** oda_replay.json ~694 KB (gzip ~235 KB; önce 409 KB — notlar, kaçan roketler, 5 yeni robot), oda_replay_sans.json
    ~464 KB (gzip ~181 KB). Doğrulama: canlı yol (`oda_oynat`/`gun_isle`) = tek robot `calistir` 5 yılda 14/14 robot birebir
    (scratchpad `w/testler.py esit`); yuva senaryosu testi `testler.py yuva` (eski 12 pozisyon, yeni 10). `oda_replay.py --makro x.pkl`
    indirilmiş altın/dolar/faiz/TÜFE ile çalışır (yoksa Yahoo + TCMB'den indirir).
- **2026-10-19: 💪 güç robotları + 🔐 kâr kilidi (dal `guc-robot`; scratchpad `gucrobot/RAPOR.md`, betikler orada):** 6 yeni
  yarışmacı (hepsi 10 yuva, Bekçi, riskli filtre, aynı emir/maliyet). 💪 Güçlü (`guclu`, tur `guc`): güç puanı ≥6 al, ≤3 ya da %20 iz sat.
  📐 Şabloncu (`sablon`): trend şablonunda al (kırılım beklemeden), şablon bozulunca sat. ☁️ Bulutçu (`bulut`): fiyat > bulut ve kijun,
  tenkan > kijun, fiyat > 26 gün önceki kapanış (chikou) al; bulut altında kapanışta sat (`cik: 'kijun'` seçeneği var, kullanılmıyor).
  🏔️ Zirveci (`zirve`): 55g zirveye ≤%3 + CMF > 0,05 al; önceki 20 günün en düşük kapanışı altı ya da %20 iz sat. 💧 Para akışı (`para`):
  CMF (20g) dün ≤0 bugün >0 ve fiyat > SMA50 al; CMF < −0,10 sat. Güç robotlarında sıra: güç puanı yüksek önce, eşitse son 20 günde az
  yükselen (`guc_giris`); veri <250 gün (yeni arz) alınmaz; 'kaçan aday' sayacı (`atla_n`) tutulmaz (her gün çok aday var).
  🔐 Kırılımcı + kâr kilidi (`kilitli_kirilimci`, tur `kirilim`, `kar_kilit: (0.08, 0.05)`): v3 girişi + %20 iz; tepe kapanış alışın
  ≥%8 üstüne çıktıysa stop = max(tepe×0,80, alış×1,05), kalıcı (alış = maliyet/(1+komisyon); scratchpad finalcikis kafa kafaya testi 'A4';
  ilk sürüm +%10 'A1' idi). Parametreler 2017-21'de
  seçildi (Bulutçu kijun→bulut çıkışı, Zirveci iz %15→%20, Para akışı −0,05→−0,10; Güçlü kullanıcının 6/3'ü — komşular 17-21'de hep zayıf).
  **Sonuç (5 yıl replay, tümü):** Güçlü +%2.740, Şabloncu +%1.651, Bulutçu +%4.238, Zirveci +%2.065, Para akışı +%2.151, Kâr kilidi +%1.635 (isabet %66, Kırılımcı %56)
  (Kırılımcı +%931, BIST 100 +%727); şans yüzdeliği tümünde 92-100. AMA 10 yıllık testte (2017-21) güç robotlarının çoğu küçük hisselerde
  çöktü (Güçlü 17-21 +%4, BIST 100'e göre −42 puan, düşüş −%67); ana listede ılımlı. Güçleri 2022-26 yüksek enflasyon yükselişinden.
  **Canlı yol:** `sinyal.guc_puani(d, ham=True)` → `analiz_et` `gh` (panoya gömülmez; tenkan/kijun/bulut üst-alt/c26/dip20/s50/cmf/cmf1)
  → `oda.ozet_hazirla` `g` (`guc_ozet`) + `kisa`. Replay: `oda_replay.guc_seri` (aynı formüller) + `guc_aday` (gun_verisi'ne aday).
  Panodaki canlı v3 kâr kilitli (bkz. '🔐 Kâr kilidi'); oda robotlarına `tarama` kilitsiz `tk_oda`'yı `tk` olarak verir, replay
  `ozellik` `kar_kilit=False` → güç robotları ve eski robotlar kilitten etkilenmez; 🔐 robot kilidi kendi içinde uygular.
  Test: canlı alanlar = replay alanları 556 hisse-günde puan/bileşenler 0 fark (fiyat düzeyleri 12'sinde sabit çarpanla farklı: sonradan
  gelen bölünme düzeltmesi, kararları etkilemez). **Bilinen eski fark:** Yahoo bazı hisselere tatil satırı (25 Aralık vb.) koyuyor,
  replay sadece BIST 100 günlerini alıyor → canlıda o hisselerin göstergeleri hafif farklı (tüm robotlar için, yeni değil).
  `oda_oynat` = tek robot `calistir` 20/20; eski 14 robot önce/sonra birebir (işlemler, kasa, şans, kaçanlar, olaylar, şans dosyası);
  eski oda.json'a 6 robot o gün 100.000 TL ile eklendi; canli_calistir 0,45 → 0,9 sn. Sayfa: salon derinliği 17,8 (viewBox −860 −185
  1660 1030), '💪 GÜÇ ROBOTLARI' sırası y=8,8, Yapay zekâ köşesi y=12,4, 🔐 'ÇIKIŞ DENEMESİ' [9,6, 12,4], Birikim y=15,5, Bekçi [14,6, 9,5];
  390/1280 px 7 senaryoda taşma/JS hatası yok. Yeni neden kodları gp/bu/kj/d20/cm/kk. oda_replay.json 693 → 1.009 KB (gzip 235 → ~335 KB;
  6 robot), replay ~4-7 dk (ikiz testleri), sans dosyası aynı.
- **2026-10-20: 6 yarışmacı daha → 26 robot (dal `guc-robot2`; analiz scratchpad `bulutcu/RAPOR.md` + `ucretli/RAPOR.md`, testler
  `gucrobot2/`).** Hepsi 10 yuva, 🛡️ Bekçi, riskli/kısa geçmişli hisse yok, sıra = güç puanı yüksek önce, eşitse son 20 günde az yükselen
  (`guc_giris`; hepsi `GUC_TUR`'da, 'kaçan aday' sayacı yok). AL koşulu 'durum' (sürdükçe aday), Weinstein hariç.
  📶 ADX yön (`adxci`, tur `adx`): güç bileşeni b[4] (ADX14 > 25 ve +DI > −DI) al; kapanışta −DI > +DI sat (iz yok).
  〽️ EMA 10/30 (`emaci`, `ema`): b[5] al, b[5] yanlış (EMA10 ≤ EMA30) sat. ⚖️ RSI 50 (`rsi50`, `rsi50`; id `rsi` = ↩️ dönüşçü): b[6]
  al, RSI ≤ 50 sat. (`GUC_BILESEN` = {adx: 4, ema: 5, rsi50: 6}.) ☁️🔐 Bulutçu + kâr kilidi (`bulutcu_kilit`, tur `bulut`,
  `kar_kilit: (0.08, 0.05)`, iz YOK): Bulutçu girişi; bulut altı kapanış VEYA tepe kapanış ≥ alış×1,08 olduktan sonra kapanış < alış×1,05.
  📐🔐 Şabloncu + kâr kilidi (`sablon_kilit`, tur `sablon`, `iz: 0.20` + `kar_kilit`, `kendi_cikis: False`): şablon girişi, çıkış sadece
  %20 iz + A4 (şablon bozulması çıkış değil). 🪜 Weinstein evre 2 + kâr kilidi (`weinstein`, tur `weinstein`, iz %20 + A4): kapanış >
  SMA200, SMA200 > 20 gün önceki, Mansfield RS = (hisse/XU100) ÷ SMA250(hisse/XU100) − 1 > 0 — üçü bugün İLK KEZ birlikte (dün değil)
  → al (`sinyal.weinstein_evre2`, scratchpad `ucretli/gosterge.weinstein(n=200)` ile 286 hissede 506.407 hisse-gün 0 fark; sadece
  XU100 günleri, Yahoo tatil satırları atılır).
  **Kod:** `oda.robot_karar` kâr kilidi artık iz stop'suz robotta da (`if kk:`; `iz_sev is None` ise stop = kilit seviyesi; satış notunda
  `iz` = o seviye) — iz'li robotlarda davranış aynı (20 eski robot birebir). `guc_ozet` alanları tek listede `oda.GUC_HAM` (+ `pdi`,
  `ndi`, `w2`, `w2d`); canlı: `guc_puani(ham=True)` pdi/ndi, `analiz_et` w2/w2d (try/except; 286 hissede +0,13 sn); replay:
  `guc_seri` g_pdi/g_ndi, `ozellik` g_w2/g_w2d, `guc_aday` bu robotlar varsa b4/b5/b6 ve Weinstein giriş günü (aday kümesi büyür ama
  eski robotların kararları ondan bağımsız — test edildi). Yeni neden kodları di/em/r50. Sayfa: salon derinliği 21,2 (viewBox
  −1015 −185 1815 1110); '💪 GÜÇ ROBOTLARI' y=8,8 (5), '💪 TEK BİLEŞEN' y=12,2 (📶 〽️ ⚖️), '🔐 ÇIKIŞ DENEMESİ · KÂR KİLİDİ' [8,6-16,7 ×
  11,4-17,4]: 🔐 Kırılımcı, ☁️🔐, 📐🔐 (y=12,2) + 🪜 [11,8, 15,6]; Yapay zekâ köşesi y=15,6 solda; 💰 Birikim y=19,0; `#kart=` artık alt
  çizgili id'leri de açar (eskiden `kilitli_kirilimci` açılmıyordu).
  **Testler (hepsi geçti):** `oda_oynat` = tek robot `calistir` 26/26; eski 20 robot önce/sonra birebir (işlemler, kasa, şans, kaçanlar,
  olaylar; `oda_replay_sans.json` aynı; önce çıktısı git'teki oda_replay.json ile `uretim` hariç aynı); canlı alanlar = replay 556
  hisse-günde puan/bileşen/w2 0 fark (fiyat düzeyleri bilinen 12 bölünme vakasında sabit çarpanla farklı, pdi/ndi 1'inde ~1e-5),
  Weinstein giriş günü ±1 240 hisse-günde 0 fark; git'teki oda.json (20 robot) + yapay 20.10 mumu → 6 yeni robot o gün 100.000 TL ile
  eklendi, eski 20 robotun durumu ve olayları kodun eski hâliyle birebir, Telegram metni aynı (sadece sıra numaraları); `node --check`;
  CDP 390/1280 px 10 senaryo + 6 kart: yatay taşma ve JS hatası yok, etiket–etiket/etiket–figür çakışması yok (etiketin arka sıradaki
  masanın ekran üstüne ~10 px binmesi eski düzende de var). **Boyut:** oda_replay.json 1.009 → 1.329 KB (gzip 336 → 432 KB; robot
  başına ~53 KB, en büyük ⚖️ RSI 50'nin 521 alımı); replay ~13 dk (950 sn). Küçültme (uygulanmadı, sayfa biçimi değişir): kilitli
  tabanda 'satılamadı' olaylarını sayıya çevirmek (~60 KB), güç robotlarının alım notunu atmak (~8 KB/robot), `d`'yi fark kodlamak.
  **5 yıl replay (2021-10 → 2026-10, tümü):** ☁️🔐 +%7.750 (yılda +%139, düşüş −%33, isabet %64), 📐🔐 +%4.246, 〽️ +%4.153 (düşüş
  −%42), 🪜 +%2.719 (isabet %68), ⚖️ +%2.684 (düşüş −%48, 521 alım), 📶 +%1.451; ☁️ +%4.238, 🔐 Kırılımcı +%1.635, 🚀 +%931, BIST 100
  +%727; şans yüzdeliği (tümü) 96-100. 10 yıllık sınavın ışığında oku (aşağıda).
  **Bulutçu analizinin özeti (scratchpad `bulutcu/RAPOR.md`, 10 yıl, Bekçisiz motor, ana 123 / küçük 163):**
  1. 'Onlarca kat' algısı: 5 yılda +%4.238'e karşı +%931 = yılda +%113'e karşı +%59 (BIST 100 +%53); bileşik büyüme farkı büyütüyor.
     Ana listede Bulutçu v3'ün gerisinde (5 yıl +%498 / yılda +%43 vs +%1.278 / +%69); farkın tamamı küçük hisselerden.
  2. Küçüklerdeki kâr Ichimoku'dan değil: hayatta kalan yanlılığı (bugünkü küçük listesi geçmişte zaten yükselmiş; rastgele hisse alıp
     bulut altında satan ikiz de 10 yılda ×113, Bulutçu şans yüzdeliği 62, ana listede 14) + birkaç dev işlem (TERA +%3.296, RTALB
     +%1.430, ODINE +%1.046; en iyi 10 işlem sıfırlanınca küçüklerde yılda +%73 → +%22). Bedeli: küçüklerde Ağu → 16 Eki 2026 −%70.
  3. Diğer güç bileşenleri (ADX, EMA, RSI 50) aynı desen: küçüklerde v3'ten çok (yılda +%54…+%87, düşüş −%50…−%73), ana listede v3
     yanında; 2017-21'de seçilen sıra 2022-26'da küçüklerde tutmuyor (sıra benzerliği 0,26). Sağlam tek istisna 📐 Şabloncu + A4
     (ana listede iki dönemde de dengeli puanda 1., yılda +%66, şans 98; küçüklerde v3+🔐 kadar).
  4. Kâr kilidi isabet aracı (her robotta +6…+20 puan), getiriye etkisi ± (26 durumun 12'sinde arttı); en çok Bulutçu'ya yarıyor: ana
     listede yılda +%36 → +%52, isabet %38 → %56, düşüş −%38 → −%30, şans 14 → 90, 9 yılın 8'inde daha iyi. Çok işlem yapan (RSI 50,
     Şabloncu kendi çıkışı) robotlarda gereksiz.
  5. **Hüküm: panodaki AL/SAT değişmez — v3 + 🔐 A4 kalır** (iki listede de en az düşüş, rastgele ikizin belirgin üstünde: şans 95/88).
     Bulutçu'ya geçmek ana listede kötüleştirir; 'v3 + bulut üstü şartı' iki listede de kötü. Yeni robotlar odada yarışmacı olarak izlenir;
     Nisan 2027'de canlı karneyle yeniden bakılacak (📐🔐 ana listede canlıda da v3+🔐'ü geçerse panoya aday olur, bugün değil).
  🪜 Weinstein (scratchpad `ucretli/RAPOR.md` 'Aday 2'): kanıt zayıf DENEME robotu — 10 yılda ana +%49 / küçük +%75 yılda, isabet %71/%66,
  dengeli puanda canlının gerisinde; panoyla farkını gerçek zamanda görmek için.
- **2026-10-20: 🔐📉 Daralan iz → 27 robot (dal `daralan-iz`; araştırma scratchpad `kademeli/RAPOR.md`, testler `daralan/`).**
  `daralan`, tur `kirilim` (giriş 🚀 Kırılımcı / 🔐 Kırılımcı ile aynı: kilitsiz v3 `tk`, 10 yuva, Bekçi, filtre), `iz: 0.20`,
  `kar_kilit: (0.08, 0.05)`, `daralan: (0.30, 0.75, 0.08)`. Çıkış 'K2': g = tepe kapanış / alış − 1; iz = min(%20, max(%8,
  0,30 / (1 + 0,75·g))); çizgi = max(tepe × (1 − iz), kilit) — kilit = tepe ≥ alış×1,08 olunca alış×1,05 (A4); kapanış < çizgi → SAT
  (kilitli tabanda bekler). Tepe ve g yalnız artar → çizgi hiç inmez. Tablo: +%50'ye kadar %20, +%75 %19, +%100 %17, +%150 %14,
  +%200 %12, +%300 %9, +%400 ve üstü %8 (+%30'a kadar çizgiyi kilit belirler). **Kod:** çizgi TEK yerde `oda.stop_seviyesi(robot,
  alış, tepe)` → (çizgi, 'kk'|'iz'|None) + `oda.iz_orani` (daralan yoksa `robot['iz']`); `robot_karar` bunu kullanır (eski robotlar
  birebir). Satış nedeni 'daralan iz (tepe X, iz %Y)' → replay neden kodu `dz` (kilit kırılırsa yine `kk`). Salon: '🔐 ÇIKIŞ
  DENEMESİ · KÂR KİLİDİ' köşesinde 🔐 Kırılımcı'nın önünde [9,1, 15,6] (kısa ad 'Daralan iz', renk #FCA5A5).
  **Aynı commit'te düzeltme:** 🧲 Dip avcısının '20 işlem günü doldu' satışları replay'de neden kodu '?' yazılıyordu (eşleşme 'gün doldu'
  arıyordu) → artık `sr`; işlemler/kasa değişmedi (test edildi).
  **Testler (hepsi geçti):** oda dışı, işlem işlem: `oda.stop_seviyesi` = `kademeli/motor3.py` K2 (10y 286 hisse, 2.361 işlem, 0 fark;
  aynı düzenekle 🔐 Kırılımcı = motor3 A4 2.280 / 🚀 = kilitsiz 1.783, 0 fark; iz tablosu aynı; `t_motor3.py`). `oda_oynat` = tek robot `calistir` 27/27; eski 26 robot önce/sonra birebir (işlemler, kasa, şans, kaçanlar,
  olaylar; `oda_replay_sans.json` aynı; 🧲'de tek fark 43 satışın kodu '?' → 'sr'; önce çıktısı git'tekiyle `uretim` hariç aynı); git'teki
  canlı oda.json (20 robot, 19.10) + yapay 20.10 mumu → 7 yeni robot (🔐📉 dahil) o gün 100.000 TL ile eklendi, eski 26 robotun durumu
  kodun eski hâliyle birebir, Telegram yalnız sıra numaraları kaydı; `node --check`; CDP 390/1280 px (canlı, #rep, tümü, #kart=daralan):
  yatay taşma ve JS hatası yok, etiket–etiket / etiket–figür çakışması yok. **Boyut:** oda_replay.json 1.329 → 1.388 KB (gzip 431 →
  451 KB), replay ~6-8 dk. **5 yıl replay (2021-10 → 2026-10, tümü):** 🔐📉 Daralan iz +%1.406 (yılda +%72, düşüş −%30, isabet %61,
  189 alım, son 1 yıl +%18, şans 88 / 1y 55) · 🔐 Kırılımcı +%1.635 (+%77, −%26, %66, son 1 yıl +%33, şans 97 / 86) · 🚀 Kırılımcı
  +%931 (+%59, −%32, %50, +%9, şans 79 / 45) · BIST 100 +%727. Odada da 🔐'ün gerisinde (araştırmadaki 'canlıdan anlamlı iyi değil' ile uyumlu).
  **Kademeli iz araştırmasının özeti (scratchpad `kademeli/RAPOR.md`; 1.383 ayar, 5 aile, kilitli/kilitsiz, 200 yarım liste):**
  1. **Kâr kilidi asıl işi yapıyor.** Kilit açıkken iz daraltmanın katkısı küçük (dengeli puanda +20…+85; kilidin v3'e katkısı +522).
     Kilit kapatılıp yerine daraltma konunca hepsi canlının çok gerisinde (−380…−455). ATR ailesi hiçbir ayarda canlıyı geçmedi.
  2. **Tek bir 'en iyi oran' yok.** 2017-21'de en iyi çıkan ayar her ailede 2022-26'da sıranın ortasına düşüyor (ve tersi); geniş
     düzlük var, belirgin zirve yok. 2017-21 'erken ve hafif sıkılaştır', 2022-26 'ilk kata kadar dokunma' diyor.
  3. **Kullanıcının '+%90 kârda %8-9 iz' fikri (K4) büyük trendleri kesiyor:** en büyük 20 kazanandan alınan kâr canlının %65'i,
     sepet %83/%91, ana 10 yuva %83; GLYHO zinciri +%219 → +%37, ASELS +%419 → +%211 (erken satıp daha yukarıdan yeniden alım).
  4. **K2 zararsız ama anlamlı değil:** toplam kârı koruyan tek aday (sepet %100/%99, 10 yuva %119/%129), ama fark neredeyse tamamen
     2022 sonrası (2017-21 ~0), son 12 ayda canlıdan biraz kötü, KTLEV +%1.543 → +%590. **Hüküm: canlı (v3 + %20 iz + 🔐) değişmez;
     K2 odada yan robot olarak karne tutar** (Nisan 2027'de 🔐 Kırılımcı ile canlı karneye bakılacak).
- **2026-10-20: ⏩ Erken kırılımcı → 28 robot (dal `erken-giris`; araştırma scratchpad `erkengiris/RAPOR.md` 'Q', testler
  `erkenrobot/`).** `erken_kirilim`, tur `erkenkir`, 10 yuva, Bekçi, filtre, `iz: 0.20` + `kar_kilit: (0.08, 0.05)` (çıkış 🔐 Kırılımcı
  ile aynı). Giriş: v3 kırılımının aynısı ama şablonda 150 günlük şartlar (fiyat > SMA150, SMA150 > SMA200, SMA50 > SMA150) yerine
  SMA50 > SMA200 (`sinyal.trend_sablonu(d, erken=True)`, `trend_kirilimi(..., erken=True)`); giriş zinciri kilitsiz (oda robotları
  gibi) → `sinyal.erken_kirilim(d, xu_ust)` = {bugun, seviye} → `analiz_et` `tq` (panoya gömülmez) → `oda.ozet_hazirla` `tq`; replay
  `ozellik` `tq_bugun` (+ `aday`'a eklenir, `ozet` `tq`). Canlı pano v3 DEĞİŞMEDİ. Alım notu = kırılan 20g zirvesi; 'kaçan aday' `atla_n`.
  Salon: 🔐 köşesi [14,5, 15,6] (kısa ad 'Erken kırılım', renk #67E8F9). BRSAN'da AL 24.08 yerine 14.08.
  **Testler (hepsi geçti):** canlı `trend_kirilimi(erken=True)` + `gercekci_cikis` = erkengiris motoru işlem işlem, 10y 286 hisse: Q+A4
  2.711, kilitsiz Q 2.082, kontrol v3+A4 2.280 işlem — 0 fark (`t_q.py`); canlı `tq` (analiz_et 4 yıl → ozet_hazirla) = replay
  1.051 hisse-günde (584 ⏩ sinyal günü dahil) `bugun` 0 fark, `tq` = `trend_kirilimi(erken=True)['bugun']`; `seviye` 28'inde sabit
  çarpanla farklı (bilinen sonradan bölünme düzeltmesi, sadece alım notu) (`t_ozellik.py`); `oda_oynat` = tek robot `calistir` 28/28;
  eski 27 robot önce/sonra AYNI veriyle (gucrobot/veri_oda.pkl) birebir (işlemler, kasa, şans, kaçanlar, olaylar, şans dosyası);
  git'teki canlı oda.json (19.10) + yapay 20.10 → eski 27 robot durumu birebir, ⏩ o gün 100.000 TL ile eklendi, Telegram yalnız sıra
  numaraları; analiz_et 257 hisse 7,9 → 8,3 sn; `node --check`; CDP 390/1280 (canlı, #rep, tümü, #kart=erken_kirilim): sayfa taşması ve
  JS hatası yok (390'da kart içindeki aylık tablo kendi kaydırmalı kutusunda — eskiden de öyle), etiket çakışması yok.
  **oda_replay.json yeniden üretildi (gerçek veri, MANIPULE'siz yeni evren, 2021-10 → 2026-10):** ⏩ +%738 (son 1 yıl +%4, düşüş −%30,
  isabet %63, 187 alım, şans 94) · 🔐 Kırılımcı +%1.694 · 🚀 Kırılımcı +%1.103 · BIST 100 +%696. Fon krizi hisseleri çıkınca güç robotları
  belirgin düştü (☁️🔐 +%7.750 → +%1.920, 〽️ +%4.153 → +%1.934, ☁️ +%4.238 → +%1.918, 💪 +%2.740 → +%1.384); 📐 Şabloncu +%1.651 →
  +%2.883, 🔐 Kırılımcı ve 🔐📉 neredeyse aynı. Uzun oyun kaotik (evren değişince her robotun yolu değişir) → farkın tamamı fon krizi
  hisselerine yazılamaz; tablo scratchpad `manipule/tablo_robot.txt`.
- **Workflow değişti** (`tarama.yml`: `git add ... oda.json oda.html`). GITHUB_TOKEN workflow dosyasını güncelleyemediği için
  **fork'taki arkadaşlar bu satırı elle güncellemeli**; güncellemezlerse oda her taramada sıfırdan başlar ve kaydedilmez (ilk gün
  sessiz kuralı sayesinde Telegram'a mesaj gitmez), panodaki düğme `oda.html` bulunamaz.

## ⏱️ Kısa vade (1-2 hafta) robotları — TEST EDİLDİ, EKLENMEDİ (2026-10-20, arşiv Documents/Bist-arastirma/2026-10/kisavade/RAPOR.md)
52 kural / 6 aile (RSI2<5-10 + SMA200, şablonda 3-4 gün düşüş / %5-8 geri çekilme, 20g kırılım + 5/10 gün ya da %5 stop/%10 hedef,
Bollinger alt bant dönüşü, IBS, haftalık momentum/tersine dönüş), MANIPULE hariç, %0,2/yön + kayma. Hiçbiri canlı v3+🔐'e (10 yuva ana
+%3.899) ya da BIST 100 al-tut'a (+%1.400) yaklaşmadı; çoğu eksi (RSI2 −%88, Bollinger −%47). Maliyet öncesi işlem başı +%0…+%0,8,
gidiş-dönüş maliyeti ~%0,6. v3 AL'ini 10 gün tutmak işlem başı +%21 → +%2. 2017-21'de seçilen ayarlar 2022-26'da canlının çok gerisinde.
Gün içi al-sat da önceki testlerde (📅 Vadeler bölümü) maliyet sonrası eksi. Kullanıcı 'kısa vade sistemi' sorarsa bu sonucu anlat.

## 🔬 29.10.2026 araştırmaları — HİÇBİRİ v3+🔐'Ü GEÇMEDİ (arşiv Documents/Bist-arastirma/2026-10-23/{borsaci,digerleri,brutkar}/RAPOR.md; tekrar araştırma)
- **Borsacının göstergeleri (159 kural):** Fibonacci EMA dizilimi 8…233, doğrusal regresyon kanalı 144/233/377, Coral Trend, Impulse Tracker (aylık MACD + Trend Meter), Lorentzian; tek başına / v3 filtresi / A4'lü erken çıkış. Dizilim ve kanal v3 şablonunda zaten var (girişlerin %93-99'unda). Zararda maliyet düşürme: stoplu ekleme kâr getirmiyor, düşüşü 2-4 puan büyütüyor; stopsuz "düşünce eklerim" canlının %20-50'si kadar kazandırıyor → v3 ekleme yapmıyor, değişiklik yok.
- **Akademik/diğer projeler (6 aile, 43 ayar):** frog-in-the-pan, MAX/piyango, artık momentum, gece/gün içi getiri, oynaklığa göre pozisyon, piyasa rejimi (XU100 12/6 ay, oynaklık). 2017-21'de seçilen ayarlar 2022-26'da tutmadı. Yan bulgu: aynı gün "son 20 günde az yükselen önce" sıralaması şans düzeyinde (değiştirilmedi, "kanıtlı en iyi" diye anlatma).
- **Brüt kârlılık (GP/A, Novy-Marx / Özkan 2021):** filtre, sıralama ve "kalite + momentum" sepeti; hiçbiri geçmedi. Sepetlerin XU100'ü geçmesi hayatta kalan yanlılığı + küçük hisse etkisi (eşit ağırlık da geçiyor).
- **Özellik önerileri:** 🧮 kaç lot hesaplayıcı, 🌡️ piyasa genişliği kartı, 📉 "sistemin normal kötü günleri" (Monte Carlo), 🔗 portföy korelasyon uyarısı, 💵 portföy vs enflasyon/altın/dolar/mevduat, 🤖 Telegram komutları → **YAPILDI** (aşağıdaki bölüm).

## 🧮 🌡️ 📉 🔗 💵 🤖 Pano araçları (2026-10-29, dal `pano-arac`; hepsi BİLGİ — AL/SAT, backtest kuralları, Telegram AL, İşlem Odası DEĞİŞMEZ)
Gerekçe/kaynaklar scratchpad `digerleri/RAPOR.md` (özellik listesi), testler `panoarac/` (RAPOR.md). **Workflow değişmedi** (yeni dosya yok; fork'lar *.py ile alır).
- **🧮 Kaç lot? (`lotHtml`/`lotHesap`/`lotStop`, JS, hisse penceresinde 🚀 kutusunun altı):** sermaye + işlem başına risk (%0,5/1/1,5/2, varsayılan
  %1) + giriş fiyatı (varsayılan son fiyat). Sermaye/risk `lot_ayar_v1` localStorage'da (eşitlenmez, hiçbir yere gitmez). Stop kaynağı sırası: portföydeyse
  `pozPlan` stop'u (uzun vadede değil), açık 🚀 pozisyonda `tk.stop` (🔐 dahil), yoksa giriş × 0,80 (v3 başlangıç iz stop'u). Risk yöntemi: lot =
  ⌊sermaye·risk / (giriş − stop + giriş·%0,4)⌋, sermayeyle sınırlı; tutar >%25 ise 'çeşitlilik azalır' notu (yakın stop → büyük lot, ör. GMTAS %3 stop
  %59). 10 eşit yuva: ⌊sermaye/10 / (giriş·1,002)⌋ + stop olursa kayıp. Stop ≥ giriş → hesap yok. Eski 'Öneri lot' metriği (100.000 TL / %1) aynen.
- **🌡️ Piyasa genişliği (`tarama.piyasa_genisligi` → `pano_uret(genislik=)` → JS `GEN`/`genHtml`, 'Bugün ne var?' PIYASA satırının altında):** taranan
  evren (KODLAR = MANIPULE hariç) için her gün SMA50 / SMA200 üstündeki hisse oranı (%), 52 haftanın (250 işlem günü, bugün dahil) en yüksek / en düşük
  kapanışındaki hisse sayısı, son 60 işlem günü (`GENISLIK_GUN`) + küçük SVG çizgi (koyu SMA50, açık SMA200). **Geçmiş dosyada SAKLANMIYOR:** her taramada
  RS ile aynı `_kapanis` (4 yıllık, bölünme düzeltmeli) verisinden yeniden hesaplanır (~0,3 sn; ilk gün dolu, fork'ta ek dosya/workflow gerekmez).
  Her hisse kendi işlem günleriyle hesaplanır, sonra XU100 takvimine yerleşir; barı/yeterli geçmişi olmayan hisse o günün paydasına girmez; son gün seans içi
  fiyat. Doğrulama: son günün SMA50 oranı = DATA.spark (c > s50) sayımı (7/287 = %2,4). Metinde 'geçmiş testte AL'e filtre olarak katkı vermedi' (strateji2).
  Telegram /piyasa'da `genislik_metni`. ~2 KB.
- **📉 Sistemin normal kötü günleri (`pano.KOTU_GUN` sabit + `kotu_gun_kiyas` + `kotu_gun_html` → `__KOTUGUN__`, dürüstlük notunun üstünde; `KGK` JS):**
  sayılar `backtest.kotu_gunler` ile (10y pkl, 286 hisse MANIPULE hariç, 2.050 v3+🔐 işlem; scratchpad `panoarac/t1_kotugun.py`). (1) `yuva_portfoy`:
  10 eşit yuva (yuva payı = dünkü değer/10, en çok nakit, yarısından azsa alım yok, aynı gün az yükselen önce, günlük kapanışla değerleme, nakit faizsiz) →
  289 işlem, 2017-10 → 2026-10 ×45,6, en büyük düşüş −%33,3. (2) Günlük getiriler durağan blok bootstrap (ort. 20 gün, 3.000 yol, tohum 20261029): 1/3/6/12
  ayda tipik en büyük düşüş −4,7/−9,4/−13,2/−18,1, 10'da 1 kötü −10,4/−18,1/−22,7/−29,1 (gerçek kayan pencereler −10,3/−18,7/−23,4/−31,5 — tutarlı);
  10'da 1 kötü getiri −6,4/−7,5/−6,5/−0,9. (3) Art arda zarar ve karne kıyası KARIŞTIRMA DEĞİL gerçek kayan pencerelerle (kayıplar kümeleniyor; kısa blok
  bootstrap seriyi küçük gösteriyordu). Karne kıyası: `gecmis.json` 'kural: v3' kapananlar (çıkış sırası), n ≥ 5 (`KG_MIN`): ortalama sonuç ardışık n işlemlik
  geçmiş dilimlerin %5-%95 aralığında mı, en uzun zarar serisi %90 sınırını (yukarı yuvarlanmış ara değer) aşıyor mu → 'icinde' / 'alt' / 'ust'; 'alt' ise
  'Bugün ne var?'da da satır. Karne sonucu komisyonsuz (sinyal günü kapanışı), backtest net (~0,4 puan fark). 29.10.2026'da karnede kapanan v3 kaydı yok
  (12 kaydın hepsi eski kural) → 'henüz yok'. backtest.py çalışınca backtest.html'e aynı tablo o verinin sayılarıyla eklenir (panodaki sabitler değişmez:
  kural değişirse t1_kotugun.py ile yeniden ölç ve `KOTU_GUN`'u güncelle). Birim testleri `t4_kotugun_birim.py` 17/17.
- **🔗 Portföy korelasyonu (`pfKorelasyon`/`korHtml`, JS, portföy tablosunun altında sektör dağılımından sonra):** her çift için iki hissenin
  `spark` (130 gün) ortak günlerinden son 120 günlük getiri korelasyonu (≥40 ortak gün); ≥0,70 çiftler uyarı (aynı endüstriyse 'aynı sektör'), sektör
  yoğunlaşması (>%40) varsa birlikte not; değer ağırlıklı 'etkin bağımsız hisse sayısı' = 1 / Σ wᵢwⱼρᵢⱼ (tüm çiftler varsa). Ek veri GEREKMEDİ (grafik verisi).
  Python numpy ile 10 çift 2e-16 fark (`t2_dogrula.py`). Sunucuya hiçbir şey gitmez.
- **💵 Paran ne kazandı? (`pano.birikim_serisi` → `KS`; JS `pfBirikim`/`birikimHtml`, endeks kıyasının altında):** alış tarihi (`tarih`) olan pozisyonlar
  için aynı paranın 🥇 gram altın / 💵 USD / 🏦 mevduat / 🧾 TÜFE ile bugünkü değeri + reel getiri ('alım gücün korundu/azaldı'). Seriler İşlem Odası'nın
  💰 birikim robotlarının günlük kasa değerinden (altinci/dolarci/faizci: oran = varlık getirisi; alım günü atlanır, makas sadeleşir): `oda_replay.json`
  (~5 yıl, 2021-10-20'den) + `oda.json` canlı `seri` (replay'in son gününün oranıyla dikiş). TÜFE `oda.json` makro (yoksa replay), alış ayı tam sayılır
  (oda `tufeKum` ile aynı), son açıklanan aya kadar. Alış tarihi yoksa / 2021-10 öncesiyse nazik not; dosya yoksa satır yok. ~43 KB (index.html'nin %1,3'ü).
  Doğrulama: dikişte KS altın oranı ↔ makro gram oranı 0,9802/0,9815, dolar 1,0057/1,0063; JS sonuçları elle hesapla 1e-6 içinde. Mevduat = politika faizi
  (gerçek banka faizi farklı olabilir), temettü yok. Fork'ta oda_replay.json fork anındaki hâliyle kalır → seri fork'un oda.json'uyla uzar (yoksa eski tarihte biter; satırda 'veri <tarih>').
- **🤖 Telegram komutları (`tarama.tg_komutlar`, main'in sonunda, durum.json yazılmadan önce):** her taramada `getUpdates` (offset = durum.json
  `tg_ofset`, düz sayı — Telegram güncelleme sayacı, portföy bilgisi içermez). SADECE `TELEGRAM_CHAT_ID` sohbetinden gelen mesajlar cevaplanır; başka
  sohbetler, 6 saatten eski mesajlar (`TG_KOMUT_ESKI_SN`) ve komut olmayan metin yok sayılır ama ofset ilerler. Komutlar: /yardim (/start, /help),
  /hisse KOD (`hisse_metni`: fiyat, 🚀 durumu + iz stop/🔐, güç/RS/RSI, uyarı rozetleri, portföydeyse `plan_metni`; kod harf/rakama süzülür, escape'li),
  /piyasa (`piyasa_metni`: piyasa durumu + genişlik + 🚀 sayıları), /portfoy (`portfoy_ozeti`). Taramada en çok 5 cevap (`TG_KOMUT_SINIR`; kalanlar
  sonraki taramada, tek not); gönderilemeyen cevap atlanır (bozuk cevap her taramada takılmasın). /yardim 'cevap sonraki taramada gelir' der.
  TELEGRAM_TOKEN/CHAT yoksa sessizce atlanır (ağ çağrısı yok). **Log'a sadece SAYI** ('Telegram komutları: 4 cevaplandı, 1 başka sohbetten yok sayıldı');
  komut metni, kod, cevap ASLA yazılmaz; HTTP hatasında gövde yazılmaz (409 = bota webhook bağlı). Bilinen: aynı bot başka bir getUpdates okuyucusunda da
  kullanılırsa mesajları ikisi paylaşır. Birim testleri `t3_telegram.py` 20/20 (sahte getUpdates; başka chat id yok sayıldı); gerçek tarama kopyası sahte
  portföy + sahte komutlarla (`kos_tg.py`, `t5_gizlilik.py`): durum.json'da tek yeni anahtar `tg_ofset` (int), log'da portföy kodu/maliyet/komut/token yok.
- **Ölçümler (29.10.2026 akşam, Telegram'sız kopya):** tarama main 125,5 / 138,7 sn ↔ yeni 122,0 / 124,5 / 121,5 sn (fark yok, ağ gürültüsü; genişlik ~0,3 sn);
  index.html 3.282 → 3.344 KB (+62 KB, %1,9: KS 43, GEN 2, kart + JS); `node --check` tamam; CDP 390/1280 px: JS hatası yok, sayfa taşması yok (390'da
  modal başlığı `.mh` 3-28 px iç taşma main'de de aynı), sahte portföyle korelasyon (AKBNK–GARAN 0,92, THYAO–PGSUS 0,83, ~1,6 bağımsız hisse), enflasyon
  kıyası, lot hesabı ve ayarın hatırlanması görünüyor.


## 📒 İşlem Defterim (2026-10-31, dal `islem-defteri`; kullanıcının KENDİ gerçek alım-satımları — AL/SAT, Telegram, backtest, İşlem Odası DEĞİŞMEZ)
Tamamı istemci JS (`pano.py` şablonunda `df*` fonksiyonları), portföyün altında katlanabilir `<details id="dfbox">` (açık/kapalı `defter_acik_v1`). Testler scratchpad
`759f2c70…/scratchpad/defter/` (`test_defter.py` Playwright + sistem Chrome, 72/72; `regen.py` taramasız yeniden üretim: eski şablonun yer tutucu değerlerini mevcut index.html'den çıkarıp yeni şablona koyar).
- **Akış:** portföy satırında **Sattım** → `dfFormAc('sat',i)` (modal `#dfust`): satış tarihi (bugün), fiyat (son fiyat), adet (tamamı; kısmi satışta portföy adedi ve `xu_birim` orantılı azalır,
  tamamı satılırsa satır silinir), komisyon (toplam TL, isteğe bağlı, boş = 0 → kâr biraz iyimser), plan/neden, not, duygu (`DF_DUYGU`: sakin, emin, fomo, korku, intikam, asiri,
  yorgun), plana uyum e/h/k, kalite A/B/C. ✕ artık 'Sil (kayıt tutmaz)'. '+ Geçmiş işlem' ile elle kayıt; ✎ düzenle, 🗑 sayfa içi onayla sil, 'Defteri temizle' onaylı.
  Portföy formunda isteğe bağlı **'Neden aldım?'** (`#pfneden`) → `defter.p[kod]` (PORTFOY'a YAZILMAZ), satışta plan alanına gelir, hisse portföyden çıkınca silinir.
- **Otomatik alanlar (kayıt anında hesaplanıp SAKLANIR; DATA zamanla değiştiği için sonradan yeniden hesaplanmaz — düzenlemede yalnız hisse/tarih/fiyat değişirse):**
  `dfSinyal`: `DATA.tkg` (son 6 🚀 v3 işlemi, çıkışı son 2 yılda/açık) ile alışta `sa` = al (açık pozisyon, sinyalden ≤5 işlem günü — XU takvimi) / tr (geç giriş) / yok / ?
  (alış tarihi yok, 2 yıldan eski ya da 6 işlem sınırının öncesi, hisse taranmıyor); satışta `ss` = erken (sistem hâlâ AL) / ayni (çıkış günü) / cikti (sistem tutuş sırasında çıkmıştı; `cg`,
  `cb` bitleri) / stopalti / yok / ?. Satış son veri gününe ≤3 gün yakınsa bugünkü stop: portföyden satışta `pozPlan` (uzun vadede karar çizgisi; portföy iz'i kırıldıysa
  stopalti), değilse açık `tk.stop`; gösterge SAT başlangıcı `gs`. `x` = aynı günlerde BIST 100 (`xuDeger`). Ek veri gömülmedi (tkg/XU zaten vardı).
- **Ekran:** 5 kart (net, isabet — BE ±%0,5 hariç, sayı, ortalama TL/%, en iyi), süzgeçler (arama hisse+not+duygu, sonuç, sinyal: AL'de / sinyalsiz-geç / erken çıkış; kartlar,
  eğri, takvim, analiz süzgece uyar), kümülatif kâr eğrisi (kendi SVG), aylık takvim (Pzt, Türkçe ay, bugün çerçeveli), tablo + ayrıntı satırı, analiz (duygu, plan, kalite,
  alışta/satışta sistem, tutma süresi ≤5/6-30/30+, BIST 100'ü yenme), 'Ne görüyorum?' cümleleri (grup başına ≥3 işlem `DF_MIN`, yoksa 'Daha fazla veri gerekli') + şans uyarısı (<20 işlem).
  Pano açık tema tek (koyu tema yok); 390 px'te sayfa taşmıyor (tablo kendi kaydırmalı kutusunda).
- **Saklama/eşitleme:** localStorage `defter_v1` = {v, u (son değişiklik ms), k [kayıt], p {kod: neden}}; kısa anahtarlar pano.py'de `DF_KEY` üstündeki yorumda (i, h, a, s, n, m, f, k, pl, no, d, u, q, t,
  sa, ss, x, sg, cg, cb, st, gs). id = `crypto.randomUUID` ilk 12 hex (yoksa zaman+rastgele). GitHub `DEFTER` Actions variable'ı, portföyle aynı anahtar (Variables R/W):
  bulutun `u`'su ≥ yereldeyse bulut esas (`dfBirlestir`), bu cihazdaki daha yeniyse buluta yazılır. İki cihazda aynı anda çevrimdışı değişiklik → yenisi kazanır (birleştirme yok).
  **48 KB sınırı:** `DF_SINIR` 46.000 bayt; aşılırsa en eski kayıtların notları (`kn`), sonra 'neden aldım'lar (`pk`), en son kayıtların kendisi (`ky`) yalnız bu cihazda kalır,
  birleştirmede korunur, `#dfbulut`'ta not. Repo variable toplamı 256 KB.
- **CSV:** UTF-8 BOM, `;`, ondalık VİRGÜL (Excel TR), duygu/plan/sistem Türkçe etiket; =+-@ ile başlayan metin `'` önekli. İçe aktarma `;`/`,`/sekme, virgül ya da nokta ondalık,
  GG.AA.YYYY de okur, mevcut kayıt silinmez, aynı id atlanır, eksik oto alanlar hesaplanır. Test: indir → temizle → içe aktar birebir aynı.
- **GİZLİLİK:** `DEFTER` `tarama.yml` env'ine EKLENMEZ (step env'indeki variable değerleri Actions logunun adım başlığında açık görünür — PORTFOY/ALARMLAR için bu zaten
  böyle). tarama.py defteri okumaz; durum.json/index.html'e defter içeriği girmez. Bu yüzden Telegram /defter komutu yapılmadı (yapılacaksa variable'ı env'e koymadan, API ile ve log'a sayı dışında bir şey yazmadan).
- **Boyut:** index.html +~53 KB (3.436 → 3.489 KB, %1,5; gzip +~17 KB) — sadece JS/CSS.

## 👔 Patron (içeriden) alımı — TEST EDİLDİ, EKLENMEDİ (2026-10-30, arşiv Documents/Bist-arastirma/2026-10-23/patron/RAPOR.md; tekrar araştırma)
- KAP Pay Alım Satım Bildirimleri 2020-01…2026-10 (4.182 bildirim, ayrıştırma hatası ~%7,5, yön hatası 0). Alım sinyalleri A1–A7 (yönetici, büyük ortak, holding, küme, düşüş sonrası, trend içi): 1 hafta/1-3-6 ayda aynı hissenin rastgele günlerinden farksız; 56 testte BH düzeltmesi sonrası hiçbiri anlamlı değil, yıldan yıla işaret değiştiriyor.
- 👔 robot (net alım): +%2.072 vs 🔐 Kırılımcı +%3.019, rastgele ikizlerin %69'unu geçiyor (ana %16, küçük %9) → robot yok. Tek zayıf aday "son 60 günde patron satışı" (v3 isabeti %61 vs %70; düzeltme sonrası p≈0,08) → eklenmedi. Şirket geri alımı (G2) anlamlı değil.

## 🧪 AKIN 4 göstergesi — TEST EDİLDİ, PANOYA EKLENMEDİ; İşlem Odası'nda 2 DENEME robotu (2026-10-31, arşiv Documents/Bist-arastirma/2026-10-23/akin/RAPOR.md; tekrar araştırma)
- Kullanıcının bulduğu TradingView göstergesi 'AKIN 4 · Sade' = BigBeluga Volume Delta + ChartPrime Ghost + DAFE RPD (Reversal Point Dynamics) + reees
  Harmonics (XABCD). Varsayılan ayarlarla günlük grafikte 58 kural (tek başına / v3 filtresi / v3 erken çıkışı / adamın ▲▼ kullanımı / harmonik kendi
  giriş-stop-hedefi / birleşik), MANIPULE hariç 257 hisse, 10 yıl, borsacı motoru (10 yuva, 200 yarım liste, dengeli puan, 🎲 100 deneme, BH): **hiçbiri
  geçmedi** (55 GEÇMEDİ, 3 ZAYIF = canlıyla aynı). Adamın RPD ▲ al / ▼ sat kullanımı 10 yuva kârı canlının %16 / %12'si; harmonik kendi kuralı %3-5, isabet %29-47.
- RPD 'olasılık %' ölçülmemiş puan: %99 yazan dipler de %65 yazanlar kadar tuttu (20 gün sonra yukarıda %49-51, rastgele gün %52,7); sinyallerin %58'inde %99.
  MTF bölümü günlük grafikte geçmiş mumlarda hiç tetiklenmiyor (gaps_on); 'Fibonacci kanalı' 8-55 günlük en yüksek/düşük.
- Grafik yanılsaması: Ghost 'B' ~22 gün, Delta halkası 5 gün, harmonik 'oluşuyor' ~5 gün geriye çiziliyor; Ghost yükseliş B'si çizildiği günden alınsa 20g
  +%9,9, bilindiği günden +%4,0 (rastgele +%3,4).
- **Odadaki deneme robotları** (`tur: 'akin'`, `sinyal: 'rpd'|'dk'`; iz %20 + 🔐 A4; salon köşesi '🧪 AKIN DENEME'): 🔄 AKIN dip (RPD) `akin_rpd` — RPD ▲ dip
  (▲ + '?' + ◈) → iz + kilit; 🟢 AKIN delta kırılımı `akin_delta` — görünür (≥%20) delta direnci kapanışla aşılınca → iz + kilit. Canlı: `sinyal.akin_rpd` /
  `akin_delta_kirilim` / `akin_sinyal` → `analiz_et` `ak` (SADECE `bar_kesin` taramada; ~22 ms/hisse; panoya gömülmez) → `oda.ozet_hazirla` `ak`; replay
  `ozellik` `ak_rpd`/`ak_dk` (+ aday). Saf numpy sürüm = araştırma (numba) 257 hissede 10 yılda RPD 6.803/6.803, delta 12.121/12.121; 4 yıllık pencere = 10
  yıl son 250 günde RPD 0 fark, delta 1/1.642.

## ☁️ Cihazlar arası güvenli eşitleme · 📱 kare kodla bağlama (2026-11-07, dal `portfoy-esitleme`; AL/SAT, Telegram, backtest, İşlem Odası DEĞİŞMEZ)
- **Üç yönlü kıyas (`esitle(l)`, JS):** PORTFOY, ALARMLAR, FAVORILER için her cihaz `gh_taban_v1_<AD>` (GitHub'la son eşit kopya, `esKanon` ile sıralı anahtar) tutar. Her okuma VE yazma önce GET yapar: bulut = yerel → eşit; taban = yerel → bulut alınır; taban = bulut → yerel yazılır; ikisi de değiştiyse portföyde `#pffark` paneli sorar (`pfFarkSor`/`pfSec`, sen seçene kadar iki taraf da değişmez), alarm/favoride birleşim (`esBirlesim`). Taban yokken (ilk bağlanma): yerel boşsa bulut, bulut boşsa yerel, ikisi doluysa ve farklıysa sorar. Eski kod bulut doluysa yereli sessizce eziyor, yazarken GET yapmıyordu (bayat cihaz körlemesine eziyordu), boş listeyi yok sayıyordu. Hata/çevrimdışı değişiklik tabanı değiştirmez, sonraki eşitlemede kendiliğinden yazılır. DEFTER kendi `u` tarihli düzeniyle kaldı.
- **Sayfaya dönünce** (`visibilitychange`): en çok 30 sn'de bir dört liste de okunur; form/pencere açıkken okunmaz (satır sırası kayabilir).
- **📱 Kare kod (`ghQrGoster`, `ghBaglantiBak`, `qrUret`/`qrSvg`):** üçüncü taraf script YOK (sayfada anahtar var), bayt kipi, M düzeltme, sürüm 1-15. Adres `#baglan=<anahtar>`: # sonrası sunucuya gitmez, açılınca `replaceState` ile silinir, karakter süzgecinden geçer, 'Bu cihazı bağla' denmeden kaydedilmez, QR 2 dk sonra kapanır. Yalnız durum 'ok' iken gösterilir.
- **Metin:** 'Telegram'a bağla' → 'Telefona ve Telegram'a bağla'. Anahtar süresi dolunca 401 + 'listen bu cihazda duruyor'.
- **Testler** (scratchpad `esitleme/`): `qr_test.js` jsQR ile 262 rastgele uzunluk + gerçek biçimli adres, ekran görüntüsünden de okuma; `test_esitle.py` iki cihaz + sahte GitHub (401, fark, bayat cihaz, çevrimdışı, tümünü silme, hızlı iki değişiklik, alarm/favori birleşimi, kaçış, 390 px). test_defter.py eski ve yeni sayfada aynı sonuç (65/72; kalan 7'si testin Ekim tarihine/eski fiyatlara bağlı). Yeni dosya/workflow yok; index.html +~11 KB. Fork'lar ilk açılışta en çok bir kez fark sorusu görebilir.

## 🐷 Kumbara köprüsü (2026-11-07, dal `kumbara-kopru`; AL/SAT, Telegram, backtest, İşlem Odası DEĞİŞMEZ)
- **Akış:** `tarama.py` sonunda `kopru.gonder` → Apps Script web uygulaması (`KUMBARA_KOPRU_URL` secret'ı; yoksa, fork'lar dahil, hiçbir şey yapılmaz) → kullanıcının özel Drive dosyası → Kumbara (`mcp`, Google Drive `download_file_content`) açılışta okur. Artifact sayfaları internetten veri çekemediği için Drive arada.
- **Gizlilik:** portföy ve fiyatlar yalnız bu özel dosyaya gider; log'a sabit durum metni yazılır (kod, fiyat, adres, hata gövdesi YOK). Betik ve dosya kimliği depoda YOK (`Documents/Butce/kopru_apps_script.js`).
- **Güvenlik:** okunamayan PORTFOY son kaydı silmez (yalnız `[]` boş liste olarak gider). Kur: `USDTRY=X`, `EURTRY=X`, `GC=F` (~+8 sn/tarama, yalnız secret varsa); gram tahmini (ons × dolar ÷ 31,1035).
- **Workflow değişti** (`tarama.yml` env'ine bir satır). Fork'ların güncellemesi gerekmez: satır yoksa köprü atlanır.
- **Satışlar (2026-11-07, dal `kumbara-satis`):** `kopru.satislar_al` DEFTER'i API ile okur (`KUMBARA_DEFTER_ANAHTAR` secret'ı, yalnız Variables okuma; DEFTER'in kendisi env'e KONMAZ, 📒 bölümündeki gizlilik kuralı geçerli). Pakete yalnız i, h, a, s, n, m, f, k gider (not, plan, duygu gitmez), en çok 300 kayıt (`SATIS_SINIR`, Apps Script 50.000 karakter sınırı). Anahtar yoksa ya da okunamazsa `satislar` alanı hiç gönderilmez, Kumbara son bildiği listeyi korur; 404 = boş liste.
- **Portföy log gizliliği (2026-11-07):** anahtar varsa `tarama.yml` PORTFOY ve ALARMLAR env'ini boş geçirir, `kopru.degiskenleri_yukle` main'in başında API'den okuyup yalnız işlemin ortamına koyar; kalan kod aynı. Anahtarsız kopyalar eski yolla çalışır (logda görünür). Anahtar reddedilirse portföy o taramada boş sayılır: log'a sabit metin + günde bir Telegram uyarısı (`durum.json` → `anahtar_uyari`, yalnız tarih), Kumbara son kaydı korur. Eski logların içeriği kendiliğinden silinmez (Actions saklama süresi).

## Ok/renk kuralı (14.11.2026)
İyi/kötü anlamı taşıyan işaretler tek kurala bağlı: **iyi = yeşil ▲, kötü = kırmızı ▼, sadece başlık = 📊**. Telegram'da yazı
renklenemediği için `🟢▲` / `🔴▼`; panoda `<span class=oky>▲</span>` / `<span class=okk>▼</span>` (CSS `.oky`/`.okk`, --pos/--neg).
🔺 (kırmızı ama "direnç aşıldı" = iyi) ve 📈 (çoğu cihazda kırmızı çizgi) kafa karıştırdığı için iyi/kötü anlamında KULLANILMAZ.
Endeksle kıyas ve BIST 100 bugün satırı sonuca göre ▲/▼ alır. Robot adlarındaki 📈/📉 (Momentumcu, Daralan iz) isimdir, dokunulmadı.
28.11: avantajı sıkı kıyasta kanıtlanmamış sinyal (🧲 Bant / 🧲 SMA200) yeşil ▲ almaz → **🟡** (Telegram ve panoda aynı emoji).

## 🌍 Dünya ve makro · 📅 Ekonomik takvim (2026-11-14, dal `makro-takvim`; SADECE BİLGİ — AL/SAT, iz stop, 🔐, piyasa filtresi, backtest, İşlem Odası DEĞİŞMEZ)
Araştırmalar: `Documents/Bist-arastirma/2026-11-14/makro/RAPOR.md` ve `.../takvim/RAPOR.md`. **İkisi de AL/SAT filtresi olarak GEÇMEDİ** (makro rejim
filtresi iki dönemde tutarsız; 'olay öncesi AL'i atla/bekle' v3'ü yılların çoğunda geçemedi; büyük makro hareketten SONRA almak kazandırmadı) →
yeniden filtre önerilirse **tekrar araştırma**, bu sonucu anlat.
- **`makro.py`:** tek `yf.download` (16 kod: BZ=F, CL=F (Brent çapraz kontrolü), GC=F, SLX, HG=F, NG=F, TRY=X, EURTRY=X (TL çapraz kontrolü), DX-Y.NYB,
  ^TNX (bp), ^VIX, ^GSPC, ES=F, ^GDAXI, EEM, TUR), günlük + 5 günlük değişim, önbellek **`makro.json` 30 dk** (workflow `git add` satırında; ~6 sn indirme,
  iki saatte bir değil 30 dk'da bir ⇒ taramaların ~yarısında +6 sn). Daemon iş parçacığında **40 sn zaman aşımı**; hata/zaman aşımında son veri `taze: False`
  ile döner, istisna fırlatmaz (tarama `try/except`; modül yüklenemezse `makro = None`). Çapraz kontrol: Brent ≥%3 oynayıp WTI <%1 → 'kontrat değişimi
  olabilir' (büyük sayılmaz, yorum yok); dolar/TL >%5 ve Euro/TL aynı yönde değil → şüpheli. 'Büyük hareket' eşikleri (2017-21 günlerinin en büyük %10'u)
  `SERILER`'de: Brent 3,4 · altın 1,4 · SLX 3,2 · dolar/TL 1,7 · dolar endeksi 0,6 · ABD 10y 6 bp · VIX 12,5 · S&P 1,6 · TUR 3,3 · (sabah) ES 1.
- **Beyaz liste `makro.DUYARLI`** ('son 2 yıl' etkisi, makro %10 (TUR %5) hareket edince endeksten fark, puan): katman 1 (10 yılın iki yarısında aynı yön)
  TRALT/TRMET/TRENJ ↔ altın +7,8/+7,7/+7,2 · TUPRS/AYGAZ ↔ Brent +3,6/+2,4 · EREGL/KRDMD/KRDMA ↔ SLX +2,3/+3,2/+3,4 · ENKAI ↔ TUR −1,7 (son 2 yılda zayıf);
  katman 2 ('son yıllarda', 2017-21'de yoktu) THYAO/PGSUS/TAVHL ↔ Brent −2,0/−2,5/−2,4 · ISDMR ↔ SLX +1,8. KRDMB (ölçümde sağlam değil) ve dolar/TL çiftleri
  (yönetilen kur → ölçüm oynak) yok; bankalar ↔ TUR gösterilmez (TUR'un çoğu banka). Beklenen etki < 0,3 puan yazılmaz. **Yılda bir yenile** (Periyodik
  bakım; araştırmanın `a1_beta.py` + `a2_saglam.py` + `a10_pano_tablo.py`); havayolu-petrol işareti dönerse listeden çıkar.
- **`takvim.json` + `takvim.py`** (ağ YOK): 62 olay (Fed 9, TCMB 5 — 2027 2. yarı yok, ECB 9, NFP 13, ABD TÜFE 13 resmî ✅; TÜİK 1 ✅ + 12 tahmini
  `dogrulandi: false` → panoda '(tarih kesinleşmedi)'). `seans: 'sonra'` → etkisi sonraki iş günü (`etki_gunu`; resmî tatiller bilinmiyor). Önem ★★★ Fed/TCMB/
  seçim, ★★ TÜİK, ★ ABD verileri/ECB. Tipik hareket = son 60 günün ort. mutlak BIST 100 hareketi × kat, SADECE `tipik_goster` (Fed 1,31 · seçim 1,54 · TÜİK 1,35);
  TCMB için 'ortalamada olağan; sürprizde ±%3-5'; diğerleri 'belirgin oynatmadı'. Metinler YÖN SÖYLEMEZ ('oynak olabilir').
  **Bakım:** `takvim_kontrol.py` (ARAÇ, taramada çalışmaz; requests + bs4 + lxml; Fed/BLS/ECB/TCMB/TÜİK resmî sayfalarını takvim.json'la karşılaştırır,
  dosyaya dokunmaz). Haftalık özetin `bakim_notu`'na '📅 Takvimi yenile … Claude'a "takvimi yenile" de' satırı: `yenile_hatirlat` (şimdi 2026-12-15: TÜİK
  2027 + kredi notu; sonra 2027-06-15 TCMB 2. yarı, 2027-11-15 yeni yıl) geldiyse ya da son kesin tarihe ≤45 gün kaldıysa. Kullanıcı 'takvimi yenile' derse:
  takvim_kontrol.py çalıştır, eksikleri resmî sayfadan ekle, tahminileri doğrula, `yenile_hatirlat`'ı bir sonrakine çek. Fork'lar takvim.json'u ana projeden
  alır (workflow'daki checkout satırına eklendi; eski workflow'lu fork'ta dosya yoksa kart görünmez).
- **Pano:** 📋 kartının altında `#dunya` kartı (`dunyaRender`): '🌍 Dünya ve makro' (seriler, oklar NÖTR gri `.okn` — fiyatın yönü; kalın = büyük hareket;
  Yahoo düşükse '⚠️ alınamadı — son veri'), bugünkü büyük hareketten etkilenebilecek beyaz liste hisseleri (renk sadece burada: `<span class=oky>▲</span>`
  lehine / `okk ▼` aleyhine), dürüstlük notu; '📅 Önümüzdeki 7 gün' (istemci kendi tarihine göre süzer; boşsa sıradaki olay). Hisse penceresinde yalnız
  beyaz listedekilerde '🌍 Neye duyarlı' kutusu (`makroHisseHtml`, neden kutusunun altında; son gün katkısı ≥0,3 puansa). Sözlükte iki madde. `MAKRO`/`TAKVIM`
  JS sabitleri (~3 KB).
- **Telegram:** (1) **☀️ Gece dünyada** — hafta içi günün ilk taraması (<12:00), günde bir kez (`durum.json` → `makro_sabah`, yalnız tarih): dünkü BIST kapanışından
  (18:00) beri vadeliler saatlik (`makro.gece`, ayrı küçük indirme ~6 sn, sadece bu blokta), gece işlem görmeyenler (VIX, 10y, SLX, TUR, DXY, S&P) dünkü seanstan;
  sadece büyük hareket ya da |ES| ≥ %1 varsa; aynı mesaja bugünkü/dün akşamki ★★+ takvim olayları (makro yoksa '📅 Bugün takvimde'). Makro bayatsa makro kısmı
  yazılmaz, 11:30'a kadar yeniden denenir. (2) **Akşam portföy özeti** sonuna: portföydeki beyaz liste hissesinin makrosu bugün büyük oynadıysa '🌍 Bugün dünya'
  satırı + etkisi bugün olan ★★+ olay için '📊 Olay sonrası: … BIST 100 🟢▲/🔴▼ %x (olağanın ~k katı)' (portföy yoksa olay satırı ayrı mesaj, `olay_tarih`).
  (3) 🚀 AL bölüm başlığına (her satıra değil, tek not) ★★★ olay bu akşam ya da sonraki iş günüyse '📅 Yarın … var: o gün fiyat sert oynayabilir …'.
  Log'a portföy kodu yazılmaz (sadece 'Makro: taze (x sn)').
- **Testler** (scratchpad `12864d42…/scratchpad/haber/uygulama/`): `t_mesaj.py` 23/23 (metinler, sessiz gün, bayat veri, kontrat değişimi, Yahoo istisnası,
  40 sn yerine 2 sn zaman aşımı, önbelleksiz çöküş, takvim dosyası yok); `entg.py` gerçek `main()` sahte saat (Cuma 10:05 / 18:40) + sahte portföy
  (Telegram yerine yazdırma): ☀️ mesajı, akşam 🌍 + 📊 olay satırları, Yahoo çöktü (önbelleksiz) → tarama tamam, ☀️ gitmedi/yeniden denenecek, makro/takvim
  modülü yüklenemedi → tarama tamam. Telegram'sız tam tarama: main 45,9/46,2 sn ↔ yeni 47,0/46,5 (önbellekten) ve 53,7/51,1 (indirmeli; makro 2,6 sn) →
  fark gürültü düzeyinde; index.html +~11 KB. `node --check` tamam; Chrome headless 1280 px + 390 px (iframe): JS hatası yok, taşma yok (`sayfa_hazirla.py`, `ekran/`).

## 🧲 Bant süpürme dönüşü · 🧲 SMA200'den dönüş — iki ikinci tür AL + 🧲 karne/grafik + 3 DENEME robotu (2026-11-16/17, dal `bant-supurme`)
Kaynak: dc_akademi 'Altın ne olur abi' likidite avı videosu + kullanıcının 'uzun süre zikzak yapan hissede süpürme tahmin edilebilir' (uzun bant)
fikri. Araştırma arşivi `Documents/Bist-arastirma/2026-11-14/sinyal2/bant/RAPOR.md` (kural, 1 hafta/1 ay/3 ay kıyası) ve `.../sinyal2/birlesik/RAPOR.md`
(kanonik oda motoruyla kıyas). **Tekrar araştırma.** 1 hafta / 1 aylık bant süpürmeleri rastgele günden KÖTÜ; bant üstü süpürmesi uyarı/çıkış olarak işe
yaramıyor; bant içi al-sat komisyonu karşılamıyor → bunlar eklenmedi.
- **⚠️ 28.11.2026 dürüstlük düzeltmesi (dal `sinyal-durustluk`; araştırma `Documents/Bist-arastirma/2026-11-28/canli-sinyal/RAPOR.md`, uygulama
  `.../2026-11-28/durustluk/RAPOR.md`):** 14.11'deki "aynı hisse + aynı yıl, rastgele gün" kıyası ŞİŞİRİCİ (o günü, aynı hissenin o yılki sıradan
  gününe göre ölçer; bu hisselerin sıradan günü zaten piyasadan kötü). **Doğru kıyas: aynı gün, benzer durumdaki** (SMA200'e uzaklık/eğim, zirveden
  düşüş, 60/120 gün getirisi, oynaklık) sinyalsiz hisse. Bu kıyasta 🧲 Bant +1,2 puan (137 olay, isabet %75 / benzer %76), 🧲 SMA200 +0,8 puan (607 olay,
  %72 / %73), 🗜️ sıkışma −0,8 (sıradan hisseye göre 60/120 g −3,6 / −5,4) — hepsi anlamsız. "Rastgele güne göre +10 / +7 / +12 puan" metinleri ve 🟢▲ /
  yeşil ▲ işaretleri kaldırıldı; yerine 🟡 "geçmiş isabet %X (N işlem); aynı gün benzer durumdaki hisseler de %Y: sinyalin ek avantajı kanıtlanmadı".
  `BANT_NOT` / `D200_NOT`: `ikiz` alanı kalktı, `benzer` geldi (n 164 / 743). **AL kuralları, listeler, Telegram gönderimi, İşlem Odası robotları DEĞİŞMEDİ**
  (yalnız metin; kullanıcı: "sadece metinleri düzelt, listeden çıkartma"). Yeni araştırmada kıyas her zaman "aynı gün benzer hisse" ile yapılmalı.
- **Kural (`sinyal.bant_olaylar` / `bant_zincir` / `bant_supurme`, sabitler `BANT_*`):** bant = bugün hariç son 60 işlem gününün en yüksek High / en düşük
  Low'u; alt/üst %25 bölge arasında en az 2 gidiş-geliş; genişlik ≤ %30 (ortaya göre). Low bant altını kırar (bant o gün dondurulur), en geç 3. günün
  kapanışında kapanış yeniden bant altının üstünde (süpürme dibi bant genişliğinin yarısından derine inerse iptal); geri almadan sonra en çok 10 gün içinde
  kapanış bant ortasının üstü → **🧲 AL** (giriş ertesi açılış; arada kapanış süpürme dibinin altına inerse iptal). Çıkış v3 ile aynı: %20 iz + 🔐 A4
  (`iz_yuru`) + kilitli tabanda `gercekci_cikis`. Açık 🧲 pozisyon varken yeni 🧲 AL yok (araştırmanın 156 işlemlik zinciri; çıkış kilitli tabanda
  bekliyorsa da açık sayılır). **Piyasa filtresi YOK** (sinyallerin ~%45'i XU100 < SMA50 iken). Evren `tarama.BANT_EVREN` = ana liste + küçükler, MANIPULE
  hariç (yeni arzlarda `analiz_et(bant=False)`). Metin sayıları TEK yerde `sinyal.BANT_NOT` (Telegram + pano `BANT_NOT`).
- **analiz_et → `bs`** (try/except: hata/eksik High-Low/kısa veri → None, tarama düşmez): `bugun`, `son` (sinyali son 60 işlem gününde olan ya da açık
  son işlem: t, gun, alt/orta/ust, dip, sup_t, geri_t, durum, giriş, tepe, stop, 🔐 alanları, çıkış), `izle` (süpürüldü + geri alındı, ortaya dönüş
  bekleniyor; kalan gün, uzak %), `g` (son 4 işlem), `poz` (girilmiş son işlem; panoya gömülmez).
- **SAT / portföy (en sade çözüm):** ayrı SAT mesajı YOK. En son sistem girişi 🧲 ise (açık 🚀 pozisyon yokken ve gösterge AL'inden yeni) `analiz_et`
  `iz`'i o girişten kurar (`iz.kaynak = 'bant'`, `al_tarih` = 🧲 sinyal günü) → mevcut portföy planı, 'iz stop kırıldı' Telegram'ı, tablo Stop sütunu aynen
  çalışır (v3'ün `tk` override'ı gibi; 🧲 Bant ile 🧲 SMA200'den en yeni giriş; `iz.kaynak` 'bant'|'sma200'). Açık 🚀 v3 pozisyonunda iz ASLA 🧲'den gelmez
  (test). 16.11'de 257 hissenin 36'sında portföy iz'i 🧲'den (34'ü SMA200) — yalnız o hisse portföydeyse görünür.
- **Pano:** tablo rozetleri `.bsb` (🟡 🧲 AL / 🧲 AL Ng önce / 🧲 bantta · Ng / 🧲 ortaya %x), hisse penceresinde 🚀 kutusunun altında `bsHtml` (bant alt/orta/üst,
  süpürme dibi = stop fikri, ilk hedef bant üstü, çıkış A4 + %20 iz, piyasa zayıfsa not, 🟡 geçmiş istatistik (28.11), 🔴▼ son 1 yıl dürüstlük satırı, son 🧲
  işlemleri), 'Bugün ne var?' kartında '🧲 Bant süpürme dönüşü (son 5 gün)' + '👀 🧲 Ortaya dönüş bekleyen' satırları, favorilerde 🧲, sözlükte 3 madde.
  `DATA[k].bs` sadece son/izle olan hissede (16.11'de 11 hisse; index.html +~13 KB).
- **Telegram:** v3 AL'lerinden AYRI bölüm '🟡 🧲 AL — Bant süpürme dönüşü (n)' (28.11'e kadar 🟢▲) (`tarama.bant_bolumu`/`bant_satiri`), SADECE kesin kapanıştan sonra (18:30+;
  kapanıştan önce gönderilmediği için iptal mesajı yok), günde bir kez (`durum.json` → `bs_gonderilen` {tarih, kodlar}; portföy bilgisi yok), 🎈/🔒/taban
  serisinde mesaj yok. /hisse cevabında 🧲 satırı. v3 AL'i, v3 piyasa filtresi, backtest.py DEĞİŞMEDİ.
- **🏢 3 DENEME robotu (2026-11-17; birlesik/RAPOR.md bölüm 7; salon köşesi '🧲 DESTEK DÖNÜŞÜ · DENEME' [1,0 / 3,7 / 6,4, 15,6] — yapay zekâ hayalet
  masası kaldırıldı; hepsi 10 yuva, Bekçi, riskli filtresi, %20 iz + 🔐 A4):** tur `destek` (`v3` bayrağı, `sinyaller` = ('bs', 'd2'), `ana`) ve tur `tuzak`.
  (1) `kirilim_destek` '🔐🧲 Kırılımcı + destek dönüşü' (ilk sürümdeki `kirilim_bant` buna dönüştü; hiç yayınlanmamıştı): aynı gün önce 🚀 v3 (kilitsiz `tk`),
  boş yuvaya 🧲 Bant VE 🧲 SMA200; ana liste. (2) `destek_donus` '🧲 Destek dönüşçü': v3 YOK, sadece 🧲 Bant + 🧲 SMA200; ana liste. (3) `tuzak_geri`
  '🔁 Tuzak sonrası AL': `sinyal.tuzak_geri` (canlı, son 500 bar, sadece `bar_kesin`) / `tuzak_geri_gunleri` (replay); odanın tüm evreni; **panoya/Telegram'a
  GİRMEZ**. Her grupta az yükselen önce. Alım notu 5. öğe 'b' (bant orta) / 's' (SMA200), JS `notMetin`; `_al_notu(..., robot)`. 'Kaçan aday' `atla_n`.
  Canlı: `ozet_hazirla` `bs`/`d2`/`tz`; replay `ozellik` `bs_bugun`/`bs_orta`/`d2_bugun`/`d2_s200`/`tz_bugun` (+ aday).
- **🧲 SMA200'den dönüş (2026-11-17; araştırma `Documents/Bist-arastirma/2026-11-14/sinyal2/erken/RAPOR.md`, `sinyal_destek200.py`):** `sinyal.d200_maske` /
  `d200_zincir` / `sma200_donus` → `analiz_et` `d2` (Bant ile aynı düzen: bugun, son, poz, g; grafik için `s2` = son 130 günün SMA200'ü). Kural: SMA200 20
  günde yükselmiş; önceki 10 günün kapanışları SMA200 × 1,02'nin üstünde; dün düşük ≤ SMA200 × 1,02 ve kapanış ≥ SMA200 × 0,98 (dokunuş); bugün kapanış dünden
  yüksek ve gün aralığının üst %30'unda → AL (ertesi açılış). Çıkış %20 iz + 🔐 + kilitli taban; zincir: kapanışla tetiklenen çıkış gününden SONRA yeni AL
  (araştırmanın motoru; Bant'ta gerçekçi çıkış günü). Piyasa filtresi yok. Evren `BANT_EVREN`. Metin `sinyal.D200_NOT` (28.11: 743 işlem, ort +%19, isabet %71,
  benzer hisseler %73 — ek avantaj kanıtlanmadı; 🔴▼ son 1 yılda işlem başı −%2,0, isabet %55). Pano: rozet '🟡 🧲 SMA200' / '🧲 SMA200 Ng önce', `d2Html` kutusu (açıklama +
  'Piyasa zayıfken de AL verir (v3 vermez). Düşen piyasada risk daha yüksek.' + istatistik + dürüst satır), 'Bugün ne var?' satırı, favoriler, sözlük. Telegram
  ayrı bölüm '🟡 🧲 AL — SMA200'den dönüş (n)' (`d2_bolumu`/`d2_satiri`, kesin kapanış sonrası, `durum.json` → `d2_gonderilen`), /hisse satırı.
- **Canlı karne (gecmis.json/gecmis.html) — 🧲 ayrı tür:** `tarama.DESTEK_KURAL` = {'bant': 'bs', 'sma200': 'd2'}; kesin kapanışta `bugun` olan 🧲 sinyali
  `kural: 'bant'|'sma200'` kaydı açar (taban serisi hariç; aynı hissede aynı türde açık kayıt yoksa; 🚀 kaydından bağımsız), kapanış mevcut genel döngüyle
  (%20 iz + 🔐). Kartlar ve 'eski kural' özeti, `KOTU_GUN` kıyası, haftalık özet yalnız eski düzen (v3 / eski); 🧲 kayıtlar tabloda `.bskb` '🧲 bant' /
  '🧲 SMA200' etiketiyle ve ayrı özet satırında (`ozet['bant'|'sma200']`, `__DESTEK__`). Eski kayıtlar değişmez.
- **Grafik:** `grafik(..., ek)` → `ekCiz`: 🧲 bant üst/orta/alt (yeşil-mavi kesikli, bantın başladığı yerden; `son` ya da `izle` olan hissede) + süpürme dibi
  (kırmızı noktalı, süpürme gününden), 🧲 SMA200 (yeşil kesikli, `d2.s2`); y ekseni bu değerleri kapsar; lejantta '┄ 🧲 bant / ┈ süpürme dibi / ╌ SMA200';
  telefonda grafik içi yazılar küçük kaldığı için grafiğin altında okunur satır (`ekSatir`: bant alt/orta/üst, süpürme dibi, SMA200 değeri).
- **Testler (scratchpad `433930d7…/scratchpad/bant/`, hepsi geçti):** `t1_sinyal.py` bölünme düzeltmeli 10y veriyle zincir = araştırma 156/156 işlem
  (giriş/çıkış/getiri 0 fark), veri sinyal gününde kesilince 156/156 'bugun', olay listesi 1.114/1.114; `t2_gungun.py` 47 hisse × 2024→ her gün kesik
  veri (32.768 hisse-gün): 23 doğru AL, 0 fazladan, 0 eksik; `t3_pencere.py` 4 yıllık pencere = 10y zincir (son 1 yıl 31 işlem, 0 fark); `t13_birim.py`
  14/14 (istisna, boş High/Low, kısa veri, bant kapalıyken eski alanlar aynı, açık v3'te iz 🧲'den gelmez, Telegram/oda aday sırası); `t14_esit.py`
  257 hissede `analiz_et` eski kodla `bs` dışında birebir (iz/al_tarih yalnız AKBNK, LYDHO'da 🧲'den); eski 26 robot aynı veriyle eski kodla `calistir`/
  `oda_oynat` birebir (işlem, kasa, olay, bekçi; 6,5y), `oda_oynat` = `calistir` 27/27; canlı yol (13.11 oda.json + 16.11 taraması): eski robotlar eski
  kodla aynı, 🔐🧲 o gün 100.000 TL ile eklendi; `node --check` (index, oda); headless Chrome 1280 + 390 px (iframe): JS hatası yok, taşma yok.
  Bilinen fark: replay sadece BIST 100 günlerini alıyor (Yahoo tatil satırları atılır, eski bilinen fark) → 10y replay'de 🧲 günleri araştırmayla 148/156
  ortak, 10 fazla (canlı tarama tatil satırlarıyla çalışır: 156/156).
- **Robot sonuçları:** kanonik motor, 10 başlangıç medyanı (`t5_robot.py`, bist_10y): ana listede v3 tek başına 105 / 955 / tümü 2.024 (araştırmayla
  birebir), v3 + 🧲 **296 / 1.132** (araştırma 227 / 1.145; fark yukarıdaki 8/10 farklı sinyal + başlangıç duyarlılığı: 2017-21 aralığı +%78…+%394),
  11.21-05.23 166 (= araştırma), son 12 ay +1 (v3 −1), düşüş −25/−20 (v3 −24/−22). **oda_replay.json yeniden üretildi** (gerçek Yahoo verisi, 15.11.2021 →
  13.11.2026, tüm robotlar yeni veriyle): 🔐🧲 **+%1.244** (düşüş −%20,7, isabet %68, 142 alım, son 1 yıl +%19,8, 6 ay −%4,8, şans 99) · 🔐 Kırılımcı
  +%1.277 (−%25,2, son 1 yıl +%28,6, 6 ay −%16,2) · 🚀 +%930 · oda_replay.json 1.497 KB.
- **2026-11-17 eki testleri (aynı scratchpad):** `t16_d2.py` 🧲 SMA200 zincir = araştırma 737/737 (çıkış günü, getiri 0 fark), kesik veri 737/737, 30 hisse
  × 2024-06→ her gün (18.237 hisse-gün) 0 fazla / 0 eksik; 4 yıllık pencere = 10y son 1 yıl 127 işlemin 125'i (CGCAM, EGEGY: pencere başındaki zincir farkı);
  🔁 tuzak: araştırmanın 1.358 işleminin hepsi repo AL günlerinde (repo 1.660 gün: zincirsiz), kesik veri 149/150 (RTALB 2017-12: <300 bar, araştırma
  fonksiyonu da False), canlı 500 bar penceresi = tüm geçmiş 3.000 hisse-günde 0 fark. `t13_birim.py` 26/26 (+ istisnalar, seans içinde tuzak yok, 3 robotun
  aday sırası, 's' notu, karne: ayrı tür, ikinci kez açılmaz, iz stop'la kapanır, kartlara girmez, gecmis.html etiketi). `t14_esit.py` 257 hissede
  `bs/d2/tz` dışında eski kodla birebir (iz/al_tarih 36 hissede 🧲'den). Eski 26 robot eski kodla `calistir`/`oda_oynat`/olaylar/bekçi birebir, `oda_oynat` =
  `calistir` 29/29; canlı yol: 3 yeni robot o gün 100.000 TL ile eklendi. `node --check` index/oda; Chrome 1280 + 390 (iframe): JS hatası yok, taşma yok.
- **3 robot, kanonik motor 10 başlangıç medyanı (`t17_robotlar.py`; 2017-21 / 2022-26 / 11.21-05.23 / son 12 ay / tümü, araştırma parantezde):**
  🔐🧲 Kırılımcı + destek 288 / 1.350 / 208 / −3 / 6.167 (306 / 1.136 / 207 / −1 / 4.897; düşüş −31/−24); 🧲 Destek dönüşçü 153 / 1.208 / 192 / −6 / 3.385
  (158 / 1.120 / 192 / −1 / 3.270); 🔁 Tuzak sonrası 263 / 1.466 / 162 / 0 / 7.411 (181 / 1.377 / 102 / −2 / 4.493) — tuzakta sapma büyük: araştırma
  listesi kendi çıkış zinciriyle seyreltilmişti (1.358 işlem), robot zincirsiz AL günlerini görüyor (1.660) + başlangıç duyarlılığı (2017-21 +%207…+%364).
  **oda_replay.json yeniden** (veri_oda.pkl, 15.11.2021 → 13.11.2026): 🔐🧲 +%1.332 (son 1y +%49, 6a −%12,8, şans 99) · 🧲 Destek dönüşçü +%1.282 (1y +%33,
  6a −%11,9, şans 98) · 🔁 Tuzak +%2.361 (1y −%0,8, 6a −%22,5, şans 1y 16) · 🔐 Kırılımcı +%1.277 (1y +%29) · 🚀 +%930; oda_replay.json 1.575 KB.
- **Süre (2026-11-17):** bant 0,26 / SMA200 0,32 / tuzak 1,96 sn (257 hisse; tuzak sadece kesin kapanış taramasında) → kapanış taramasında ~+2,5 sn,
  gün içinde ~+0,6 sn. index.html +~78 KB (%2; 40 hissede `d2` + `s2` grafik serisi). Yeni durum.json anahtarı `d2_gonderilen`.
- **Süre:** `bant_supurme` 257 hissede 0,2-0,4 sn (~1 ms/hisse); Telegram'sız tam tarama yerelde 55-70 sn (ağ gürültüsü baskın). Workflow ve fork'lar için
  değişiklik yok (yeni dosya yok; yeni durum.json anahtarı `bs_gonderilen`).
## 🎁 🪤 🎢 💎 Bilgi paketi (2026-11-17, dal `bilgi-paketi`; SADECE BİLGİ — v3 AL/SAT, iz stop, 🔐, piyasa filtresi, backtest, İşlem Odası DEĞİŞMEZ)
Araştırmalar (tekrar araştırma): `Documents/Bist-arastirma/2026-11-14/` → `OZET_14-11.md`, `tuzak/{haber,fiyat,kirmizi}/RAPOR.md`, `ucuz/RAPOR.md`,
`sinyal2/erken/RAPOR.md` (🗜️). Kod: yeni `bilgi.py` (KAP sınıflaması, değerleme, metinler `NOT`/`BASLIK` — pano JS'e `BP_NOT` olarak gömülür, tek kaynak),
`sinyal.bilgi_fiyat` → `analiz_et` `bp` (fiyattan: 🎢, 🪤 tavanlı, 🗜️, bölünme oranları `bl`), `tarama.py` RS/genişlikten sonra `bilgi.paket_uygula`
(try/except; hata → rozet yok, F/K–PD/DD boş, tarama düşmez). Veri `s["bp"]` = {bz, bd, ko, tv, sk, uc, dz} (yalnız dolu alanlar; DATA'ya sadece olan hissede).
Testler scratchpad `433930d7…/scratchpad/paket/` (`t_birim.py`, `t_dogrula.py`, `t_sikisma.py`, `t_chrome.py`).
- **🎁 bedelsiz sonrası (`bz`):** kap.json 45 günlük ODA önbelleğinde (YENİ KAP isteği yok) `bilgi.sermaye_tur` = 'o' (tuzak/haber `siniflandir.py`'nin
  sermaye kısmı birebir: 6.668 sermaye bildiriminde 0 fark) → en son SPK onayının tepki günü (18:00+ ertesi gün, hafta sonu → sonraki işlem günü; takvim =
  hissenin kendi günleri) gün 0, 20 işlem günü (`BZ_GUN`) görünür. Metin: %63 endeksin gerisinde (diğer günler %54), −3,7 puan, 9/9 yıl. Karar/başvuru ('k',
  raporda 'daha hafif aynı rozet') EKLENMEDİ (iş tanımı yalnız onay).
- **🪤 bedelli/tahsisli (`bd`):** İş Yatırım aynı tek istekten `2OA` ödenmiş sermaye (bu dönem / geçen yıl aynı dönem) + `4CBC` nakit akışında sermaye
  artırımı (son 4 çeyrek / geçen yıl): sermaye ≥ ×1,10 VE nakit ≥ eski sermayenin %8'i (`bilgi.bedelli_mi`; bedelsiz nakit getirmez → ayrılır; araştırma
  fiyattaki bölünme izine bakıyordu, canlıda nakit kalemi daha temiz). USAK/MRGYO/GSRAY bedelli, TUKAS/ENTRA/SASA değil. Metin: 12 ayda sektörünü %42 geçti
  (diğerleri %51), 9/9 yıl. 💎 tuzak işareti olarak da kullanılır.
- **🎢 aşırı koşmuş + oynak (`ko`):** 120 günde ≥ ×2 ve 60 günlük oynaklık ≥ %4 (`sinyal.KOSU_*`); 🎈 şişme varsa gösterilmez. Canlı = araştırma `u1.pkl` 3.000
  kesilmiş hisse-günde 0 fark. AL'i susturmaz (filtre testte kârı düşürdü).
- **🪤 tavanlı kırılım (`tv`):** açık 🚀 pozisyonun sinyal günü dahil son 20 günde ≥2 kapanış ≥ +%9,5 → not (%45 zararla vs %29). `islemler_A4.csv` 2.269 işlemde
  0 fark. **Telegram 🚀 AL satırına tek satır** (`bilgi.TV_TG`; raporun önerisi) — AL gönderimi değişmez.
- **🗜️ sıkışma kırılımı (`sk`, kullanıcı özellikle istedi):** kapanış ≤ SMA200, önceki 10 günün aralığı önceki 60 günün ≤ %35'i, kapanış önceki 10 günün
  en yükseğini İLK kez aşıyor (`sinyal.sikisma_seri`, ≥260 gün), son 5 işlem günü rozet. Araştırma (`sinyal2/erken/sinyaller.sikisma`) ile vektörel 0 fark,
  6.894 kesilmiş hisse-günde 0 fark, araştırma motoruyla (zincir, %15 iz) `sinyaller_sikisma.csv` 1.894/1.894 işlem birebir. Metin (28.11 düzeltildi):
  eski "rastgele güne göre +12 / +7,5 puan" şişiriciydi, aynı gün benzer hisselere göre fark yok (−0,8), isabet %42-49; 🔴▼ sıradan hisseye göre 3-6 ayda
  −4 / −5 puan, 2022-26'da BIST 100'ü geçmedi, AL olarak elendi. Telegram'a, İşlem Odası'na girmez.
- **💎 kalitesine göre ucuz (`uc`):** her taramada log(PD/DD) = değerleme grubu sabiti + ROE (finans ayrı eğim, ROE −0,5…1 kırpılı) `lstsq`, kalıntı sırası
  c ≥ 0,8 + son 4 çeyrek kârlı (sanayi/hizmet, holding) ya da GYO'da grup içi B/P ≥ 0,8; tuzak (⚠️ MANIP2, 🎈, bedelli) varsa '🪤 ucuz ama dikkat' ('t');
  c ≤ 0,2 'p' pahalı satırı; banka/finans 'b' (rozet yok). Gruplar = KIYAS_GRUP → `bilgi.BIRLESTIR` → `ELLE` (araştırmanın ortak.py'si). <40 hisse
  (`UC_MIN_HISSE`) → 💎 hiç yok; bilanço bilinmesi 200 günden eskiyse o hisse değerlenmez. **F/K ve PD/DD sütunları artık İş Yatırım'dan** (piyasa değeri =
  son fiyat × ödenmiş sermaye × bilanço dönem sonundan sonraki bölünme çarpanı; Yahoo kayıtlı bölünmeler `tarama.YAHOO_BOLUNME` — `veri_cek` artık
  `actions=True` indirip 'Stock Splits'i ayırıyor, sütunları atıyor; Yahoo'nun kaydetmediği bölünmeler fiyattan `bolunme_oran`). Yahoo F/K yedek DEĞİL: veri
  yoksa '—'. THYAO PD/DD 0,39 (Yahoo 19), ENKAI 1,15. **AL+, tüm-hisse-medyanlı ucuz/pahalı okları ve yorumdaki 'görece ucuz' cümlesi KALKTI.**
- **İş Yatırım (`bilanco.isy_cek`):** aynı tek istekten e/e1 (`2O`), s/s1 (`2OA`), k/k2 (`4CBC`); eski kayıtlarda bu alanlar yoksa yeni dönemden sonra
  'eksik alan' önceliğiyle yeniden çekilir (seans içi 8 sn, dışı 30 sn bütçe → ~1-2 günde dolar; dolana kadar o hissede F/K–PD/DD boş, 💎 yok). Çökerse
  önbellekle devam (17.11 gecesi ara ara ReadTimeout verdi, sonra çalıştı).
- **📊 dipte zayıf bilanço (`dz`):** ana listede 📊 zayıf tepki + haberden önceki gün (j−1) kapanış SMA200'ün %20+ altı → tepki ölçümünden sonraki 20 işlem
  günü 'panikle satma' notu (%70 endeksi geçti vs %38; az örnek).
- **Metin düzeltmeleri:** 🪤 trend tuzağı 'düşüşteki hissede sert sıçrama … %54 geri verdi, çizgi kırılmayan benzer sıçramalarda da aynı; çizgi kırılımı tek
  başına AL sebebi değil' (tablo, sözlük, pencere, sade anlat, Telegram /hisse); 🎈 / ⚠️ dağıtım / ⚠️ MANIP2 sözlük + pencere kutusuna 'risk notu' cümlesi
  (çakılma 3-11 kat, ortalama endeksle benzer); sözlükte '💥 rozetlerin göremediği' (çöküşlerin %61-77'si uyarısız, çoğu piyasa geneli) + 'Sistemi nasıl
  kullanırım?' 5. madde; F/K–PD/DD kartları.
- **Gösterim:** tablo rozetleri (`pano._bp_rozet`), pencere `bpUyariHtml` (🎢 🎁 🪤 bedelli, uyarı kutularının ardından), `tvHtml` + `skHtml` (🚀 kutusunun
  altında), `ucHtml` + `dzHtml` (📊 kutusunun üst/altı), `modalOzet` (💎, 🗜️), `bugunUyari` (🎢 🎁 🪤; dz yalnız portföy), sade anlat (🪤'dan sonra 🎢, 🎁).
  Telegram: AL'e yalnız 🪤 tavanlı satırı; /hisse'de `bilgi.tg_satirlari`. durum.json/oda.json'a yeni anahtar YOK.
- **Ölçüm (17.11 gece, Telegram'sız kopya, aynı önbellek, 2'şer tur):** main 212 / 45 sn ↔ yeni 203 / 43 sn (ilk turlar indirmeli; fark yok, paket 0,1 sn);
  index.html 3.586 → 3.617 KB (+%0,9). O gece: 💎 24, 🪤 ucuz ama dikkat 4, 🪤 bedelli 29, 🎁 1, 🗜️ 52, 📊 dipte 18, 🎢 0, F/K–PD/DD 282/291 hisse.
  Birim testleri 36/36; `node --check` tamam; Chrome (Playwright, sistem Chrome) 1280/390 px: JS hatası yok, sayfa taşması yok, 10 kutu türü açıldı.
- **Açık:** 'kaliteye göre ucuz' sayıları yılda bir yenilenmeli (`ucuz/t7_son_kural.py`); Yahoo'nun sessizce (kayıtsız) düzelttiği bedelsizlerde bilanço
  sonrası piyasa değeri eksik çıkabilir (bir sonraki bilançoda düzelir).

## 🛑 Kırılım stopu önerisi (2026-11-17, dal `kirilim-stop`; SADECE BİLGİ — v3 AL/SAT, %20 iz stop, 🔐, backtest, İşlem Odası DEĞİŞMEZ)
- Kaynak: arşiv Documents/Bist-arastirma/2026-11-14/sinyal2/tuzak/RAPOR.md bölüm 3: kırılımların %60'ı 10 gün içinde seviyenin altına sarkıyor; seviyenin hemen altındaki başlangıç stopu silkeler (rastgeleden kötü). Seviye − 3 ATR: −%20'den kötü kayıp %12-14 → %3-6, bedeli ortalamadan ~1-3 puan.
- `sinyal.trend_kirilimi` → `out["kstop"] = {s: kırılım seviyesi (önceki 20 kapanışın en yükseği), a: ATR14 (Wilder, `_atr(d,14)`), v: s − 3a}`. Açık 🚀 pozisyonda kırılım gününden ≤10 gün (seviye ve ATR kırılım gününden), ya da şablonda pozisyonsuz (bugünkü hh ve ATR). try/except: hata → alan yok.
- Pano 🚀 kutusu: bugün / AL ≤10 gün / şablonda bekleniyor iken '🛑 Kırılım stopu önerisi' satırı; sözlükte madde. Telegram 🚀 AL mesajında tek satır.

## ⏱️ 🧲 17:00 ön uyarı — 'olası AL, kapanışta kesinleşir' (2026-11-17, dal `on-uyari`; 🧲 AL kuralları, v3, backtest, İşlem Odası DEĞİŞMEZ)
Kullanıcı 18:00-18:10 kapanış seansında canlı fiyata kendisi bakıp alacak (bizim veri ~15 dk gecikmeli). Testler scratchpad `433930d7…/scratchpad/onuyari/`.
- **`sinyal.bant_aday(d)` / `d200_aday(d)` / `d200_esik(a, yüksek, düşük)`** — d = DÜNKÜ kapanışa kadarki veri (bugünkü yarım mum KULLANILMAZ). Bant:
  (a) süpürülüp geri alınmış, 10 günlük orta penceresi bugünü kapsıyor, iptal yok → eşik = bant ortası; (b) süpürme dün/evvelsi gün, geri alma penceresi açık
  (`bant_olaylar(..., bekleyen=[])`, olay listesini değiştirmez) → eşik = bant ortası + 'bugünün en düşüğü bant altı − yarım genişliğin altına inerse geçersiz'
  (`dip_sinir`); açık 🧲 pozisyon (ya da kilitli tabanda bekleyen çıkış; `bant_zincir` işleme `kil` alanı eklendi) → aday yok; birden çok aday → en düşük eşik.
  SMA200: dün yükselen SMA200'e yukarıdan dokunuş (SMA200 şartları dünün verisiyle kesin; bugünkü kapanış onları değiştirmez) + açık 🧲 SMA200 pozisyonu yok →
  bugün AL şartı: kapanış > dünkü kapanış VE kapanış ≥ düşük + 0,7·(yüksek − düşük) (günün üst %30'u; kural 'ust' teyidi — 'tepe' değil) → canlı eşik =
  max(dünkü kapanış, düşük + 0,7·(yüksek − düşük)) gün içi H/L ile; yeni dip/zirve eşiği değiştirir (metinde not). Eşikler 4 haneli (düşük fiyatlı hissede
  2 haneye yuvarlama eşiği kaydırıyordu).
- **Doğrulama (`v1_dogrula.py`, 10y bist_10y, bölünme düzeltmeli; tüm sinyal günleri + 60 hisse × 2021→ her gün, 63.000+ hisse-gün):** SMA200 734/734
  (%100), 0 fazla; Bant 153/157 (%97,5), 2 fazla. Uyuşmayanlar: 2 aynı gün süpürme + AL (EGEEN 23.03.2021, METRO 20.12.2021 — bugünün dibi bilinmeden
  önceden görülemez), 2 eksik + 2 fazla (TTKOM 2019, ATATP 2025, FRIGO 2025) zincirin bilinen sıra özelliği: iki üst üste binen olayda zincir olayları
  süpürme sırasıyla işler; dünkü veride erken olay 'dün AL' verir (bugün açık pozisyon → aday yok), tam veride geç olay AL olur (araştırmanın 156 işlemlik
  listesi de böyle, kural değiştirilmedi).
- **`analiz_et` → `oa`** = {b, s} (sadece `bar_kesin` değil, son mum bugünün yarım mumu ve 🧲 evreninde; try/except). Panoya `DATA[k].oa`.
- **Telegram (`tarama.on_uyari_adaylari` / `on_uyari_mesaji`):** hafta içi 17:00-18:00 (`OA_BAS`/`OA_SON`; veri ~16:45+) ilk taramada, günde bir kez
  (`durum.json` → `oa_tarih`, yalnız tarih), aday yoksa mesaj yok. Her aday tek satır: kod, tür, **EŞİK: kapanış X TL üstü**, şu anki fiyat ve uzaklık; fiyatı
  eşiğin −%3'ünden yukarıda olanlar (`OA_ALT`), eşiğin %5+ üstünde 'kovalamadan' (`OA_UST`), altındaysa 'şu an eşiğin altında'. 🧲 süzgeçleri aynı (taban serisi,
  🔒, 🎈 → `_riskli`; `BANT_EVREN`). Sonda talimat ('18:00-18:10 … eşiğin ÜSTÜNDEYSE kapanış seansında al; altındaysa alma. Kesin liste 18:30 mesajında.').
  **Tutma oranı (`OA_TUTMA`, `v3_15dk.py`, Yahoo 15 dk 26.08 → 16.11.2026, 698 aday-gün):** 16:45'te eşiğin üstündeki 38 adayın 35'i kapanışta da üstündeydi
  (Bant 8/8, SMA200 27/30); eşiğin 0…−%3 altındakilerden 9/81 geçti (Bant 0/28). Az örnek — mesajda 'kesin değil'; dönem değişince yeniden ölç.
- **Pano:** hisse penceresinde 🚀 kutularının altında `oaHtml` ('Bugün kapanış X TL üstündeyse 🧲 AL', şu anki fiyat ve uzaklık, iptal/geçersizlik notu,
  kapanış seansı talimatı); 'Bugün ne var?' kartında '⏱️ 🧲 Olası AL' satırı (seans içinde, −%3 süzgeciyle).
- **Testler:** `t_oa.py` 10/10 (eşik, −%3 süzgeci, 'kovalamadan'/'altında' notları, riskli/evren dışı, mesaj parçaları, AKBNK bant eşiği 68,83, kesin kapanışta
  `oa` yok); eski `t13` 26/26, `t14` (main ile `analiz_et` `oa` dışında 257 hissede birebir); Telegram'sız tam tarama sahte 17:05 (17.11): 1 aday (HRKET SMA200,
  eşiğin −%5,4 altında → mesaj yok), `oa_tarih` yazıldı; süre main 54,5 sn ↔ yeni 55,8 sn (aday hesabı ~0,5 sn); `node --check`; Chrome 1280 + 390 px: JS hatası
  yok, taşma yok, kutu ve kart satırı görünüyor.

## 🎯 Tahtacı Haritası (2026-11-19, dal `tahtaci-harita`; SADECE BİLGİ sayfası — AL/SAT, Telegram, backtest, İşlem Odası DEĞİŞMEZ)
Araştırmalar (tekrar araştırma): `Documents/Bist-arastirma/2026-11-19/test1/RAPOR.md` (E kelepir, C yön durumu; B trend çizgisi tuzağı ve D kâr/zarar oranı
TUTMADI → sayfada YOK), `.../test2/RAPOR.md` (seviyeler, 📦 kutu alt bölgesi), `.../piyasa-yapici/` (eğitmenin mantığı), `.../spring/RAPOR.md` (Wyckoff spring
portföyde rastgele eklemeden iyi değil → sayfada YOK; 🌱 simgesi panoda SMA200'e ait). Uygulama notları: `.../2026-11-19/harita/BENIOKU.md`.
- **Dosyalar:** `harita.py` (hesap + `calistir`), `harita_sayfa.py` (şablon `SAYFA`), üretilenler `harita.json` + `harita.html` (workflow `git add` satırında →
  **fork'lar workflow'u elle güncellemeli**; güncellemezlerse sayfa ana projenin harita.json'unu okur). Pano başlığında '🎯 Tahtacı Haritası' düğmesi (İşlem Odası'nın yanında).
- **Mantık araştırmayla BİREBİR** (değiştirirsen sayılar geçersiz): `kelepir_param` = testE.olaylar (tepe = 260 hafta, son 4 hafta hariç; taban = tepeden önceki 156
  hafta; ≥4 kat; kelepir [0,7T, 1,3T], ucuz T+0,214(P−T)'ye kadar), `yon_durumu` = testC.bolumler (%40 / %15 / %20 / %8) + son bölümün durumu, `kutu_param` =
  olaylar.k4_olaylar(8 hafta, ≤%30, tepeden ≥%20, alt üçte bir, hafta dibi ≥ kutu dibi×0,97), `seviyeler` = test2 harita.tahtaci_haritasi. Doğrulama: 13.11 kelepir
  listesi 14/14, tepe/taban 246/247; yön olayları 29.488 hisse-haftada 0 fark; kutu olayları 2.027/2.027; seviyeler 256/256.
- **Veri/zamanlama:** günde bir kez (+ yeni hafta başlayınca, + cuma kesin kapanıştan sonra; anahtar `gun`/`hafta`/`tamam`) `yenile`: 10 yıllık GÜNLÜK veri ayrı
  indirilir (tek `yf.download`, daemon iş parçacığı, `ZAMAN_ASIMI` 45 sn), son 4 yıl taramanın düzeltilmiş verisinden; `bolunme_duzelt` + W-FRI. 1wk yerine günlük:
  bölünme düzeltmesi günlükte doğru çalışıyor, süre aynı (~10 sn). Ham veri saklanmaz; harita.json'da seviyeler + 157 haftalık grafik serisi. Diğer taramalarda `canli`:
  anlık fiyat + bu haftanın en düşüğü saklanan seviyelerle kıyaslanır. 'Bu hafta' = taramanın son işlem gününün haftası; parametreleri ÖNCEKİ haftalardan, kapanış yerine
  anlık fiyat (hafta kapanışında kesinleşir); yön durumu yalnız tamamlanmış haftalarla. İndirme başarısızsa eski harita (`taze: false`), dosya yoksa atlanır.
- **Süre/boyut:** yenileme 9-15 sn (günde 1-2 kez; gerçek tarama içinde 9,0 sn), diğer taramalar 0,3 sn; harita.json ~360 KB (gzip ~117 KB), harita.html ~26 KB.
  Testler `Documents/Bist-arastirma/2026-11-19/harita/testler/` (t1 kelepir, t2 eşitlik, t3 birim 31/31, t5 JSON şeması); `node --check`; Chrome 1280 + 390 px (iframe).
- **Yer tutucu:** `YABANCI_ACIK = False` + `yabanci_payi(kod)` (yabancı payı satırı; test OLUMSUZ — `2026-11-19/yabanci/RAPOR.md`: sonraki getiriyi öngörmüyor; kapalı, sayfada görünmez). Açmak için BENIOKU.
- **📚 Eğitim katmanı (2026-11-19, dal `egitim-katmani`; SADECE GÖSTERİM — AL/SAT, Telegram, İşlem Odası, backtest DEĞİŞMEZ):** kullanıcı, tutmasa bile dünyada
  çok kullanılan eğitmen kavramlarının görünmesini istedi. Her kartın altında 8 madde + rozet, grafikte turuncu çizgiler (`📚 Eğitim çizgileri` düğmesi,
  `localStorage harita_eg`), üstte açıklama, iki ek liste/süzgeç (`tdestek` 3+ temaslı desteğin ≤%3 üstü, `supurme` son 20 günde süpürme). Hesap `harita.egitim_katmani`
  (haftalık: trend çizgisi = test1 B kuralı, iki durak = %15 zigzag son dip + ondan %5 derin önceki dip, ana tepe = `yon_durumu` varsa o yoksa son dibe ait %15 tepe,
  8 hafta kutu, kâr/zarar = durak→ana tepe / durak−1 haftalık ATR, kilit ≈ son 26 haftanın en yüksek kapanışı — "eğitmenin hesabı bilinmiyor") + `bariz_seviyeler`
  (GÜNLÜK destek/direnç + süpürme = `2026-11-20/temas` `seviye.seviyeler` birebir: pivot 5, 0,5 ATR, ömür 250 gün, kapanışa ≤%15; son 750 gün yeter). harita.json → `h[kod].eg`,
  `egr`. **Rozet metinleri TEK yerde `harita.EGITIM_ROZET`** ([durum y/s/r/o, BIST satırı, ABD sonucu (None = test sürüyor)]); yeni test gelince yalnız orayı güncelle
  (json'a her yenilemede yazılır, sayfa değişmez). `SURUM` 2 (ilk taramada yeniden hesap). Hata → o hissede `eg` yok, harita/tarama sürer.
  Testler (`2026-11-19/harita/testler/`): t3 31/31, `t6_egitim.py` 28/28 (kenar durumları), `t7_temas_esit.py` (seviyeler 256/256 hisse ve süpürme 4.676/4.676 olay araştırmayla
  0 fark, 750 gün penceresi = tam veri); `node --check`; Playwright + sistem Chrome 1280/390 (THYAO, ADEL, ASELS, VESBE): JS hatası yok, taşma yok. Yenileme +~2,8 sn
  (8,5 → 11,3 sn, günde bir kez), canlı taramalar ~0,5 sn; harita.json 359 → 466 KB (+%30, gzip 145 KB).
- **🥇 Altın, gümüş ve döviz bölümü (2026-11-28, dal `altin-harita`; SADECE BİLGİ — AL/SAT, Telegram, İşlem Odası, backtest DEĞİŞMEZ):** harita.html'de
  'Bu sayfa ne?' kartının altında `#emtia` (`emCiz`/`kartEm`/`tbMetin`/`emDurum`, bir seferde tek varlık, çiplerle seçilir, `harita.html#ALTIN` ile açılır).
  Varlıklar `harita.EMTIA`: ons altın GC=F (XAUUSD=X Yahoo'da yok), gram altın = GC=F × USDTRY=X ÷ 31,1035 (`gram_altin`; O/H/L/C o günün dolar kapanışıyla,
  dolar en çok 5 gün ileri taşınır), ons gümüş SI=F, USDTRY=X, EURTRY=X, BTC-USD. Hesap = hisse kartıyla aynı (`hisse_kaydi`: kelepir, kutu, yön, seviyeler,
  📚 eğitim katmanı, bariz destek/direnç) + **🧱 taban bölgesi** (`taban_bolgesi`, sabitler `TB_*`): kırılım haftasından geriye büyütülen en uzun pencere —
  ≥8 hafta, en yüksek/en düşük ≤%25, her kapanış medyanın ±%8'i, log kapanış doğrusunun toplam eğimi ≤±%6; kırılım = kapanış penceredeki en yüksek gövdenin
  üstünde; itki = sonraki 52 haftada bölge üstü × 1,40 görülmüş ve o zamana kadar bölge altında kapanış yok; en yeni uyan. Bölge = gövde bandının çekirdeği
  (gövde altlarının %20'lik, üstlerinin %80'lik dilimi; tüm gövdeler `a0`/`u0` ayrıca), tavan `tv` = penceredeki en yüksek fitil ('kırılan eski tepe').
  İlk deneme (yalnız ≤%25 genişlik + 'en uzun') altında Şubat–Ağustos 2025'i (2.846–3.516) veriyordu; yükselen merdiven de taban sayılıyordu → medyan ±%8 ve
  eğim ≤%6 eklendi. Sonuç (28.11.2026): ons 11.04–29.08.2025, bölge 3.246–3.453 $, eski tepe 3.534 $ (eğitmenlerin 3.300–3.500'ü). Geriye dönük: taban
  ancak itki görüldükten sonra bilinir (Aralık 2025 verisiyle 2025 tabanı henüz yok). Bölünme düzeltmesi YOK (`emtia_hazirla`; gümüş 30.01.2026 −%31,
  BTC 12.03.2020 −%37 gerçek). Hisse kartlarındaki BIST oranları emtia metinlerine YAZILMAZ. Rozet `EGITIM_ROZET['taban']` = 🔴 tutmadı (BIST: benzer düşmüş hisselerden
  belirgin iyi değil, yalnız 2018 sonrası hafif +; ABD −4 puan) + `TABAN_EMTIA` (json `tbr`, yalnız 🥇 kartlarında: emtiada bölge rastgele seviyeden daha sık
  kırıldı, tutma %58 vs %69; altında 1970'ten 8 olay ort. +%11, karışık) — kaynak `Documents/Bist-arastirma/2026-11-28/taban/RAPOR.md` (tekrar araştırma).
  JS rozet durumu 't' (🧪 test sürüyor) da destekli.
  **Veri:** `calistir` içinde `emtia_guncelle` en çok `EM_YENILE_DK` (30) dakikada bir ayrı tek `yf.download` (10y günlük, daemon iş parçacığı, `EM_ZAMAN` 20 sn;
  ölçüm ilk 8,6 sn sonra ~3 sn + hesap 0,8 sn); başarısız denemeden sonra da 30 dk beklenir (`d`). Hata → eski bölüm `taze: false`, hiç yoksa `{'h': {}}` ve sayfada
  bölüm gizli; istisna haritayı/taramayı bozmaz (`EMTIA_ACIK = False` kapatır). harita.json → `em` = {v, t, taze, sira, h{kod: kayıt + tb, ad, br, yf, g0, son}}
  ~14 KB (518 → 532 KB). `SURUM` 4. **Workflow ve tarama.py değişmedi** (harita.json zaten `git add`'de; fork'lar *.py ile alır).
  Testler `Documents/Bist-arastirma/2026-11-28/altin-harita/testler/` (`t9_altin.py` 49/49: ons tabanı, kesitler, yapay seriler, gram hesabı, veri yok/zaman aşımı/eksik
  varlık/30 dk kısma, calistir hatası; eski t1/t3/t6/t7/t8 aynı; t2 main'de de bozuk: `spring_param` kaldırılmıştı). Playwright 1280/390 + koyu tema: JS hatası yok, taşma yok.
- **🔎 Rozet denetimi (2026-11-28, dal `altin-harita`; SADECE METİN):** "aynı hisse + aynı yıl" kıyası kriz haftalarına yığılan olayları şişiriyordu; aynı hafta benzer koşu+derinlik
  kıyasıyla (`Documents/Bist-arastirma/2026-11-28/denetim/RAPOR.md`) `EGITIM_ROZET` durak s/s, tepe s/**y**(ABD), kutu r/r, dipara r/r, supurme r/r; sayfada kelepir 🟡, ucuz ▼, 📏 kıyas notu. `SURUM` 5.
  **Açık soru (kilit):** 🔴 "kilit üstünde haftalık kapanışta al rastgeleden iyi değil" metni yeni kıyasla çelişiyor (taban içi kilit üstü benzer hisselerden 52 haftada +15 ▲ BIST 25 y, +34 ▲ 10 y, +5 ▲ ABD; medyan farkı eksi). **11.12.2026 incelendi, metin KALIYOR** (`Documents/Bist-arastirma/2026-12-11/teyit/`): trend eşitlenince üstünlük kayboluyor (p 0,44 / 0,19), İşlem Odası'na eklemek 2022-26'da v3'ü kötüleştiriyor → AL/robot YAPILMAZ.
- **⚖️ Arz-talep bölgeleri (2026-11-28, dal `altin-harita`; SADECE BİLGİ — AL/SAT, Telegram, İşlem Odası, backtest DEĞİŞMEZ):** kullanıcı "arz talep çizgileri ve
  bölgesi" istedi. Kural = 28.11 SMC testinin ana ayarı (`Documents/Bist-arastirma/2026-11-28/smc/RAPOR.md`, `smc_ortak.atr14/bars/itkiler/bolge`, 'taban' + 'a3'):
  itki = 1-3 mumda kapanış ≥ 3 ATR14 yukarı; talep bölgesi = itkiden hemen önceki 2-8 mumluk dar taban (≤ 2 ATR, en uzunu), yükseklik ≤ %25, itki bölge üstüne
  kapanmalı; dokunuş = itkiden ≥3 mum sonra en düşük bölge tavanına değer (sonraki dokunuş ≥1 ATR uzaklaşıp dönünce); bölge dibinin altında kapanış = kırıldı
  (gösterilmez); ucuz yarı = test tanımı; itki son 500 gün / 104 hafta içinde. **Arz = aynası** (test yalnız talebi ölçtü). G ve H (W-FRI, süren hafta dahil);
  her yönde fiyatın %40 içinde en yakın 2, kesişmeyen. Kod `harita.arz_talep` / `arz_talep_tf` / `at_taze_talep` (sabitler `AT_*`), `hisse_kaydi` içinde (hisse +
  🥇 kartları; günde bir kez / emtia 30 dk), hata → yalnız `at` düşer. json `h[kod].at` = {tg, ag, th, ah: [[alt, üst, taban başı, dokunuş sayısı, ilk dokunuş, ucuz/pahalı
  yarı, yeni]]}, liste `taze_talep` (fiyat bölgenin içinde ve taze ya da ilk dokunuş son 10 işlem günü). Sayfa: kartta `atMetin` kutusu (+ rozet + kural), grafikte
  turkuaz/kırmızı çerçeveli kutular (oluştuğu haftadan bugüne; H dolu, G kesikli çerçeve; sarı 🧱 ve yeşil kelepir şeridinden ayrı), tabloda satır (`atSeviye`),
  '⚖️ Taze talep bölgesinde' listesi + süzgeç. Rozet `EGITIM_ROZET['arztalep']` 🔴 (BIST 26 haftada 4-7 puan kötü; ABD ve 46 varlıkta fark yok). `SURUM` 6.
  Doğrulama (`Documents/Bist-arastirma/2026-11-28/altin-harita/testler/t10_arztalep.py` 25/25): smc_ortak ile 60 hissede bölge/ilk dokunuş/dokunuş sayısı 0 fark, altın
  G 3.396,1–3.452,5 (25.11 ilk dokunuş) = smc b1; arz = aynalanmış serinin talebi; kenar durumları. Süre: 256 hisse 10 yıl ~1,2 sn (vektörel), gerçek yenilemede hesap
  7,1 → 7,3 sn; harita.json 534 → 552 KB (+%3,2, gzip +5 KB). Rapor `Documents/Bist-arastirma/2026-11-28/arztalep/RAPOR.md`.

## 🔎 Rozet denetimi (2026-12-11, dal `rozet-durustluk`; SADECE METİN — hesap, AL/SAT, Telegram AL, İşlem Odası DEĞİŞMEZ)
Araştırma `Documents/Bist-arastirma/2026-12-11/` (PLAN kilitli 16 test; kıyas = aynı gün benzer başka hisse, plasebo ile doğrulandı). Doğrulanan
(çakılma/zarar riski): 🎢 🎈 ⚠️ dağıtım ⚠️ MANIP2 🪤 tavanlı 🚀. 🟡: en pahalı %20. Getiri iddiası kanıtlanamayan: 📊 güçlü/zayıf/dipte, RS ≥ 80, 🧾, 🎁, 🪤 bedelli,
🪤 ucuz ama dikkat, 💎 (sektörüne göre üstün, benzer düşmüş hisseye göre değil). Plan dışı ekler: ▼ özel düşüş, taban serisi, kilitli taban doğrulandı; destekten tepki
benzerlerinden biraz kötü; 🌱 UV, dirence yaklaşıyor, 🚩 fark yok. Metinler `bilgi.NOT/BASLIK`, `pano.BT_NOT` (JS ile aynı), RS/🧾 satırı ve sözlükte düzeltildi.
