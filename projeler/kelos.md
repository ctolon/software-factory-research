# Kelos

Ajan işlerini CRD olarak tanımlayan, Kubernetes denetleyicisi olarak çalışan çerçeve.

- **Repo:** [kelos-dev/kelos](https://github.com/kelos-dev/kelos)
- **Lisans:** Apache-2.0
- **Puan:** 75,5 / 100
- **İlk 10 sırası:** 2
- **Sonuç:** GitHub kullanan, Kubernetes ve GitOps bilen platform ekibi için en temiz izolasyon modeli.

## Özellikler

| Konu | Bulgu |
|---|---|
| Kiracı modeli | Namespace başına ekip; yetki Kubernetes RBAC ile |
| NetworkPolicy | Chart'ta yok, sizin eklemeniz gerekir |
| RuntimeClass (gVisor/Kata) | `podOverrides.runtimeClassName` |
| Kota / bütçe | Kubernetes ResourceQuota; günlük TaskBudget (USD/token) |
| SSO | Konsolda OIDC veya GitHub |
| Rol / yetki | Namespace üyeliği, SubjectAccessReview |
| Audit | Konsol yetki olayları + Kubernetes audit |
| Yüksek erişilebilirlik | Lider seçimi, replika ve PDB desteği |
| Git platformu | Yalnız GitHub/GHES; kodda GitLab yok |
| Kurulum | Helm / CLI, cert-manager gerekir |

## Puan

| Ölçüt | Puan (0-5) | Ağırlık | Gerekçe |
|---|---:|---:|---|
| İzolasyon | 4,5 | 25 | Kiracı sınırı Kubernetes'in kendi namespace ve RBAC sınırı; en doğrudan model. NetworkPolicy ve pod kısıtlarını siz eklersiniz. |
| Kubernetes | 5 | 20 | CRD, denetleyici, HA, namespace kapsamlı kurulum: tamamen yerel tasarım. |
| Bakım | 2,5 | 20 | Düzenli sürüm ve e2e CI var; fakat katkının neredeyse tamamı tek kişiden ve SECURITY.md yok. |
| Factory | 3,5 | 15 | Issue/Jira/Linear/cron tetikleyicileri ve TaskPipeline var; hazır pano ve onay akışı sınırlı. |
| Kurumsal | 3,5 | 15 | OIDC ve namespace rolleri var; GitLab yok, bütçe yalnız günlük. |
| Topluluk | 2 | 5 | 200-999 yıldız. |

## Bakım verileri (2026-12-23)

| Yıldız | Fork | 90 günlük commit | İnsan katkıcı | En büyük katkıcı | 10+ commit yapan | 90 günde kararlı sürüm | Açık issue |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 373 | 49 | 401 | 12 | %97 | 2 | 10 | 103 |

En çok commit yapan insanlar: gjkim42 (2147), knechtionscoding (47), scottt732 (7), stearz (3). Ayıklanan bot/ajan hesapları: kelos-bot[bot].

Proje açılışı: 2026-02-01. Son sürüm: v0.67.0 (2026-12-20).

## Güçlü yanlar

- GitOps, kota, PSA, Kyverno ve mevcut izleme araçlarıyla doğal çalışır.
- Kiracı eklemek, namespace ve RoleBinding eklemektir.
- `watchNamespaces` ile küme genelinde yetki vermeden kurulabilir.

## Riskler ve eksikler

- Bakım neredeyse tamamen tek kişiye bağlı.
- `watchNamespaces` listesi verilince webhook, Slack ve gateway sunucuları kullanılamaz; polling ve cron kalır.
- Task yazabilen kişi service account ve güvenlik bağlamı seçebilir; admission politikası şart.
- Denetleyici, izlediği namespace'lerde Secret okur. Telemetri varsayılan açık.
- GitLab kullanan kurum için uygun değil.

## Kaynaklar

İncelenen commit: `7091ec1ed685`

- [Chart: HA, namespace kapsamı, OIDC](https://github.com/kelos-dev/kelos/blob/7091ec1ed6857c3bcde2c48e076bee80c520fda6/internal/manifests/charts/kelos/README.md)
- [CRD ve konsol referansı](https://github.com/kelos-dev/kelos/blob/7091ec1ed6857c3bcde2c48e076bee80c520fda6/docs/reference.md)
- [RBAC şablonu](https://github.com/kelos-dev/kelos/blob/7091ec1ed6857c3bcde2c48e076bee80c520fda6/internal/manifests/charts/kelos/templates/rbac.yaml)
- [Varsayılan değerler](https://github.com/kelos-dev/kelos/blob/7091ec1ed6857c3bcde2c48e076bee80c520fda6/internal/manifests/charts/kelos/values.yaml)
- [Entegrasyonlar](https://github.com/kelos-dev/kelos/blob/7091ec1ed6857c3bcde2c48e076bee80c520fda6/docs/integration.md)
- [Bütçe denetimi kodu](https://github.com/kelos-dev/kelos/blob/7091ec1ed6857c3bcde2c48e076bee80c520fda6/internal/controller/task_budget_admission.go)
