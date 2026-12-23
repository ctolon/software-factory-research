# Centaur

Slack merkezli, her konuşmayı Kubernetes sandbox'ında çalıştıran ortak ekip ajanı.

- **Repo:** [paradigmxyz/centaur](https://github.com/paradigmxyz/centaur)
- **Lisans:** Apache-2.0 veya MIT
- **Puan:** 61 / 100
- **İlk 10 sırası:** 5
- **Sonuç:** Slack üzerinden ortak ajan isteyen ekip için.

## Özellikler

| Konu | Bulgu |
|---|---|
| Kiracı modeli | Kanal/kullanıcı "principal" ve yetki ataması |
| NetworkPolicy | Chart'ta var |
| RuntimeClass (gVisor/Kata) | `runtimeClassName` |
| Kota / bütçe | Derin incelenmedi |
| SSO | Derin incelenmedi |
| Rol / yetki | Principal, rol, grant |
| Audit | Olay kaydı |
| Yüksek erişilebilirlik | Bazı servislerde iki replika |
| Git platformu | GitHub |
| Kurulum | Helm, 1Password örnekli |

## Puan

| Ölçüt | Puan (0-5) | Ağırlık | Gerekçe |
|---|---:|---:|---|
| İzolasyon | 3 | 25 | Kimlik bilgisi principal bazında; kurum içi tek ajan modeli. |
| Kubernetes | 3,5 | 20 | agent-sandbox tabanlı chart. |
| Bakım | 3,5 | 20 | Çok sayıda katkıcı ve sık sürüm. |
| Factory | 2,5 | 15 | Genel ajan; hazır ticket → PR hattı değil. |
| Kurumsal | 2,5 | 15 | Slack kimliği ağırlıklı. |
| Topluluk | 3 | 5 | 1.000-9.999 yıldız. |

## Bakım verileri (2026-12-23)

| Yıldız | Fork | 90 günlük commit | İnsan katkıcı | En büyük katkıcı | 10+ commit yapan | 90 günde kararlı sürüm | Açık issue |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 1.505 | 316 | 648 | 78 | %50 | 10 | 100 | 76 |

En çok commit yapan insanlar: mslipper (706), akshaan (138), decofe (100), goksu (96). Ayıklanan bot/ajan hesapları: svc-paradigm, dependabot[bot], devin-ai-integration[bot].

Proje açılışı: 2026-05-18. Son sürüm: centaur-0.1.249 (2026-12-20).

## Güçlü yanlar

- Kimlik bilgisi sandbox'a ham verilmiyor.
- Geniş katkıcı tabanı.

## Riskler ve eksikler

- Slack bağımlılığı yüksek.
- Factory akışını siz tanımlarsınız.

## Kaynaklar

İncelenen commit: `0a5f24ce56f9`

- [Genel bakış](https://github.com/paradigmxyz/centaur/blob/0a5f24ce56f9e81ee3d414ebd8053ab6c08d8812/README.md)
- [Yetki modeli](https://github.com/paradigmxyz/centaur/blob/0a5f24ce56f9e81ee3d414ebd8053ab6c08d8812/docs/pages/secrets/advanced-permissioning.mdx)
- [Chart değerleri](https://github.com/paradigmxyz/centaur/blob/0a5f24ce56f9e81ee3d414ebd8053ab6c08d8812/contrib/chart/values.yaml)
