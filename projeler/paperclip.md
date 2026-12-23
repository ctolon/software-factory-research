# Paperclip

Ajan ekiplerini şirket, görev, bütçe ve onay yapısıyla yöneten kontrol düzlemi.

- **Repo:** [paperclipai/paperclip](https://github.com/paperclipai/paperclip)
- **Lisans:** MIT
- **Puan:** 66 / 100
- **İlk 10 sırası:** 4
- **Sonuç:** Namespace izolasyonu ve geniş topluluk isteyen, factory akışını kendisi tanımlayacak ekip için.

## Özellikler

| Konu | Bulgu |
|---|---|
| Kiracı modeli | Şirket başına veri kapsamı ve ayrı Kubernetes namespace |
| NetworkPolicy | Eklenti varsayılan reddeden politika oluşturuyor |
| RuntimeClass (gVisor/Kata) | Ayarla (`runtimeClassName`) |
| Kota / bütçe | Namespace başına ResourceQuota ve LimitRange; ajan bütçesi |
| SSO | E-posta/parola; ücretsiz kodda SSO doğrulanamadı |
| Rol / yetki | owner / admin / operator / viewer / member |
| Audit | Etkinlik günlüğü |
| Yüksek erişilebilirlik | Doğrulanamadı |
| Git platformu | GitHub (review botu) |
| Kurulum | Sunucu için Helm chart bulunamadı; K8s sandbox eklentisi alpha |

## Puan

| Ölçüt | Puan (0-5) | Ağırlık | Gerekçe |
|---|---:|---:|---|
| İzolasyon | 4 | 25 | Kod, şirket başına namespace, Role, kota ve ağ politikası kuruyor. Eklenti alpha. |
| Kubernetes | 2,5 | 20 | Ajanlar Kubernetes'te çalışıyor; sunucunun kendi manifestini siz yazarsınız. |
| Bakım | 4 | 20 | Geniş katkıcı tabanı ve düzenli sürüm; yine de katkının çoğu tek kişiden. |
| Factory | 2,5 | 15 | Görev, onay ve review güçlü; proje kendini "pull request değil iş hedefi" yöneticisi olarak tanıtıyor. |
| Kurumsal | 2,5 | 15 | Rol ve etkinlik günlüğü var; SSO doğrulanamadı. |
| Topluluk | 5 | 5 | 50.000+ yıldız. |

## Bakım verileri (2026-12-23)

| Yıldız | Fork | 90 günlük commit | İnsan katkıcı | En büyük katkıcı | 10+ commit yapan | 90 günde kararlı sürüm | Açık issue |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 123.909 | 20.690 | 6.228 | 100+ | %72 | 21 | 10 | 4.523 |

En çok commit yapan insanlar: cryppadotta (7134), devinfoley (1296), nickyleach (677), scotttong (119). Ayıklanan bot/ajan hesapları: dependabot[bot], paperclipbugbot, github-actions[bot], commitperclip[bot], paperclip-lockfile-bot[bot].

Proje açılışı: 2026-03-02. Son sürüm: v2026.1221.0 (2026-12-22).

## Güçlü yanlar

- Kiracı başına namespace, kota ve ağ politikasını kendisi kuran ender projelerden.
- Çok sayıda düzenli committer.

## Riskler ve eksikler

- Kubernetes eklentisi alpha ve bağımlı olduğu CRD `v1alpha1`.
- Hazır issue → PR hattı değil; akışı görev ve ajan talimatlarıyla kurarsınız.
- README'deki SSO ifadesinin ücretsiz sürümü kapsadığı doğrulanamadı.

## Kaynaklar

İncelenen commit: `0b890e47c85e`

- [Genel bakış](https://github.com/paperclipai/paperclip/blob/0b890e47c85ebbe20380078b9a2bfa1511c6fda8/README.md)
- [Kubernetes eklentisi](https://github.com/paperclipai/paperclip/blob/0b890e47c85ebbe20380078b9a2bfa1511c6fda8/packages/plugins/sandbox-providers/kubernetes/README.md)
- [Kiracı oluşturma kodu](https://github.com/paperclipai/paperclip/blob/0b890e47c85ebbe20380078b9a2bfa1511c6fda8/packages/plugins/sandbox-providers/kubernetes/src/tenant-orchestrator.ts)
- [Dağıtım modları](https://github.com/paperclipai/paperclip/blob/0b890e47c85ebbe20380078b9a2bfa1511c6fda8/docs/deploy/deployment-modes.md)
- [Etkinlik günlüğü](https://github.com/paperclipai/paperclip/blob/0b890e47c85ebbe20380078b9a2bfa1511c6fda8/docs/guides/board-operator/activity-log.md)
- [Kimlik doğrulama kodu](https://github.com/paperclipai/paperclip/blob/0b890e47c85ebbe20380078b9a2bfa1511c6fda8/server/src/auth/better-auth.ts)
