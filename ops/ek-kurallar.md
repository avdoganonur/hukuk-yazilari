# Yazar ve denetçi için ek kurallar (ops/talimatlar.md'nin üstündedir)

## OKUR VE ÜSLUP (Onur, 21.10.2026 – ÖNCELİKLİ)
Okur hukuki sorununa çözüm arayan MESLEKTAŞLARDIR. YAZIM-KURALLARI.md "Metin" bölümü: hukuk dili, 1.500–2.800 kelime, 5–8 ara başlık; mutlaka "Usul" (görevli/yetkili mahkeme, dava şartı, süreler, harç türü, ispat, tedbir, kanun yolu) ve "Dilekçede ve dosyada dikkat edilecekler" (talep sonucu, sık hatalar, karşı tarafın muhtemel savunmaları) bölümleri. ops/talimatlar.md'deki eski "halk için sade dil, 900–1.200 kelime" kuralının yerine geçer. Yazı tarihi turun tarihidir (21.10.2026 öncesi tarih eski kurala düşer).

## BAŞLIK KURALI (Onur, 21.10.2026)
Başlık kurumsal ve genel: konuyu adlandırır ("Yayım Sözleşmesinde Yazar ve Yayımcının Hakları"). Birinci tekil kişi veya okur ağzından soru başlığı YOK.

