# Tail 回路図とGitHub設計資料の照合（2026-12-15）

## 照合元
- [Tail仕様書 §14 LED表示](https://github.com/wasa-birdman-43rd/Docs/blob/main/specifications/tail_control_board_spec.md#14-led表示)（更新日2026-12-12、blob 7e72b5deeccfa040b4c46e97226da6edc86e8bc3）
- [設計判断ログ](https://github.com/wasa-birdman-43rd/Docs/blob/main/decisions/electrical_design_decisions.md)（blob 72ddf68f3faac053921ff366fc3f2b55365f097f、12月12日追補を優先）
- [操舵CAN共通仕様](https://github.com/wasa-birdman-43rd/Docs/blob/main/specifications/steering_can_interface.md)（blob c40ec1497054ab27bc1d8bde7140d6d71af0f204）
- [回路図照合](https://github.com/wasa-birdman-43rd/Docs/blob/main/specifications/schematic_review.md)（11月30日の旧コミットの照合記録）
- [Hard feature/Tail](https://github.com/wasa-birdman-43rd/Hard/tree/feature/Tail/Tail)（5回路図を読み取り。旧部品選定が残る）
- 編集対象：直前の Tail_PCBA_layout_rev.zip の5枚の回路図。最新のユーザー指示（TPS3823、USB4105-GF-A、安価な5A PTC、秋月115703、ESP32裏面手実装、電解コンPCBA）を優先し、旧Docsへ巻き戻さない。

## 反映内容
LED15個：緑10・青3・黄1・赤1。Value末尾の[G]/[B]/[Y]/[R]と非表示のLED_Colorフィールド、LCSC、CSVの記載を整合。9個のLCSCを変更。15個すべての直列抵抗が仕様書の初期案と一致することを回路図ソースで確認（LED_check.csv参照）。抵抗値は変更なし。
- 緑 KT-0805G C2297、青 KT-0805B C2293、黄 KT-0805Y C2296、赤 NCD0805R1 C84256。すべて0805。色・型番はJLCPCBカタログで確認。緑・黄・赤の掲載はBasic、青はExtendedの掲載を確認したが発注時再確認。
- 緑LEDのVf=2.6～3.1V、青LEDは3.1Vの掲載。GitHubの初期計算（緑2.0V・青2.8V）より高いため、3.3V系の実際の電流・視認性を検証する。明るさの仕様を満たしたとは判断しない。ST表示はUSB電源の正常を保証しない。
- U206: PTCAN3413DR → TCAN3413DR、U504: TPS2116DRL → TPS2116DRLR（既存BOMと一致）、F501: Polyfuse → 1812L150/24MR。いずれもValueのみ変更、部品・配線はそのまま。
- 電解4個の旧UCDシリーズ型番・35V注記を、現在選定されている日本ケミコン25V品に合わせて修正（LCSC C1845439/C2162990維持）。35V品から25V品への変更は前版の選定に由来し、今回新たに耐圧を決めたものではない。実機サージ余裕は別途確認する。
- PTC注記を5 A hold / 1.5 A holdと明記。CAN Transceiverのスペル修正。

## 照合結果・残差
| 項目 | 回路図の現状 | 判定・残作業 |
|---|---|---|
| LED表示15個 | 仕様の15機能と直列抵抗が一致、RESET/CAN EN/STのバッファU202/U205/U507あり | 色・BOM・Value整合済。Vf、低電圧時、視認性の実機試験が残る |
| CAN | TCAN3413、120Ω、XA4極、ESD2CAN24 | TXD/STBの10kΩ、100nF各1個を確認。共通10µFの専用Cは図面に見当たらない。追加採否をPCB配線確定前に判断。TVS pin1/2のCANH/L順は仕様表と逆に見える（双方向対称品だが実ネットとランドをERC/netlistで照合）。 |
| ICS | TXU0101 U301 / SN74LVC1G97 U302、2.2kΩ等 | 主要回路・ピン機能が仕様と一致。逆給電・実ハーネス試験は未実施 |
| INA226 | U401=0x40、U402=0x44、U502=0x41、U503=0x45、U506=0x4F（A1/A0をソースで確認） | 旧文書の部品番号に注意。GPIO/ファームウェア対応を更新する必要あり |
| WDT | TPS3823-33DBVR、GPIO15、RESET表示バッファ | 最新のユーザー決定を維持。DocsにはTPS3820の旧記述。WDI-GND 1kΩ DNPの専用シンボルは現行回路図にない。追加するか決定が必要 |
| USB | GCT USB4105-GF-A、CC各5.1kΩ、D+/D-各22Ω、シールド330Ω/100nF | Docsの旧USB型番・USBLC6-2SC6案と差異あり。現行は個別ESD321/441を維持、極性・容量・耐圧照合が残る |
| 電源 | LMR51420、TPS7B6950、TPS2116、47µF×4、PTC1.5Aと5A×2 | 選定済み部品と表記を合わせた。逆接保護、短絡遮断、MLCC実効容量、AMS1117のESR、電解耐圧・在庫は別途検証 |
| 機械・実装 | ESP32 B面手実装、JST4個と秋月SWも手実装、残り130部品PCBA | 実際のB面反転はPCBで行う。手実装部品のCPL除外設定を維持。専用TP4点は現行回路図に専用部品なし、実装要否を決定する |
| 文書 | GitHubは旧番号（U4等）・旧採用部品を含む | 本回路図を確認後、Docsの現行仕様を更新することを推奨。今回はGitHubを変更していない |

## 部品カタログ
- https://jlcpcb.com/partdetail/C2297
- https://jlcpcb.com/partdetail/Hubei_KentoElec-KT0805B/C2293
- https://jlcpcb.com/partdetail/C2296
- https://jlcpcb.com/partdetail/C84256
- https://www.lcsc.com/product-detail/C1845439.html
- https://www.lcsc.com/product-detail/C2162990.html
- https://jlcpcb.com/partdetail/C142805

## 検証範囲
回路図構文をS式として解析し、インスタンスのフィールドと自由テキストを除いた全構造が編集前後で同一であることを確認。全136部品のValue/LCSC/Footprintとassignment_review.csvを再照合。部品数、ピンUUID、配線、階層、フットプリント、DNP設定を維持。PCBA用BOMは130部品・46種類、手実装6部品。KiCad実機ERC、F8、図面の文字重なり、PCB DRC、部品実装在庫は未検証。未確定の電気回路変更は今回行っていない。
