# MerQuR+: Değişiklik Günlüğü

## 4.2.1 (2026-12-31)

> "Çalışmadan, yorulmadan, üretmeden rahat yaşamak isteyen toplumlar; önce haysiyetlerini sonra hürriyetlerini ve daha sonra da istiklal ve istikballerini kaybetmeye mahkûmdurlar."
> — Mustafa Kemal Atatürk

- **Temel sürüm:** ücretsiz MerQur 3.2.1.
- **Açıklama sekmesi (yeni):** seçili analizin ya da şablonun Başvuru Kitabı bölümü programın içinde, internet gerekmeden okunur. Parametre tablolarında her seçeneğin sonuca etkisi ve yorumu yazar; bir hakemin sorgulayacağı kavramlar vurgulanır. Şablon bölümleri Türkçedir; öteki dillerde şablonun İngilizce özeti ve girdi tablosu gösterilir.
- Hesaplanan sonuçlar ve rapor çıktıları 4.2.0 ile aynıdır.

## 4.2.0 (2026-12-31)

> "Çalışmadan, yorulmadan, üretmeden rahat yaşamak isteyen toplumlar; önce haysiyetlerini sonra hürriyetlerini ve daha sonra da istiklal ve istikballerini kaybetmeye mahkûmdurlar."
> — Mustafa Kemal Atatürk

- **Temel sürüm:** ücretsiz MerQur 3.2.0 (196 form tabanlı analiz; vaka seçimi, veri ağırlığı, gruplara bölme). 3.2.0 ve öncesindeki sonucu değiştiren düzeltmeler MerQuR+'ta da geçerlidir; liste MerQur değişiklik listesindedir.
- **REFI-QDA değişimi (yeni):** Nitel sekmesinde projeler (.qdpx) ve kod kitapları (.qdc) içe ve dışa aktarılır; taşınamayan bilgiler raporda listelenir.
- **Veri seçimi:** şablonlar, Kod sekmesi ve betik kod adımı Veri sekmesindeki filtreyi ve eksik değer kodlarını uygular; genel ağırlık ve bölme şablonlara uygulanmaz ve bu her kartta yazar.
- **Nitel modül:** çerçeve matrisi, kod kitabı, öznitelikler, metin çözümlemesi ve raporda iyileştirmeler.
- **Sonucu değişebilenler:** tema kod kümesi alt temaları ve alt kodları da kapsar; "bırakıldı" temaları çıktılardan çıkar; kod yoğunluğu ve konuşma sırası birlikte geçme yalnız katılımcı metnini sayar; rapordaki alıntılar doğal sırayla ve belgelere dağıtılarak seçilir; metin öznitelikleri ve sıralı düzeyler Veri sekmesindeki kuralla okunur.
- Şablon kütüphanesi: 26 kategoride 251 şablon.

## 4.0.0 (2026-12-22) — ilk sürüm

> "Çalışmadan, yorulmadan, üretmeden rahat yaşamak isteyen toplumlar; önce haysiyetlerini sonra hürriyetlerini ve daha sonra da istiklal ve istikballerini kaybetmeye mahkûmdurlar."
> — Mustafa Kemal Atatürk

MerQuR+, MerQur 3.0.0 temel sürümü üzerine kurulu, ücretsiz bir analiz ortamıdır. MerQur 3.0.0'ın bütün analizlerini içerir; bunlara 251 doğrulanmış analiz şablonu, Python ve R ile kod çalıştırma ve nitel araştırma modülü ekler.

#### Kullanım ve veri
- MerQuR+ ücretsizdir; herkes kayıt olmadan kurup kullanabilir. Ticari kullanım yazılı izne bağlıdır (kullanıcı sözleşmesi, Madde 6). Kaynak kod kapalıdır.
- Yorumlar ve raporlar bilgisayarda, kural tabanlı üretilir. Program hiçbir veriyi dışarı göndermez; tek ağ bağlantısı, Yardım → Güncellemeleri Denetle dendiğinde GitHub'dan sürüm bilgi dosyasının alınmasıdır.

#### Temel sürüm
- MerQur 3.0.0: 184 form tabanlı analiz, 7 harita yöntemi, APA 7 raporları.