## Künye ve atıf
- Yargı kararı künyesi yalnız karararama.yargitay.gov.tr / emsal.uyap.gov.tr / AYM / Danıştay resmî karar aramada bulunursa, tam künye ve en çok iki cümlelik alıntıyla. Bulunamazsa künye yok; "uygulamada / öğretide aktarıldığına göre" çizgisi.
- Yazarın kendi çıkarımı "kanaatimizce / savunulabilir" diye işaretlenir; kesin hüküm gibi sunulmaz.
- Emin olunmayan kanun maddesi yazılmaz.
- Değişken tutar (harç, parasal sınır, asgari ücret, tavan, ceza TL'leri) rakamla yazılmaz.

## Kaynak yöntemi
- Köprü bağlıysa: ops/talimatlar.md sonundaki fetch yöntemi (mevcut mevzuat.gov.tr sekmesi "seed", YÖNLENDİRME YOK).
- Köprü yoksa: AYM norm kararları (normkararlarbilgibankasi – madde metni içerir), bakanlık/kurum konsolide PDF'leri (csgb 4857/657, EGM 6136, Adalet Bakanlığı mgm/higm, TÜRKPATENT, EPDK, ms.hmb rehberleri), lexpera konsolide/RG metinleri, TBB Dergisi, DergiPark; avukat sitesi yalnız ikinci bağımsız kaynakla örtüşürse. curl çoğu resmî siteye proxy'de 403 alır; WebFetch kullanılır. mevzuat.gov.tr/resmigazete WebFetch engeli aşılmaz.

## GÜNCEL DEĞİŞİKLİK NOTLARI (teyitli)
- 7589 s.K. (kabul 16.7.2026, RG 31.07.2026): HMK m.107 belirsiz alacak davası MÜLGA (7589/19); önce açılan davalarda 7589 geçici m.1/10 ile uygulanmaya devam eder. HMK 109/4 eklendi (7589/20): bir defaya mahsus, tahkikat sonuna kadar artırım; zamanaşımı artırılan kısım için de dava tarihinde kesilmiş sayılır. HMK 147, 149/4, 166, 168, 362 değişti (109/3 değişikliği 7589 RG metninde teyit edilemedi; 7589 m.20 yalnız 109/4 ekler). TBK yalnız m.55; İİK yalnız m.114 (7589/1: 114/2'ye mirasçılar arası ortaklığın giderilmesinde birinci artırmanın yalnız malik mirasçılar arasında yapılması; 114/7-(6) satış isteyen alacaklı alacağı ölçüsünde teminattan, Hazine tamamen muaf; 114/7-(8) teklif alt sınırı %50, mirasçılar arası birinci artırmada %100, ikinci artırmada %50 ile rüçhanlı alacaklardan fazlası + masraflar – birinci artırma için yalnız %50 yazma, m.115/1 ayrıca uygulanır; 114/7-(9) bedeli yatırmayan alıcının teminatı iade edilmez + teklifin %5'i idari para cezası; geçici m.1/1: önceden ilanı yapılmış artırmalara uygulanmaz. Kaynak: alomaliye RG metni + hukukegitim konsolide); TCK m.158; CMK 80, 231 (231/5 müsadere hariç; 7589/15), 247, 308. 3095 m.1 değişti. İYUK (7589 m.5-6): m.45/3 (üç bentli ret: hukuka uygun, gerekçe değiştirilerek, maddi yanlışlık düzeltilerek), m.45/5 (geri gönderme yalnız sayılı hâllerde), m.46/1-(c) mülga, yeni m.46/2 (BİM'in kaldırıp yeniden verdiği kararlar 30 gün içinde temyize açık; istisnalar tek hâkim, 4081, 3091, 6458, sınır altı fark, yalnız vekâlet ücreti/gider); geçici m.1/3: 31.07.2026 sonrası BİM kararları. 2576 m.7 tek hâkim sınırı artırıldı (geçici m.1/2: sonra açılan davalar).
- 7571 s.K. (RG 25.12.2025): İİK 134 (yetkisiz fesih talebinin dosya üzerinden kesin reddi; harç/teminat eksikliğinde iki haftalık kesin süre), 278, ek m.1; 4734 m.53(j); 5235 m.12'den yalnız nitelikli dolandırıcılık çıktı.
- 7593 s.K. (kabul 8.8.2026, RG 18.08.2026): TCK m.31 (12–15 yaş: 13–18 yıl / 10–12 yıl, her fiil için en çok 9 yıl; 15–18 yaş: 19–27 / 15–18 yıl, en çok 15 yıl; yeni 31/4) ve m.233; 5395'te "suça sürüklenen çocuk" → "adli süreçteki çocuk", m.5/A yönlendirme tedbirleri, 23/2-3, 35/3, 45/5; CMK 174/1-e; 6136 m.13/A (silahın özensiz saklanmasıyla çocuğun eline geçmesi, 1–3 yıl); 5326 m.43/C.
- 7533 s.K. (30.11.2024): 6136 m.13 cezaları (13/1: 2–4 yıl + 100–500 gün; 13/2: 5–8 yıl + 500–5000 gün; 13/3: 1–3 yıl + 100–500 gün; 13/4: 6 aya kadar + 30–500 gün; 13/5–7 idari para cezası, mülki amir), silah parçaları eklendi.
- 7524 s.K. (RG 2.8.2024): tarhiyat sonrası uzlaşma yalnız cezalar (vergi aslı dışarıda).
- 7578: 5651 ek m.4 değişti, ek m.5 eklendi (yürürlük 1.11.2026). 5651 m.9 AYM E.2020/76 K.2023/172 ile iptal (10.10.2024). 7590 (RG 31.07.2026): Kurum → Siber Güvenlik Başkanlığı.
- AYM iptalleri ileri yürürlüklü: E.2024/229 K.2026/35 (6502 m.47/A 2,3,7 fıkralardaki yönetmelik ibareleri; 30.01.2027) ve E.2024/187 K.2026/42 (6502 m.48/6-d "ile 11 inci" ibaresi; 6563 m.9/1 tüketici sözleşmeleri yönünden; 02.03.2027). Bu tarihlerde ayipli-mal-tuketici-haklari ve e-ticaret yazıları gözden geçirilecek.
- Diğer teyitli noktalar: TCK 257 lafzı "haksız bir menfaat" (6086). 257/3 6352 m.105 ile mülga. 657 m.13'te rücu için ayrı süre YOK (TBK m.73; AYM K.2025/101); bir yıllık süre HMK 46/3 ve CMK 141/4'te. VUK 370 izah süresi 30 gün (7194; VUK GT 519). Zimmette 4483 uygulanmaz (3628 m.17/1); 3628 m.18 katılan sıfatı Hazine avukatının başvurusuyla Bakanlık. CMK 100/3 katalogda TCK 247 yok (yalnız banka zimmeti). İİK 135/2 güncel lafzı "Taşınmaz borçlu tarafından veya hacizden evvelki bir tarihte yapıldığı resmî bir belge ile belgelenmiş bir akde dayanmayarak..." (7343 ek cümlesi dahil). 2802 m.82 izin mercii kaynaklarda çelişkili (HSK/Adalet Bakanlığı) – yazılmaz. STK parasal sınır başvuru tarihine göre; Yİ-ÜFE ile artar. TMK 166/4 bir yıl (7532). CMK 144/1-a 6459 ile mülga. VUK 359 feragat şartı AYM K.2023/153 ile iptal. Vergi yargısı harçları (3) sayılı tarife. Haricen tahsilde cezaevi harcı hesaplanmaz.

## Notlar
- Daldaki eski build.py 900–1.200 kelime uyarısı verir; origin/main build.py 21.10.2026 sonrası yazılarda 1.500–2.800 (1.300–3.200 tolerans) kullanır. Uyarı önemsizdir.
- İç bağlantı kontrolü origin/main'e göre yapılır (çalışma ağacı eksik olabilir).
