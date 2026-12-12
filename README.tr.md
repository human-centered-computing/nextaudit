[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# NextAudit

[İş akışı ve kabul kontrolleri](docs/WORKFLOW.tr.md)

**NextLife modülü.**

![NextAudit: Bağımsız kanıt doğrulama](assets/module-cover.webp)

## NextLife’taki görevi

Kanıtı ve ilgili sürümü bağımsız olarak doğrular; onay kararı vermez.

### Kapsam ve güvenceler

İlgili sürümü ve dayanakları, işi hazırlayan taraftan bağımsız olarak inceler. Eksik veya güncelliğini yitirmiş kanıtı doğrulanmış saymaz.

## İlgili modüller

- [NextLog](https://github.com/human-centered-computing/nextlog/blob/main/README.tr.md) · İzin verilen işlem ve güvenlik olaylarını kaydeder. Kayıt, tek başına insan faydasının kanıtı değildir.
- [NextResult](https://github.com/human-centered-computing/nextresult/blob/main/README.tr.md) · Geri bildirim ve diğer kanıtlarla insanlara sağlanan faydayı ve olası zararları değerlendirir.
- [NextReport](https://github.com/human-centered-computing/nextreport/blob/main/README.tr.md) · Paylaşımı onaylanmış bulguları, özel ayrıntıları koruyarak raporlar.
- [NextHumanAI](https://github.com/human-centered-computing/nextroadmap/blob/main/NextHumanAI/README.tr.md) · NextAI üzerine kurulan uzman destek modülüdür. Kanıtları düzenler, eksikleri ve çelişkileri işaretler; karar vermez.
- [NextCouncil](https://github.com/human-centered-computing/nextcouncil/blob/main/README.tr.md) · Yetkili kurul üyeleri etik kuralları belirler ve yetkileri kapsamındaki projeler hakkında onay kararı verir. NextApproval bu kararları kaydeder.

## Mevcut dokümantasyon

> Bu herkese açık belge deposu Framework tanımına dayanır. Geliştirme, sürüm ve işletim hazırlığı ayrı inceleme gerektirir. Asıl Framework malzemesi ve geçmişi korunur.
>
> [Kaynak tanım](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextAudit/README.tr.md) · [Planlama ve analiz](https://github.com/human-centered-computing/nextroadmap/tree/main/NextAudit)

> **Yerelleştirme standardı:** İngilizce esas, varsayılan ve yedek dildir; Almanca, Türkçe ve Arapça zorunlu seçilebilir çevirilerdir. Mevcut ek diller korunabilir. Bkz. [HCC politikası](https://github.com/human-centered-computing/.github/blob/main/POLICIES.md#10-multilingual-and-universal-design).

## NextLife içindeki konumu

![NextAudit: Bağımsız kanıt doğrulama. Doğrulanmış bulgular.](assets/module-relationships.tr.svg)

## Depo ve modül bağımlılıkları

- **Bağımsız ürün deposu:** [NextAudit](https://github.com/human-centered-computing/nextaudit)
- [Framework depo kataloğu](https://github.com/human-centered-computing/nextlife-framework/blob/main/README.tr.md)

**İlgili modüller ve depolar (tasarım bağlantılarıdır; çalışan entegrasyon kanıtı değildir):**

- [NextContribution](https://github.com/human-centered-computing/nextcontribution) · [Framework tanımı](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextContribution/README.tr.md)
- [NextResult](https://github.com/human-centered-computing/nextresult) · [Framework tanımı](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextResult/README.tr.md)
- [NextLog](https://github.com/human-centered-computing/nextlog) · [Framework tanımı](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextLog/README.tr.md)
- [NextID](https://github.com/human-centered-computing/nextid) · [Framework tanımı](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextID/README.tr.md)
- [NextRole](https://github.com/human-centered-computing/nextrole) · [Framework tanımı](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextRole/README.tr.md)

## Amaç

NextAudit, NextLife platformunda i̇şlem denetimi, hesap verebilirlik ve incelenebilir kayıt geçmişi için planlanan uygulama çalışma alanıdır.

## Mimari

Uygulamaya özgü ayarlar, arayüzler ve entegrasyonlar burada bulunur. Ortak açık kaynak Core bileşenlerini buraya kopyalamak yerine [merkezî Core kataloğundan](https://github.com/human-centered-computing/nextlife-framework/blob/main/Core/README.tr.md) sürümleri belirlenerek kullanırız.

## Mevcut çalışma

Kişisel NextLife deposunda [mevcut NextAudit uygulama klasörü](https://github.com/muratdelen/NextLife/tree/main/apps/NextAudit) bulunuyor. Bu bağlantı ileride inceleme ve uyarlama için referanstır; **kaynak kodlar ve yapılandırmalar bu depoya henüz aktarılmadı**. Taşımadan önce bağımlılıklar, lisanslar, gizlilik ve sır niteliğindeki veriler gözden geçirilmelidir.

**Durum:** Yalnızca başlangıç dokümantasyonu; uygulama kodunun aktarımı yapılmadı.

## NextDeveloper entegrasyonu

Bağımsız inceleme ve test kanıtları, ilgili kod sürümü, görev kapsamı, aktör, onay ve yayın kararıyla ilişkilendirilir. Üreten aktör kendi denetim sonucunu değiştiremez veya işini onaylayamaz; gizliliği gözeten denetim izi tutulur. Entegrasyon henüz planlamadır.
