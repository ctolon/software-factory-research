# Karşılaştırma

Veri tarihi: 2026-12-23. Yöntem ve sınırlar: [01-metodoloji.md](01-metodoloji.md).

## Puanlar

| Sıra | Proje | İzolasyon (25) | Kubernetes (20) | Bakım (20) | Factory (15) | Kurumsal (15) | Topluluk (5) | Toplam |
|---:|---|---:|---:|---:|---:|---:|---:|---:|
| 1 | [Optio](projeler/optio.md) | 3,5 | 4,5 | 3 | 5 | 5 | 3 | **80,5** |
| 2 | [Kelos](projeler/kelos.md) | 4,5 | 5 | 2,5 | 3,5 | 3,5 | 2 | **75,5** |
| 3 | [Maku](projeler/maku.md) * | 4,5 | 4,5 | 1 | 4,5 | 3,5 | 0 | **68,5** |
| 4 | [Moyai](projeler/moyai.md) | 3,5 | 4 | 3 | 3 | 3,5 | 2 | **67** |
| 5 | [Scion](projeler/scion.md) * | 3,5 | 4 | 3 | 2,5 | 3,5 | 3 | **66,5** |
| 6 | [Paperclip](projeler/paperclip.md) | 4 | 2,5 | 4 | 2,5 | 2,5 | 5 | **66** |
| 7 | [Centaur](projeler/centaur.md) | 3 | 3,5 | 3,5 | 2,5 | 2,5 | 3 | **61** |
| 8 | [Aixle Flow](projeler/aixle-flow.md) | 3,5 | 2 | 2,5 | 4,5 | 3,5 | 1 | **60,5** |
| 9 | [CodeAF](projeler/codeaf.md) | 3 | 3 | 3 | 4 | 2,5 | 2 | **60,5** |
| 10 | [uzi](projeler/uzi.md) | 3 | 2,5 | 2,5 | 5 | 2,5 | 2 | **59,5** |
| 11 | [Agent Swarm](projeler/agent-swarm.md) | 1,5 | 3 | 4 | 4,5 | 2 | 3 | **58** |
| 12 | [DevBox](projeler/devbox.md) | 2,5 | 3,5 | 2,5 | 5 | 1 | 2 | **56,5** |
| 13 | [OpenHands (Agent Canvas)](projeler/openhands.md) * | 1 | 2 | 5 | 3,5 | 1 | 5 | **51,5** |
| 14 | [AgentRail Software Factory](projeler/agentrail.md) * | 2,5 | 1,5 | 2 | 4 | 3,5 | 1 | **50** |
| 15 | [Open-Inspect](projeler/open-inspect.md) * | 2 | 0,5 | 2,5 | 4,5 | 3,5 | 3 | **49** |

Sütunlar 0-5 arasıdır; toplam, parantezdeki ağırlıklarla 100 üzerinden hesaplanır. `*` işaretli projeler ilk 10 listesinde değildir: Maku'nun tek committer'ı var; Scion, OpenHands ve Open-Inspect zorunlu ölçütlerden birini karşılamıyor.

## İzolasyon ve Kubernetes

