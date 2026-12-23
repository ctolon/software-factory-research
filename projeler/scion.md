# Scion

Ajan ekiplerini yerelde veya Kubernetes'te çalıştıran işbirliği platformu. Resmi Google ürünü değil.

- **Repo:** [GoogleCloudPlatform/scion](https://github.com/GoogleCloudPlatform/scion)
- **Lisans:** Apache-2.0
- **Puan:** 66,5 / 100
- **İlk 10 sırası:** liste dışı
- **Sonuç:** Kendi factory'sini yazmak isteyen ekip için temel.

## Özellikler

| Konu | Bulgu |
|---|---|
| Kiracı modeli | Çok kullanıcı; grup ve erişim politikaları |
| NetworkPolicy | Chart'ta var, varsayılan kapalı |
| RuntimeClass (gVisor/Kata) | `runtime_class_name` |
| Kota / bütçe | Derin incelenmedi |
| SSO | Google / GitHub OAuth |
| Rol / yetki | Grup ve politika |
| Audit | Kodda audit izleri var; kapsamı doğrulanmadı |
| Yüksek erişilebilirlik | PostgreSQL ile çoklu Hub |
| Git platformu | GitHub App |
| Kurulum | Helm |

## Puan

| Ölçüt | Puan (0-5) | Ağırlık | Gerekçe |
|---|---:|---:|---|
| İzolasyon | 3,5 | 25 | Grup politikaları ve namespace seçimi var. Proje, kurum izolasyonu anlamında multi-tenant terimini kullanmıyor. |
| Kubernetes | 4 | 20 | Hub ve relay chart'ları, HA modu, PDB var. |
| Bakım | 3 | 20 | Çok yüksek tempo; fakat katkı tek hesapta yoğun ve sürümlerin çoğu nightly/preview. |
| Factory | 2,5 | 15 | Hazır issue → PR hattı bulunamadı; akışı siz kurarsınız. |
| Kurumsal | 3,5 | 15 | OAuth ve politika var. |
| Topluluk | 3 | 5 | 1.000-9.999 yıldız. |

## Bakım verileri (2026-12-23)

| Yıldız | Fork | 90 günlük commit | İnsan katkıcı | En büyük katkıcı | 10+ commit yapan | 90 günde kararlı sürüm | Açık issue |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 2.247 | 327 | 5.795 | 48 | %97 | 8 | 2 | 41 |

En çok commit yapan insanlar: ptone (9582), Ravshan04 (34), ernani (31), mfreeman451 (30). Ayıklanan bot/ajan hesapları: dependabot[bot], github-actions[bot].

Proje açılışı: 2026-03-10. Son sürüm: nightly-20261223 (2026-12-23).

## Güçlü yanlar

- Kubernetes çalışma zamanı iyi belgelenmiş.
- Çok sayıda ajan CLI'ı destekliyor.

## Riskler ve eksikler

- Factory değil, altyapı: plan, kalite kapısı ve merge akışı hazır gelmiyor.
- API değişebilir uyarısı var.

## Kaynaklar

İncelenen commit: `06f1dd8b3395`

- [Proje durumu](https://github.com/GoogleCloudPlatform/scion/blob/06f1dd8b33950d8ab7c019286afc52a87e25d07b/README.md)
- [Tenancy tanımı](https://github.com/GoogleCloudPlatform/scion/blob/06f1dd8b33950d8ab7c019286afc52a87e25d07b/GLOSSARY.md)
- [Kubernetes çalışma zamanı](https://github.com/GoogleCloudPlatform/scion/blob/06f1dd8b33950d8ab7c019286afc52a87e25d07b/docs-site/src/content/docs/hosted/ha/kubernetes.md)
- [Hub chart değerleri](https://github.com/GoogleCloudPlatform/scion/blob/06f1dd8b33950d8ab7c019286afc52a87e25d07b/deploy/helm/scion-hub/values.yaml)
