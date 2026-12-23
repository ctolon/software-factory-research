# DevBox

Ticket'ı plan, kod, test ve öz-review aşamalarından geçirip taslak PR açan factory.

- **Repo:** [rudderlabs/devbox](https://github.com/rudderlabs/devbox)
- **Lisans:** MIT
- **Puan:** 56,5 / 100
- **İlk 10 sırası:** 10
- **Sonuç:** Tek ekipte hızlı deneme için.

## Özellikler

| Konu | Bulgu |
|---|---|
| Kiracı modeli | Tek kurum; repo listesiyle sınırlı |
| NetworkPolicy | Chart'ta var |
| RuntimeClass (gVisor/Kata) | `sandbox.runtimeClassName` |
| Kota / bütçe | Derin incelenmedi |
| SSO | Bulunamadı |
| Rol / yetki | Bulunamadı |
| Audit | Bulunamadı |
| Yüksek erişilebilirlik | Replika ayarı var |
| Git platformu | GitHub, GitLab |
| Kurulum | Helm |

## Puan

| Ölçüt | Puan (0-5) | Ağırlık | Gerekçe |
|---|---:|---:|---|
| İzolasyon | 2,5 | 25 | İş başına sandbox ve kimlik bilgisi proxy'si iyi; kiracı kavramı yok. |
| Kubernetes | 3,5 | 20 | İki namespace'li chart, NetworkPolicy, PDB. |
| Bakım | 2,5 | 20 | Şirket desteği var; yaklaşık iki aylık. |
| Factory | 5 | 15 | Aşamalı hat ve geri bildirim döngüsü tam. |
| Kurumsal | 1 | 15 | SSO ve rol bulunamadı. |
| Topluluk | 2 | 5 | 200-999 yıldız. |

## Bakım verileri (2026-12-23)

| Yıldız | Fork | 90 günlük commit | İnsan katkıcı | En büyük katkıcı | 10+ commit yapan | 90 günde kararlı sürüm | Açık issue |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 351 | 25 | 268 | 7 | %56 | 3 | 2 | 2 |

En çok commit yapan insanlar: itsmihir (149), rahulkumark (100), dhawal1248 (13), fxenik (1). Ayıklanan bot/ajan hesapları: dependabot[bot].

Proje açılışı: 2026-10-27. Son sürüm: v0.2.0 (2026-11-12).

## Güçlü yanlar

- Üretici, dahili PR'larının yaklaşık %35'ini bununla birleştirdiğini söylüyor (bağımsız doğrulanmadı).

## Riskler ve eksikler

- SSO, rol ve kiracı yönetimi bulunamadı.

## Kaynaklar

İncelenen commit: `e2d4a809b255`

- [Genel bakış](https://github.com/rudderlabs/devbox/blob/e2d4a809b25555454c02067c1c84b9c8547d2a93/README.md)
- [Mimari](https://github.com/rudderlabs/devbox/blob/e2d4a809b25555454c02067c1c84b9c8547d2a93/docs/architecture.md)
- [Chart değerleri](https://github.com/rudderlabs/devbox/blob/e2d4a809b25555454c02067c1c84b9c8547d2a93/deploy/helm/devbox/values.yaml)
