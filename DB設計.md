## Proposals

提案イベントテーブル

|column|name|type|null|note|
|---|---|---|---|---|
|id|ID|bigint|x||
|title|イベントタイトル|varchar|x||
|overview|イベント概要|text|o||
|uuid|uuid|uuid|x|insert時に自動発行|
|archived_at|アーカイブ日時|timestamp|o||
|proposed_at|提案日時|timestamp|x||
|updated_at|更新日時|timestamp|x||

## votes

投票テーブル
提案に対して誰でもログインなしに投票が可能なシステム設計のため、「誰が投票したか」はデータとして持たせていない

|column|name|type|null|note|
|---|---|---|---|---|
|id|ID|bigint|x||
|proposal_uuid|提案イベントのuuid|uuid|x|Foreign Key|
|created_at|作成日時|timestamp|x||