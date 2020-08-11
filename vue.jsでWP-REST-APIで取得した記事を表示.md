# やりたいこと
下記記事のようにWPを記事の入稿機能だけをもったバックエンドサーバーとして用意して、Viewをvue.jsで作成する  
[React SSR＋WordPress REST APIをDocker Composeで試す](https://qiita.com/KeitaMoromizato/items/37a732831ed21a9ef318)

環境構築については別リポジトリで作成済み  
[WP Docker](https://github.com/YoshikiShiota/docker_wp)

## vue.jsはCDNで最新読み込み
`https://cdn.jsdelivr.net/npm/vue/dist/vue.js`

## api取得のためにaxios読み込み
`https://unpkg.com/axios/dist/axios.min.js`

## css フレームワーク Buluma使用(CDN)
https://bulma.io/