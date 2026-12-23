# Aixle Flow

Kanban kartını Temporal iş akışına bağlayan, şirket ve proje kavramı olan kontrol düzlemi.

- **Repo:** [AixleHQ/flow](https://github.com/AixleHQ/flow)
- **Lisans:** Apache-2.0
- **Puan:** 60,5 / 100
- **İlk 10 sırası:** 6
- **Sonuç:** Resmî Helm chart çıkarsa yeniden değerlendirin.

## Özellikler

| Konu | Bulgu |
|---|---|
| Kiracı modeli | Şirket → proje; proje başına namespace |
| NetworkPolicy | Kod tarafından oluşturuluyor |
| RuntimeClass (gVisor/Kata) | Bulunamadı |
| Kota / bütçe | Oturum maliyeti; ResourceQuota izi kodda sınırlı |
| SSO | Google / Microsoft, belgeli |
| Rol / yetki | Şirket üyeliği |
| Audit | Derin incelenmedi |
| Yüksek erişilebilirlik | Doğrulanamadı |
| Git platformu | GitHub, Azure DevOps |
| Kurulum | Compose; üretim K8s manifestleri repoda yok |

## Puan

| Ölçüt | Puan (0-5) | Ağırlık | Gerekçe |
|---|---:|---:|---|
| İzolasyon | 3,5 | 25 | Veri modelinde gerçek multi-tenancy ve proje başına namespace var. |
| Kubernetes | 2 | 20 | Kubernetes çalışma zamanı kodu var, fakat README üretim manifestlerinin repoda olmadığını söylüyor. |
| Bakım | 2,5 | 20 | Kararlı sürüm sık; katkı büyük ölçüde tek kişiden. |
| Factory | 4,5 | 15 | Pano, DAG, onay kapısı ve maliyet takibi hazır. |
| Kurumsal | 3,5 | 15 | SSO belgeli. |
| Topluluk | 1 | 5 | 20-199 yıldız. |

## Bakım verileri (2026-12-23)

| Yıldız | Fork | 90 günlük commit | İnsan katkıcı | En büyük katkıcı | 10+ commit yapan | 90 günde kararlı sürüm | Açık issue |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 51 | 19 | 793 | 18 | %69 | 8 | 53 | 7 |

En çok commit yapan insanlar: artempartos (1349), NOX73 (388), dvislov (84), alex-astafyev (51). Ayıklanan bot/ajan hesapları: dependabot[bot], aixle-com[bot], claude.

Proje açılışı: 2026-08-05. Son sürüm: v2.4.0 (2026-12-23).

## Güçlü yanlar

- Kiracılık veri modeline en açık işlenmiş projelerden.

## Riskler ve eksikler

- Kubernetes kurulumunu sıfırdan yazmanız gerekir.
- Küçük topluluk.

## Kaynaklar

İncelenen commit: `15f80caf2512`

- [Üretim notu](https://github.com/AixleHQ/flow/blob/15f80caf2512571984ca24be57a7b3f8333193f6/README.md)
- [Multi-tenancy](https://github.com/AixleHQ/flow/blob/15f80caf2512571984ca24be57a7b3f8333193f6/ARCHITECTURE.md)
- [Kubernetes çalışma zamanı](https://github.com/AixleHQ/flow/blob/15f80caf2512571984ca24be57a7b3f8333193f6/app/services/container_runtime/kubernetes_runtime.rb)
- [SSO](https://github.com/AixleHQ/flow/blob/15f80caf2512571984ca24be57a7b3f8333193f6/docs/user-guide/configuring-sso.md)
