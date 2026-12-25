# 相づち音声会話スキル / Aizuchi Voice Conversation Skill

> **English summary:** A Muse skill for natural voice conversation with a character. It fills the gap between the user finishing speaking and the main answer audio starting, by playing staged backchannels (aizuchi): acknowledgement → thinking → waiting 1 → waiting 2 → waiting 3, with relative timing (2s / 3s / 2s / 2s gaps measured from the end of the previous segment). Utterances are classified on four axes (speech function, emotion, expected wait, stance certainty). Heavy topics get acknowledgement only; greetings and thanks get no thinking/waiting stages; praise gets shy/grateful replies only. Playback runs as one session with one queue, so waiting phrases are never cut mid-word and the screen does not flash white when the answer loads. Body motion is reserved for the end of the conversation. The reference implementation uses 441 pre-generated phrases plus 5 greetings (160 acknowledgements, 60 neutral waiting, 160 positive waiting, and others). Voice files and character assets are not included; bring your own TTS and character. MIT License. The full documentation below is in Japanese.

キャラクターの声で会話するとき、利用者が話し終えてから本回答の音声が流れるまでの空白を、相づち・思考・待機の段階再生で自然につなぐためのスキルです。実際のキャラクター会話画面で運用し、実会話の違和感から直してきた仕組みを、他のキャラクターにも適用できる形に汎用化したものです。

## 何ができるか

- 発話を4軸（発話機能・感情・予想待ち時間・立場の確定度）で分類し、場面に合う受け止めを選ぶ
- 受け止め→思考→待機1→待機2→待機3を相対タイミング（2秒・3秒・2秒・2秒の間）で段階再生し、本回答が用意できたら語の終わりで切り替える
- 重い話題では受け止めのみ、挨拶・お礼では思考・待機を出さない、褒め言葉には照れ・感謝系だけ、といった場面のルールを守る
- 1セッション再生で、待機が途中で切れる・画面が白くなる・自動再生しない、といった再生まわりの不具合を避ける
- 表情・モーション・口パク・文字表示を声と合わせる（モーションは会話の終わりだけ）
- 実会話で違和感を拾い、分類・文言・タイミングのどれを直すか切り分けて反復する

## 理論：なぜこの形なのか

音声会話では、利用者が話し終えてから本回答の音声が流れるまでに、分類・生成・音声合成の時間がかかります。この空白を無音で放置すると「聞いていない」「止まった」と感じられます。かといって、適当な相づちを鳴らすと、場面に合わない反応や、本回答と矛盾する約束をしてしまいます。

このスキルは、空白を「受け止め→思考→待機1→待機2→待機3」の段階で埋めます。各段階には役割があります。

- **受け止め**：まず「聞いた」ことを伝えます。発話を4軸（発話機能・感情・予想待ち時間・立場の確定度）で分類し、場面に合う一言を選びます。ここが薄いと、後の待機を増やしても違和感が残ります
- **思考**：考え始めていることを伝えます。受け止めの終了から2秒空けて鳴らします
- **待機1・2・3**：待たせていることを段階的に伝えます。待機群ごとに役割を分け、同じ意図・同じ感情語・同じ語尾を連続させません。待機の間にも2秒ずつ空け、矢継ぎ早に鳴らさないようにします

タイミングは、前の音声の**終了**を基準にした相対タイミングです。開始からの固定時刻で鳴らすと、長い文言では詰まり、短い文言では間延びします。文言の実際の長さを測ってから間隔を決めてください。

場面のルールも理論の一部です。

- **重い話題では受け止めのみ**：明るい待機文を重ねると、軽く扱っているように聞こえます
- **挨拶・お礼・気遣いでは思考・待機を出さない**：短い声かけに「考えています」と重ねると大げさになります
- **褒め言葉には照れ・感謝系だけ**：驚きや他人事のような反応は、好意的な声かけへの返しとして合いません
- **禁止語**：「確かに」「おっしゃる通り」「いいですね」等は、本回答の前に賛成や称賛を約束してしまい、本回答と矛盾する可能性があります
- **制約内フォールバック**：制約に合う候補が無ければ、無理に鳴らさず無音にします。場面に合わない相づちより、無音の方が自然です
- **似た相づちを重ねない**：直近に鳴らした文言・系統を避けて候補を回し、固定化を防ぎます

再生は1セッションにまとめます。相づち・本回答・表情・文字表示を1つの再生キューで順に鳴らし、再生中は画面の再読み込みや全面更新を止めます。本回答の取得で画面が白くなったり、鳴っている待機が途中で切れたりするのは、再生と更新が競合しているためです。本回答が用意できても、鳴っている相づちは語の終わりまで鳴らしてから切り替えます。

表情とモーションは、声と合わせます。ただし首かしげ・体の傾き等のモーションは会話の終わりだけに付け、途中は顔の表情だけにします。本回答の前に無言で動くと、話し始める前の不自然な間になります。

## 文言のパターン数

参照実装では、文言は次の規模で用意しています。雛形では各分類20件を目安に作ります。

- 受け止め：8分類（質問・報告・相談・褒め言葉・良い知らせ・心配・重い話題・驚き）× 20件 = 160件
- neutral待機：待機1・2・3 各20件 = 60件
- positive待機：4系統（褒め・お礼／良い知らせ・達成／楽しい話題／安心）× 40件 = 160件
- 思考・挨拶等を含めた参照中の相づち音声：441件＋挨拶5件

件数が多いのは、直近に鳴らした文言を避けて回すためです。少ないと、同じ相づちが繰り返し聞こえて固定化します。

## 使い方

1. このフォルダをあなたのスキルの置き場所に置き、`SKILL.md` を読ませてください
2. `references/aizuchi-spec.md` で分類と段階の骨格を決めます
3. `references/phrase-tables.md` の手順で、あなたのキャラクターの文言表を作ります。文言案は音声生成の前に利用者に見せて承認を得てください
4. 文言の音声を事前生成し、ASR照合してから登録します
5. `references/implementation-checklist.md` に沿って実装し、実測ログを入れます
6. `references/phrase-making-process.md` の反復手順で、実会話の違和感を直していきます

## 含まれるもの

- `SKILL.md`：スキル本体（分類・段階・タイミング・再生方式・表情・検証）
- `skill.yaml`：スキルの説明
- `references/aizuchi-spec.md`：相づち仕様の汎用版
- `references/phrase-tables.md`：文言表の雛形と例文（受け止め8分類、neutral待機、positive待機）
- `references/phrase-making-process.md`：相づちを作っていく反復プロセス
- `references/implementation-checklist.md`：実装・検証チェックリスト、実測ログ項目、音声生成の注意
- `examples/phrase-tables-sample.md`：参照実装で実際に使っている文言表の実文言サンプル（延べ460件、音声は含まない）

## 含まれないもの

- 声ファイル、キャラクター素材、表情部品は含まれません。各自で用意してください
- 音声合成モデルやランタイムは含まれません。お使いのTTSに合わせて文言表の音声を生成してください
- 特定のキャラクターの口調そのものは含まれません。`examples/` の文言は参照実装の実文言サンプルで、自分のキャラクターに合わせて書き換えて使ってください

## 注意

- 実在の人物・キャラクター本人の声をまねる指定や、同意のない録音を参照に使わないでください
- 生成音声を公開する場合はAI音声である旨を明示してください
- ライセンス：MIT（`LICENSE` を参照）
