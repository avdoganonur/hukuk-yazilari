# Günlük makale turu (zamanlanmış görev) – çalışma düzeni

Bu dosya zamanlanmış görevin çalışma düzenidir; site çıktısına girmez. (16.11.2026'da oturum ortamı sıfırlandığı için scratchpad'deki saatlik.md, ek.md, denetci-ek.md ve yayinla.sh buraya taşındı.)

Onur 30.11.2026: "websitesindeki yazıları günde 5 e yükseltelim" → TUR BAŞINA 5 YAZI (önceki: 24.10.2026 günde 2).

## Her tetiklemede sırayla
0. ZİNCİR: İlk iş send_later (initiation human_schedule, name "Günde 2 makale (avukatonurdogan.com)") ile ertesi gün aynı saatin :02'sine aynı mesajı kur.
1. DEPO: /home/claude/hukuk-yazilari, dal yazilar-100 (taslak dalı). Yoksa: `git clone`, `git fetch origin yazilar-100:yazilar-100 && git checkout yazilar-100`. Yayın için ayrı worktree: /home/claude/araclar-wt (detached origin/main). Depo yerel ayarı mutlaka: `git config user.name "Onur Doğan"; git config user.email "343915022+avdoganonur@users.noreply.github.com"` (ortam sıfırlanınca kaybolur; her tur kontrol et). Kişisel e-posta ASLA.
2. KONU: ops/geo-konular.md'de "- [ ]" varsa önce onlar; yoksa `git ls-tree --name-only origin/main content/yazilar/` ile işlenmemiş somut 5 soru seç. Onur 30.11.2026: "iş hukuku alanına ağırlık ver, genelde insanlar buradan ulaşıyor, her 4 yazı iş hukuku alanında olsun" → her turda 4 yazı İŞ HUKUKU (alan: is-hukuku; işçi alacakları, fesih, işe iade, iş kazası, SGK/sosyal güvenlik bağlantılı iş uyuşmazlıkları vb.; mevcut iş yazılarıyla tekrara düşme, alt konuya in), 1 yazı diğer alanlardan dönüşümlü (borçlar, tüketici, vergi/idare, icra/usul, ceza, aile, taşınmaz). Aynı slug yok.
3. YAZ: konu başına bir yazar alt ajanı (arka planda). Talimat: ops/talimatlar.md (yazar bölümü) + ops/ek-kurallar.md. Atıf listesi: scratchpad/grup-30/<slug>.atiflar.txt (scratchpad silinebilir; kayıp önemli değil).
4. DENETLE: yazar bitince ayrı denetçi alt ajanı. Talimat: ops/talimatlar.md (denetçi bölümü) + ops/ek-kurallar.md. YAYINLANAMAZ denen yayınlanmaz.
5. Ara kayıt: stop hook temiz ağaç ister; taslakları yazilar-100'e commit+push et.
6. YAYINLA: `git -C /home/claude/hukuk-yazilari show origin/main:ops/yayinla.sh > /tmp/yayinla.sh && bash /tmp/yayinla.sh "Yeni yazılar: ..." <slug1> <slug2>` (betik kendi geçici worktree.sini açar). Sonra `gh run list -R avdoganonur/hukuk-yazilari -L 1` ile "Siteyi yayınla" başarı kontrolü. geo-konular'dan seçildiyse satırları "- [x]" yap.
7. PİN (Onur 22.10.2026): Metricool (blogId 7460259) bağlıysa her yazı için Pinterest pini: providers [{"network":"pinterest"}], media ["https://avukatonurdogan.com/og/<slug>.png"], pinterestData {"boardId":"774619273348500994","pinTitle": kurumsal başlık ≤100 karakter,"pinLink":"https://avukatonurdogan.com/yazilar/<slug>/","pinNewFormat":true}, text = aciklama. Günde en çok 2 pin (11:00 ve 19:00 İstanbul), dolu saatleri atla. Bağlı değilse veya o ayın ücretsiz plan hakkı (20) dolmuşsa ops/pin-bekleyen.md'ye ekle; ay başında o dosyadaki kurala göre planla.
7b. PAZARTESİ: ops/olcum.md "Haftalık nitelik turu" adımlarını da uygula (yeni 5 yazıya ek olarak).
8. BİLDİR: SendUserMessage ile kısa Türkçe: yayınlanan başlıklar, önemli düzeltmeler, yayınlanmayan varsa nedeni, bekleyen pin sayısı.

Kurallar: Türk hukuku; reklam yasağı; karar künyesi yalnız resmî karar aramada bulunursa; değişken tutar yok; Instagram/WhatsApp/Facebook açılmaz; mevzuat.gov.tr/resmigazete WebFetch engelini aşmaya çalışma.
Durdurma: Onur "görevi durdur" derse zincir kurulmaz, bekleyen send_later delete_trigger ile silinir.
