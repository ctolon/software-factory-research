# Metodoloji

Veri tarihi: 2026-12-23.

## Kapsam ve lisans kuralı

"Hiçbir lisansa tabi olmayan" ifadesi, onayladığınız biçimde **izin verici açık kaynak lisans** (MIT, Apache-2.0, BSD ve benzeri) olarak uygulandı. Lisans dosyası olmayan bir repo özgür değildir: varsayılan telif hakkı geçerlidir ve kullanım izni yoktur.

Kiracılar şirket içi ekiplerdir, yani yarı güvenilir sayılır. Dış müşteriye hizmet verilecekse sonuçlar yeniden değerlendirilmelidir.

## Zorunlu ölçütler

1. İzin verici lisans. Özellikleri ücretli katmanda olan projelerde o özellikler puan almaz.
2. Arşivlenmemiş ve son 6 ayda commit almış.
3. Kendi altyapınızda, Kubernetes üzerinde çalışabiliyor.
4. İş kaydından pull request'e giden bir akış sunuyor.

İlk 10 listesi için ek ölçüt: 10 veya daha fazla commit yapmış **en az iki insan**. Bu ölçüt liste genişletilirken eklendi. Maku bu nedenle liste dışı.

Paperclip dördüncü ölçütü kısmen karşılıyor: görev ve review akışı var, hazır issue → PR hattı yok. Scion aynı eksik nedeniyle dışarıda; Paperclip'i içeride tutmak bir yorum kararıdır ([ayrıntı](06-ilk-10.md)). Centaur da genel amaçlı bir ajan; factory akışını siz tanımlarsınız.

OpenHands, Open-Inspect ve Scion zorunlu ölçütlerden birini karşılamıyor. Sık anıldıkları için karşılaştırma amacıyla puanlandılar; listeye aday değillerdi.

## Puanlama

Ağırlıklar proje incelemesi bitmeden, onaylanan planda belirlendi ve sonradan değiştirilmedi. Liste 10'a çıkarılırken tek bir puan düzeltildi: uzi'nin bakım puanı 3,5'ten 2,5'e indi, çünkü ikinci büyük "katkıcısı" projenin kendi bot hesabıydı (commit'leri `uzi-agent` imzalıyor).

| Ölçüt | Ağırlık | Neye bakıldı |
|---|---:|---|
| İzolasyon ve multi-tenancy | 25 | Kiracı modeli, namespace, NetworkPolicy, RuntimeClass, secret ayrımı, varsayılan ayarlar |
| Kubernetes | 20 | Helm/CRD, HA, yükseltme, kota |
| Bakım | 20 | Katkıcı dağılımı, sürüm düzeni, proje yaşı, CHANGELOG ve SECURITY.md |
| Factory yetkinliği | 15 | Tetikleyici, plan, review, CI döngüsü, onay kapısı |
| Kurumsal özellikler | 15 | SSO, rol, audit, bütçe, GitLab |
| Yıldız / topluluk | 5 | 50.000+ = 5, 10.000+ = 4, 1.000+ = 3, 200+ = 2, 20+ = 1, altı = 0 |

Yıldızın ağırlığı düşük, çünkü kaliteyi ve izolasyonu göstermiyor. En çok yıldızlı aday olan OpenHands'in ücretsiz sürümü tek kiracılı.

## Nasıl incelendi

- Havuz: [awesome-software-factories](https://github.com/varun1505/awesome-software-factories), GitHub aramaları, [re:cinq haritası](https://re-cinq.com/software-factory-map), [MightyBot](https://mightybot.ai/compare/best-open-source-diy-software-factories/) ve [Hashnode](https://hashnode.com/blog/ai-software-factory-tools) karşılaştırmaları. Son üçü kendi ürünü olan firmalara ait; yalnız aday bulmak için kullanıldı.
- Kısa liste sığ klonlandı; README, dokümantasyon, Helm şablonları ve ilgili kod okundu.

## Sınırlar

- **Hiçbir proje kurulup çalıştırılmadı.** Bulgular belge ve kod okumasına dayanır. Performans, kaçış testi ve yükseltme denenmedi.
- Bu makinede `helm` olmadığı için chart'lar render edilmedi.
- Puanlar uzman yorumudur. 3 puandan küçük farkları eşitlik sayın.
- "Bulunamadı" ifadesi, bakılan dosyalarda görülmediği anlamına gelir; yokluğun kanıtı değildir.
- Optio, Kelos, Maku ve Moyai daha derin incelendi. Diğerlerinde "derin incelenmedi" notları vardır.
- Katkıcı payı GitHub API'nin commit sayısından gelir, botlar ile `claude`, `desplega-bot` gibi ajan/servis hesapları ada bakılarak ayıklanmıştır. Yanlış sınıflanan hesap kalmış olabilir. İnsan hesabıyla atılan commit'lerde AI payı görünmez.
- Bu alan çok hızlı değişiyor; karar öncesi verileri yenileyin.
