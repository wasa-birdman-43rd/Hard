# WASA 43代 鳥人間電装 KiCadデータ

操舵基板の回路図とPCBデータを管理します。設計方針・仕様・試験記録は [Docs](https://github.com/wasa-birdman-43rd/Docs#readme) を参照してください。

## 基板を開く

| 対象 | GitHubの場所 | 状態 |
| --- | --- | --- |
| Tail操舵基板 | [KiCadプロジェクト](https://github.com/wasa-birdman-43rd/Hard/blob/feature/Tail/Tail/Tail.kicad_pro) ／ [親回路図](https://github.com/wasa-birdman-43rd/Hard/blob/feature/Tail/Tail/Tail.kicad_sch) | `feature/Tail` で回路図を作業中 |
| Cockpit操舵基板 | [作業フォルダ](https://github.com/wasa-birdman-43rd/Hard/tree/feature/Tail/Cockpit) | 同じブランチに電源・ESP32コアの作業シートあり。親回路図への階層接続前 |
| Tail BBM | [旧作業フォルダ](https://github.com/wasa-birdman-43rd/Hard/tree/BBM/CAN-Steering/CAN-Steering/TailBBM) | 発注しない方針。従来の試作データとして参照 |

`main` は資料の案内です。回路を見るときは表の作業ブランチに切り替え、KiCad 10で対象のプロジェクトを開きます。Cockpitの個別シートは作業フォルダ内にあります。

## 設計資料との照合

| 確認内容 | 参照先 |
| --- | --- |
| Tailの部品、配線、製作前の確認項目 | [Tail仕様](https://github.com/wasa-birdman-43rd/Docs/blob/main/specifications/tail_control_board_spec.md) |
| Cockpitの入力、電源、CAN | [Cockpit設計案](https://github.com/wasa-birdman-43rd/Docs/blob/main/specifications/cockpit_control_board_spec.md) |
| 特定コミットの図面と設計資料の差 | [回路図照合](https://github.com/wasa-birdman-43rd/Docs/blob/main/specifications/schematic_review.md) |
| 試験項目とBBM履歴 | [試験資料](https://github.com/wasa-birdman-43rd/Docs/tree/main/tests) |

回路を変更したら、仕様や判断理由を変えた項目はDocsも更新してください。照合や試験に使用した回路図はコミットの固定リンクで記録します。