#### Şablonlar
- **251 doğrulanmış şablon, 26 kategori** (221 R, 30 Python), 3877 ayarlanabilir parametre. Her şablonun parametre penceresi, örnek verisi ve örnek ayarları vardır. Şablonlar yayımlanmış kaynaklarla, eşdeğer bir yordam varsa SAS ile karşılaştırıldı. Öne çıkanlar:
  - çok kriterli karar verme: TOPSIS, VIKOR, MABAC, EDAS, ARAS, COPRAS, WASPAS, MOORA/MULTIMOORA, MARCOS, CoCoSo, GRA, SAW, CODAS ve PROMETHEE II ile sıralama; Entropi, CRITIC, standart sapma, MEREC ve LOPCOW ağırlıkları; AHP, BWM, SWARA;
  - finans: koşullu aşırı değer VaR/ES, varyans oranı testleri, getiri eğrisi, teknik göstergeler, kayan beta, likidite ölçüleri, iflas skorları, Merton temerrüt modeli, kredi skor kartı, finansal oran analizi, Black–Litterman, opsiyon fiyatlama, yatırım ve tahvil değerleme;
  - ekonometri: ARDL/NARDL, kırılmalı birim kök, eşikli regresyon ve eşikli VAR, eşbütünleşme ve VECM, ikinci kuşak ve ek panel testleri, yapısal VAR, genişletilmiş GARCH, stokastik sınır analizi, veri zarflama analizi ve bootstrap DEA, kesikli seçim, bulanık regresyon;
  - klinik: klinik tahmin modeli, cezalı Cox, RMST, çapraz geçiş, biyoeşdeğerlik, parametrik (binormal) ve ROC-GLM ROC, gruplara göre referans aralığı;
  - orman ağacı ıslahı ve nicel genetik: orijin–döl denemesi, kalıtım derecesi ve genetik korelasyon, seleksiyon indeksleri, QST–FST, tohum bahçesinde çeşitlilik, klon ve çok lokasyonlu denemeler;
  - genetik: dizi verisiyle AMOVA, MrBayes ile Bayesçi filogeni, DNA barkodlama, dizi hizalama;
  - tohum tescili (DUS ve VCU/TDÖ), ekoloji (topluluk ağırlıklı ortalamalar, PERMANOVA ve PERMDISP, doluluk modelleri), zaman serisi (MFDFA, fraktal boyut ve Hurst üssü, joinpoint), metin (Reinert, LDA, uygunluk analizi, birlikte geçme ağı), NIST SP 800-22 rastgelelik testleri ve diğerleri.
- **Parametre ayarları penceresi:** yöntemin anlamlı bütün seçenekleri Değişkenler, Model, Seçenekler, Gelişmiş ve Çıktı sekmelerinde ayarlanır; **Tamam ve çalıştır** analizi bu ayarlarla çalıştırır.
- **Çok dilli çıktı:** metin çıktıları, tablo sütun adları ve hücreleri ile kod yorumları Türkçe, İngilizce ve İspanyolca gösterilir.
- **MrBayes 3.2.9 birlikte gelir** (GNU GPL v3, ayrı program; kaynak kodu kurulum klasöründe).

#### Nitel araştırma modülü (Nitel sekmesi)
- Proje dosyası (`.mqn`), kurtarma kopyası; TXT, DOCX, PDF, ODT, RTF, CSV ve XLSX belgeleri.
- Kodlama: kod ağacı, bölüt kodlama, notlar, öznitelikler, Boolean sorgu, Framework matrisi, Joint Display; Veri sekmesine aktarım.
- Kodlayıcılar arası uyum: Cohen ve Fleiss κ, Krippendorff α, Gwet AC1, Light κ, sözcük birimli uyum, birimlendirme α; uzlaşma ekranı.
- Metin analizleri: sözcük sıklığı, n-gram, TF-IDF, KWIC, sözlük analizi; Türkçe ön işleme.
- Uygunluk analizi ve birlikte geçme ağları (merkezilik ölçüleri, kapsayan ağaç, Walktrap toplulukları); şekiller PNG/SVG. Sonuçlar R ile karşılaştırıldı.

#### Kod sekmesi
- Gömülü Python 3.13 ve bilgisayardaki R 4.5.x ile kod çalıştırma; isteğe bağlı olarak kendi Python yorumlayıcınız. Etkin veri `df` olarak gelir; çıktılar Sonuçlar, Tablo, Grafik ve Rapor sekmelerine kart olarak düşer.
- Kod ayrı işçi süreçte çalışır: İptal 1 saniyede durdurur, zaman sınırı ayarlanabilir.
- **`mq` modülü:** MerQur analiz motorları koddan çağrılır; `mq.veriye_yaz` sonuçları onay penceresiyle Veri sekmesine yazar.
- **`.mqs` kod adımı:** arayüzde her kod adımı için onay istenir; başsız çalıştırmada kod adımları yalnız `--kod-izin` ile çalışır.

#### Yazılım ve atıflar
- Her kod ve şablon koşusunda MerQuR+, R/Python ve kullanılan paketler sürümleri ve resmî atıflarıyla listelenir. `.mqs` betiği farklı paket sürümleriyle yeniden çalıştırılırsa uyarı verilir.
- Atıf: Örücü, Ö. K. (2026). *MerQuR+: Bütünleşik Akademik Veri Analizi ve Raporlama Platformu* (Sürüm 4.0.0; temel sürüm 3.0.0) [Bilgisayar yazılımı]. https://doi.org/10.53463/merqur.2026001

#### Kurulum
- MerQur ile aynı bilgisayarda **yan yana** çalışır: ayrı klasör, ayarlar, son dosyalar listesi ve simge.
- Kurulum programı yüklü R'yi tanır; istenirse R'yi, Rtools'u ve şablonların kullandığı R paketlerini indirip kurar.
- Kurulum dosyası `MerQuRPlus-4.0.0-windows-x64-Setup.exe`; kurulum dosyası ve program Ömer Kamil Örücü adına kod imzalıdır.
- Başvuru Kitabı (10 cilt) her şablonu örnek veriyle ve bağımsız hesapla anlatır.

İletişim: info@sekizgenacademy.com
