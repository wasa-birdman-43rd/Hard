# WASA 43代 鳥人間電装 KiCadデータ

操舵基板の回路図とPCBデータを管理します。設計方針・仕様・試験記録は [Docs](https://github.com/wasa-birdman-43rd/Docs#readme) を参照してください。

## ブランチの使い分け

| ブランチ | 用途 |
| --- | --- |
| `main` | リポジトリの案内と[リリースノート](https://github.com/wasa-birdman-43rd/Hard/blob/main/CHANGELOG.md)。設計仕様はDocsを参照 |
| [`feature/Tail`](https://github.com/wasa-birdman-43rd/Hard/tree/feature/Tail) | TailとCockpitの本番機向けKiCadデータの作業先 |
| [`feature/Measurement`](https://github.com/wasa-birdman-43rd/Hard/tree/feature/Measurement) | 計測基板のKiCadデータの作業先 |
| `claude/…` など | 1件の変更のための短い作業用ブランチ。マージしたら使わない |
| [`archive/bbm-can-steering`](https://github.com/wasa-birdman-43rd/Hard/tree/archive/bbm-can-steering) | 操舵BBMの試作データを参照するための履歴 |

## ブランチの作り方

1. 変えたい基板の作業先（TailとCockpitは `feature/Tail`、計測基板は `feature/Measurement`）の最新を取り込む。
2. そこから、変更1件ごとに作業用ブランチを作る。名前は、変える内容が分かる短い英語にする（例：`fix/cockpit-usb-label`）。
3. KiCadで変更し、ERCとDRC（回路図と基板の照合を含む）を通す。残した指摘は、理由をPull Requestに書く。
4. 1の作業先に向けてPull Requestを出す。`main` には向けない。
5. 差分を確認してからマージする。マージ済みのブランチには追加せず、次の変更は1からやり直す。

```sh
git fetch origin
git switch -c fix/cockpit-usb-label origin/feature/Tail
```

- 同じ基板のPCBを、2人が別のブランチで同時に直さない。KiCadのファイルは、競合すると手で直しにくい。
- 製造データ（ガーバー、BOM、CPL）は、マージした後の作業先から書き出す。発注したら、使ったコミットをリリースノートに記録する。
- 使う人に関係することを変えたら、`main` の[リリースノート](https://github.com/wasa-birdman-43rd/Hard/blob/main/CHANGELOG.md)に1行書く。作業先のPull Requestには入らないので、`main` に向けた別のPull Requestで足す。
- `main` は案内とリリースノートだけを置く。READMEを直すときは、`main` と作業先の両方に入れる。

## 基板を開く

| 対象 | GitHubの場所 | 状態 |
| --- | --- | --- |
| Tail操舵基板 | [KiCadプロジェクト](https://github.com/wasa-birdman-43rd/Hard/blob/feature/Tail/Tail/Tail.kicad_pro) ／ [親回路図](https://github.com/wasa-birdman-43rd/Hard/blob/feature/Tail/Tail/Tail.kicad_sch) | `feature/Tail` に回路図とPCBあり（未発注） |
| Cockpit操舵基板 | [KiCadプロジェクト](https://github.com/wasa-birdman-43rd/Hard/blob/feature/Tail/Cockpit/Cockpit.kicad_pro) ／ [親回路図](https://github.com/wasa-birdman-43rd/Hard/blob/feature/Tail/Cockpit/Cockpit.kicad_sch) | `feature/Tail` に回路図とPCBあり（未発注） |
| 計測基板 | [作業フォルダ](https://github.com/wasa-birdman-43rd/Hard/tree/feature/Measurement/Measurement) | `feature/Measurement` で作業中（未発注） |
| Tail BBM | [旧作業フォルダ](https://github.com/wasa-birdman-43rd/Hard/tree/archive/bbm-can-steering/CAN-Steering/TailBBM) | 発注しない方針。従来の試作データとして参照 |

回路を見るときは、対象のブランチに切り替えてKiCad 10でプロジェクトを開きます。

## 設計資料との照合

| 確認内容 | 参照先 |
| --- | --- |
| Tailの部品、配線、製作前の確認項目 | [Tail仕様](https://github.com/wasa-birdman-43rd/Docs/blob/main/specifications/tail_control_board_spec.md) |
| Cockpitの入力、電源、CAN | [Cockpit設計案](https://github.com/wasa-birdman-43rd/Docs/blob/main/specifications/cockpit_control_board_spec.md) |
| 特定コミットの図面と設計資料の差 | [回路図照合](https://github.com/wasa-birdman-43rd/Docs/blob/main/specifications/schematic_review.md) |
| 試験項目とBBM履歴 | [試験資料](https://github.com/wasa-birdman-43rd/Docs/tree/main/tests) |

回路を変更したら、仕様や判断理由を変えた項目はDocsも更新してください。照合や試験に使用した回路図はコミットの固定リンクで記録します。
