## Project

本アプリのプロジェクト名は `proposed_events` としている

## Database

提案一覧取得時に、投票数を取得している
supabase-jsの書き方上、joinしてカウントを取ってくる書き方ができないので、supabase DBのfunctionを設定して呼び出している

ローカルや別でsupabase環境を用意する際は以下の設定のfunctionを作成すること
<img width="654" alt="votes_count" src="https://user-images.githubusercontent.com/9813287/222954917-047e3318-bfa1-4ddb-9de5-dc3240029232.png">

## Authentication

supabaseに作成したDBにはRLS (Row Level Security) が設定してある
そのため、アプリ側からデータのselect, insertができるようにするためAuthenticationにてpolicyの作成が必要
イベント提案・投票アプリでは、匿名による提案・投票を可能としているため制限をゆるく設定している
（設定内容は三宮.dev slackにて運営のてさおに確認してください）

今後、ユーザ制限など必要になればissueとして実装する
