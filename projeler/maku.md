# Maku

Issue'yu gVisor/microVM içinde işleyip kapılardan geçen PR üreten, Kubernetes için yazılmış factory.

- **Repo:** [Smana/maku](https://github.com/Smana/maku)
- **Lisans:** Apache-2.0
- **Puan:** 68,5 / 100
- **İlk 10 sırası:** liste dışı
- **Sonuç:** Puanı yüksek, ama tek committer'ı olduğu için ilk 10 listesine alınmadı.

## Özellikler

| Konu | Bulgu |
|---|---|
| Kiracı modeli | Ekip başına ayrı kurulum ve namespace |
| NetworkPolicy | Varsayılan reddet; izinli çıkış listesi |
| RuntimeClass (gVisor/Kata) | Varsayılan gVisor, `internal` için Kata microVM |
| Kota / bütçe | Run, iş, kişi ve gün bazında USD sınırı |
| SSO | OIDC |
| Rol / yetki | GitHub repo yetkisinden türeyen roller |
| Audit | Yalnız eklemeye açık oda günlüğü |
| Yüksek erişilebilirlik | Çoklu replika; pilotta tek PostgreSQL |
| Git platformu | GitHub.com, GHES |
| Kurulum | Helm; gVisor düğümü ve PostgreSQL 16+ gerekir |

## Puan

| Ölçüt | Puan (0-5) | Ağırlık | Gerekçe |
|---|---:|---:|---|
| İzolasyon | 4,5 | 25 | İzolasyon varsayılan açık: sandbox, kapalı ağ, kısa ömürlü token. Kiracı ayrımı ekip başına ayrı kurulumla. |
| Kubernetes | 4,5 | 20 | Helm, CRD, admission politikaları, aynı kümede birden çok kurulum testli. |
| Bakım | 1 | 20 | Tek katkıcı, fork yok, yaklaşık üç aylık proje. |
| Factory | 4,5 | 15 | Triage, plan, uygulama, review, merge politikası ve bakım rutinleri var. |
| Kurumsal | 3,5 | 15 | OIDC ve bütçe güçlü; GitLab yok. |
| Topluluk | 0 | 5 | 20 yıldızın altında. |

## Bakım verileri (2026-12-23)

| Yıldız | Fork | 90 günlük commit | İnsan katkıcı | En büyük katkıcı | 10+ commit yapan | 90 günde kararlı sürüm | Açık issue |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 3 | 0 | 956 | 1 | %100 | 1 | 97 | 29 |

En çok commit yapan insanlar: Smana (896). Ayıklanan bot/ajan hesapları: dependabot[bot].

Proje açılışı: 2026-09-29. Son sürüm: v0.66.0-rc.1 (2026-12-23).

## Güçlü yanlar

- İncelenenler arasında varsayılan güvenlik duruşu en güçlü proje.
- Yeni değişiklik türleri önce "shadow" modda çalışır, insan merge eder.
- Hangi özelliğin canlı kanıtlandığını ayrı ayrı yazıyor.

## Riskler ve eksikler

- Tek bakımcı ve neredeyse hiç topluluk: sürdürülebilirlik kanıtı yok.
- CRD'ler `v1alpha1`; 90 günde çok sık sürüm çıkmış.
- Her ekip için ayrı kurulum ve veritabanı işletme yükü getirir.
- GitLab yok.

## Kaynaklar

İncelenen commit: `e0effc257d58`

- [Genel bakış ve bakımcı notu](https://github.com/Smana/maku/blob/e0effc257d58287c26cfb237f48adaa74b2e6d65/README.md)
- [Olgunluk durumu](https://github.com/Smana/maku/blob/e0effc257d58287c26cfb237f48adaa74b2e6d65/website/content/docs/status.md)
- [Aynı kümede birden çok kurulum](https://github.com/Smana/maku/blob/e0effc257d58287c26cfb237f48adaa74b2e6d65/website/content/docs/reference/support.md)
- [Çekirdek değerler (gVisor)](https://github.com/Smana/maku/blob/e0effc257d58287c26cfb237f48adaa74b2e6d65/charts/maku-core/values.yaml)
- [Run pod politikası](https://github.com/Smana/maku/blob/e0effc257d58287c26cfb237f48adaa74b2e6d65/charts/maku-core/templates/run-pod-policy.yaml)
- [Kota](https://github.com/Smana/maku/blob/e0effc257d58287c26cfb237f48adaa74b2e6d65/charts/maku-core/templates/runs-quota.yaml)
- [Ekip rolleri](https://github.com/Smana/maku/blob/e0effc257d58287c26cfb237f48adaa74b2e6d65/website/content/docs/use/work-as-a-team.md)