| Proje | Kiracı modeli | NetworkPolicy | RuntimeClass (gVisor/Kata) | Kota / bütçe | Yüksek erişilebilirlik |
|---|---|---|---|---|---|
| Optio | Workspace; sahiplik ve erişim ayarına göre ayrılan pod havuzları | Chart içinde, varsayılan kapalı | Ayarla açılır (`agent.runtimeClassName`) | ResourceQuota şablonu; aylık token/USD bütçesi | API çoklu replika, HPA, PDB; yükseltmede kısa kesinti |
| Kelos | Namespace başına ekip; yetki Kubernetes RBAC ile | Chart'ta yok, sizin eklemeniz gerekir | `podOverrides.runtimeClassName` | Kubernetes ResourceQuota; günlük TaskBudget (USD/token) | Lider seçimi, replika ve PDB desteği |
| Maku | Ekip başına ayrı kurulum ve namespace | Varsayılan reddet; izinli çıkış listesi | Varsayılan gVisor, `internal` için Kata microVM | Run, iş, kişi ve gün bazında USD sınırı | Çoklu replika; pilotta tek PostgreSQL |
| Moyai | Tek kurulumda ekip ve oturum sahipliği | Chart'ta var, varsayılan kapalı; blueprint çıkış listesi | Sandbox havuzu / blueprint ile | Kullanım analitiği LiteLLM üzerinden | HPA, PDB, Temporal |
| Scion | Çok kullanıcı; grup ve erişim politikaları | Chart'ta var, varsayılan kapalı | `runtime_class_name` | Derin incelenmedi | PostgreSQL ile çoklu Hub |
| Paperclip | Şirket başına veri kapsamı ve ayrı Kubernetes namespace | Eklenti varsayılan reddeden politika oluşturuyor | Ayarla (`runtimeClassName`) | Namespace başına ResourceQuota ve LimitRange; ajan bütçesi | Doğrulanamadı |
| Centaur | Kanal/kullanıcı "principal" ve yetki ataması | Chart'ta var | `runtimeClassName` | Derin incelenmedi | Bazı servislerde iki replika |
| Aixle Flow | Şirket → proje; proje başına namespace | Kod tarafından oluşturuluyor | Bulunamadı | Oturum maliyeti; ResourceQuota izi kodda sınırlı | Doğrulanamadı |
| CodeAF | Kurulum başına tek kurum; sohbetler sahibine ait, rolle paylaşılır | Varsayılan açık | Bulunamadı | Kişi ve kurum harcama takibi | Yok: temel servisler tek kopya |
| uzi | Kullanıcı başına worker ve kimlik bilgisi; ekip/kurum katmanı bulunamadı | Worker'lar için ayrıntılı politikalar | Genel ayar bulunamadı; Sysbox yolu belgelenmiş | Kullanıcı bazlı sınırlar | Yok: API tek kopya olmak zorunda |
| Agent Swarm | Tek kurulum; kiracı kavramı bulunamadı | Chart'ta yok | Yalnız API pod'u için ayar görüldü | Bulunamadı | Yok: SQLite nedeniyle tek API kopyası |
| DevBox | Tek kurum; repo listesiyle sınırlı | Chart'ta var | `sandbox.runtimeClassName` | Derin incelenmedi | Replika ayarı var |
| OpenHands (Agent Canvas) | Yok: tek kiracılı | Chart'ta görülmedi | Chart'ta görülmedi | Bulunamadı | Yok; tek pod |
| AgentRail Software Factory | Workspace; PostgreSQL RLS | Doğrulama ağsız konteynerde | Derin incelenmedi | Token/USD sınırı | Doğrulanamadı |
| Open-Inspect | Tek kiracı; içinde ekipler | Uygulanamaz | Uygulanamaz | Derin incelenmedi | Cloudflare'e bağlı |

## Kurumsal özellikler

| Proje | SSO | Rol / yetki | Audit | Git platformu | Kurulum |
|---|---|---|---|---|---|
| Optio | OIDC, Google, GitHub, GitLab, LDAP/AD | admin / member / viewer + deployment admin | Var; CSV/JSON dışa aktarım, SIEM için log | GitHub, GitLab, CodeCommit | Helm |
| Kelos | Konsolda OIDC veya GitHub | Namespace üyeliği, SubjectAccessReview | Konsol yetki olayları + Kubernetes audit | Yalnız GitHub/GHES; kodda GitLab yok | Helm / CLI, cert-manager gerekir |
| Maku | OIDC | GitHub repo yetkisinden türeyen roller | Yalnız eklemeye açık oda günlüğü | GitHub.com, GHES | Helm; gVisor düğümü ve PostgreSQL 16+ gerekir |
| Moyai | OIDC (Entra, Okta) | Özel roller | Belirgin audit kaydı bulunamadı | GitHub, GitLab | Helm + Temporal + OpenSandbox + LiteLLM |
| Scion | Google / GitHub OAuth | Grup ve politika | Kodda audit izleri var; kapsamı doğrulanmadı | GitHub App | Helm |
| Paperclip | E-posta/parola; ücretsiz kodda SSO doğrulanamadı | owner / admin / operator / viewer / member | Etkinlik günlüğü | GitHub (review botu) | Sunucu için Helm chart bulunamadı; K8s sandbox eklentisi alpha |
| Centaur | Derin incelenmedi | Principal, rol, grant | Olay kaydı | GitHub | Helm, 1Password örnekli |
| Aixle Flow | Google / Microsoft, belgeli | Şirket üyeliği | Derin incelenmedi | GitHub, Azure DevOps | Compose; üretim K8s manifestleri repoda yok |
| CodeAF | Parola; isteğe bağlı GitHub girişi | Sohbet rolleri ve kurum operatörü | Derin incelenmedi | GitHub | Helm, Terraform; EKS/AKS/GKE rehberi |
| uzi | OIDC (tek sağlayıcı) | Kullanıcı / admin | Sınırlı | GitHub, GitLab, Forgejo | Helm (cosign imzalı) |
| Agent Swarm | oauth2-proxy ile; yerleşik giriş yok | admin / requester / viewer; varsayılan herkes admin | auditor rolü; tam audit doğrulanmadı | GitHub, GitLab | Helm |
| DevBox | Bulunamadı | Bulunamadı | Bulunamadı | GitHub, GitLab | Helm |
| OpenHands (Agent Canvas) | Yok; Enterprise'da | Yok; Enterprise'da | Bulunamadı | GitHub ve diğer entegrasyonlar | Helm (deneysel) |
| AgentRail Software Factory | Hosted uygulamada | CODEOWNERS, görev ayrılığı | İşlem defteri | GitHub | Runner için K8s dosyası; tam chart yok |
| Open-Inspect | GitHub/e-posta tabanlı giriş | Workspace rolleri, ekipler | RBAC audit tabloları | GitHub, GitLab | Terraform, Cloudflare |

