<div align="center">

<a href="https://apiko.app/ja/seedance-2-0-prompts?utm_source=github&utm_medium=banner&utm_campaign=awesome-seedance-2.0-prompts"><img src="assets/banner.jpg" alt="Awesome Seedance 2.0 プロンプト集" width="100%"></a>

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey)](LICENSE)
[![Prompts](https://img.shields.io/badge/Prompts-277_cases-111111)](README_ja.md#menu)
[![Try Seedance 2.0 on APIKO](https://img.shields.io/badge/Try_Seedance_2.0-on_APIKO-4F46E5)](https://apiko.app/ja/models/seedance-2.0?utm_source=github&utm_medium=badge&utm_campaign=awesome-seedance-2.0-prompts&utm_content=model_try)
[![Seedance 2.0 API docs](https://img.shields.io/badge/Seedance_2.0-API_docs-111111)](https://apiko.app/ja/docs/api-manual/video-series/seedance/seedance-2.0?utm_source=github&utm_medium=badge&utm_campaign=awesome-seedance-2.0-prompts&utm_content=docs)

[![🇺🇸 English](https://img.shields.io/badge/%F0%9F%87%BA%F0%9F%87%B8_English-Default-4F46E5)](README.md)
[![🇨🇳 简体中文](https://img.shields.io/badge/%F0%9F%87%A8%F0%9F%87%B3_%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-%E6%9F%A5%E7%9C%8B-4F46E5)](README_zh-CN.md)
[![🇹🇼 繁體中文](https://img.shields.io/badge/%F0%9F%87%B9%F0%9F%87%BC_%E7%B9%81%E9%AB%94%E4%B8%AD%E6%96%87-%E6%9F%A5%E7%9C%8B-4F46E5)](README_zh-TW.md)
[![🇰🇷 한국어](https://img.shields.io/badge/%F0%9F%87%B0%F0%9F%87%B7_%ED%95%9C%EA%B5%AD%EC%96%B4-%EB%B3%B4%EA%B8%B0-4F46E5)](README_ko.md)
[![🇯🇵 日本語](https://img.shields.io/badge/%F0%9F%87%AF%F0%9F%87%B5_%E6%97%A5%E6%9C%AC%E8%AA%9E-Current-111111)](README_ja.md)

</div>

# Awesome Seedance 2.0 プロンプト集

<a id="introduction"></a>
## 🌟 はじめに

**Seedance 2.0 のプロンプト集。アニメやクレイアニメから、アクション、美容広告、Vlog、DIY のタイムラプスまで、生成された動画付きでコピーできる動画プロンプトを277件掲載しています。**

各プロンプトを、実際に生成されたクリップと一緒に掲載しています。コピーするか、長さとアスペクト比を設定済みの状態でモデルページを開いてください。 すべての生成動画は GitHub ページ上でそのまま再生できます。

オンラインでの検索・絞り込み： [apiko.app/seedance-2-0-prompts](https://apiko.app/ja/seedance-2-0-prompts?utm_source=github&utm_medium=readme&utm_campaign=awesome-seedance-2.0-prompts&utm_content=intro).

> [!NOTE]
> プロンプトは作成者が投稿した原文のまま掲載しているため、多くは英語です。タイトルと解説は私たちが執筆しました。すべての事例に作成者と元の投稿へのリンクを記載しています。

<a id="quick-start"></a>
## 🚀 クイックスタート

**ブラウザで使う：** 各事例の **APIKO で実行** リンクから [apiko.app](https://apiko.app/ja/seedance-2-0-prompts?utm_source=github&utm_medium=quickstart&utm_campaign=awesome-seedance-2.0-prompts&utm_content=browser) の該当ページを開き、**使う** を押すと Seedance 2.0 プレイグラウンドにプロンプトが入力されます。

**API で使う：** [APIKO API キー](https://apiko.app/ja/dashboard/apikeys?utm_source=github&utm_medium=quickstart&utm_campaign=awesome-seedance-2.0-prompts&utm_content=api_key) を作成し、タスクを作成して動画が完成するまでステータスをポーリングします。

```bash
export APIKO_API_KEY="your_key_here"

TASK_ID=$(curl -s https://api.apiko.app/v1/videos \
  -H "Authorization: Bearer $APIKO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "model": "seedance-2.0",
  "duration": 5,
  "resolution": "720p",
  "aspect_ratio": "16:9",
  "prompt": "A paper boat drifting across a calm lake at sunrise, slow dolly-in, soft wind and birdsong."
}' | python3 -c 'import json,sys; print(json.load(sys.stdin)["id"])')

while :; do
  TASK=$(curl -s https://api.apiko.app/v1/videos/$TASK_ID \
    -H "Authorization: Bearer $APIKO_API_KEY")
  printf '%s\n' "$TASK"
  printf '%s' "$TASK" | grep -qE '"status": *"(completed|failed)"|"error": *\{' && break
  sleep 10
done
```

エンドポイント: `POST https://api.apiko.app/v1/videos` (タスク作成) · `GET https://api.apiko.app/v1/videos/{id}` (ステータスと結果を取得)

<a id="how-to-write"></a>
## ✍️ Seedance 2.0 のプロンプトの書き方

このページのプロンプトに繰り返し出てくる4つの型です。

- **秒数で区切る** · `0〜3秒：… 3〜7秒：… 7〜15秒：…` — 多くのプロンプトはクリップを秒数の範囲で区切り、それぞれに1つの動作を割り当てます。こうすると15秒のクリップでも順番が崩れません。
- **カメラを名指しする** · `カメラ本体やフォーマット + 動かし方 + 誰が持っているか` — MiniDV、16mm、腕を伸ばして持つスマホ、固定した三脚など、何で撮ったかを書くと、映像の質感と揺れ方の両方が決まります。
- **参照に番号を振る** · `@Image1 = キャラクター。@Image2 = 商品。保つ：… 変える：…` — 参照を使うプロンプトは、ファイルを並び順の番号で呼び、それぞれ何を変えてよいかを書きます。そのため顔や商品が変わりません。
- **変化を描写する** · `開始状態 → きっかけ → 最終状態` — DIY、メイクオーバー、クリーチャーのプロンプトは、変化前、変化の瞬間、結果を描写します。Seedance 2.0 はそれを一歩ずつたどります。

**作例からわかること**

- **長い台本は複数のクリップに分けます。** Seedance 2.0 は1リクエストで4〜15秒を生成します。それより長いカードは、複数回生成して編集でつないだものです。
- **アニメーションのスタイルはよく保たれます。** クレイアニメ、水墨画、アニメ、手描きのストップモーションは、最初にスタイルを書くとクリップ全体で風合いが保たれます。
- **音を書きます。** 音声は動画と一緒に生成されます。ASMR の質感、音楽、セリフを書いたプロンプトには、それが入ります。
- **リアルさを壊すものは禁止します。** Vlog や DIY のプロンプトは CG、音楽、テキストのオーバーレイを除外し、本物の映像に見えるようにしています。
- **正確なレイアウトには開始フレームを使います。** 商品や設計図のカードはアップロードした画像から始まるため、何かが動き出す前に構図が決まります。

<a id="menu"></a>
## 📑 目次

- [⭐ おすすめ](#featured) (6)
- [🎬 シネマティック](prompts/cinematic_ja.md) (31) — 人間のようにふるまう動物、マクロショット、シュールな瞬間など、カメラの発想が際立つワンシーンの映像。
- [🥊 アクション](prompts/action_ja.md) (49) — 武侠の決闘からバイクの逃走まで、格闘、チェイス、スタント。
- [🎭 ドラマ・恋愛](prompts/drama_ja.md) (10) — 別れ、最初のまなざし、仕事の長い一日など、人を描く短いシーン。
- [🐉 ファンタジー・SF](prompts/fantasy-scifi_ja.md) (27) — ドラゴン、メカ、怪物、魔法をスケール大きく描いた映像。
- [🧸 アニメーション](prompts/animation_ja.md) (44) — アニメ、3D カートゥーン、クレイアニメ、水墨画、手描きのストップモーション。
- [🤳 Vlog・ライフスタイル](prompts/vlog-lifestyle_ja.md) (35) — スマホや MiniDV の映像、旅先の散歩、ゆったりした日常の瞬間。
- [👟 商品・美容・ファッション](prompts/product_ja.md) (55) — スキンケア、ジュエリー、食品、ファッションの CM。UGC 風のものも多くあります。
- [⏳ DIY・タイムラプス](prompts/craft-timelapse_ja.md) (26) — エポキシ床、リノベーション、手作りの品、料理を最初から最後まで見せる映像。
- [❓ よくある質問](#faq)
- [🔗 関連リンク](#related)

<a id="featured"></a>
## ⭐ おすすめ

<a id="cinematic-01"></a>
### 1. 赤いスクーターに乗る2匹の猫を車から撮影

作成者 [@Just_sharon7](https://x.com/Just_sharon7) · 15 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/seedance-2-0-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedance-2.0-prompts&utm_content=cinematic-01#cinematic-01)** · [元の投稿](https://x.com/Just_sharon7/status/2084901309988425731)

https://github.com/user-attachments/assets/a73e7827-858a-4f85-862a-f39b6bd24fd8

**プロンプト:**

```text
A highly realistic cinematic shot filmed from inside a moving car looking out the side window, capturing two cats riding a small red mini motorcycle on a suburban road. An orange tabby cat is driving, gripping the handlebars with both front paws, mouth open in a surprised or determined expression, ears slightly back from the wind. Behind it, a fluffy pure white cat is perched as a passenger, holding up a shiny empty metal food bowl with one paw while the other rests for balance, mouth wide open as if meowing or yelling. The motorcycle is a compact red mini bike with a visible headlight, black tires, and a small license plate area. Background shows a typical American suburban street with houses, trees, power lines, a concrete barrier, other cars passing, and a partly cloudy sky. Dynamic motion blur on the background to convey speed, natural daylight, humorous and absurd vibe.
```

<a id="fantasy-scifi-04"></a>
### 94. 戦士と白竜が溶岩の球を砕く

作成者 [@Zyrellix](https://x.com/Zyrellix) · 30 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/seedance-2-0-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedance-2.0-prompts&utm_content=fantasy-scifi-04#fantasy-scifi-04)** · [元の投稿](https://x.com/Zyrellix/status/2092121112746287527)

https://github.com/user-attachments/assets/0b3b595f-e1d6-4881-bbbc-52cc4c1b6977

**プロンプト:**

```text
A cinematic dark fantasy epic video in 8K resolution. Extreme macro close-up of a female warrior's eye, iris reflecting a burning molten celestial orb swirling inside dark storm clouds. Low-angle tracking shot as an East Asian female warrior clad in sleek black leather-and-steel armor walks through shallow water carrying an ornate key. She steps onto a circular stone platform engraved with glowing golden runes, surrounded by mist, cascading waterfalls, and ancient temple ruins. Above, a colossal magma-veined celestial sphere looms within a vortex of swirling clouds. She inserts the key into a moss-covered stone altar, triggering a massive circular runic array that launches vertical high-pressure water geysers into the sky. A giant, majestic white serpentine dragon with fiery orange eyes emerges from the mist. The warrior extends her hand as her eyes glow bright golden, establishing a powerful magical bond. The dragon turns upwards, soaring into the sky and unleashing a beam of pure radiant white energy directly into the celestial orb, causing it to shatter into shockwaves of blinding light. Epic cinematic scale, volumetric fog, photorealistic visual effects, Unreal Engine 5 render style, dark gray and golden color grading, hyper-detailed.
```

<a id="animation-19"></a>
### 136. クレイアニメのオデュッセウスとキュクロプス

作成者 [@miilesus](https://x.com/miilesus) · 15 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/seedance-2-0-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedance-2.0-prompts&utm_content=animation-19#animation-19)** · [元の投稿](https://x.com/miilesus/status/2080744222571848176)

https://github.com/user-attachments/assets/1b395962-dc6f-45db-a475-1c178df27617

**プロンプト:**

```text
Create a 3D claymation style animation of a cute caricature of Odysseus, wearing weathered bronze armor, a deep red cape, leather sandals, and windswept hair, sailing alone across a miniature stormy sea in a tiny wooden ship. A gigantic Cyclops suddenly rises from the water and reaches toward him. Odysseus calmly pulls out an enormous olive, launches it into the Cyclops’s mouth with a tiny catapult, and watches as the confused giant begins chewing happily. The storm instantly clears, the Cyclops gives him a thumbs up, and Odysseus takes a triumphant selfie with the giant in the background. Smooth expressive clay animation, epic orchestral music mixed with playful sound effects, handcrafted textures, cinematic lighting, mythological scale, absurd humor, viral energy.
```

<a id="craft-timelapse-11"></a>
### 262. 古タイヤがインフィニティミラーのテーブルに

作成者 [@Ruslanchain](https://x.com/Ruslanchain) · 24 秒 · 9:16 · **[▶ APIKO で実行](https://apiko.app/ja/seedance-2-0-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedance-2.0-prompts&utm_content=craft-timelapse-11#craft-timelapse-11)** · [元の投稿](https://x.com/Ruslanchain/status/2118023608815571361)

https://github.com/user-attachments/assets/a2352d5b-f26d-4725-962e-97309a2d59db

**プロンプト:**

```text
Vertical DIY video, photorealistic style. A man in a black baseball cap, gray t-shirt and black cargo pants kneels on a concrete patio beside a red brick wall with potted plants. He sprays foaming cleaner onto a filthy mud-caked car tire, scrubs it with a brush until white foam drips down, then wipes the tire spotless black with a cloth. He fits a round plywood disc inside the tire, drives screws with a yellow cordless drill, attaches three angled wooden legs, flips the tire upright into a sturdy table base and sets a round glass top on it. He coils a warm white LED strip around the inner rim, places the glass back on top, and plugs in a power cord from the side of the tire so the LEDs glow through the glass. The scene transitions to a cozy living room at night with a beige sectional sofa, a floor lamp and a round jute rug, where the glowing tire coffee table now sits as the centerpiece. The camera slowly pushes in on the tabletop, revealing a hypnotic infinite mirror tunnel of repeating golden LED rings receding into darkness. Warm ambient lighting, smooth camera movements, satisfying transformation montage, high detail, realistic textures and reflections.
```

<a id="action-02"></a>
### 33. ジュエリーブティックでの格闘

作成者 [@mimu_ai1](https://x.com/mimu_ai1) · 10 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/seedance-2-0-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedance-2.0-prompts&utm_content=action-02#action-02)** · [元の投稿](https://x.com/mimu_ai1/status/2091215411341930633)

https://github.com/user-attachments/assets/42027033-7a36-4323-8ee4-32092c469add

**プロンプト:**

```text
A dynamic, cinematic action sequence inside a luxury jewelry boutique at night. A confident young woman with long dark hair, olive skin, and sharp green eyes is the hero. She wears an elegant emerald silk evening gown and gold earrings. Three masked thieves in black tactical gear attempt a robbery, and she single-handedly defeats them with fast, precise martial arts choreography. She vaults over glass display cases, shattering them in dramatic slow motion as diamonds, pearls, and glass shards scatter and sparkle through the air like rain, catching warm spotlight beams. She slides across a marble counter, throws one attacker into a shelf of watches, and disarms the last with a spinning kick. At the end, she stands calm amid the glittering wreckage, picks up a single diamond ring, examines it in the light, and looks directly into the camera with a faint smile. Dynamic handheld camera, whip pans, slow-motion inserts, moody warm lighting with deep shadows, realistic physics, high production value, cinematic style, 4K.
```

<a id="cinematic-15"></a>
### 15. 底なしの峡谷で崩れていく吊り橋

作成者 [@zyvaoz](https://x.com/zyvaoz) · 15 秒 · 16:9 · **[▶ APIKO で実行](https://apiko.app/ja/seedance-2-0-prompts?utm_source=github&utm_medium=case&utm_campaign=awesome-seedance-2.0-prompts&utm_content=cinematic-15#cinematic-15)** · [元の投稿](https://x.com/zyvaoz/status/2081398750996746385)

https://github.com/user-attachments/assets/f87e11b6-1311-4689-a53f-ce51683d2b29

**プロンプト:**

```text
0-3 sec:
A vast canyon with no visible bottom. A rope bridge spans the gap, wooden planks suspended on frayed ropes. A lone traveler steps onto the first plank.

3-6 sec:
The traveler takes a step. Behind them, the plank they left dissolves into mist. The ropes unravel silently. The bridge shortens. No return possible.

6-9 sec:
More steps. Each plank crumbles after use. The traveler glances back. Nothing but empty air. They grip the rope rail tighter. The end grows closer.

9-12 sec:
The traveler runs now. Planks dissolve faster. The bridge disintegrates behind them in a cascading wave. The far edge approaches. One final leap.

12-15 sec:
The traveler lands on solid ground. They turn. The entire bridge is gone. Only the two rope stumps remain, swaying over the void. Fade to black.

Sound: Wood creak, plank snap, rope fray, running footsteps, landing thud, silence.
```

- **[🎬 「シネマティック」の全 31 件を見る](prompts/cinematic_ja.md)**
- **[🥊 「アクション」の全 49 件を見る](prompts/action_ja.md)**
- **[🎭 「ドラマ・恋愛」の全 10 件を見る](prompts/drama_ja.md)**
- **[🐉 「ファンタジー・SF」の全 27 件を見る](prompts/fantasy-scifi_ja.md)**
- **[🧸 「アニメーション」の全 44 件を見る](prompts/animation_ja.md)**
- **[🤳 「Vlog・ライフスタイル」の全 35 件を見る](prompts/vlog-lifestyle_ja.md)**
- **[👟 「商品・美容・ファッション」の全 55 件を見る](prompts/product_ja.md)**
- **[⏳ 「DIY・タイムラプス」の全 26 件を見る](prompts/craft-timelapse_ja.md)**

<a id="faq"></a>
## ❓ よくある質問

<details>
<summary><b>Seedance 2.0 のプロンプトは無料で使えますか？</b></summary>

どれもコピー、編集、実行できます。プロンプトと動画の権利は各カードに記載した制作者にあるため、クリップを商用で再利用する前に元の投稿を確認してください。

</details>

<details>
<summary><b>Seedance 2.0 の動画はどれくらいの長さにできますか？</b></summary>

1リクエストあたり4〜15秒で、解像度は480p、720p、1080p です。このページの長いカードは複数のクリップから作っています。

</details>

<details>
<summary><b>どのアスペクト比に対応していますか？</b></summary>

16:9、9:16、1:1、4:3、3:4、21:9 です。

</details>

<details>
<summary><b>参照画像、参照動画、参照音声は使えますか？</b></summary>

使えます。参照画像は最大9枚、参照動画は最大3本（合計15秒まで）、参照音声は最大3本まで指定でき、指定した順に @Image1、@Video1、@Audio1 と呼びます。開始フレーム（終了フレームの追加も可）は参照メディアと併用できません。

</details>

<details>
<summary><b>プロンプトはどれくらいの長さまで書けますか？</b></summary>

最大20,000文字です。セリフ、音、カメラの指示もすべてプロンプトに書きます。

</details>

<details>
<summary><b>Seedance 2.0 と Seedance 2.5 のどちらを使うべきですか？</b></summary>

Seedance 2.5 は最大30秒のクリップを作れ、参照も多く渡せます（画像30枚、動画10本、音声10本）。15秒に収まるアイデアなら、ほとんど Seedance 2.0 で足ります。それぞれの1秒あたりの料金はモデルページに掲載しています。

</details>

<details>
<summary><b>作例とクリップが違うのはなぜですか？</b></summary>

実行のたびに結果は変わります。また制作者が参照、別の解像度、Seedance 2.0 Fast を使っている場合もあります。比べるときは1回に1か所ずつ変えてください。

</details>

<details>
<summary><b>API でプロンプトを実行するには？</b></summary>

model を seedance-2.0 にして、プロンプトを prompt として /v1/videos に POST し、タスクをポーリングしてから動画をダウンロードします。すべてのフィールドは API ドキュメントに記載しています。

</details>


<a id="related"></a>
## 🔗 関連リンク

- [Seedance 2.0 プロンプト集 · apiko.app](https://apiko.app/ja/seedance-2-0-prompts?utm_source=github&utm_medium=related&utm_campaign=awesome-seedance-2.0-prompts)
- [Seedance 2.0 を試す](https://apiko.app/ja/models/seedance-2.0?utm_source=github&utm_medium=related&utm_campaign=awesome-seedance-2.0-prompts)
- [Seedance 2.0 API ドキュメント](https://apiko.app/ja/docs/api-manual/video-series/seedance/seedance-2.0?utm_source=github&utm_medium=related&utm_campaign=awesome-seedance-2.0-prompts)
- [Seedance 2.5 プロンプト集](https://apiko.app/ja/seedance-2-5-prompts?utm_source=github&utm_medium=related&utm_campaign=awesome-seedance-2.0-prompts)
- [Kling 4.0 プロンプト集](https://apiko.app/ja/kling-4-0-prompts?utm_source=github&utm_medium=related&utm_campaign=awesome-seedance-2.0-prompts)
- [すべてのプロンプト集](https://apiko.app/ja/prompts?utm_source=github&utm_medium=related&utm_campaign=awesome-seedance-2.0-prompts)
- [APIKO API コード例](https://github.com/tong0619453646-dev/apiko-ai-api-examples)

**その他のプロンプト集**

- [Awesome Seedance 2.5 Prompts](https://github.com/tong0619453646-dev/awesome-seedance-2.5-prompts/blob/main/README_ja.md)
- [Awesome Kling 4.0 Prompts](https://github.com/tong0619453646-dev/awesome-kling-4.0-prompts/blob/main/README_ja.md)
- [Awesome GPT Image 2.6 Prompts](https://github.com/tong0619453646-dev/awesome-gpt-image-2.6-prompts/blob/main/README_ja.md)
- [Awesome Nano Banana 2.1 Prompts](https://github.com/tong0619453646-dev/awesome-nano-banana-2.1-prompts/blob/main/README_ja.md)
- [Awesome GPT Image 2.5 Prompts](https://github.com/tong0619453646-dev/awesome-gpt-image-2.5-prompts/blob/main/README_ja.md)
- [Awesome GPT Image 2 Prompts](https://github.com/tong0619453646-dev/awesome-gpt-image-2-prompts/blob/main/README_ja.md)
- [Awesome Claude Opus 5.5 Video Prompts](https://github.com/tong0619453646-dev/awesome-claude-opus-5.5-video-prompts/blob/main/README_ja.md)
- [Awesome Claude Fable 5.2 Video Prompts](https://github.com/tong0619453646-dev/awesome-claude-fable-5.2-video-prompts/blob/main/README_ja.md)
- [Awesome Seedream 5.5 Prompts](https://github.com/tong0619453646-dev/awesome-seedream-5.5-prompts/blob/main/README_ja.md)
- [Awesome Wan 3.0 Prompts](https://github.com/tong0619453646-dev/awesome-wan-3.0-prompts/blob/main/README_ja.md)

<a id="license"></a>
## 📄 ライセンスと出典

プロンプトと生成動画の権利は、各カードに記載した制作者に帰属します。各カードから X の元の投稿へ移動できます。 タイトル・解説・翻訳およびビルドスクリプトは [CC BY 4.0](LICENSE) で公開しています。

この一覧が役に立ったら、⭐ を付けてもらえると他の人にも届きやすくなります。
