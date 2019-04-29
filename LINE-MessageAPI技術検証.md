# LINEのMessageAPIを利用して任意のタイミングで任意の相手に任意のメッセージを送信する

## 前提
最低限のRailsアプリがあること

SSL通信が行えること(https//:...)

## LINEと連携する
LINEの新規チャネルとして[MessageAPI](https://developers.line.biz/ja/services/messaging-api/)を作成する

チャンネル基本情報の「Channel Secret」と「アクセストークン」を発行し、メモする

railsで暗号化し、アプリ内で呼び出せるようにする
```bash
$ rails credentials:edit
# 実際に編集するファイルは config/credentials.yml.enc
# この時 master.key がなければ自動生成される
# 以降は暗号化した値を復号、編集する場合に同じ master.key の値が必要になる
```
```yaml
# 例
line:
  channel_secret: abcd1234
  access_token: wxyz6789
```
```ruby
# アプリ側での呼び出し方
Rails.application.credentials.line[:channel_secret]
#=> abcd1234
Rails.application.credentials.line[:access_token]
#=> wxyz6789
```

## メッセージを送信する
[リファレンス](https://developers.line.biz/ja/reference/messaging-api/#send-push-message)があるので参考にする

以下のコマンドでメッセージを送信できる
```bash
$ curl -v -X POST https://api.line.me/v2/bot/message/push \
-H 'Content-Type:application/json' \
-H 'Authorization: Bearer <access_token>' \
-d '{
      "to": "<user_id>",
      "messages":[
        { "type":"text", "text":"Hello, world1" },
        { "type":"text", "text":"Hello, world2" }
      ]
    }'
```
`<access_token>`には先ほどメモったアクセストークンを当てはめる

`<user_id>`にはメッセージ送信先アカウントのuserIdを当てはめる

## userIdの取得
userIdはフォローイベントで取得することにする

まずはパラメータを受け取るコントローラを作成する
```bash
$ rails g controller callback
```
```ruby
class CallbackController < ApplicationController
  # callbackアクションのCSRFトークン認証を無効にする
  # CSRFトークン認証っていうのは外部からの不正なPOSTを防ぐものだけど
  # 今回は外部からのコールバックなのでリクエストヘッダーで認証を行うので不要
  protect_from_forgery except: :callback
  def callback
  end
end
```
```bash
Parameters: {"events"=>[{"type"=>"follow", "replyToken"=>"a4b0a8b2ba664c4f9848cc7b4fc21cee", "source"=>{"userId"=>"<友達になったアカウントのuserId>", "type"=>"user"}, "timestamp"=>1556515617069}], "destination"=>"U2ba6b1cd31a394d5735a96b2c5a8f761", "linebot"=>{"events"=>[{"type"=>"follow", "replyToken"=>"a4b0a8b2ba664c4f9848cc7b4fc21cee", "source"=>{"userId"=>"<友達になったアカウントのuserId>", "type"=>"user"}, "timestamp"=>1556515617069}], "destination"=>"U2ba6b1cd31a394d5735a96b2c5a8f761"}}