## Bakım

| Proje | Yıldız | Açılış | 90 gün commit | Katkıcı | En büyük pay | 10+ commit | Kararlı sürüm (90 gün) | Medyan PR süresi (saat) |
|---|---:|---|---:|---:|---:|---:|---:|---:|
| Optio | 1.164 | 2026-03-19 | 661 | 26 | %91 | 5 | 57 | 0,3 |
| Kelos | 373 | 2026-02-01 | 401 | 12 | %97 | 2 | 10 | 4,3 |
| Maku | 3 | 2026-09-29 | 956 | 1 | %100 | 1 | 97 | 0,6 |
| Moyai | 379 | 2026-09-30 | 5.316 | 14 | %42 | 8 | 100 | 1,1 |
| Scion | 2.247 | 2026-03-10 | 5.795 | 48 | %97 | 8 | 2 | 1,2 |
| Paperclip | 123.909 | 2026-03-02 | 6.228 | 100+ | %72 | 21 | 10 | 0,8 |
| Centaur | 1.505 | 2026-05-18 | 648 | 78 | %50 | 10 | 100 | 0,2 |
| Aixle Flow | 51 | 2026-08-05 | 793 | 18 | %69 | 8 | 53 | 0,4 |
| CodeAF | 985 | 2026-08-05 | 486 | 19 | %84 | 3 | 11 | 0,5 |
| uzi | 261 | 2026-08-27 | 2.335 | 8 | %98 | 3 | 9 | 3,9 |
| Agent Swarm | 1.263 | 2025-12-19 | 2.474 | 81 | %78 | 10 | 99 | 1,7 |
| DevBox | 351 | 2026-10-27 | 268 | 7 | %56 | 3 | 2 | 27,0 |
| OpenHands (Agent Canvas) | 96.183 | 2024-03-13 | 1.312 | 100+ | %11 | 47 | 39 | 11,9 |
| AgentRail Software Factory | 139 | 2026-11-22 | 1.853 | 31 | %84 | 9 | 1 | 19,0 |
| Open-Inspect | 3.596 | 2026-01-25 | 606 | 59 | %85 | 6 | 0 | 0,8 |

Bu tabloyu okurken:

- Çok commit ve çok sürüm tek başına iyi bakım değildir; hızlı değişen arayüz ve yükseltme yükü anlamına da gelir.
- Çok kısa PR süresi, bakımcının kendi PR'ını hemen birleştirdiğini gösterebilir; bağımsız review kanıtı değildir.
- "En büyük pay" yüksekse proje tek kişinin ayrılmasına karşı kırılgandır.

## Ağırlıklar değişirse

Yalnız ilk 10 listesindeki projeler arasında.

| Senaryo | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| Onaylı ağırlıklar | Optio (80,5) | Kelos (75,5) | Moyai (67) | Paperclip (66) |
| Eşit ağırlık | Optio (80) | Kelos (70) | Paperclip (68,3) | Moyai (63,3) |
| Bakım öncelikli | Optio (76,5) | Kelos (70) | Paperclip (69) | Moyai (65,5) |
| İzolasyon öncelikli | Kelos (79,5) | Optio (78) | Paperclip (69) | Moyai (68) |
| Yıldız öncelikli | Paperclip (75,5) | Optio (74,5) | Kelos (66,5) | Centaur (61) |
