---
name: follow-upstream
description: リポジトリを cloudflare/cloudflare-os の更新に追従する
---

このリポジトリ (aliyome/cloudflare-os-go) は cloudflare/cloudflare-os を fork して作った。
git のリモートブランチの cloudflare は cloudflare/cloudflare-os を指している。


やること:

- upstream である cloudflare/cloudflare-os(main) の修正を取り込む
- aliyome/cloudflare-os-go の修正は rebase して cloudflare/cloudflare-os のコミットの後に積む
- コンフリクトしたら修正して解決する
  - ただし、修正方法が自明ではない場合はユーザーに修正案を提案して許可を求める
- `git push --force-with-lease` で origin に push する

完了条件:

- cloudflare/cloudflare-os のコミットがすべて取り込まれる
- aliyome/cloudflare-os-go に対するコミットは cloudflare/cloudflare-os のコミットの後に積まれる
- aliyome/cloudflare-os-go の origin とローカルが同期されている

