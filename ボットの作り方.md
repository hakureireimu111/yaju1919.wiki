まず、
https://discord.com/developers/applications/
のサイトにはいる。
そこで、右上のNEW　applicationをクリック。
ボットにつけたい名前を設定してCreate をクリック。
APP ICON をクリックしてアイコンを設定。
アイコンを設定したら緑色のボタン Save Changes をクリックして保存。
SETTINGSの Bot から Add Bot をクリックしてBotを追加します。
なんか出てきますがとりあえず Yes, do it!w
Botのアカウント作成は完了！あとは中身だけ。
Glitchの準備
https://glitch.com/
でサインインする。
まあ、Googleアカウントが手っ取り早いw
次に
https://glitch.com/~pumped-chopper/
のサイトに入り、右下の Remix your own をクリック。
Bot Token の設定
最初に .env を選択します。
DiscordのBotアカウントを作成したページ（Discord Developer Portal）に戻ります。
SETTINGS の Bot にある TOKEN の Copy ボタンをクリックします。
そしたら、そして .env の DISCORD_BOT_TOKEN に貼り付けます。
Botをサーバーに招待する
再びDiscordのBotアカウントを作成したページ（Discord Developer Portal）に戻ります。
今度は SETTINGS の OAuth2 を選択します。
OAuth2 URL GENERATOR の bot にチェックを入れます。
次に、BOT PERMISSIONS の 管理者 にチェックを入れます。
（Botに管理者権限を渡したくない場合はチェックを入れなくて良いですが、各権限を厳密に設定しておかないと、Botの権限が足りなくて動かないという事態に陥りますので、そのあたりは注意が必要です。）
チェックを入れ終わったらURL横の Copy ボタンをクリックします。
そして、コピーしたURLにアクセスするとBotの招待ページに飛べるはずです。
招待するサーバーを選択して 認証 ボタンをクリックします。
あなたがロボットではないことを証明しましてね♡。
あとはBotの中身を作っていくだけです。
main.js を選択します。
Remix元のアプリケーションのソースコードが確認できます。
先頭の部分はGlitch用の内容なので特に気にしなくて良いです。
触らずにそのまま残しましょう。

client.on('ready', message =>
{
  console.log('bot is ready!');
});

この部分はBotの準備が完了したタイミング（ready）で、Botに何かをさせたいときに使います。
1行追加して、Botの準備が完了したら 〇〇をプレイ中 を表示させましょう。

client.on('ready', message =>
{
  client.user.setPresence({ game: { name: 'with discord.js' } });  
  console.log('bot is ready!');
});

Discordで確認するとプレイ中がちゃんと表示されています。
これで、普通に反応するようになりました。