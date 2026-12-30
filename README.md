# 建物の高さ未入力マップ

OpenStreetMap の建物のうち、高さ情報（`building:levels` も `height` も）が付いていない建物を、約100m四方のマスごとに集計して色分け表示するウェブアプリです。建物の高さ（階数）マッピングを支援するために作りました。

公開ページ: https://k-sakanoshita.github.io/building-levels-map/

## 使い方

- 「現在地で検索」ボタンを押すと、現在地の周辺を検索します（位置情報の許可が必要です）。
- 地図を動かして「地図の中心で検索」を押すと、表示中心の周辺を検索します。
- 検索半径は 1km / 2km / 3km から選べます。
- 画面上に建物の件数（全体／高さ入力済み／高さ未入力）を表示し、未入力の建物が多いマスほど濃い色で塗ります。高さ未入力が0棟のマスには色が付きません。

## データ出典

- 建物データ: © OpenStreetMap contributors（ODbL）。取得は armd-01 の Overpass API 経由です。
- 背景地図: OpenStreetMap のタイル（© OpenStreetMap contributors）。
- 集計はブラウザ側で行い、検索範囲内の建物の中心点が属するマスに数えます。
