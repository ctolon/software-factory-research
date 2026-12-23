# Optio

Ticket, CI olayı veya zamanlamadan PR üreten, kendi kümenizde çalışan tam kapsamlı factory.

- **Repo:** [jonwiggins/optio](https://github.com/jonwiggins/optio)
- **Lisans:** MIT
- **Puan:** 80,5 / 100
- **İlk 10 sırası:** 1
- **Sonuç:** Şirket içi ekipler için en dengeli seçim.

## Özellikler

| Konu | Bulgu |
|---|---|
| Kiracı modeli | Workspace; sahiplik ve erişim ayarına göre ayrılan pod havuzları |
| NetworkPolicy | Chart içinde, varsayılan kapalı |
| RuntimeClass (gVisor/Kata) | Ayarla açılır (`agent.runtimeClassName`) |
| Kota / bütçe | ResourceQuota şablonu; aylık token/USD bütçesi |
| SSO | OIDC, Google, GitHub, GitLab, LDAP/AD |
| Rol / yetki | admin / member / viewer + deployment admin |
| Audit | Var; CSV/JSON dışa aktarım, SIEM için log |
| Yüksek erişilebilirlik | API çoklu replika, HPA, PDB; yükseltmede kısa kesinti |
| Git platformu | GitHub, GitLab, CodeCommit |
| Kurulum | Helm |

## Puan

| Ölçüt | Puan (0-5) | Ağırlık | Gerekçe |
|---|---:|---:|---|
| İzolasyon | 3,5 | 25 | Workspace kapsamı veri modelinde var, pod havuzları kiracıya göre ayrılıyor. Ancak tüm ajan podları tek namespace'te ve koruyucu ayarlar varsayılan kapalı. |
| Kubernetes | 4,5 | 20 | Helm, HPA, PDB, dış PostgreSQL/Redis, air-gapped rehberi var. Yükseltme `Recreate` kullanıyor. |
| Bakım | 3 | 20 | Sık kararlı sürüm, CHANGELOG ve SECURITY.md var. Commit'lerin çoğu tek kişiden. |
| Factory | 5 | 15 | Ticket → PR → CI takibi → review → isteğe bağlı otomatik merge hazır. |
| Kurumsal | 5 | 15 | SSO, LDAP eşitleme, audit, bütçe ve roller ücretsiz sürümde. |
| Topluluk | 3 | 5 | 1.000-9.999 yıldız. |

## Bakım verileri (2026-12-23)

| Yıldız | Fork | 90 günlük commit | İnsan katkıcı | En büyük katkıcı | 10+ commit yapan | 90 günde kararlı sürüm | Açık issue |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 1.164 | 153 | 661 | 26 | %91 | 5 | 57 | 24 |

En çok commit yapan insanlar: jonwiggins (1394), AsafMeizner (35), barrydobson (25), arenstar (19). Ayıklanan bot/ajan hesapları: claude, dependabot[bot].

Proje açılışı: 2026-03-19. Son sürüm: v0.30.0 (2026-12-20).

## Güçlü yanlar

- Kurumsal özelliklerin tamamı MIT kodunda; ücretli katman bulunmadı.
- GitLab ve çok sayıda tetikleyici (Jira, Linear, Sentry, PagerDuty vb.) destekli.
- Kendi izolasyon sınırlarını açıkça yazan bir güvenlik incelemesi var.

## Riskler ve eksikler

- Bakım büyük ölçüde tek kişiye bağlı.
- `networkPolicy.enabled: false`, `podScope: repo` ve `workspaces.creation: everyone` varsayılan. Üçü de değiştirilmeli.
- Aynı havuzdaki işler birbirine güvenir; proje, sıradan podların düşman kiracılar için sınır olmadığını belirtiyor.
- Ajan CLI'ları izin kontrolleri atlanarak çalışıyor; güvenlik pod sınırına dayanıyor.

## Kaynaklar

İncelenen commit: `04676cfdcaf2`

- [Workspace, roller ve izolasyon uyarısı](https://github.com/jonwiggins/optio/blob/04676cfdcaf29f2a8f9c91baef424287481557eb/README.md)
- [İzolasyon incelemesi](https://github.com/jonwiggins/optio/blob/04676cfdcaf29f2a8f9c91baef424287481557eb/docs/security-review-2026-10.md)
- [Pod kapsamı](https://github.com/jonwiggins/optio/blob/04676cfdcaf29f2a8f9c91baef424287481557eb/docs/pod-scope.md)
- [NetworkPolicy şablonu](https://github.com/jonwiggins/optio/blob/04676cfdcaf29f2a8f9c91baef424287481557eb/helm/optio/templates/network-policy.yaml)
- [Varsayılan değerler](https://github.com/jonwiggins/optio/blob/04676cfdcaf29f2a8f9c91baef424287481557eb/helm/optio/values.yaml)
- [Audit](https://github.com/jonwiggins/optio/blob/04676cfdcaf29f2a8f9c91baef424287481557eb/docs/audit.md)
- [LDAP eşitleme](https://github.com/jonwiggins/optio/blob/04676cfdcaf29f2a8f9c91baef424287481557eb/docs/directory-sync.md)
- [Bütçe](https://github.com/jonwiggins/optio/blob/04676cfdcaf29f2a8f9c91baef424287481557eb/docs/usage.md)
- [Üretim ve replikalar](https://github.com/jonwiggins/optio/blob/04676cfdcaf29f2a8f9c91baef424287481557eb/docs/production-eks.md)
- [Air-gapped](https://github.com/jonwiggins/optio/blob/04676cfdcaf29f2a8f9c91baef424287481557eb/docs/air-gapped.md)
- [Ajan politikası](https://github.com/jonwiggins/optio/blob/04676cfdcaf29f2a8f9c91baef424287481557eb/docs/agent-policy.md)
- [Paylaşılan git token kısıtı](https://github.com/jonwiggins/optio/blob/04676cfdcaf29f2a8f9c91baef424287481557eb/docs/repo-access.md)
