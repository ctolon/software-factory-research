# AgentRail Software Factory

PR'ları ağsız temiz konteynerde yeniden doğrulayan, onay odaklı factory.

- **Repo:** [agentrail-co/software-factory](https://github.com/agentrail-co/software-factory)
- **Lisans:** Apache-2.0
- **Puan:** 50 / 100
- **İlk 10 sırası:** liste dışı
- **Sonuç:** Doğrulama kapısı olarak izleyin; platform olarak erken.

## Özellikler

| Konu | Bulgu |
|---|---|
| Kiracı modeli | Workspace; PostgreSQL RLS |
| NetworkPolicy | Doğrulama ağsız konteynerde |
| RuntimeClass (gVisor/Kata) | Derin incelenmedi |
| Kota / bütçe | Token/USD sınırı |
| SSO | Hosted uygulamada |
| Rol / yetki | CODEOWNERS, görev ayrılığı |
| Audit | İşlem defteri |
| Yüksek erişilebilirlik | Doğrulanamadı |
| Git platformu | GitHub |
| Kurulum | Runner için K8s dosyası; tam chart yok |

## Puan

| Ölçüt | Puan (0-5) | Ağırlık | Gerekçe |
|---|---:|---:|---|
| İzolasyon | 2,5 | 25 | Tasarım güçlü, ama hosted sürümde gerçek yürütücü bağlı değil. |
| Kubernetes | 1,5 | 20 | Yalnız runner deployment ve sandbox paketi var. |
| Bakım | 2 | 20 | Yaklaşık bir aylık proje, tek kararlı sürüm. |
| Factory | 4 | 15 | Kapılar ve onay modeli çok iyi. |
| Kurumsal | 3,5 | 15 | Yönetişim özellikleri geniş, canlı kanıtı sınırlı. |
| Topluluk | 1 | 5 | 20-199 yıldız. |

## Bakım verileri (2026-12-23)

| Yıldız | Fork | 90 günlük commit | İnsan katkıcı | En büyük katkıcı | 10+ commit yapan | 90 günde kararlı sürüm | Açık issue |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 139 | 47 | 1.853 | 31 | %84 | 9 | 1 | 52 |

En çok commit yapan insanlar: GoyalSidhant (1547), rajharsh81070 (102), Teja-ManiKumar (24), thisisanubhav (22). Ayıklanan bot/ajan hesapları: yok.

Proje açılışı: 2026-11-22. Son sürüm: v0.2.1 (2026-12-13).

## Güçlü yanlar

- Doğrulama modeli incelenenlerin en katılarından.
- Başka factory'nin ürettiği PR'ları denetlemek için tek başına kullanılabilir.

## Riskler ve eksikler

- Multi-tenant hosted sunucu varsayılan olarak simüle yürütücüyle açılıyor.
- Çok yeni.

## Kaynaklar

İncelenen commit: `96e2d64894ea`

- [Genel bakış](https://github.com/agentrail-co/software-factory/blob/96e2d64894ea50605ad201fb00d0d1211c94ce0c/README.md)
- [Hosted yürütücü sınırı](https://github.com/agentrail-co/software-factory/blob/96e2d64894ea50605ad201fb00d0d1211c94ce0c/docs/deploy-render.md)
- [Güvenlik modeli](https://github.com/agentrail-co/software-factory/blob/96e2d64894ea50605ad201fb00d0d1211c94ce0c/docs/security-model.md)
