# Agent Swarm

Lider ajanın Slack, GitHub, Linear vb. kaynaklardan gelen işi uzman worker'lara dağıttığı platform.

- **Repo:** [desplega-ai/agent-swarm](https://github.com/desplega-ai/agent-swarm)
- **Lisans:** MIT
- **Puan:** 58 / 100
- **İlk 10 sırası:** 9
- **Sonuç:** Tek ekipte zengin otomasyon için; ortak kurumsal platform olarak değil.

## Özellikler

| Konu | Bulgu |
|---|---|
| Kiracı modeli | Tek kurulum; kiracı kavramı bulunamadı |
| NetworkPolicy | Chart'ta yok |
| RuntimeClass (gVisor/Kata) | Yalnız API pod'u için ayar görüldü |
| Kota / bütçe | Bulunamadı |
| SSO | oauth2-proxy ile; yerleşik giriş yok |
| Rol / yetki | admin / requester / viewer; varsayılan herkes admin |
| Audit | auditor rolü; tam audit doğrulanmadı |
| Yüksek erişilebilirlik | Yok: SQLite nedeniyle tek API kopyası |
| Git platformu | GitHub, GitLab |
| Kurulum | Helm |

## Puan

| Ölçüt | Puan (0-5) | Ağırlık | Gerekçe |
|---|---:|---:|---|
| İzolasyon | 1,5 | 25 | Ortak hafıza ve ortak kontrol düzlemi; ağ politikası chart'ta yok. |
| Kubernetes | 3 | 20 | Chart var, ancak API kopyası 1'e sabit. |
| Bakım | 4 | 20 | On düzenli insan committer, sık sürüm, CHANGELOG ve SECURITY.md. |
| Factory | 4,5 | 15 | İş akışı DAG'ları, onay kapıları ve geniş tetikleyiciler. |
| Kurumsal | 2 | 15 | SSO yalnız proxy ile; basit modda herkes operatör anahtarını paylaşıyor. |
| Topluluk | 3 | 5 | 1.000-9.999 yıldız. |

## Bakım verileri (2026-12-23)

| Yıldız | Fork | 90 günlük commit | İnsan katkıcı | En büyük katkıcı | 10+ commit yapan | 90 günde kararlı sürüm | Açık issue |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 1.263 | 217 | 2.474 | 81 | %78 | 10 | 99 | 32 |

En çok commit yapan insanlar: tarasyarema (1310), ZedingZhang (117), fuvidani (50), marcelpallares (14). Ayıklanan bot/ajan hesapları: desplega-bot, capchase-bot, dependabot[bot], claude, reveri-bot.

Proje açılışı: 2025-12-19. Son sürüm: v2.24.0 (2026-12-23).

## Güçlü yanlar

- İyi dağılmış ekip ve yüksek hareketlilik.
- İş akışı ve entegrasyon yelpazesi geniş.

## Riskler ve eksikler

- Çok ekipli izolasyon için ekip başına ayrı kurulum gerekir.
- Yeni kullanıcılar varsayılan admin; rol ataması elle yapılmalı.

## Kaynaklar

İncelenen commit: `385e4f7fae2d`

- [Genel bakış](https://github.com/desplega-ai/agent-swarm/blob/385e4f7fae2d93d0f04d4b9d466ff0cff2a411ac/README.md)
- [SSO seçenekleri ve roller](https://github.com/desplega-ai/agent-swarm/blob/385e4f7fae2d93d0f04d4b9d466ff0cff2a411ac/docs-site/content/docs/%28documentation%29/guides/self-hosted-sso.mdx)
- [Kubernetes rehberi](https://github.com/desplega-ai/agent-swarm/blob/385e4f7fae2d93d0f04d4b9d466ff0cff2a411ac/docs-site/content/docs/%28documentation%29/guides/kubernetes.mdx)
- [Tek kopya sınırı](https://github.com/desplega-ai/agent-swarm/blob/385e4f7fae2d93d0f04d4b9d466ff0cff2a411ac/charts/agent-swarm/values.yaml)
