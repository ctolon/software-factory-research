# OpenHands (Agent Canvas)

En büyük topluluğa sahip açık kaynak kodlama ajanı ve kontrol merkezi.

- **Repo:** [OpenHands/OpenHands](https://github.com/OpenHands/OpenHands)
- **Lisans:** MIT
- **Puan:** 51,5 / 100
- **İlk 10 sırası:** liste dışı
- **Sonuç:** Yıldız sayısına rağmen bu gereksinim için önerilmez.

## Özellikler

| Konu | Bulgu |
|---|---|
| Kiracı modeli | Yok: tek kiracılı |
| NetworkPolicy | Chart'ta görülmedi |
| RuntimeClass (gVisor/Kata) | Chart'ta görülmedi |
| Kota / bütçe | Bulunamadı |
| SSO | Yok; Enterprise'da |
| Rol / yetki | Yok; Enterprise'da |
| Audit | Bulunamadı |
| Yüksek erişilebilirlik | Yok; tek pod |
| Git platformu | GitHub ve diğer entegrasyonlar |
| Kurulum | Helm (deneysel) |

## Puan

| Ölçüt | Puan (0-5) | Ağırlık | Gerekçe |
|---|---:|---:|---|
| İzolasyon | 1 | 25 | Chart belgesi "unauthenticated, single-tenant" diyor; tüm ajanlar aynı pod ve PVC'de. |
| Kubernetes | 2 | 20 | Tek StatefulSet; belge ölçek ve kesintisiz dağıtımı kapsamadığını yazıyor. |
| Bakım | 5 | 20 | En geniş katkıcı tabanı, düzenli sürüm. |
| Factory | 3,5 | 15 | Otomasyon ve PR var. |
| Kurumsal | 1 | 15 | SSO, RBAC ve multi-tenancy ücretli OpenHands Enterprise'da. |
| Topluluk | 5 | 5 | 50.000+ yıldız. |

## Bakım verileri (2026-12-23)

| Yıldız | Fork | 90 günlük commit | İnsan katkıcı | En büyük katkıcı | 10+ commit yapan | 90 günde kararlı sürüm | Açık issue |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 96.183 | 12.949 | 1.312 | 100+ | %11 | 47 | 39 | 768 |

En çok commit yapan insanlar: enyst (777), hieptl (746), tofarr (669), xingyaoww (642). Ayıklanan bot/ajan hesapları: dependabot[bot], openhands-release-bot[bot], openhands-agent, all-hands-bot.

Proje açılışı: 2024-03-13. Son sürüm: v1.58.0 (2026-12-21).

## Güçlü yanlar

- Bakım ve topluluk açısından açık ara en güçlü.
- Ajan motoru olarak başka factory'lerde kullanılabilir (Maku varsayılan olarak kullanıyor).

## Riskler ve eksikler

- Ücretsiz sürüm istenen izolasyonu sağlamıyor.
- Eksikler ancak ücretli sürümle veya ekip başına ayrı kurulumla kapanıyor.

## Kaynaklar

İncelenen commit: `a8218f2c6bb5`

- [Helm chart uyarısı ve Enterprise farkı](https://github.com/OpenHands/OpenHands/blob/a8218f2c6bb54366dc95a0bf382920c6c331454f/helm/agent-canvas/README.md)
- [Self-hosting](https://github.com/OpenHands/OpenHands/blob/a8218f2c6bb54366dc95a0bf382920c6c331454f/docs/SELF_HOSTING.md)
