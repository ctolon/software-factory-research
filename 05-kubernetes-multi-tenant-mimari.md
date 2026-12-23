# Kubernetes multi-tenant mimarisi

Şirket içi, yarı güvenilir ekipler için. Dış müşterilere hizmet verilecekse her müşteriye ayrı kontrol düzlemi veya küme ve microVM kullanın.

Aşağıdaki örnekler **kurulup denenmedi**. Anahtarlar incelenen sürümlerdeki chart'lardan alındı; kurmadan önce kendi sürümünüzle karşılaştırın.

## Hedef yapı

```mermaid
flowchart TB
  U[Ekipler] --> SSO[OIDC / Active Directory]
  SSO --> CP[Factory kontrol düzlemi]
  G[GitHub / GitLab] <--> CP
  CP --> A
  CP --> B
  subgraph A[Ekip A sınırı]
    PA[Ajan pod'u<br/>gVisor veya Kata]
  end
  subgraph B[Ekip B sınırı]
    PB[Ajan pod'u<br/>gVisor veya Kata]
  end
  PA --> E[Çıkış denetimi]
  PB --> E
  E --> L[LLM gateway<br/>ekip anahtarı ve bütçe]
  E --> G
  CP --> DB[(PostgreSQL)]
```

## İzolasyon katmanları

| Katman | Araç | Neyi önler |
|---|---|---|
| Kimlik | OIDC, ekip rolleri | Yetkisiz erişim |
| Kiracı sınırı | Namespace; hassas ekipte [vCluster](https://github.com/loft-sh/vcluster) veya ayrı kurulum | Ekiplerin birbirinin kaynağını görmesi |
| Çalışma zamanı | [gVisor](https://github.com/google/gvisor) veya [Kata](https://github.com/kata-containers/kata-containers) | Ajan kodunun düğüm çekirdeğine erişmesi |
| Ağ | NetworkPolicy; alan adı bazlı kural için destekleyen bir CNI | Veri sızdırma, metadata erişimi |
| Admission | Pod Security, ValidatingAdmissionPolicy veya Kyverno | Yetkili pod, keyfi service account |
| Kaynak | ResourceQuota, LimitRange, isteğe bağlı [Kueue](https://github.com/kubernetes-sigs/kueue) | Bir ekibin kümeyi doldurması |
| Secret | Ekip başına kısa ömürlü, dar kapsamlı kimlik bilgisi | Bir sızıntının yayılması |
| LLM | Gateway'de ekip anahtarı ve bütçe | Maliyet patlaması |
| Git | Branch koruması, zorunlu review | Ajanın doğrudan ana dala yazması |

Namespace tek başına çekirdek izolasyonu sağlamaz. vCluster da kontrol düzlemini ayırır, pod'lar aynı düğümde çalışabilir; ikisini de gVisor veya Kata ile birlikte kullanın.

Tamamlayıcı araçların lisansı da kontrol edilmeli: LiteLLM'in `enterprise/` klasörü MIT dışında. Yalnız MIT kısmındaki özelliklere güvenin.

## Optio örneği

```yaml
networkPolicy:
  enabled: true
agent:
  podScope: run
  runtimeClassName: gvisor
agentPolicy:
  builtInRules: true
sharedGitToken:
  restricted: true
resourceQuota:
  enabled: true
api:
  replicas: 2
  pdb:
    enabled: true
```

Ek olarak:

- `workspaces.creation` varsayılanı `everyone`; kurum politikanıza göre kısıtlayın.
- `networkPolicy.agentEgress` boşken ajanlar genel 443 ve 80 adreslerine çıkabilir. İzin listesini doldurun.
- Üretimde dış PostgreSQL ve Redis kullanın.
- `podScope: run` ayarı interaktif oturumları ve kalıcı ajanları etkilemez.
- Workspace ayrımı uygulama düzeyindedir. Birbirini hiç görmemesi gereken ekipler için ayrı kurulum yapın.

## Kelos örneği

```yaml
watchNamespaces: [team-a, team-b]
admissionWebhooks:
  enabled: true
telemetry:
  enabled: false
controller:
  replicas: 2
```

CRD'leri platform yöneticisi önceden kurar. Bu kapsamda webhook, Slack ve gateway sunucuları kullanılamaz.

Her ekip namespace'i için başlangıç politikası:

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: team-a
  labels:
    pod-security.kubernetes.io/enforce: restricted
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny
  namespace: team-a
spec:
  podSelector: {}
  policyTypes: [Ingress, Egress]
  egress:
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
          podSelector:
            matchLabels:
              k8s-app: kube-dns
      ports:
        - {protocol: UDP, port: 53}
        - {protocol: TCP, port: 53}
---
apiVersion: v1
kind: ResourceQuota
metadata:
  name: team-a
  namespace: team-a
spec:
  hard:
    pods: "20"
    requests.cpu: "20"
    requests.memory: 64Gi
```

Bu politika DNS dışındaki tüm çıkışı kapatır. Git, LLM gateway, paket deposu ve Kelos'un ihtiyaç duyduğu küme içi hedefleri siz eklemelisiniz. Kelos pod'larının "restricted" düzeyinde çalışması için `podOverrides` güvenlik ayarları gerekebilir.

Admission kuralı şunları zorunlu kılmalı:

- `runtimeClassName: gvisor` (veya Kata)
- yalnız izin verilen service account
- onaylı imaj deposu
- yetkili konteyner ve `hostPath` yasağı

## Moyai örneği

```yaml
networkPolicy:
  enabled: true
  sandbox:
    enabled: true
autoscaling:
  enabled: true
  minReplicas: 2
```

- Birden fazla kopya için depolama `local` olmamalı; `s3` veya `postgres` kullanın.
- `networkPolicy.sandbox.namespace` ve `podSelector` değerlerini kendi sandbox pod'larınıza göre doldurun.
- Ekip sandbox'ında `runtimeClassName: gvisor` ve çıkış izin listesini ayarlayın.
- Ekip ayrımı uygulama düzeyindedir. Hassas ekiplere ayrı kurulum yapın.

## Maku örneği (liste dışı, tek committer)

- Ekip başına ayrı release, namespace, veritabanı ve GitHub App.
- RuntimeClass ve agentgateway denetleyicisini kümede yalnız bir kurulum oluştursun.
- gVisor düğümleri ve PostgreSQL 16+ hazır olsun. Pilotun tek kopya veritabanını üretimde kullanmayın.
- Merge politikasını `shadow` modda tutun.

## İşletme

- Chart, imaj ve CRD sürümünü sabitleyin; imajları kendi deponuza alın.
- Yükseltmeyi önce test kümesinde yapın, veritabanı geri dönüşünü deneyin.
- Kaynak kodun fork'unu tutun; güvenlik duyurularını izleyecek kişi belirleyin.
- Çıkışı kolaylaştırın: iş kaydı ve kod GitHub/GitLab'da kalsın, promptlar ve ayarlar Git'te dursun.
