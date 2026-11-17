# ミスト服研究：解析コードと結果

2025年のミスト服実験に対する再解析と、2026年11月17日の追加解析です。

## 現在の状態

追加解析と数値検証は完了しています。元論文のコードと今回の追加解析コードはMac側に整理済みですが、登録直前に実行環境との接続が切れたため、このリポジトリへのコード登録はまだ完了していません。接続が戻り次第、保存済みファイルを登録します。

## すぐ確認できるもの

- [追加解析の結果メモ](https://chatgpt.com/library?file_id=libfile_8ea0de7319bc81919a3024a74c5cc362&account_id=personal)
- [追加解析の再現用データ・全計算結果](https://chatgpt.com/library?file_id=libfile_c912fcf77314819190d5c59d9733fbaa&account_id=personal)
- [元論文の解析コード・入力・TeX一式](https://chatgpt.com/library?file_id=libfile_45d1cf79407c81918ce25e4b6c403a88&account_id=personal)
- [どのように解析したかの解説PDF](https://chatgpt.com/library?file_id=libfile_ff3d038f39448191a4781871b366a2d3&account_id=personal)

上記資料は、所有者のChatGPTアカウントで開きます。

## 追加解析の要点

6日32噴霧回・256系列を基本に、系列等重みと日単位交差検証で評価しました。

| 比較 | 比較内で共通の点数 | 元M2のRMSE | 追加した式のRMSE |
|---|---:|---:|---:|
| 開始前の温度T₀・熱流束q₀を追加 | 25,048 | 25.15 | 20.17 |
| GL820温度を使う仮の温度差変化＋速度 | 25,000 | 25.15 | 21.47 |

RMSEの単位はW/m²です。表の2行は対象点が異なります。GL820の測点と時計同期は未確認で、熱伝達率を同定した結果ではありません。候補群は探索的で、新しい実験日での最終検証は残っています。

- 時間を50〜80秒ずらすだけでは、速度項を含む式に届きませんでした。
- 10分噴霧13回中11回で、後半5分の積算増分が前半より大きい結果でした。
- 停止後5分にも、基準を上回る積算値が30回中26回で残りました。
- P1・P2・P7・P8の平均応答は、P3・P4・P5・P6より32回全てで大きい結果でした。

積算値は開始前の局所基準との比較です。ミスト単独の正味冷却効果、水利用効率、独立した素材比較の因果効果ではありません。

## 登録予定のコード

- `mist_reanalysis/analysis.py`：元の読込・前処理・M0〜M4・検証・感度分析・回復比較
- `mist_reanalysis/diagnostics.py`：層別性能・残差・係数の診断
- `mist_reanalysis/make_paper.py`：論文の表・図用データの生成
- `mist_reanalysis/package_and_verify.py`：作成時の照合・梱包
- `mist_followup/analyze_followup.py`：今回の時間差・初期状態・履歴・積算量・GL820解析
- `mist_followup/verify_followup.py`：指標別集計・積算量・元ファイル・オフライン再計算の確認
- `mist_followup/build_report.py`：結果メモ生成

今回の33モデル分のRMSE・MAEを保存推定値から別集計し、積算量、元コード、GL820の6ファイル、元資料へアクセスしないキャッシュ再計算も照合済みです。
