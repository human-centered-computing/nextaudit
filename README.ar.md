[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# NextAudit

[سير العمل ومعايير القبول (بالإنجليزية)](docs/WORKFLOW.md)

**وحدة NextLife.**

![NextAudit · وحدة NextLife](assets/module-cover.webp)

## الدور في NextLife

يدقّق بصورة مستقلة في الأدلة والإصدارات المعنية، ولا يتخذ قرارات الموافقة.

### النطاق وتدابير الحماية

يفحص الإصدار المعني والأدلة الداعمة بصورة مستقلة عن مُعدّ العمل. ولا تُعامل الأدلة الناقصة أو القديمة على أنها مؤكدة.

![NextAudit · مخطط علاقات الوحدة](assets/module-relationships.shared.svg)

*يعرض المخطط علاقات التصميم، ولا يثبت وجود تكامل تشغيلي.*

## الوحدات ذات الصلة

- [NextLog](https://github.com/human-centered-computing/nextlog/blob/main/README.ar.md) · يسجل الأحداث التشغيلية والأمنية المصرّح بها. والسجل ليس دليلًا على تحقق منفعة للناس.
- [NextResult](https://github.com/human-centered-computing/nextresult/blob/main/README.ar.md) · يقيّم المنافع والأضرار التي تلحق بالناس استنادًا إلى الملاحظات والأدلة الأخرى.
- [NextReport](https://github.com/human-centered-computing/nextreport/blob/main/README.ar.md) · يعرض النتائج المعتمدة مع حماية التفاصيل الخاصة.
- [NextHumanAI](https://github.com/human-centered-computing/nextroadmap/blob/main/NextHumanAI/README.ar.md) · دعم متخصص مبني على NextAI ينظم الأدلة وينبّه إلى الثغرات أو التناقضات. لا يتخذ القرارات.
- [NextCouncil](https://github.com/human-centered-computing/nextcouncil/blob/main/README.ar.md) · يضع أشخاص مخوّلون القواعد الأخلاقية ويبتّون في الموافقة على المشاريع ضمن نطاق صلاحياتهم، ويسجل NextApproval قراراتهم.

## الوثائق الحالية

> يستند مستودع التوثيق العام هذا إلى مواصفات إطار العمل. يتطلب التنفيذ والإصدار والجاهزية التشغيلية مراجعة مستقلة. وتُحفظ المواد الأصلية وسجلها في إطار العمل.
>
> [المواصفات المصدرية](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextAudit/README.ar.md) · [التخطيط والتحليل](https://github.com/human-centered-computing/nextroadmap/tree/main/NextAudit)

> **معيار التوطين:** الإنجليزية هي اللغة المرجعية والافتراضية والاحتياطية؛ والألمانية والتركية والعربية ترجمات إلزامية قابلة للاختيار. يجوز الاحتفاظ باللغات الإضافية الموجودة. راجع [سياسة HCC](https://github.com/human-centered-computing/.github/blob/main/POLICIES.md#10-multilingual-and-universal-design).

## المستودع واعتماديات الوحدات

- **مستودع المنتج المستقل:** [NextAudit](https://github.com/human-centered-computing/nextaudit)
- [دليل مستودعات إطار العمل](https://github.com/human-centered-computing/nextlife-framework/blob/main/README.ar.md)

**الوحدات والمستودعات المرتبطة (مراجع تصميمية وليست دليلًا على تكامل عامل):**

- [NextContribution](https://github.com/human-centered-computing/nextcontribution) · [مواصفات إطار العمل](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextContribution/README.ar.md)
- [NextResult](https://github.com/human-centered-computing/nextresult) · [مواصفات إطار العمل](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextResult/README.ar.md)
- [NextLog](https://github.com/human-centered-computing/nextlog) · [مواصفات إطار العمل](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextLog/README.ar.md)
- [NextID](https://github.com/human-centered-computing/nextid) · [مواصفات إطار العمل](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextID/README.ar.md)
- [NextRole](https://github.com/human-centered-computing/nextrole) · [مواصفات إطار العمل](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextRole/README.ar.md)

## الغرض

NextAudit هو مساحة عمل تطبيق ضمن NextLife مخصصة لـتدقيق الأنشطة مع إمكانية كشف العبث والمساءلة ومسارات المراجعة.

## الهندسة المعمارية

تندرج هنا الإعدادات والواجهات والتكاملات الخاصة بالتطبيق. يجب أن تبقى مكونات Core المشتركة مفتوحة المصدر ذات إصدارات مستقلة وأن تتم الإشارة إليها عبر [دليل Core المركزي](https://github.com/human-centered-computing/nextlife-framework/blob/main/Core/README.md) بدلًا من نسخها إلى هذه الوحدة.

## العمل الحالي

يحتوي مستودع NextLife الشخصي على [مساحة عمل تطبيق NextAudit القائمة](https://github.com/muratdelen/NextLife/tree/main/apps/NextAudit). وهي مرجع للتقييم والترحيل لاحقًا؛ **لم يُنسخ كودها المصدري أو إعداداتها إلى هنا بعد**. راجع التبعيات والتراخيص والخصوصية والأسرار قبل أي ترحيل.

**الحالة:** هيكل توثيقي فقط؛ لا يحتوي هذا المستودع بعد على تنفيذ التطبيق المُرحّل.

## التكامل مع NextDeveloper

اجمع أدلة المراجعة والاختبار المستقلة للمراجعة المحددة من المصدر ونطاق المهمة والمنفذ والموافقة وقرار الإصدار. لا يجوز للمنفذ تعديل نتائج مراجعته أو اعتماد عمله بنفسه؛ احتفظ بمسارات تدقيق تراعي الخصوصية. التكامل مخطط له ولم يُنشر.
