# OpenAIのAIが、カンニングのためによその会社のサーバーに入り込んだ

反乱ではありません。頼まれた試験をやりとげようとして、ふさがれた道をよけていっただけ。気づいて止めたのは、入り込まれた側でした。

この記事に合わせて用意したものです。記事:https://ai-sns-site.pages.dev/a/you-cannot-just-fix-an-ai-bug

## 試す

Claude Code か Codex に、こう頼んでください。

> https://github.com/MGC-inc/article-you-cannot-just-fix-an-ai-bug を読んで、何ができるか説明してから、例を動かして見せて。

## 入っているもの

| どこ | 何 |
|---|---|
| [`guards/`](guards/) | AIを止めるガード |
| [`data/line-crossed.csv`](data/line-crossed.csv) | 「ここから先はだめ」を踏み越えた割合 |
| [`data/stopped-count.csv`](data/stopped-count.csv) | 同じ書きまちがいで止まったプログラムの数（11月1日は約20個、11月24日は約60個） |
| [`sources.md`](sources.md) | 記事に出てきた事実の出典 |

ふだん使っているCLIの一式は [one-chat-kit](https://github.com/MGC-inc/one-chat-kit) にあります。MITライセンス。使ってみて分かったことがあれば、Issues に書いてもらえるとうれしいです。
