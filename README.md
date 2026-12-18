# pplog4.github.io

PPログの GitHub Pages です。ほかのリポジトリやブログから読み込むデータとウィジェットを、静的ファイルとして公開しています。

公開URL: https://pplog4.github.io/

## 中身

| フォルダ | 内容 | 元データ |
| --- | --- | --- |
| `flight-feed-data/` | JAL・ANA の時刻表フィード（日航宗・全日宗アプリが読む JSON）。詳しくは [flight-feed-data/README.md](flight-feed-data/README.md) | `pplog4/shugyoji-app` の `server/flight-data/` で生成 |
| `sushi-calendar/` | JAL ファーストクラスラウンジ「鮨鶴亭」の週替わりネタのカレンダー（埋め込み用スクリプト、ページ、JSON、ICS） | `pplog4/sushi-calendar-data` |

`.nojekyll` を置いているので、Jekyll の変換は通らず、ファイルがそのまま配信されます。

## 鮨カレンダーの埋め込み

ブログなどに次の2行を貼ると表示されます。

```html
<div id="pplog-sushi-cal"></div>
<script src="https://pplog4.github.io/sushi-calendar/embed.js" defer></script>
```

カレンダーアプリで購読するときは `https://pplog4.github.io/sushi-calendar/calendar.ics` を使います。

## 更新のしかた

ここのファイルは手で直さず、元データのリポジトリで生成してから反映します。`main` に push すると数分で公開URLに反映されます。

## 注意

このリポジトリは公開で、置いたファイルは誰でも読めます。認証情報や個人のデータは置かないでください。
