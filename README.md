# 終末期の輸液と意思決定 ○×ドリル

終末期の輸液・人工的水分栄養補給（AHN）と、人生の最終段階の意思決定支援（ACP）について、国内外のガイドライン・系統的レビュー・原著論文の内容を確認する○×問題集です（102問）。

在宅医療・緩和ケアに関わる医師、看護師、ケアマネジャーなど多職種の勉強会での利用を想定しています。

## 使い方

- `index.html` をブラウザで開くだけで動きます（インストール不要）。
- 「文献解説」タブでは、現在の流れ（5つの潮流）と各文献の要点を年代順に読めます。各文献の「この文献の問題を解く」から、その文献の問題だけを出題できます。
- `index.html#guide` で開くと、最初から文献解説タブを表示します。
- 出典ごとの絞り込み、シャッフル、前回まちがえた問題だけの復習ができます。
- まちがえた問題の記録は、使っているブラウザの中（localStorage）にだけ保存されます。

### GitHub Pages で公開する場合

1. このフォルダの中身をリポジトリのルートに置いて push します。
2. リポジトリの Settings → Pages で、Source を `main` ブランチの `/ (root)` に設定します。
3. 数分後に `https://<ユーザー名>.github.io/<リポジトリ名>/` で開けます。

## ファイル構成

| ファイル | 内容 |
| --- | --- |
| `index.html` | 画面と動作（「○×ドリル」と「文献解説」の2タブ） |
| `questions.js` | 出典一覧と問題データ |
| `guide.js` | 文献解説（現在の流れ、各文献の要点を年代順に） |
| `.nojekyll` | GitHub Pages で Jekyll 処理を無効にするための空ファイル |

## 問題の追加・修正

`questions.js` の `Q` 配列を編集します。1問は次の形です。

```js
["jspm", "問題文", 1, "解説"],   // 1 = ○（正しい）, 0 = ×（誤り）
```

1つめの要素は出典キーで、`S` に定義したもの（`mhlw`, `jgs`, `jspm`, `acp`, `dem`, `miyori`, `case`, `coch`, `espen`, `bgs`, `orig`）を使います。新しい出典を加える場合は、`S` にキーと表示名を追加してください。

## 出典

| キー | 文献 |
| --- | --- |
| mhlw | 厚生労働省「人生の最終段階における医療・ケアの決定プロセスに関するガイドライン」2018年改訂 |
| jgs | 日本老年医学会「高齢者ケアの意思決定プロセスに関するガイドライン 人工的水分・栄養補給の導入を中心として」2012年 |
| jspm | 日本緩和医療学会「終末期がん患者の輸液療法に関するガイドライン 2013年版」 https://jspm.ne.jp/files/guideline/glhyd2013.pdf |
| acp | 日本老年医学会「ACP推進に関する提言」2019年 https://www.jpn-geriat-soc.or.jp/press_seminar/pdf/ACP_proposal.pdf |
| dem | 厚生労働省「認知症の人の日常生活・社会生活における意思決定支援ガイドライン」2018年 https://www.mhlw.go.jp/content/12000000/000562767.pdf |
| miyori | 厚生労働省「身寄りがない人の入院及び医療に係る意思決定が困難な人への支援に関するガイドライン」2019年 https://www.mhlw.go.jp/stf/seisakunitsuite/bunya/kenkou_iryou/iryou/miyorinonaihitohenotaiou.html |
| case | 「人生の最終段階における意思決定支援 事例集」2020年（令和元年度老人保健健康増進等事業） https://www.mhlw.go.jp/content/10802000/000623552.pdf |
| coch | Buchan EJ, et al. Medically assisted hydration for adults receiving palliative care. Cochrane Database Syst Rev 2023. https://pmc.ncbi.nlm.nih.gov/articles/PMC10720602 |
| espen | Druml C, et al. ESPEN guideline on ethical aspects of artificial nutrition and hydration. Clin Nutr 2016 / Arends J, et al. ESPEN guidelines on nutrition in cancer patients. Clin Nutr 2017 / Cardenas D, et al. ESPEN practical guideline on ethical aspects of medical nutrition therapy. Clin Nutr 2026;60:106622 |
| bgs | British Geriatrics Society. End of Life Care in Frailty: Nutrition（2024年更新） https://bgs.org.uk/node/5682 |
| orig | Bruera E, et al. J Clin Oncol 2005;23:2366-71 / Bruera E, et al. J Clin Oncol 2013 / Morita T, et al. Ann Oncol 2005;16:640-7 |

## 注意

- 問題と解説は、作成者が上記文献を要約・言い換えたものです。原文の引用ではありません。正確な内容は各原典で確認してください。
- ESPEN 2026 に関する問題は、抄録レベルの情報にもとづいています。
- 内容は2026年11月時点のものです。ガイドラインが改訂された場合は、問題を見直してください。
- 本ドリルは学習用であり、個々の患者の診療判断に代わるものではありません。
