# WASA 43代 鳥人間電装 KiCadデータ

操舵基板の回路図とPCBデータを管理します。設計方針・仕様・試験記録は [Docs](https://github.com/wasa-birdman-43rd/Docs#readme) を参照してください。

## ブランチの使い分け

| ブランチ | 用途 |
| --- | --- |
| `main` | リポジトリの案内。設計仕様はDocsを参照 |
| [`feature/Tail`](https://github.com/wasa-birdman-43rd/Hard/tree/feature/Tail) | TailとCockpitの本番機向けKiCadデータの作業先 |
| [`archive/bbm-can-steering`](https://github.com/wasa-birdman-43rd/Hard/tree/archive/bbm-can-steering) | 操舵BBMの試作データを参照するための履歴 |

## 基板を開く

| 対象 | GitHubの場所 | 状態 |
| --- | --- | --- |
| Tail操舵基板 | [KiCadプロジェクト](https://github.com/wasa-birdman-43rd/Hard/blob/feature/Tail/Tail/Tail.kicad_pro) ／ [親回路図](https://github.com/wasa-birdman-43rd/Hard/blob/feature/Tail/Tail/Tail.kicad_sch) | `feature/Tail` で回路図を作業中 |
| Cockpit操舵基板 | [KiCadプロジェクト](https://github.com/wasa-birdman-43rd/Hard/blob/feature/Tail/Cockpit/Cockpit.kicad_pro) ／ [親回路図](https://github.com/wasa-birdman-43rd/Hard/blob/feature/Tail/Cockpit/Cockpit.kicad_sch) | 同じブランチに回路図の初版と、基板（PCB）の配線の初版あり（未レビュー・未発注） |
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
