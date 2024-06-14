<img src="https://github.com/RabbitAndTurtles/V-collaboration-AI/assets/52926422/121aaaac-30a1-4f35-9571-eda74b91fbe1" height="200">


# ページ一覧<br>
・[使い方説明　メインページ](https://github.com/RabbitAndTurtles/V-collaboration-AI/wiki/V%E2%80%90collaboration%E2%80%90AI-%E4%BD%BF%E3%81%84%E6%96%B9%E8%AA%AC%E6%98%8E)<br>
・[Windows音声認識の設定](https://github.com/RabbitAndTurtles/V-collaboration-AI/wiki/Windows-%E9%9F%B3%E5%A3%B0%E8%AA%8D%E8%AD%98%E3%81%AE%E8%A8%AD%E5%AE%9A)<br>
<br>
# 事前準備<br>
V-collaboration-AI(以下VCA)を利用開始する前に、以下のものを準備してください<br>

・VRMモデル<br>
・[OpenAI APIキー](https://platform.openai.com/api-keys)<br>
・[VoiceVox](https://voicevox.hiroshiba.jp/)<br><br>
# 起動<br>
VCAをBoothからダウンロードしてください。<br>
ダウンロードしたzipを解凍すると、中に「**VcollaborationAI.exe**」があるので、ダブルクリックして起動します。<br><br>
<img src="https://github.com/RabbitAndTurtles/V-collaboration-AI/assets/52926422/4a679398-bd10-4ddc-9a1d-4645372db05d" height="200"><br>
<br>
初回起動時、下記画面に遷移するので、OpenAIのAPIキーをコピーし、「**OK**」をクリックしてください<br><br>
<img src="https://github.com/RabbitAndTurtles/V-collaboration-AI/assets/52926422/e1f01628-aacd-4584-9d30-63c6d1c88c85" height="300"><br><br>
# 基本的な使い方<br>
①画面左下に「**〇〇を押して認識開始**」書いてあるので、**〇〇(デフォルトだと左ctrl)のキーを押します**。<br>
②音声入力モードに入るので、マイクに向かって話します。<br>
③**話し終えると、自動で音声認識が終了して会話が送信されます**。<br>
④しばらく待つと、キャラクターが会話を返してくれます。(この時VoiceVoxを起動しているとVoiceVoxで喋ります！)<br>
⑤**一度音声を送信すると音声認識が自動終了する**ので、もう一回喋りたい場合には再度音声認識キーを押し、①から繰り返しましょう！<br>

(音声認識中にアクティブなタブを切り替えると、音声認識が強制終了してしまうのでご注意ください)<br><br>
<img src="https://github.com/RabbitAndTurtles/V-collaboration-AI/assets/52926422/dc2ad852-a44d-4818-b06d-e826c0fc3ef9" height="300"><br>
<br>
<br>
# 動かない場合<br>
音声認識が認識しない場合、下記ページのプライバシー設定の確認をお願いします。<br>
・[Windows音声認識の設定](https://github.com/RabbitAndTurtles/V-collaboration-AI/wiki/Windows-%E9%9F%B3%E5%A3%B0%E8%AA%8D%E8%AD%98%E3%81%AE%E8%A8%AD%E5%AE%9A)<br>
<br>
キャラクターから返答が返ってこない場合、APIキーが正しいかどうかご確認ください。<br>
また、併せてOpenAIのサービス状況もご確認ください。
<br>
<br>
# VRMモデルのロード<br>
**左上の「Settings」**ボタンを押すと設定画面が開きます。<br>
設定画面の「**VRMモデルを選択**」を押下して、エクスプローラーからVRMモデルを選択できます。<br><br>
<img src="https://github.com/RabbitAndTurtles/V-collaboration-AI/assets/52926422/6de09ad1-14d8-4992-8813-0313200e587a" height="300"><br>
<br>
# キャラクター設定変更<br>
設定画面のキャラクタータブでキャラクター設定を変更できます。<br>
　**「ユーザー名」**　　・・・あなたのハンドルネーム等入力してください。<br>
　**「キャラ名」**　　　・・・キャラクターの名前を入力してください。<br>
　**「キャラ設定」**　　・・・キャラ設定を設定できます。{CHARACTER_NAME}はキャラ名、{USER_NAME}はユーザー名で自動で置き換えられます。<br>
　**「会話履歴保存数」**・・・過去の会話履歴を何個まで保存しておくか選択できます。<br>
<img src="https://github.com/RabbitAndTurtles/V-collaboration-AI/assets/52926422/88bccb16-e9d6-4cd2-baa6-f0d69d9dc2f3" height="300"><br>
<br>
# キャラクターの位置移動<br>
マウス右クリックで、キャラクターの位置を移動させることができます。<br>
マウス左クリックで、キャラクターを回転させることができます。(マウス上下で縦方向に回転・マウス左右で横方向に回転)<br>
<br>
# 設定のセーブ & ロード<br>
設定画面、VRMモデルのロードの横の「**設定をロード**」「**設定をセーブ**」を押すと、設定のセーブ&ロードを実行できます<br>
最後にロードした設定ファイルは、次回以降起動時に自動でロードされるようになります。<br>
<img src="https://github.com/RabbitAndTurtles/V-collaboration-AI/assets/52926422/6de09ad1-14d8-4992-8813-0313200e587a" height="300"><br>
<br>
<br>
# 会話履歴の表示機能<br>
ソフトウェアのトップ画面左上、**設定ボタン横のチャット吹き出しマークのボタン**を押すと、過去の会話履歴を確認できます。<br>
会話履歴は、個別に削除が可能です。<br>
<img src="https://github.com/RabbitAndTurtles/V-collaboration-AI/assets/52926422/bd626106-6e98-4da6-a8b3-ce47efc77936" height="300"><br>
<br>
<br>
# 画像キャプチャ・送信機能<br>
あらかじめ選択しておいた画面の画像をキャプチャし、チャットで画像を送信することが可能です。<br>
設定画面の各種機能タブに行き、「**画像キャプチャ機能の使用**」にチェックを入れます。<br>
その下の**プルダウンから、キャプチャ対象の画面を選択**すると、画像のようにキャプチャ中の画面のプレビューが表示されます。<br>
<br>
(プレビューが表示されない場合、一回タブを切り替えてキャプチャ対象の画面をアクティブ状態にしてみてください)<br>
<img src="https://github.com/RabbitAndTurtles/V-collaboration-AI/assets/52926422/a265aa63-387d-413d-abc4-c884ac569121" height="300"><br>
<br>
設定画面を閉じ、**画像キャプチャキー(デフォルトではF9)を押す**と画像がキャプチャされます。<br>
キャプチャされた画像は会話履歴タブで確認することが可能です。<br>
<img src="https://github.com/RabbitAndTurtles/V-collaboration-AI/assets/52926422/6de09ad1-14d8-4992-8813-0313200e587a" height="300"><br>
<br>
また、キャプチャしただけではチャットは送信されないので、別途チャットを送り画像を送信してあげる必要があります。
<img src="https://github.com/RabbitAndTurtles/V-collaboration-AI/assets/52926422/0b6ab118-6a4e-4a85-bc85-199da6437bdb" height="300"><br>
<br>
**キャプチャ画像は、最大3枚までしか会話履歴として扱われない**ため、ご注意ください。<br>
3枚より古いキャプチャ画像は、APIで送信されません。<br>