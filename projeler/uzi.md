# uzi

Issue'yu plan onayı, kodlama ve paralel review döngüsüyle PR'a çeviren factory.

- **Repo:** [vtmocanu/uzi](https://github.com/vtmocanu/uzi)
- **Lisans:** MIT
- **Puan:** 59,5 / 100
- **İlk 10 sırası:** 8
- **Sonuç:** Tek ekip için güçlü; çok ekipte ekip başına kurulum gerekir.

## Özellikler

| Konu | Bulgu |
|---|---|
| Kiracı modeli | Kullanıcı başına worker ve kimlik bilgisi; ekip/kurum katmanı bulunamadı |
| NetworkPolicy | Worker'lar için ayrıntılı politikalar |
| RuntimeClass (gVisor/Kata) | Genel ayar bulunamadı; Sysbox yolu belgelenmiş |
| Kota / bütçe | Kullanıcı bazlı sınırlar |
| SSO | OIDC (tek sağlayıcı) |
| Rol / yetki | Kullanıcı / admin |
| Audit | Sınırlı |
| Yüksek erişilebilirlik | Yok: API tek kopya olmak zorunda |
| Git platformu | GitHub, GitLab, Forgejo |
| Kurulum | Helm (cosign imzalı) |

## Puan

| Ölçüt | Puan (0-5) | Ağırlık | Gerekçe |
|---|---:|---:|---|
| İzolasyon | 3 | 25 | Ağ ve worker izolasyonu özenli; ekip düzeyinde kiracı yok. |
| Kubernetes | 2,5 | 20 | Chart iyi, ama değerler dosyası API için "HARD SINGLETON (do NOT raise)" diyor. |
| Bakım | 2,5 | 20 | Güvenlik duyurusu ve imzalı sürüm var; fakat insan commit'lerinin neredeyse tamamı tek kişiden. |
| Factory | 5 | 15 | Plan onayı, kod, review, test, CI düzeltme akışı eksiksiz. |
| Kurumsal | 2,5 | 15 | OIDC var, ayrıntılı rol yok. |
| Topluluk | 2 | 5 | 200-999 yıldız. |

## Bakım verileri (2026-12-23)

| Yıldız | Fork | 90 günlük commit | İnsan katkıcı | En büyük katkıcı | 10+ commit yapan | 90 günde kararlı sürüm | Açık issue |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 261 | 31 | 2.335 | 8 | %98 | 3 | 9 | 347 |

En çok commit yapan insanlar: vtmocanu (1770), radughitescu (14), MirceaTufanDev (11), gabiudrescu (4). Ayıklanan bot/ajan hesapları: vtmocanu-uzi, github-actions[bot].

Proje açılışı: 2026-08-27. Son sürüm: v0.88.0-rc.5 (2026-12-23).

## Güçlü yanlar

- En olgun plan → kod → review akışlarından biri.
- Üç Git platformunu destekliyor.
- Yayımlanmış güvenlik duyuruları şeffaflık göstergesi.

## Riskler ve eksikler

- API yatay ölçeklenmiyor.
- Ekip bazlı kiracılık yok.
- Diğer iki düzenli katkıcının payı çok küçük.

## Kaynaklar

İncelenen commit: `e73c6aaf6021`

- [Mimari](https://github.com/vtmocanu/uzi/blob/e73c6aaf60216d72c68c2396df17426c3f301b16/ARCHITECTURE.md)
- [Kimlik doğrulama ve sınırlar](https://github.com/vtmocanu/uzi/blob/e73c6aaf60216d72c68c2396df17426c3f301b16/docs/auth-design.md)
- [Tek kopya zorunluluğu](https://github.com/vtmocanu/uzi/blob/e73c6aaf60216d72c68c2396df17426c3f301b16/deploy/chart/values.yaml)
- [Çıkış profilleri](https://github.com/vtmocanu/uzi/blob/e73c6aaf60216d72c68c2396df17426c3f301b16/docs/egress-profiles.md)
