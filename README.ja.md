[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# NextAudit

[ワークフローと受入確認（英語）](docs/WORKFLOW.md)

**NextLifeモジュール.**

![NextAudit · NextLifeモジュール](assets/module-cover.webp)

## NextLifeにおける役割

証拠と対象の正確な改訂版を独立して検証する。承認の可否は決めない。

### 適用範囲と保護措置

作成者とは独立して、対象バージョンと裏づけとなる証拠を確認する。欠落した証拠や古くなった証拠を検証済みとして扱ってはならない。

![NextAudit · モジュール関連図](assets/module-relationships.shared.svg)

*図は設計上の関係を示すもので、連携の稼働を示すものではありません。*

## 関連モジュール

- [NextLog](https://github.com/human-centered-computing/nextlog/blob/main/README.ja.md) · 認められた運用・セキュリティ上のイベントを記録する。ログは人への利益を証明するものではない。
- [NextResult](https://github.com/human-centered-computing/nextresult/blob/main/README.ja.md) · 意見やその他の証拠を用いて、人にとっての利益と害を評価する。
- [NextReport](https://github.com/human-centered-computing/nextreport/blob/main/README.ja.md) · 非公開の詳細を保護しながら、承認された調査結果を報告する。
- [NextHumanAI](https://github.com/human-centered-computing/nextroadmap/blob/main/NextHumanAI/README.ja.md) · NextAIを基盤とする特化型の支援。証拠を整理し、不足や矛盾を指摘する。決定は行わない。
- [NextCouncil](https://github.com/human-centered-computing/nextcouncil/blob/main/README.ja.md) · 権限を持つ人が倫理規則を定め、委任された範囲でプロジェクトの承認を決定する。その決定はNextApprovalが記録する。

[英語の詳細な参照 README](README.md)
