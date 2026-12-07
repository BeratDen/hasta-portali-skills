---
name: hasta-portali
description: Hasta portalında yeni özellik geliştirme, hata düzeltme veya inceleme işine başlarken kullan (randevu, tahlil sonucu, reçete, mesajlaşma, hasta profili, doktor paneli). Doğru skill zincirini sırayla yürütür. Brainstorming, plan, TDD, KVKK kontrolü, güvenlik incelemesi ve doğrulama adımlarını içerir.
---

# Hasta Portalı — Geliştirme Akışı

Bu skill bir **orkestratördür**: işi kendisi yapmaz, doğru skill'leri doğru sırada çağırır. Sağlık verisi işlendiği için `kvkk-saglik-verisi` her adımda geçerlidir.

## 0. Her zaman önce

`kvkk-saglik-verisi` skill'ini yükle. Kurallarını tüm akış boyunca uygula.

## 1. İşin türünü belirle

| İş | Akış |
|---|---|
| Yeni özellik / ekran / endpoint | A |
| Hata / beklenmeyen davranış | B |
| Mevcut kodu / PR'ı inceleme | C |
| DB şema değişikliği | A + `caveman:migration` |

## Akış A — Yeni özellik

1. `superpowers:brainstorming`: gereksinim, roller (hasta/doktor/sekreter/admin), hangi veri sınıfına dokunulduğu. Veri sınıfı ve rol matrisi netleşmeden plana geçme.
2. **Tasarım onayı (UI içeren her işte zorunlu kapı):**
   - `frontend-design:frontend-design` ile kod yazmadan önce mockup hazırla. Grafik varsa (tahlil trendi) `dataviz` kurallarını uygula.
   - Mockup tek, bağımsız bir HTML dosyası olur. Dosyayı scratchpad'e yaz ve tarayıcıda aç. Kullanıcı link isterse artifact olarak yayınla.
   - Mockup'ta **sentetik veri** kullan, gerçek hasta verisi kullanma.
   - Kullanıcı aksini söylemedikçe 2-3 alternatif sun ve her birinin farkını tek cümleyle yaz.
   - Mockup ilgili rollerin görünümünü (ör. hasta ve doktor) ve boş / hata / yükleniyor durumlarını gösterir.
   - Erişilebilirlik zorunlu: büyük dokunma alanı, yüksek kontrast, ekran okuyucu etiketleri, yaşlı kullanıcı.
   - Sonra **dur** ve kullanıcıya sor: "Hangi tasarımla devam edelim, değiştirilecek bir şey var mı?" Açık onay gelene kadar plan yazma ve kod yazma. Revizyon isteğinde mockup'ı güncelle ve tekrar sor.
   - Onaylanan mockup'ın yolunu plana referans olarak ekle.
3. Mimari değişiklik varsa `archify` ile ERD / veri akışı diyagramı. Özel nitelikli verinin nereden nereye aktığı görünür olsun.
4. `superpowers:writing-plans`: plan. Her görevde "yetkisiz erişim testi" ve "audit log" maddesi bulunsun.
5. Ayrı dal gerekiyorsa `superpowers:using-git-worktrees`.
6. Uygulama: `superpowers:subagent-driven-development`. Her görev içinde `superpowers:test-driven-development` uygulanır. Önce başka hastanın verisine erişim testleri yazılır. UI, onaylanan mockup'a sadık kalır. Sapma gerekirse önce kullanıcıya sor.
7. Akış D (kapanış).

## Akış B — Hata

1. `superpowers:systematic-debugging`: kök neden.
2. Hata bir erişim/sızıntı sorunuysa (başka hastanın verisi görünüyor, log'da TC no var) bunu **güvenlik olayı** olarak kullanıcıya açıkça bildir. Etkilenen kayıt kapsamını tahmin etmeye çalış. KVKK m.12 kapsamında 72 saat içinde Kurul'a bildirim gerekebileceğini hatırlat.
3. Önce hatayı yakalayan test (`superpowers:test-driven-development`), sonra düzeltme.
4. Akış D.

## Akış C — İnceleme

1. `security-review`: IDOR, auth, injection, dosya yükleme.
2. `code-review`: doğruluk hataları.
3. `kvkk-saglik-verisi` kontrol listesini tek tek uygula ve sonucu madde madde raporla.

## Akış D — Kapanış (atlanmaz)

1. `security-review` değişiklik üzerinde.
2. `kvkk-saglik-verisi` kontrol listesi.
3. E2E duman testi: playwright MCP ile giriş → ilgili akış → çıkış. Ayrıca bir hasta hesabıyla başka hastanın kaynağına erişim denemesi.
4. `superpowers:verification-before-completion`: test çıktısını görmeden "bitti" deme.
5. `superpowers:finishing-a-development-branch`.

## Kullanıcıya rapor

Her işin sonunda kısa rapor ver:
- Ne değişti
- Dokunulan veri sınıfları
- Eklenen yetki testleri
- KVKK kontrol listesi sonucu (geçen / geçmeyen / uygulanamayan + neden)
- Açık riskler
