# CodeAF

Açık modeller için kodlama aracı; "organization" kurulumu issue'dan PR üreten factory'yi ekibe açıyor.

- **Repo:** [Agent-Field/CodeAF](https://github.com/Agent-Field/CodeAF)
- **Lisans:** Apache-2.0
- **Puan:** 60,5 / 100
- **İlk 10 sırası:** 7
- **Sonuç:** Yerel veya açık model kullanan tek ekip için.

## Özellikler

| Konu | Bulgu |
|---|---|
| Kiracı modeli | Kurulum başına tek kurum; sohbetler sahibine ait, rolle paylaşılır |
| NetworkPolicy | Varsayılan açık |
| RuntimeClass (gVisor/Kata) | Bulunamadı |
| Kota / bütçe | Kişi ve kurum harcama takibi |
| SSO | Parola; isteğe bağlı GitHub girişi |
| Rol / yetki | Sohbet rolleri ve kurum operatörü |
| Audit | Derin incelenmedi |
| Yüksek erişilebilirlik | Yok: temel servisler tek kopya |
| Git platformu | GitHub |
| Kurulum | Helm, Terraform; EKS/AKS/GKE rehberi |

## Puan

| Ölçüt | Puan (0-5) | Ağırlık | Gerekçe |
|---|---:|---:|---|
| İzolasyon | 3 | 25 | Ağ politikası varsayılan açık ve sınırlar iyi belgelenmiş; ekip başına ayrı kurulum gerekir. |
| Kubernetes | 3 | 20 | Chart ve bulut rehberleri iyi. Beş servis tek kopya ve imajlar "restricted" Pod Security ile uyumsuz. |
| Bakım | 3 | 20 | Üç düzenli committer; pay bir kişide yoğun, proje "early preview". |
| Factory | 4 | 15 | SWE-AF issue'yu PR'a çeviriyor, PR-AF inceliyor. |
| Kurumsal | 2,5 | 15 | Rol ve harcama var; genel OIDC bulunamadı. |
| Topluluk | 2 | 5 | 200-999 yıldız. |

## Bakım verileri (2026-12-23)

| Yıldız | Fork | 90 günlük commit | İnsan katkıcı | En büyük katkıcı | 10+ commit yapan | 90 günde kararlı sürüm | Açık issue |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 985 | 126 | 486 | 19 | %84 | 3 | 11 | 325 |

En çok commit yapan insanlar: santoshkumarradha (2825), AbirAbbas (417), ZeroPoint95 (102), 7vignesh (7). Ayıklanan bot/ajan hesapları: claude, agentfield-bot.

Proje açılışı: 2026-08-05. Son sürüm: dev-20261222-392ab2258c6b (2026-12-23).

## Güçlü yanlar

- Kubernetes güvenlik belgesi açık ve ayrıntılı.
- Açık modellerle çalışmak üzere tasarlanmış.

## Riskler ve eksikler

- Proje kendini "early preview" olarak tanımlıyor.
- Yüksek erişilebilirlik yok.
- DNS çıkışı tüm çözümleyicilere açık; belge bunu sızıntı kanalı olarak not ediyor.

## Kaynaklar

İncelenen commit: `392ab2258c6b`

- [Genel bakış](https://github.com/Agent-Field/CodeAF/blob/392ab2258c6b8b85b45dddc5f2c3584800b45491/README.md)
- [Kurum modeli](https://github.com/Agent-Field/CodeAF/blob/392ab2258c6b8b85b45dddc5f2c3584800b45491/docs/organizations.md)
- [Kubernetes güvenliği ve tek kopya sınırı](https://github.com/Agent-Field/CodeAF/blob/392ab2258c6b8b85b45dddc5f2c3584800b45491/deploy/org/kubernetes/docs/security.md)
- [Kubernetes kurulumu](https://github.com/Agent-Field/CodeAF/blob/392ab2258c6b8b85b45dddc5f2c3584800b45491/deploy/org/kubernetes/README.md)
- [Ağ politikaları](https://github.com/Agent-Field/CodeAF/blob/392ab2258c6b8b85b45dddc5f2c3584800b45491/deploy/org/kubernetes/chart/templates/networkpolicies.yaml)
