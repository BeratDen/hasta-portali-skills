---
name: kvkk-saglik-verisi
description: Sağlık verisi (hasta kaydı, teşhis, tahlil, reçete, randevu, TC kimlik no) işleyen kod yazarken, incelerken veya tasarlarken kullan. KVKK özel nitelikli kişisel veri kurallarını, erişim kontrolünü, audit log, şifreleme, maskeleme ve rıza akışlarını zorunlu kılar. Hasta portalı, HBYS, klinik yazılımı, sağlık API'si işlerinde tetiklenir.
---

# KVKK — Sağlık Verisi Kuralları

Sağlık verisi KVKK m.6 kapsamında **özel nitelikli kişisel veridir**. Bu skill yüklüyken aşağıdaki kurallar pazarlık konusu değildir. Bir kural uygulanamıyorsa sessizce atlama: kullanıcıya hangi kuralın neden uygulanamadığını açıkça söyle.

## 1. Veri sınıflandırması

Her yeni alan/tablo için önce sınıfını belirle:

| Sınıf | Örnek | Zorunlu önlem |
|---|---|---|
| **Özel nitelikli** | teşhis, tahlil sonucu, reçete, ilaç, alerji, görüntüleme, psikiyatri notu, genetik veri | Alan seviyesinde şifreleme + audit log + rol kısıtı |
| **Kimlik** | TC kimlik no, ad soyad, doğum tarihi, telefon, e-posta, adres | Loglarda maskeleme + rol kısıtı |
| **Operasyonel** | randevu saati, poliklinik, doktor ID | Rol kısıtı |

## 2. Erişim kontrolü (IDOR en büyük risk)

- Her endpoint, sorguyu **oturumdaki kullanıcıya göre** filtreler. `GET /hasta/{id}/tahlil` gibi URL'deki ID'ye asla tek başına güvenme.
- Yetki kontrolü sunucu tarafında, veri katmanına en yakın yerde yapılır (policy/guard/scope). Sadece frontend'de gizlemek kontrol değildir.
- Varsayılan: **reddet**. Erişim açıkça izin verilmişse açılır.
- Rol matrisi (projeye göre uyarla, yeni rol eklerken bu tabloyu güncelle):

| Kaynak | Hasta | Doktor | Sekreter | Admin |
|---|---|---|---|---|
| Kendi profil/iletişim | R/W | R (kendi hastası) | R/W | R |
| Teşhis / tahlil / reçete | R (yalnız kendi) | R/W (kendi hastası) | — | — |
| Randevu | R/W (kendi) | R (kendi) | R/W | R |
| Audit log | R (kendi kaydına kim baktı) | — | — | R |

- Admin klinik içeriği **varsayılan olarak görmez**. Gerekirse "acil erişim" (break-glass) akışı: gerekçe zorunlu, ayrıca loglanır, uyarı üretir.

## 3. Audit log (zorunlu)

Özel nitelikli veriye her **okuma, oluşturma, güncelleme, silme, dışa aktarma** için kayıt:

```
kim (user_id, rol) | ne zaman (UTC) | hangi kayıt (kaynak tipi + id) | eylem | IP / user-agent | sonuç (izin/ret)
```

- Audit tablosu append-only. Uygulama kullanıcısının UPDATE/DELETE yetkisi yok.
- Reddedilen erişim denemeleri de loglanır.
- Audit kaydına klinik içeriğin kendisi yazılmaz, sadece referansı.

## 4. Şifreleme

- In-transit: yalnız TLS 1.2+. HTTP→HTTPS yönlendirme, HSTS.
- At-rest: özel nitelikli alanlar uygulama seviyesinde şifrelenir (ör. framework'ün encrypted cast'i / KMS). Disk şifrelemesi tek başına yetmez.
- Anahtarlar kodda veya repoda olmaz. `.env` commit edilmez.
- Dosya eklentileri (tahlil PDF, görüntü): public bucket'ta değil; kısa ömürlü imzalı URL ile sunulur, erişim yetki kontrolünden geçer.
- Parolalar: bcrypt/argon2. Asla geri çözülebilir şifreleme değil.

## 5. Loglama ve maskeleme

- Uygulama loglarına, hata izlerine (Sentry vb.), analitiğe **asla** düşmeyecekler: TC kimlik no, teşhis, tahlil değeri, reçete, tam ad + doğum tarihi birlikte.
- Maskeleme örnek: TC `123******01`, telefon `0532***4567`.
- Request/response body loglama, sağlık endpoint'lerinde kapalı.
- Test fixture'ları ve seed verisi **sentetik** olur. Gerçek hasta verisi dev/test ortamına kopyalanmaz.

## 6. Kimlik doğrulama ve oturum

- Hasta ve personel için 2FA (SMS/TOTP). Personel için zorunlu.
- Oturum zaman aşımı: personel 15 dk hareketsizlik, hasta 30 dk. Mutlak oturum süresi sınırı var.
- Parola sıfırlama, giriş, 2FA endpoint'lerinde rate limit ve hesap kilitleme.
- Cookie: `HttpOnly`, `Secure`, `SameSite=Lax` veya `Strict`. CSRF koruması açık.

## 7. Rıza, aydınlatma ve hasta hakları

- Kayıt akışında aydınlatma metni + açık rıza ayrı ayrı, versiyonlu saklanır (hangi metin versiyonuna, ne zaman onay verildi).
- KVKK m.11 hakları için akış: verimi görmek, düzeltme, silme/anonimleştirme talebi, dışa aktarma. Talep kaydı ve yanıt süresi (30 gün) takip edilir.
- Silme: yasal saklama yükümlülüğü olan tıbbi kayıtlar silinmez, erişimi kısıtlanır; bu ayrım kodda açık olur.
- Üçüncü tarafa aktarım (SMS sağlayıcı, e-posta, bulut, yurt dışı sunucu) yeni eklenecekse kullanıcıyı uyar: KVKK m.9 yurt dışı aktarım şartları gerekebilir.

## 8. Bildirimler

- SMS / e-posta / push içeriğinde teşhis veya sonuç **yazılmaz**. Örnek: "Yeni tahlil sonucunuz portalda hazır." doğru; "HbA1c sonucunuz 8.2" yanlış.

## Kod incelerken kontrol listesi

Bir değişikliği bitmiş saymadan önce her maddeyi kontrol et ve sonucu kullanıcıya raporla:

- [ ] Yeni alanların veri sınıfı belirlendi mi?
- [ ] Her yeni endpoint oturum kullanıcısına göre filtreliyor mu? Başka hastanın ID'si ile denendi mi (test var mı)?
- [ ] Özel nitelikli veri erişimi audit log yazıyor mu?
- [ ] Özel nitelikli alanlar at-rest şifreli mi?
- [ ] Log / hata izi / analitikte kişisel veri sızıyor mu?
- [ ] Dosyalar imzalı URL + yetki kontrolüyle mi sunuluyor?
- [ ] Bildirim içeriklerinde klinik bilgi var mı?
- [ ] Yeni üçüncü taraf servis eklendi mi? Eklendiyse kullanıcı uyarıldı mı?
- [ ] Test/seed verisi sentetik mi?

Her endpoint için en az bir **yetkisiz erişim testi** yaz: başka hastanın kaynağına erişim → 403/404 dönmeli ve audit log'a ret kaydı düşmeli.

> Bu skill hukuki danışmanlık değildir. Aydınlatma metni, VERBİS kaydı ve yurt dışı aktarım gibi konularda kullanıcıya hukuk/uyum ekibine danışmasını hatırlat.
