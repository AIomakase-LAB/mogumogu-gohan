# もぐもぐ幼児ごはん

2歳児向けの幼児食レシピアプリです。献立の提案、レシピ検索、アレルゲンの除外、買い物リスト、食べ具合の記録、自分のレシピの追加ができます。

## 公開

GitHubの Settings → Pages で、Source を「Deploy from a branch」、Branch を `main` / `(root)` にします。

## 保存先と共有

記録は、使っている端末のブラウザ内（localStorage）に保存されます。

家族との共有には Firebase の Cloud Firestore を使います。

1. Firebase でプロジェクトを作り、Firestore Database を作成する
2. Firestore の「ルール」を `firestore.rules` の内容に置き換えて公開する
3. ウェブアプリを登録し、表示された `firebaseConfig` の内容を `index.html` の `const FB=null;` に入れる

`firebaseConfig` は公開される前提の接続情報です。招待リンク（共有コード）は公開しないでください。
