# Voron 2.4 組立ノート（株式会社MAKHINAによる非公式資料）

株式会社MAKHINAが Voron 2.4R2（LDO製キット Rev D+、300mm）を組み立てた経験をもとに作成した、組立マニュアルの日本語改訂版と部品表です。

**本資料は Voron Design の公式資料ではなく、Voron Design の承認・サポートを受けたものでもありません。**
公式の情報は次を参照してください。

- Voron Documentation：https://docs.vorondesign.com/
- VoronDesign/Voron-2（設計データと公式マニュアル）：https://github.com/VoronDesign/Voron-2

## 内容

| 場所 | 内容 |
|---|---|
| [Releases](https://github.com/makhina-coltd/voron-24-build-notes-makhina/releases) | Voron 2.4R2 組立マニュアルの日本語改訂版（PDF） |
| `manual/source/` | なし（PDFを直接編集しているため、PDFが編集用データを兼ねる） |
| `bom/` | 部品表（Excel）。Voron 公式のBOM、LDOキットのBOM、届いたキットの現物を照合した一覧 |
| `CHANGELOG.md` | 改訂履歴 |

## 元にした資料

- Voron 2.4R2 Assembly Manual（Voron Design）
  - 版：VERSION 2023-07-04
  - 入手元：https://github.com/VoronDesign/Voron-2

## 原本からの主な変更点

- 英語から日本語に翻訳した
- わかりにくい箇所に説明を追記した。追記した箇所には「MAKHINA注」と明記している
- Voron Design のロゴを削除した（印刷部品の形状として図中に現れるロゴは、実物と一致させるため残した）
- 改訂ごとの変更内容と日付は `CHANGELOG.md` に記録している

## 部品表について

- 株式会社MAKHINAが購入したキットの現物をもとに作成した（購入元：Sugoi3D、購入時期：2026-09-21）
- 「Rev D+」はLDO製キットの版の呼び方で、Voron Design の版（R2）とは別のものである
- 「推定」と記した項目は現物からの推測で、未確認である
- キットの内容は版やロットによって変わる可能性がある。購入前に販売店に確認すること

## 改訂の方針

本資料の改訂は、次の方針で行う。

1. 原本の図はそのまま残し、追記は「MAKHINA注」として原本の内容と区別できるようにする。ただし、図中の Voron Design のロゴは消す。印刷部品の形状として現れるロゴ（Stealthburner の正面など）は、実物と図を一致させるため残す
2. 原本の内容を修正・削除した場合は、原本のページ番号とあわせて `CHANGELOG.md` に記録する
3. Voron Design のロゴは使用しない
4. PDFの表紙または奥付に、非公式資料であること、原本の版、改訂日、GPL-3.0で提供することを明記する
5. 取り込むのは GPL-3.0 で公開されている資料に限る。販売店の資料やライセンス表記のない資料は写さず、リンクで示す
6. 根拠のない数値や推測は、「根拠なし」「推定」と明記する

## ライセンス

本リポジトリの内容は、GNU General Public License バージョン3（GPL-3.0）のもとで提供する。全文は [LICENSE](LICENSE) を参照のこと。

- 原本：Copyright (C) Voron Design
- 翻訳・追記・部品表：Copyright (C) 2026 株式会社MAKHINA

本資料は、GPL-3.0 の条件に従って複製・改変・再配布できる。

## 商標

VORON、STEALTHBURNER は Voron Design, LLC の米国における登録商標である。本資料での名称の使用は、対象機種を示すためのものである。

## 無保証と安全上の注意

- GPL-3.0 第15条・第16条のとおり、本資料は無保証である。本資料にもとづく作業によって生じた損害について、株式会社MAKHINAは責任を負わない
- 電源（AC100V）の配線、ヒーター、電源ユニットの入力電圧設定など、感電・火災につながる作業は、公式資料と各部品メーカーの指示を必ず確認すること

## 連絡先

- 株式会社MAKHINA：https://makhina.co.jp/
- 誤りの指摘は、このリポジトリの Issues で受け付ける

---

## English summary

An unofficial Japanese translation and annotated revision of the Voron 2.4R2 assembly manual, together with a BOM based on an LDO kit (Rev D+, 300mm), published by MAKHINA Co., Ltd.
**This is not an official Voron Design document and is not affiliated with or endorsed by Voron Design.**
"Rev D+" is LDO's kit revision and is separate from the Voron Design revision (R2).
Original manual: Copyright (C) Voron Design. Translation, annotations and BOM: Copyright (C) 2026 MAKHINA Co., Ltd. Licensed under GPL-3.0 (see [LICENSE](LICENSE)).
VORON and STEALTHBURNER are registered trademarks of Voron Design, LLC in the United States.
