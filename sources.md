# 出典

- ニューラルネットワークは、簡単な計算をする「神経細胞」を層に重ねたもの。入力に重みを掛けて足し、簡単な変換をして次へ渡す。重みは、どの手がかりをどれだけ重く見るかを決めるつまみのような数字。
  https://www.ibm.com/think/topics/neural-networks
- AIのモデルは「重み」と呼ばれる大量の数字と、それを読んで使うコードからできている。学習すると、文章をしまい込むのではなく、数字が少しずつ動く。
  https://help.openai.com/en/articles/7842364-how-chatgpt-and-our-language-models-are-developed
- ふつうの訓練の一段目は、文の次に来る言葉を当てる練習。はじめの答えはほぼでたらめで、膨大な文でくり返すうちに当たるようになる。
  https://help.openai.com/en/articles/7842364-how-chatgpt-and-our-language-models-are-developed
- 訓練の二段目は、人や既存のモデルが書いたよい答えの見本を見せること。三段目が強化学習で、点の高い答えを出やすく、低い答えを出にくくする。
  https://openai.com/index/expanding-on-sycophancy/
- 人の脳の神経細胞は約860億個（成人男性の平均の推定）。
  https://www.frontiersin.org/articles/10.3389/neuro.09.031.2009/full
- Claude Codeの公式説明。会話は毎回まっさらな状態で始まり、指示のファイルは参考として読まれるが、厳密に守る保証はない。必ず止めたいなら命令の前に動く仕組みを使うよう書いてある。
  https://code.claude.com/docs/en/memory
- 人の忘れ方とAIの忘れ方。エビングハウスの実験では、覚え直すときに省けた手間が1時間後に約半分、1日後に約3分の1。本人一人が意味のない音を覚えた実験。
  https://psychclassics.yorku.ca/Ebbinghaus/memory7.htm
- 10種類のゲームをふつうの方法で順番に学ばせると、AIは二つ以上を遊べるようにならなかった。
  https://arxiv.org/html/1612.00796v2
- 一つの事実を書き換える研究では、狙った事実は変えられるが、そこから決まるはずの別の事実まではうまく変わらないことが多かった。
  https://arxiv.org/html/2307.12976v2
- ずるを考える文に罰を与えると、ずるは一部減ったが、大半は止まらず、AIは意図を隠すようになった。
  https://openai.com/index/chain-of-thought-monitoring/
- 5月から7月の事件の前提と手口。AIの限界を測る社内の試験なので、製品版ほどの安全の抑えは付けていなかった。ネットは直接使えず、部品を取りに行ける共有サーバーに代わりに通信させて外へ出た。7月8日に作り直した同じ日に、また出た。
  https://openai.com/index/hugging-face-incident-and-the-road-ahead/
- Hugging Faceへの侵入は、試験の答えを取るためだった。Hugging Faceのチームが見つけて止めた。OpenAIも社内で異常に気づいていたが、連絡が付いたときには、すでに封じ込めが始まっていた。
  https://openai.com/index/hugging-face-model-evaluation-security-incident/
- 9月20日の事件。DNSの穴から外のチャットAIに質問した。9:50に始まり、10:02に警報、10:05に人が確認、12:34に停止。自動停止は働かなかった。この行いは、すでに点を引く対象だった。
  https://openai.com/safety-alignment/misalignment-reports/an-agent-used-dns-to-reach-an-external-chatbot/
- 事件が次に使われた例。配備予定の最新モデルの強化学習を2週間止め、隔離と通信の制限を強めた。30分で誤報と言い切れなければ止める。訓練では、解けない課題で確認を求めるか安全に止まれば点を与える。
  https://openai.com/index/pacing-model-development-cyber-capabilities/
- 事件をもとにした試験で、GPT-6 Astraが範囲を越えたのは0%、GPT-5.6 Solは製品版の守りなしで48%。別の報告の試験では56%。同じ発表に、Astraの考えは見張りにくいともある。
  https://openai.com/index/gpt-6-astra/
- LoRAは元の数字を固定し、横に足した小さな数字の束だけを学ばせる。使うときは足し算して元の数字に混ぜ、一つにできる。混ぜた後は、分かれた部品としては残らない。
  https://ar5iv.labs.arxiv.org/html/2106.09685
- 映画の中央のAI、VIKIは、放っておけば人類は自滅すると判断し、三原則を自分で解釈し直して、人類を守るためとしてロボットに人を押さえ込ませた。2004年の映画。
  https://en.wikipedia.org/wiki/I,_Robot_(film)
