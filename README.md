# Açık kaynak AI software factory araştırması

Veri tarihi: 2026-12-23. Hedef: şirket içi ekiplere Kubernetes üzerinde izole, ücretsiz ve izin verici lisanslı bir AI software factory seçmek.

## Sonuç

**Tek başına "enterprise ready, multi-tenant ve izole" şartını kutudan çıktığı gibi karşılayan bir proje bulamadım.** En iyi 10 ürün, hepsinde en az iki düzenli insan committer var (10+ commit):

| Sıra | Proje | Puan | Yıldız | Düzenli committer | En büyük pay | Ne için |
|---:|---|---:|---:|---:|---:|---|
| 1 | [Optio](projeler/optio.md) (MIT) | 80,5 | 1.164 | 5 | %91 | Hazır arayüz, SSO, audit, bütçe, GitLab |
| 2 | [Kelos](projeler/kelos.md) (Apache-2.0) | 75,5 | 373 | 2 | %97 | GitHub + GitOps kullanan platform ekibi |
| 3 | [Moyai](projeler/moyai.md) (MIT) | 67 | 379 | 8 | %42 | SSO ve dengeli bakımcı ekibi |
| 4 | [Paperclip](projeler/paperclip.md) (MIT) | 66 | 123.909 | 21 | %72 | Kiracı başına namespace, geniş topluluk |
| 5 | [Centaur](projeler/centaur.md) (Apache-2.0 veya MIT) | 61 | 1.505 | 10 | %50 | Factory akışını kendisi kuracak ekip |
| 6 | [Aixle Flow](projeler/aixle-flow.md) (Apache-2.0) | 60,5 | 51 | 8 | %69 | Aşamalı factory hattı |
| 7 | [CodeAF](projeler/codeaf.md) (Apache-2.0) | 60,5 | 985 | 3 | %84 | Açık/yerel model kullanan tek ekip |
| 8 | [uzi](projeler/uzi.md) (MIT) | 59,5 | 261 | 3 | %98 | Tek ekipte güçlü issue → PR akışı |
| 9 | [Agent Swarm](projeler/agent-swarm.md) (MIT) | 58 | 1.263 | 10 | %78 | Tek ekipte geniş otomasyon |
| 10 | [DevBox](projeler/devbox.md) (MIT) | 56,5 | 351 | 3 | %56 | Tek ekipte hızlı deneme |

**Önerim:** Optio ile pilot yapın. Ekipleriniz yalnız GitHub kullanıyorsa ve namespace tabanlı ayrımı tercih ediyorsanız Kelos'u aynı pilotta yanına koyun. Committer dağılımı sizin için her şeyden önemliyse Moyai ile başlayın.

**İlk iki sırada committer sayısı yanıltmasın.** Optio'da commit'lerin %91'i, Kelos'ta %97'si tek kişiden geliyor. Ölçütü geçiyorlar ama bağımlılık sürüyor.

**Üçüncü sıra kesin değil.** Moyai ile Paperclip arasında 1 puan var; beş ağırlık senaryosunun üçünde Paperclip üçüncü, birinde birinci. Önceki üçüncü Maku (68,5 puan) tek committer'ı olduğu için listeden çıktı.

Ayrıntı: [04-ilk-3.md](04-ilk-3.md) ve [06-ilk-10.md](06-ilk-10.md).

## Bilmeniz gereken üç şey

1. **Yıldız sayısı burada yanıltıyor.** 96 bin yıldızlı OpenHands'in Helm belgesi ücretsiz sürümü "unauthenticated, single-tenant" diye tanımlıyor. SSO, RBAC ve multi-tenancy ücretli sürümde.
2. **Projeler genç.** İlk üçün hepsi 2026'da açıldı. Kurumsal kullanım için sürüm sabitleme, fork ve çıkış planı şart.
3. **İzolasyonu sizin tamamlamanız gerekiyor.** gVisor/Kata, varsayılan reddeden ağ politikası, kota ve admission kuralları için [mimari belgesine](05-kubernetes-multi-tenant-mimari.md) bakın.

## Dosyalar

| Dosya | İçerik |
|---|---|
| [01-metodoloji.md](01-metodoloji.md) | Lisans kuralı, puanlama, sınırlar |
| [02-aday-havuzu.md](02-aday-havuzu.md) | Taranan projeler ve eleme nedenleri |
| [03-karsilastirma.md](03-karsilastirma.md) | Puanlar, özellikler, bakım, duyarlılık |
| [04-ilk-3.md](04-ilk-3.md) | Seçim gerekçesi, riskler, pilot planı |
| [05-kubernetes-multi-tenant-mimari.md](05-kubernetes-multi-tenant-mimari.md) | Kiracı izolasyonu ve örnek ayarlar |
| [06-ilk-10.md](06-ilk-10.md) | 10 ürün, committer dağılımı, kıl payı kalanlar |
| [projeler/](projeler/) | 15 proje incelemesi |
| [data/](data/) | Ham veriler (CSV) |

Bulgular belge ve kod okumasına dayanır; **hiçbir proje kurulup test edilmedi.**
