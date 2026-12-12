# NextAudit · Bağımsız kanıt incelemesi

[English](WORKFLOW.md) · [Türkçe](WORKFLOW.tr.md) · [Modül sayfası](../README.tr.md)

Önerilen iş akışı. Bu depo belge aşamasındadır; çalışan hizmeti, otomasyonu veya üretim dağıtımını doğrulamaz.

Belirli bir iddia ve sürümün kanıtını üreticisinden bağımsız incele. Olumlu denetim bulgusu proje onayı değildir.

![Bağımsız kanıt incelemesi](../assets/workflow.tr.svg)

## Adımlar

1. Denetim yetkisini ve bağımsızlığı doğrula. İnceleyeni çıktıyı üretenden ayır ve neyi inceleyebileceğini belirt.
2. İddiayı, kesin sürümü ve kanıt referanslarını tanımla. Kaynak izini kaydet ve tüm referansların aynı sürüme karşılık geldiğini doğrula.
3. Belgelenen kontrolü tekrarla ve önemli karşı kanıtı ara. Günlük kaydını bir olayın izi olarak ele al; insan faydası kanıtı sayma.
4. Bulguyu desteklendi, çürütüldü veya doğrulanmadı olarak sınıflandır. Gereksiz kişisel veri kopyalamadan gerekçeyi ve kontrol sınırını kaydet.
5. Bulguyu yetkili insanın değerlendirmesine sun. Denetim izini koru; sistem veya üretici kendi çıktısını onaylamaz.

## Durma koşulu

Kapsam, sürüm, kanıt veya inceleyen bağımsızlığı eksikse dur ya da doğrulanmadı olarak işaretle.

## Önerilen kabul kontrolleri

- Önceki sürümün kanıtı değişen sürümü doğrulamaz.
- Yalnızca üreticinin kanıtı bağımsızlık koşulunu karşılamaz.
- Eksik veya karşıt malzeme açıkça görünür ve sessizce onaya dönüşmez.

İncelenen kaynak: [`main` README](https://github.com/human-centered-computing/nextaudit/blob/fc098ae57eb3a5d68eefc4b7f4bc6f08dae1f8b8/README.md) · [NextHumanAI](https://github.com/human-centered-computing/nexthumanai/tree/main/Modules/NextAudit).
