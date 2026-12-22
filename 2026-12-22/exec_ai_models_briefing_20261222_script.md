# 最新AIモデル動向　役員向け発表原稿

2026年12月22日（対象：12月15日〜22日、現地発表日）

全8枚・読み上げ目安：6分20秒。HTMLのNキーでも表示できます。

## 1 / 8　AIの能力境界が、再び広がった

**約30秒**

今週にかけてGoogle、Anthropic、OpenAIから相次いでモデルの発表がありました。約1週間で何が変わったのかを、性能、業務コスト、最先端モデルの3点からご説明します。特に、日常業務のコストが下がる一方、これまで難しかった研究開発にもAIが使われ始めている点が重要です。

---

## 2 / 8　約1週間で3社が10モデルを発表・公開

**約40秒**

12月15日からの約1週間に、3社から確認できたモデルは10種類です。ここでは音声モデルの派生版と限定提供も数えています。全部が通常のチャット用というわけではありません。大量文書の判定、自然な対話、汎用業務、研究開発と、用途に応じた分化が進んでいます。まずは汎用モデルの比較です。

---

## 3 / 8　Opus 5.6が従来の上位モデルを超えた

**約50秒**

今回最も目立つのはOpus 5.6です。汎用知能の指標では前モデル55から65に伸びました。しかも、11月に発表された上位のFable 5.2の62を超えています。右側はコーディングの評価で、ここでもOpus 5.6とSonnet 5.6は非常に高い水準です。一方で、これらの評価は推論条件や得意領域が異なるので、単純に全業務で勝ったという意味ではありません。

---

## 4 / 8　高い能力をより低い費用で使える

**約55秒**

次は経済性です。Opus 5.6は前モデルと同じ価格ですが、Fableの半額で、いくつかの評価ではより高い点数が出ています。またGoogleはHeliumという高速・低価格モデルを発表し、同等の知能で出力トークンを40%以上減らし、社内のコーディング評価では費用を20から30%減らしたと報告しています。同じ金額でできることが増えています。ただし実際の業務では、再試行や推論量で費用が動くため、単価でなく1件の完了コストで比較すべきです。

---

## 5 / 8　対話以外の専用モデルも実用域を広げる

**約45秒**

もう一つは用途特化です。Decision 2は文章を生成せず、指定した基準に対する確率スコアを返します。たとえば大量のニュースを分類するような処理で、実用性が上がりそうです。もう一方ではGoogleとOpenAIが、話しながら映像も理解し続けるモデルを発表しました。会話の順番を待つAIから、共同で作業しながら状況に反応するAIに近づきます。これらの利用例は当社での効果を実測したものではなく、検証候補です。

---

## 6 / 8　GPT-Adaは研究開発そのものに関与

**約60秒**

ここからは最先端の話です。OpenAIはGPT-Adaを招待制で公開しました。左はCPUを仕様から設計し、性能をシミュレーションした結果です。合格した設計の推定性能は基準の5倍で、GPT-6.3 Astraでは2.1倍でした。実機の測定ではありません。右はJavaScriptエンジンの開発例で、約70体のエージェントを並列に動かし、2日で37万行超のコードとテストを作りました。最終調整には複数モデルも使用しています。大量の計算資源を使った事例ですが、設計判断を含めて大規模な仕事を進める力が伸びていることが分かります。物理学でも人間と共同の研究成果が出ています。

---

## 7 / 8　一般公開モデルと内部の最先端モデルに差が生まれる

**約55秒**

最後の技術的な論点です。従来の上位モデルFableは5.2のまま、一般向けのOpusが複数の評価でこれを上回りました。次世代Fableが存在していて公開を待っている、というのは考えられますが、確認された事実ではありません。ただし、Anthropicは実際に安全対策でOpusの公開を遅らせ、公開モデルの一部LLM研究能力の向上を意図的に抑えています。内部研究モデルに同じ制限はないとも明言しています。GPT-Adaも招待制です。公開モデルの性能と、企業内で開発されている技術の最先端は、必ずしも同じではなくなっています。

---

## 8 / 8　業務評価の対象を広げ、実測で導入判断する

**約45秒**

まとめます。今回の発表は単にモデルの順位が入れ替わったという話ではありません。既存業務では、同じ品質をより安く実現できる可能性があります。新たな専用モデルで文書分類などを検討でき、高難度の研究開発にもAIが関与し始めています。これまで検討して見送った業務も、改めて固定の評価課題で試す価値があると考えます。もちろん、規程、権限、情報管理、成果物の検証は引き続き人間側の責任です。以上です。


## 出典一覧

- decision: https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/
- googlelive: https://blog.google/intl/ja-jp/company-news/technology/gemini-live-duplex-1/
- googlehelium: https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/
- anthropic: https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6
- fable: https://www.anthropic.com/claude-fable-and-mythos-5-2
- aa: https://artificialanalysis.ai/models/comparisons
- astra: https://developers.openai.com/api/docs/models/gpt-6.3-astra
- live: https://openai.com/index/introducing-gpt-live-1-2/
- livecard: https://deploymentsafety.openai.com/gpt-live-1-2/alignment
- ada: https://openai.com/index/voyager/
- adacard: https://deploymentsafety.openai.com/gpt-ada
- physics: https://openai.com/index/gpt-ada-physics/
- epoch: https://epoch.ai/models/gpt-ada
- cyber: https://www.reuters.com/business/retail-consumer/openai-offers-select-firms-access-powerful-internal-ai-models-days-after-agents-2026-12-21/
- safeguards: https://www.anthropic.com/news/expanding-safeguards-ai-research
- js: https://github.com/openai/jillclimb
