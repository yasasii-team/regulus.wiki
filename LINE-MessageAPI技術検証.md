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
`gem 'line-bot-api'`を追加する
```ruby
gem 'line-bot-api'
```
```ruby
Rails.application.routes.draw do
  post '/callback' => 'callback#callback'
end

class CallbackController < ApplicationController

  # callbackアクションのCSRFトークン認証を無効にする
  # CSRFトークン認証っていうのは外部からの不正なPOSTを防ぐものだけど
  # 今回は外部からのコールバックなので署名認証を行うので不要
  protect_from_forgery except: :callback

  # from line-bot-api
  require 'line/bot'

  def callback

    # リクエストボディーの取得
    body = request.body.read

    # リクエストの署名を取得
    signature = request.env['HTTP_X_LINE_SIGNATURE']

    # 比較して認証する
    return head :bad_request unless client.validate_signature(body, signature)

    # イベントパラメータ(配列)の取得
    events = client.parse_events_from(body)
    # Ex.フォロー
    # [#<Line::Bot::Event::Follow:0x000055ad6268a4b0 @src={"type"=>"follow", "replyToken"=>"...", "source"=>{"userId"=>"...", "type"=>"user"}, "timestamp"=>1556518311726}>]
    # Ex.アンフォロー
    # [#<Line::Bot::Event::Unfollow:0x000055ad62500fb8 @src={"type"=>"unfollow", "source"=>{"userId"=>"...", "type"=>"user"}, "timestamp"=>1556518212301}>]
    # Ex.メッセージ受信
    # [#<Line::Bot::Event::Message:0x00007f5bc00359f8 @src={"type"=>"message", "replyToken"=>"...", "source"=>{"userId"=>"...", "type"=>"user"}, "timestamp"=>1556518109897, "message"=>{"type"=>"text", "id"=>"...", "text"=>"コメント"}}>]

    events.each do |event|
      case event
      when Line::Bot::Event::Message
        user_id = event['source']['userId']

        # こんな感じで存在しなければ保存しておく
        User.find_or_create_by!(line_user_id: user_id)
      end
    end

    # 有効なリクエストの場合、必ずステータス200を返却する
    head :ok
  end
end
```
MessageAPI チャンネル基本設定の Webhook URL にcallback用のURLを設定する

MessageAPI チャンネル基本設定 Webhook送信 を「利用する」に設定する
## メッセージをプッシュする
コマンドじゃなくてRubyのコード使って送信するならこんな感じ
```ruby
require 'line/bot'

message = [{ type: 'text', text: '送信するメッセージ' }]
client.push_message(user_id, message)

def client
  @client ||= Line::Bot::Client.new do |config|
    config.channel_secret = Rails.application.credentials.line[:channel_secret]
    config.channel_token = Rails.application.credentials.line[:access_token]
  end
end
```
複数送信なら`client.multicast([userIds],[messages]) `

[ブロードキャスト送信](https://developers.line.biz/ja/reference/messaging-api/#send-broadcast-message)に対応するメソッドが見つからなかった
- モンキーパッチをあててやれば実現可能