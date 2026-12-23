# Open-Inspect

Ramp Inspect'ten esinlenen arka plan ajanı; kontrol düzlemi Cloudflare üzerinde.

- **Repo:** [open-inspect/background-agents](https://github.com/open-inspect/background-agents)
- **Lisans:** MIT
- **Puan:** 49 / 100
- **İlk 10 sırası:** liste dışı
- **Sonuç:** Kubernetes şartı nedeniyle elenir.

## Özellikler

| Konu | Bulgu |
|---|---|
| Kiracı modeli | Tek kiracı; içinde ekipler |
| NetworkPolicy | Uygulanamaz |
| RuntimeClass (gVisor/Kata) | Uygulanamaz |
| Kota / bütçe | Derin incelenmedi |
| SSO | GitHub/e-posta tabanlı giriş |
| Rol / yetki | Workspace rolleri, ekipler |
| Audit | RBAC audit tabloları |
| Yüksek erişilebilirlik | Cloudflare'e bağlı |
| Git platformu | GitHub, GitLab |
| Kurulum | Terraform, Cloudflare |

## Puan

| Ölçüt | Puan (0-5) | Ağırlık | Gerekçe |
|---|---:|---:|---|
| İzolasyon | 2 | 25 | README "single-tenant only" diyor; ekipler kiracı izolasyonu değil. |
| Kubernetes | 0,5 | 20 | Kontrol düzlemi Cloudflare Durable Objects; Kubernetes'te çalışmıyor. |
| Bakım | 2,5 | 20 | Çok katkıcı var ama katkı yoğun; etiketli sürüm yok. |
| Factory | 4,5 | 15 | Çok kullanıcılı oturum, otomasyon, PR akışı iyi. |
| Kurumsal | 3,5 | 15 | RBAC ve audit var. |
| Topluluk | 3 | 5 | 1.000-9.999 yıldız. |

## Bakım verileri (2026-12-23)

| Yıldız | Fork | 90 günlük commit | İnsan katkıcı | En büyük katkıcı | 10+ commit yapan | 90 günde kararlı sürüm | Açık issue |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 3.596 | 523 | 606 | 59 | %85 | 6 | 0 | 26 |

En çok commit yapan insanlar: ColeMurray (1618), rhlsthrm (58), jehiah (54), duboff (26). Ayıklanan bot/ajan hesapları: open-inspect[bot], dependabot[bot].

Proje açılışı: 2026-01-25. Son sürüm: yok.

## Güçlü yanlar

- Kullanıcı deneyimi ve işbirliği özellikleri güçlü.

## Riskler ve eksikler

- Kubernetes şartını karşılamıyor.

## Kaynaklar

İncelenen commit: `df81613ed48b`

- [Single-tenant uyarısı ve mimari](https://github.com/open-inspect/background-agents/blob/df81613ed48b30865016ccbc83dcd70082c8116a/README.md)
- [Yetkilendirme](https://github.com/open-inspect/background-agents/blob/df81613ed48b30865016ccbc83dcd70082c8116a/docs/AUTH.md)
