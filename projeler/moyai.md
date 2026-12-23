# Moyai

Kodlama ajanlarını Kubernetes sandbox'larında çalıştıran, SSO ve ekip destekli platform (LiteLLM ekibinden).

- **Repo:** [BerriAI/moyai](https://github.com/BerriAI/moyai)
- **Lisans:** MIT
- **Puan:** 67 / 100
- **İlk 10 sırası:** 3
- **Sonuç:** Committer dağılımı en sağlıklı güçlü aday; bakım riski önceliğinizse ilk bakılacak ürün.

## Özellikler

| Konu | Bulgu |
|---|---|
| Kiracı modeli | Tek kurulumda ekip ve oturum sahipliği |
| NetworkPolicy | Chart'ta var, varsayılan kapalı; blueprint çıkış listesi |
| RuntimeClass (gVisor/Kata) | Sandbox havuzu / blueprint ile |
| Kota / bütçe | Kullanım analitiği LiteLLM üzerinden |
| SSO | OIDC (Entra, Okta) |
| Rol / yetki | Özel roller |
| Audit | Belirgin audit kaydı bulunamadı |
| Yüksek erişilebilirlik | HPA, PDB, Temporal |
| Git platformu | GitHub, GitLab |
| Kurulum | Helm + Temporal + OpenSandbox + LiteLLM |

## Puan

| Ölçüt | Puan (0-5) | Ağırlık | Gerekçe |
|---|---:|---:|---|
| İzolasyon | 3,5 | 25 | Kimlik bilgisi her tur için aracı üzerinden veriliyor, oturumlar sahibine ait. Ağ kısıtları varsayılan kapalı. |
| Kubernetes | 4 | 20 | HPA, PDB, sıcak pod havuzu, ölçülmüş kapasite örnekleri var; bağımlılık sayısı fazla. |
| Bakım | 3 | 20 | Sekiz kişi 10+ commit yapmış; ancak proje üç aylık, CHANGELOG ve SECURITY.md yok. |
| Factory | 3 | 15 | Otomasyon ve PR var; hazır aşamalı hat, pano ve kalite kapısı yok. |
| Kurumsal | 3,5 | 15 | SSO ve özel rol ücretsiz; audit bulunamadı. |
| Topluluk | 2 | 5 | 200-999 yıldız. |

## Bakım verileri (2026-12-23)

| Yıldız | Fork | 90 günlük commit | İnsan katkıcı | En büyük katkıcı | 10+ commit yapan | 90 günde kararlı sürüm | Açık issue |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 379 | 63 | 5.316 | 14 | %42 | 8 | 100 | 7 |

En çok commit yapan insanlar: yassin-berriai (1384), tin-berri (1307), moe-berri (291), ishaan-j-berri (245). Ayıklanan bot/ajan hesapları: devin-ai-integration[bot], moyai-dev-test[bot], litellm-moyai[bot], claude, dependabot[bot].

Proje açılışı: 2026-09-30. Son sürüm: v2026.1223.178 (2026-12-23).

## Güçlü yanlar

- Birden fazla aktif geliştirici ve arkasında bilinen bir ekip var.
- GitLab, Entra ve Okta rehberleri hazır.
- Kimlik bilgisi tasarımı ayrıntılı belgelenmiş.

## Riskler ve eksikler

- Kullanıcı başına token exchange, belgeye göre LiteLLM Enterprise JWT özelliğini ister. Ücretsiz yol ortak servis token'ıdır.
- GitHub issue izleme görevleri sahibin GitHub yetkisini almaz; PR için oturum açılmış tur veya ayrı otomasyon gerekir.
- Factory'den çok ajan çalışma platformu.

## Kaynaklar

İncelenen commit: `2d17b96ea771`

- [Dağıtım ve kapasite](https://github.com/BerriAI/moyai/blob/2d17b96ea771956d08fe97d09a90499d81532979/docs/deploy.md)
- [Kimlik bilgisi aracısı](https://github.com/BerriAI/moyai/blob/2d17b96ea771956d08fe97d09a90499d81532979/docs/credential-broker.md)
- [Özel roller](https://github.com/BerriAI/moyai/blob/2d17b96ea771956d08fe97d09a90499d81532979/docs/custom-roles.md)
- [Entra ve LiteLLM Enterprise notu](https://github.com/BerriAI/moyai/blob/2d17b96ea771956d08fe97d09a90499d81532979/docs/connect-entra.md)
- [GitHub issue izleme](https://github.com/BerriAI/moyai/blob/2d17b96ea771956d08fe97d09a90499d81532979/docs/connect-github.md)
- [Otomasyon yetkileri](https://github.com/BerriAI/moyai/blob/2d17b96ea771956d08fe97d09a90499d81532979/docs/automation-credentials.md)
- [Varsayılan değerler](https://github.com/BerriAI/moyai/blob/2d17b96ea771956d08fe97d09a90499d81532979/charts/moyai/values.yaml)
- [Sandbox ağ politikası kodu](https://github.com/BerriAI/moyai/blob/2d17b96ea771956d08fe97d09a90499d81532979/packages/server/src/runtime/opensandbox.ts)
