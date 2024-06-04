# 事前準備<br>
V-collaboration-AI(以下VCA)を利用開始する前に、以下のものを準備してください<br>

・VRMモデル<br>
・[OpenAI APIキー](https://platform.openai.com/api-keys)<br>
・[VoiceVox](https://voicevox.hiroshiba.jp/)<br>
# 起動<br>
VCAをBoothからダウンロードしてください。<br>
ダウンロードしたzipを解凍すると、中に「**ChatGPT_Unity.exe**」があるので、ダブルクリックして起動します。<br>
<br>
初回起動時、下記画面に遷移するので、OpenAIのAPIキーをコピーし、「**OK**」をクリックしてください<br>
<img src="https://github.com/RabbitAndTurtles/V-collaboration-AI/assets/52926422/e1f01628-aacd-4584-9d30-63c6d1c88c85" height="300"><br>
# 基本的な使い方<br>
①画面左下に「**〇〇を押して認識開始**」書いてあるので、**〇〇(デフォルトだと左ctrl)のキーを押します**。<br>
②音声入力モードに入るので、マイクに向かって話します。<br>
③**話し終えると、自動で音声認識が終了して会話が送信されます**。<br>
④しばらく待つと、キャラクターが喋ってくれます。(この時VoiceVoxを起動しているとVoiceVoxで喋ってくれます。)<br>
⑤**一度音声を送信すると音声認識が自動終了する**ので、もう一回喋りたい場合には再度①から繰り返しましょう！<br>

(音声認識中にアクティブなタブを切り替えると、音声認識が強制終了してしまうのでご注意ください)<br>
<img src="https://github.com/RabbitAndTurtles/V-collaboration-AI/assets/52926422/dc2ad852-a44d-4818-b06d-e826c0fc3ef9" height="300"><br>
<br>
# VRMモデルのロード<br>
**左上の「Settings」**ボタンを押すと設定画面が開きます。<br>
設定画面の「**VRMモデルを選択**」を押下して、エクスプローラーからVRMモデルを選択できます。<br>
<img src="https://github.com/RabbitAndTurtles/V-collaboration-AI/assets/52926422/6de09ad1-14d8-4992-8813-0313200e587a" height="300"><br>
<br>
# 設定のセーブ & ロード<br>
上記、VRMモデルのロードの横の「**設定をロード**」「**設定をセーブ**」を押すと、設定のセーブ&ロードを実行できます<br>
最後にロードした設定ファイルは、次回以降起動時に自動でロードされるようになります。<br>
<br>
# 画像キャプチャ<br>
あらかじめ選択しておいた画面の画像をキャプチャし、チャットで画像を送信することが可能です。<br>
設定画面の各種機能タブに行き、「**画像キャプチャ機能の使用**」にチェックを入れます。<br>
その下の**プルダウンから、キャプチャ対象の画面を選択**すると、画像のようにキャプチャ中の画面のプレビューが表示されます。<br>
<br>
(プレビューが表示されない場合、一回タブを切り替えてキャプチャ対象の画面をアクティブ状態にしてみてください)<br>
<img src="https://github.com/RabbitAndTurtles/V-collaboration-AI/assets/52926422/6de09ad1-14d8-4992-8813-0313200e587a" height="300"><br>
設定画面を閉じ、**画像キャプチャキー(デフォルトではF9)を押す**と画像がキャプチャされます。<br>
キャプチャされた画像は会話履歴タブで確認することが可能です。<br>
<br>
また、キャプチャしただけではチャットは送信されないので、キャプチャ後チャットを送り画像を送信してあげる必要があります。
<img src="https://github.com/RabbitAndTurtles/V-collaboration-AI/assets/52926422/0b6ab118-6a4e-4a85-bc85-199da6437bdb" height="300"><br>
<br>
