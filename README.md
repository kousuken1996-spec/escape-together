# ESCAPE TOGETHER ゲームサーバー

このフォルダの `server.js` と `package.json` の2ファイルだけで動きます。
ゲーム画面もこのサーバーが配るので、サーバーのURLを開けばそのまま遊べます。

## しくみ

- ゲームの進行（ギミック・アイテム・誰がどこにいるか）はすべてサーバーが持つ正本です。
- 各スマホは「押した操作」と「自分の位置」を送り、サーバーが判定して全員に配ります。
- ルームはサーバーの中にあるので、作った人が抜けても残ります。全員が抜けると消えます。
- アプリを閉じても退出扱いになりません。開き直すと同じルームに自動で戻ります。
- サーバーが再起動しても、遊んでいた人のスマホに残っている状態からルームを復元します。

## A. いますぐ試す（パソコン1台・アカウント不要）

1. パソコンに Node.js（18以上）を入れる
2. このフォルダで `node server.js`
3. 別のターミナルで `cloudflared tunnel --url http://localhost:8080`
4. 表示された `https://〜.trycloudflare.com` をLINEなどで仲間に送る

パソコンを閉じると止まります。試遊向けです。

## B. ずっと置いておく（iPhoneのSafariだけでもできる）

1. GitHub で新しいリポジトリを作り、「Add file → Upload files」で
   `server.js` と `package.json` をアップロード
2. Render（render.com）で「New → Web Service」→ そのリポジトリを選ぶ
3. 設定：Runtime = Node ／ Build Command = 空欄 ／ Start Command = `node server.js` ／ プラン = Free
4. 出てきた `https://〜.onrender.com` を開く → ホーム画面に追加

無料プランは15分だれも使わないと眠り、次に開いたとき起きるまで30秒〜1分かかります。

## 確認用

`/health` を開いて `ok` と出ればサーバーは動いています。
