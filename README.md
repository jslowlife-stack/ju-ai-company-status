# ju-ai-company-status

「じゅのAI会社 管理画面」に、どの部署が作業中かを伝えるための小さなファイルです。

- `status.json` … 部署ごとの状態。`id` / `state` / `task` / `updated_at` だけ。
  - `state` は `working`（作業中）/ `idle`（待機）/ `done`（完了）
  - `updated_at` は日本時間（ISO 8601）
- ここには、部署名・作業名だけを書きます。売上・個人情報・家族のことは書きません。
- 更新は、箱の `/workspace/ju-ai-company/bin/status.sh` から行います（手で書き換えてもOK）。
