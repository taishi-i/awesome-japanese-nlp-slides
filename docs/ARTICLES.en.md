# awesome-japanese-nlp-slides — Articles

![Awesome Japanese NLP Slides](../images/awesome-japanese-nlp-slides.png)

[日本語 (Japanese)](https://github.com/taishi-i/awesome-japanese-nlp-slides/blob/main/docs/ARTICLES.ja.md) | [English](https://github.com/taishi-i/awesome-japanese-nlp-slides/blob/main/docs/ARTICLES.en.md) | [繁體中文 (Chinese)](https://github.com/taishi-i/awesome-japanese-nlp-slides/blob/main/docs/ARTICLES.zh-hant.md) | [简体中文 (Chinese)](https://github.com/taishi-i/awesome-japanese-nlp-slides/blob/main/docs/ARTICLES.zh-hans.md)

← Back to the [slide list](https://github.com/taishi-i/awesome-japanese-nlp-slides/blob/main/docs/README.en.md)

A curated list of web pages and blog posts on Japanese natural language processing (NLP), written by companies and individual developers.
Organized under the same 32 topics as the [slide list](https://github.com/taishi-i/awesome-japanese-nlp-slides/blob/main/docs/README.en.md).

583 articles across 32 categories.

Article titles are kept as published, so most of them are in Japanese.

> [!NOTE]
> This list is updated regularly, with new articles added all the time.

## 🎉 The Latest Additions

Articles added to this list in the last 7 days. Each one stays here for 7 days from the day it was added.

**Japanese Text Analysis (Morphological & Syntactic)**
- [「はな」は花か鼻か：Apple のトークナイザーと JMdict で日本語の単語を引く](https://zenn.dev/tudoran/articles/e06d16e20c7bca) - Igor Tudoran (2026-12)

**Dictionaries, Kana-Kanji Conversion & Japanese Input (IME)**
- [自作 IME の変換ミスを追ったら評価リークが見つかった話 — 自作 LM を手放して本家 KenLM trie に乗り換えるまで](https://zenn.dev/kuwafu1618/articles/9a10dd62709d9a) - kuwafu (2026-12)
- [「最中」はもなか？さいちゅう？ 漢字の読み分けはLLMより Open JTalk + tsqyomi が正確だった](https://zenn.dev/yellowback/articles/kanji-reading-openjtalk-tsqyomi) - ono（YellowBack） (2026-12)
- [Googleのmecari入門 ― 読みとピッチアクセントを推定する](https://zenn.dev/tuna_takenoko/articles/google-mecari-reading) - ツナ (2026-12)

**Word & Sentence Embeddings**
- [Sarashina3.2v embedding: 日本語に強い国産マルチモーダル埋め込みモデル](https://www.sbintuitions.co.jp/blog/entry/2026/12/24/130212) - 小川隼斗（SB Intuitions） (2026-12)

**Building Japanese LLMs (Pretraining & Corpus Construction)**
- [RTX4090で日本語LLMはフルスクラッチできるのか](https://zenn.dev/kiakiraki/articles/4f2592ebe1c6bc) - あきらき (2026-12)

**Fine-tuning & Post-training**
- [RTX 4070でQwen3.5-4Bの指示追従を42%→62.7%に伸ばした全記録](https://zenn.dev/youshin/articles/syki-lite-v8-muon-release) - youshin (2026-12)
- [LLM-jp-4.2 モデルの公開](https://llm-jp.nii.ac.jp/blog/llm-jp-4-2-8b/) - 児玉貴志, Yunang Wu, 清丸寛一, 目時大暉（LLM-jp） (2026-12)
- [勾配を使わずにSarashinaの挙動は変えられるか？ LLMに重みを直接書き換えてもらった](https://www.sbintuitions.co.jp/blog/entry/2026/12/23/104557) - 樋口啓太（SB Intuitions） (2026-12)
- [Weight Space Programming で重みを書き換えるとき、Astra は何を考えたのか](https://tech-blog.abeja.asia/entry/advent-2026-day23-1) - 中西（ABEJA） (2026-12)

**LLM Inference Optimization & Serving**
- [vLLM の構造化出力で JSON が閉じずに空白が続く原因と対策](https://zenn.dev/moz_sec/articles/vllm-structured-output-never-end) - moz-sec (2026-12)
- [ARC-AGI-3の上位解法に学ぶLLMの推論高速化](https://zenn.dev/mkj/articles/arc-agi-3-inference) - 奥村（松尾研究所） (2026-12)

**Evaluation & Benchmarks**
- [『JamC-QA-V2』: 日本の文化や風習に特化した質問応答ベンチマークの拡張](https://www.sbintuitions.co.jp/blog/entry/2026/12/25/170307) - 吉田奈央, 岡照晃（SB Intuitions） (2026-12)

**Full-text Search & Search Infrastructure**
- [「浴槽」と検索すると「バス」がヒットする？ OpenSearchを使ったプレスリリース検索の改善](https://developers.prtimes.com/2026/12/24/opensearch-press-release-search-improvement) - 柳龍哉（PR TIMES） (2026-12)

**Search & RAG**
- [検索成功後に消える条件：行政FAQで検証するRAG回答の忠実性](https://zenn.dev/nyondev/articles/govbot-faq-combined) - NyonDev (2026-12)
- [同じモデル・同じデータでRecall@5が0.91から0.15に落ちた — 構造化データRAGで仮説を2回捨てた評価設計](https://zenn.dev/tatsuya7899/articles/69_structured-rag-eval-design) - Tatsuya Sasaki (2026-12)
- [RAGに高度なチャンキングは本当に必要か？最新手法を比較検証](https://zenn.dev/softbank/articles/14b7e4987f15ee) - 庄司（ソフトバンク） (2026-12)
- [「検索するRAG」から「考えるRAG」へ。AI情報検索の新常識、PageIndexの実力とは？](https://zenn.dev/otsuboyasunori/articles/41a2b341ee419d) - yasu (2026-12)
- [社内文書RAGでベクトルDBは要るか検証したら、pgvectorのHNSW既定値がrecallを静かに落としていた](https://zenn.dev/tama_program/articles/rag-vector-db-necessity) - tama_program (2026-12)

**LLM Application Development & Operations**
- [評価駆動開発の歴史から、2 年前の「継続的評価」の取り組みを振り返る](https://zenn.dev/asei/articles/history-of-evaluation-driven-development) - Asei Sugiyama (2026-12)

**LLM Safety & Security**
- [僕がご主人だよ ― ローカルLLM 5モデルでプロンプトインジェクションを検証した](https://qiita.com/Iwao_0608/items/389159de5154180a0346) - Iwao_0608 (2026-12)

**Information Extraction, NER & Annotation**
- [日本語WebページをJSONにする2Bモデル「Yomitori-2B」を公開しました](https://zenn.dev/naveed92/articles/6342b2ddc7aa2c) - Naveed Afzal (2026-12)

**Document AI & OCR**
- [文字数は足りていた — 化けた PDF の文字層が OCR をすり抜けて索引に入った話](https://zenn.dev/shinsei99/articles/garbled-pdf-passed-as-thick-text) - shinsei99 (2026-12)
- [そのPDFの数値、本当に正しい？ SnowflakeのAI\_PARSE\_DOCUMENT読み取り結果を1セルずつ照合してみた](https://zenn.dev/nttdata_tech/articles/af63dd130e8c7d) - yasu（NTT DATA） (2026-12)
- [PDF を Markdown にする道具12個を、日本の統計と公開ベンチで比べた](https://zenn.dev/shotanagafuchi/articles/5d9767f58230ab) - Shota Nagafuchi (2026-12)

**Machine Translation**
- [辞書の語義をプロンプトに入れると翻訳が悪くなった：日英翻訳モデルを作り直した記録](https://zenn.dev/ryanfarrar/articles/dc547df0e81946) - ryanfarrar1 (2026-12)
- [Gemma 4の構造を活かした小型翻訳モデル開発 : Logit蒸留からCPO, 非対称量子化まで](https://zenn.dev/knowledgework/articles/2f951461067ff2) - Taein Kim（ナレッジワーク） (2026-12)
- [PLaMo 3 Translateがうまく翻訳できない文章を探索してみた](https://zenn.dev/hukuda222/articles/b9cdfd9e135078) - hukuda222 (2026-12)

**Speech Recognition & Speech Processing**
- [【論文サク読み 第28回】ATLAS: Agentic ASR Tuning for Research Labor Scaling](https://zenn.dev/team_nishika/articles/1a938b1673c2dd) - 渡辺（Nishika） (2026-12)
- [Gemini Decisionに音声を直接渡して、電話の用件を振り分けられるか](https://zenn.dev/genax_corp/articles/20261222-gemini-decision-voice-agent) - 箕輪（Gen-AX） (2026-12)
- [エッジ向け日本語TTSが続々登場！M5Stack CoreP4Xでベンチマークしてみた](https://qiita.com/nnn112358/items/71e3ecd63e416d475bf3) - nnn112358 (2026-12)
- [DeBERTa 抜きで原版並みの音質。73 MiB 単一 ONNX 日本語 TTS「KotoLite v1.0」](https://zenn.dev/guangchen233/articles/7aa086316afc46) - GuangChen233 (2026-12)
- [日本語ASR 13条件の精度をFLEURS test 650件で測った](https://qiita.com/SatoshiGachiFujimoto/items/4d02b69d7f8ce44183f0) - 藤本賢志 (2026-12)
- [難読漢字を読むSakana AIの日本語TTS "LongTail-TTS" をDatabricksで動かし読みの正確さも測った](https://zenn.dev/hiouchiy/articles/af1c5b7c3bc54c) - Hiroshi Ouchiyama (2026-12)
- [Amazon TranscribeとSpeech-to-Text（Chirp 3）で日本語の文字起こしを比べてみた](https://qiita.com/masatomasato1224/items/4783cb090e0716b45257) - suzuki masato（エイチームライフデザイン） (2026-12)
- [Nano JA / Pico JA：軽量・高精度なApache 2.0日本語音声認識モデル](https://zenn.dev/hkomi/articles/c9369b63688a79) - hKomi (2026-12)
- [「えー」を数えるアプリを作ったら、音声認識が「えー」を消していた話](https://qiita.com/kyne6111/items/3ab9c24647727ea3e24d) - 無川（NTTテクノクロス） (2026-12)

**Dialogue Systems & Spoken Dialogue**
- [Gemini Live APIやGPT-Liveの日本語は、文字起こしと声が違うことがある](https://zenn.dev/koromo_io/articles/realtime-voice-api-japanese-phone-benchmark) - 笠原元輝（koromo） (2026-12)
- [第8回対話システムライブコンペティションで最優秀賞をいただいた人型ロボット店長システムの構成](https://zenn.dev/tash_base/articles/dslc8-humanoid-store-manager) - Yusei Tashiro (2026-12)
- [対話の途中で届く指令に全二重音声対話モデルを追従させる](https://zenn.dev/tash_base/articles/haru-mid-dialogue-directive) - Yusei Tashiro (2026-12)

**Generation, Summarization & Proofreading**
- [会議の文字起こしから「えっと」をローカル LLM や軽量モデルで消すときの頼み方](https://zenn.dev/fukunagajiro/articles/llm-transcript-cleanup) - ジロ (2026-12)
- [文書校正業務をAIエージェントで楽にしてみた](https://qiita.com/sato_guchi/items/2ab9cab61094437bca2e) - sato_guchi (2026-12)

**Interpretability, Analysis & Linguistic Perspectives**
- [softmax の情報幾何学と dual steering - ICML 2026 論文](https://zenn.dev/snaka0213/articles/1ba37de4fdc758) - Shinichiro NAKAMURA (2026-12)

**Industry Applications & Case Studies**
- [架電音声データを現場改善につなげるまで: 生成 AI モデルを活かすための現実的な落とし所](https://zenn.dev/digitalgrid/articles/841ac78fb3ab74) - 菅沼（デジタルグリッド） (2026-12)

_Updated on 2026-12-29_

## Contents

- [Getting Started / Big Picture](#getting-started--big-picture)
- [Conference Tutorials](#conference-tutorials)
- [University Lectures & Course Materials](#university-lectures--course-materials)
- [Japanese Text Analysis (Morphological & Syntactic)](#japanese-text-analysis-morphological--syntactic)
- [NLP Library & Tool Development](#nlp-library--tool-development)
- [Japanese Text Normalization & Spelling Variants](#japanese-text-normalization--spelling-variants)
- [Dictionaries, Kana-Kanji Conversion & Japanese Input (IME)](#dictionaries-kana-kanji-conversion--japanese-input-ime)
- [Word & Sentence Embeddings](#word--sentence-embeddings)
- [Pretrained Models & Transformers](#pretrained-models--transformers)
- [Large Language Models (Overview & Trends)](#large-language-models-overview--trends)
- [Building Japanese LLMs (Pretraining & Corpus Construction)](#building-japanese-llms-pretraining--corpus-construction)
- [Fine-tuning & Post-training](#fine-tuning--post-training)
- [LLM Inference Optimization & Serving](#llm-inference-optimization--serving)
- [Evaluation & Benchmarks](#evaluation--benchmarks)
- [Full-text Search & Search Infrastructure](#full-text-search--search-infrastructure)
- [Search & RAG](#search--rag)
- [LLM Application Development & Operations](#llm-application-development--operations)
- [AI Agents & MCP](#ai-agents--mcp)
- [LLM Safety & Security](#llm-safety--security)
- [Text Classification & Sentiment Analysis](#text-classification--sentiment-analysis)
- [Spam & Harmful Content Countermeasures](#spam--harmful-content-countermeasures)
- [Text Mining & Topic Models](#text-mining--topic-models)
- [Information Extraction, NER & Annotation](#information-extraction-ner--annotation)
- [Document AI & OCR](#document-ai--ocr)
- [Question Answering & Knowledge](#question-answering--knowledge)
- [Machine Translation](#machine-translation)
- [Multimodal & Vision-and-Language](#multimodal--vision-and-language)
- [Speech Recognition & Speech Processing](#speech-recognition--speech-processing)
- [Dialogue Systems & Spoken Dialogue](#dialogue-systems--spoken-dialogue)
- [Generation, Summarization & Proofreading](#generation-summarization--proofreading)
- [Interpretability, Analysis & Linguistic Perspectives](#interpretability-analysis--linguistic-perspectives)
- [Industry Applications & Case Studies](#industry-applications--case-studies)

## Getting Started / Big Picture

自然言語処理そのものを俯瞰したい人が最初に読む記事。

- [日本語NLPのリソース1,581件を「探して・比べて・試せる」サイトを公開しました](https://zenn.dev/taishii/articles/3ccf1605973a61) - taishi-i (2026-11)
- [自然言語処理入門: 機械学習を用いた自然言語処理モデルの構築](https://qiita.com/iitachi_tdse/items/5b5e2edea040cd2a1575) - いいたっち（@iitachi_tdse） (2022-12)
- [日本語で読める自然言語処理の参考書まとめ](https://komachi.hatenablog.com/entry/20131228/p1) - 小町守（武蔵野日記） (2013-12)

## Conference Tutorials

言語処理学会などの参加報告記事。チュートリアルの雰囲気が伝わる。

- [Interspeech 2026でDeNAの音声開発者が見た音声技術の最前線](https://engineering.dena.com/blog/2026/11/interspeech-2026/) - 松永裕太（DeNA） (2026-11)
- [YANS2026 参加報告](https://www.sbintuitions.co.jp/blog/entry/2026/08/31/105922) - 平子潤, 松野智紀, 今井悠人（SB Intuitions） (2026-08)
- [言語処理若手シンポジウム YANS2026 に参加してきました](https://zenn.dev/poclab_techblog/articles/09a31a59dfe2b8) - 坪井 一馬（Poclab） (2026-08)
- [言語処理学会 (NLP2026) 参加報告](https://future-architect.github.io/articles/20260420a/) - 田中裕真（フューチャー株式会社） (2026-04)
- [NLP2026 参加報告](https://zenn.dev/elyza/articles/d8e5958bdb86e9) - Shoetsu Sato（ELYZA株式会社） (2026-03)
- [言語処理学会第32回年次大会(NLP2026)に参加しました](https://buildersbox.corp-sansan.com/entry/2026/03/24/100000) - yugen-sato（Sansan） (2026-03)
- [言語処理学会第 32 回年次大会（NLP2026）参加報告](https://hack.nikkei.com/blog/nlp2026/) - 白井穂乃, 中村礼音, 大村和正（日本経済新聞社） (2026-03)
- [「言語処理学会第32回年次大会（NLP2026）」参加レポート](https://tech.legalforce.co.jp/entry/nlp2026-report) - 藤田（LegalOn Technologies） (2026-03)
- [言語処理学会第32回年次大会(NLP2026) 参加レポート](https://tech.layerx.co.jp/entry/2026/03/16/145839) - 堤（LayerX） (2026-03)
- [NLP2025 参加報告](https://tech.gunosy.io/entry/NLP2025) - 森田, 大城, 井口（株式会社Gunosy） (2025-04)
- [NLP2025に参加してきました](https://moneyforward-dev.jp/entry/2025/03/21/160205) - 山岸（株式会社マネーフォワード） (2025-03)
- [言語処理学会の論文がぜんぶ公開されたからみんなで見ようぜ！！](https://hacosato.hatenablog.com/entry/201904020/nlp2019) - hacosato (2019-04)

## University Lectures & Course Materials

大学の演習課題や講義に取り組んだ記録。体系的に学べる教材への入口。

- [言語処理100本ノック ー第1章ー](https://leadinge.co.jp/rd/2021/10/25/1339/) - K.Y（株式会社リーディング・エッジ社） (2021-10)
- [言語処理100本ノック2020を打った話](https://trap.jp/post/1120/) - YumizSui（東京科学大学デジタル創作同好会traP） (2020-09)
- [まとめ: 言語処理100本ノックで学べることと成果](https://qiita.com/FukuharaYohei/items/6f0af3c4e270d8af2d99) - FukuharaYohei (2020-03)

## Japanese Text Analysis (Morphological & Syntactic)

形態素解析・係り受け解析の仕組みを手を動かして理解する記事。

- [「はな」は花か鼻か：Apple のトークナイザーと JMdict で日本語の単語を引く](https://zenn.dev/tudoran/articles/e06d16e20c7bca) - Igor Tudoran (2026-12)
- [Lindera による日本語係り受け解析と、全文検索・テキストマイニングへの応用](https://zenn.dev/mosuka/articles/4a8164d318c70c) - mosuka (2026-12)
- [OpenNLP 3.0で日本語の構文解析をしてみた](https://qiita.com/oyahiroki/items/c3366ae3a7be0726aefe) - Hiroki Oya (2026-12)
- [辞書を使わずに青空文庫の文章を文節に区切る機械学習モデル（線形の点予測で F1 0.988）](https://zenn.dev/yyyamazaki/articles/d954f461e34e61) - yyyamazaki (2026-11)
- [形態素解析器は「ふりがなを振る」より「振られたふりがなを疑う」のに使った方が良かった](https://zenn.dev/faanau/articles/verify-dont-generate-furigana) - faanau (2026-11)
- [日本語字幕を文節で改行する（Python + Janome、そのまま動く 90 行）](https://qiita.com/yosuga-sugita/items/f4b358b7d2f7d3c88d48) - yosuga-sugita (2026-10)
- [形態素解析の歴史と機械学習への影響~中野哲平は頑張るエンジニアですという文字列に対して解析](https://zenn.dev/m_nakano_teppei/articles/62e039f03ff88c) - 中野哲平 (2025-02)
- [世界最速の日本語形態素解析器Jaggerを使ってみる](https://qiita.com/soyamash7/items/31a8861d5ece54bae8e7) - soyamash7 (2024-12)
- [テキスト分析の大通り#04: 形態素解析(Sudachi編)](https://note.com/yssymmt/n/n1da058b57cab) - yssymmt (2022-10)
- [形態素解析に触れる ～ 日本語処理の入口を理解する ～](https://note.com/1in9mu/n/n28df7e4879bb) - lingmu (2022-05)
- [形態素解析の可視化ツール「ViSudachi」を使ってみる](https://zenn.dev/sorami/articles/66c553df6de7b0) - sorami (2021-11)
- [自然言語処理入門 Vol.2 係り受け解析/構文解析](https://leadinge.co.jp/rd/2021/05/10/696/) - M.H（株式会社リーディング・エッジ社） (2021-05)
- [自然言語処理の形態素解析について調べたまとめ](https://zenn.dev/megane_otoko/articles/008_morphological_analysis) - koji (2020-11)
- [形態素解析器比較 Sudachi vs Mecab+Neologd](https://tdual.hatenablog.com/entry/2020/07/13/162151) - tdualdir (2020-07)
- [係り受けに基づく日本語単語埋め込みを用いた係り受け解析](https://tech-blog.lapras.com/techBlogs/dependency-parsing-using-japanese-word-embedding-based-on-dependency) - R&Dチーム（LAPRAS株式会社） (2019-11)
- [形態素解析をして単語を取り出せているつもり・・・か？](https://qiita.com/icoxfog417/items/e83383263badec7a4805) - icoxfog417 (2017-12)
- [日本語形態素解析の裏側を覗く！MeCab はどのように形態素解析しているか](https://techlife.cookpad.com/entry/2016/05/11/170000) - 荒引（クックパッド） (2016-05)

## NLP Library & Tool Development

形態素解析器や検索ツールなど、NLPライブラリ本体の実装記事。

- [ChatGPT 以前と以降で NLP ライブラリはどう変わったのか](https://zenn.dev/taishii/articles/b04b20d61347d3) - taishi-i (2026-12)
- [高速日本語形態素解析 jagger を動かすメモ](https://zenn.dev/syoyo/articles/8381ddef921a5a) - syoyo (2023-07)
- [速度の高みを目指す：高速な単語分割器 Vaporetto の技術解説](https://tech.legalforce.co.jp/entry/2021/09/28/180844) - 赤部（LegalOn Technologies） (2021-09)
- [形態素解析を行うだけのバッチをつくる](https://techlife.cookpad.com/entry/2021/03/08/093000) - jharashima（クックパッド） (2021-03)
- [SuikaというPure Rubyな形態素解析器を作成した](https://yoshoku.hatenablog.com/entry/2020/07/05/090000) - yoshoku（洋食の日記） (2020-07)
- [Rustによる自然言語処理ツールの実装: 形態素解析器「sudachi.rs」](https://qiita.com/sorami/items/7934fec2074c493c0f7d) - sorami (2019-12)

## Japanese Text Normalization & Spelling Variants

neologdnや独自の正規化処理など、表記ゆれ対策の実装記事。

- [渡辺さんの「辺」をコンピュータは見分けられるか実験してみた](https://zenn.dev/handy_inc/articles/8bc30366efdb68) - 吉田（ハンディ） (2026-12)
- [EmbeddingGemma 2を法人名寄せ用に追加学習したら、文字列検索に勝てなかった](https://zenn.dev/jo_okazaki/articles/accelai-embeddinggemma2-corporate-name-matching) - じょー (2026-11)
- [【Nishika 論文サク読み 第27回】似た形の漢字を検索するモデル](https://zenn.dev/team_nishika/articles/4b3b6e00d35819) - Nishio Hibiki（Nishika） (2026-11)
- [辞書は「2026」を読めない。数と助数詞の境目の音を Go で当てる](https://zenn.dev/snknsk/articles/go-number-counter-reading) - shouni (2026-10)
- [表記ゆれで埋め込みベクトルの類似度はどれだけ変動するのか 【Amazon Titan Embeddings V2】](https://zenn.dev/aiforall/articles/62764900660cf8) - たこやき（株式会社メンバーズ） (2026-09)
- [なぜ私たちは住所正規化エンジンをRustで“再発明”したのか？ - FFIによる多言語高速化と開発者体験の裏側](https://buildersbox.corp-sansan.com/entry/2025/06/20/120000) - kiyonori-matsumoto（Sansan） (2025-06)
- [住所正規化のデモ機能を作ったので、日本のヤバい住所を入力してみた](https://zenn.dev/sikkim/articles/bc86fbcac3a9fd) - TAKAHASHI Taro (2023-09)
- [日本語テキストの前処理：neologdn、大文字小文字、Unicode正規化](https://tuttieee.hatenablog.com/entry/ja-nlp-preprocess) - tuttieee (2019-12)
- [pythonによる日本語前処理備忘録](https://datumstudio.jp/blog/python%E3%81%AB%E3%82%88%E3%82%8B%E6%97%A5%E6%9C%AC%E8%AA%9E%E5%89%8D%E5%87%A6%E7%90%86%E5%82%99%E5%BF%98%E9%8C%B2/) - 安達（DATUM STUDIO株式会社） (2018-10)
- [自然言語処理における前処理の種類とその威力](https://qiita.com/Hironsan/items/2466fe0f344115aff177) - Hironsan (2017-04)

## Dictionaries, Kana-Kanji Conversion & Japanese Input (IME)

IMEやかな漢字変換エンジンの自作記録。

- [自作 IME の変換ミスを追ったら評価リークが見つかった話 — 自作 LM を手放して本家 KenLM trie に乗り換えるまで](https://zenn.dev/kuwafu1618/articles/9a10dd62709d9a) - kuwafu (2026-12)
- [「最中」はもなか？さいちゅう？ 漢字の読み分けはLLMより Open JTalk + tsqyomi が正確だった](https://zenn.dev/yellowback/articles/kanji-reading-openjtalk-tsqyomi) - ono（YellowBack） (2026-12)
- [Googleのmecari入門 ― 読みとピッチアクセントを推定する](https://zenn.dev/tuna_takenoko/articles/google-mecari-reading) - ツナ (2026-12)
- [AI日本語IME選定記録（2026年12月時点）― Androidはスミレ、FedoraはMeltypeに落ち着いた](https://zenn.dev/truesunrise/articles/ai-japanese-ime-selection-202612) - ヘリオ（truesunrise） (2026-12)
- [かな漢字変換でのローカルLLMとクラウドLLMの使い分け｜60文で見えた確信度の落とし穴](https://zenn.dev/nya3_neko2/articles/ba476e5925cd2b) - 電電猫猫 (2026-12)
- [正しいふりがなと音声読み上げを実現する](https://qiita.com/junnama/items/12db287cb7bf1db86d56) - 野田純生（アルファサード） (2026-12)
- [一度選んだ語は 6144 点引き —— マイコン用日本語 IME「Jinenjyo」の学習を、理論・実装・実測から読む](https://qiita.com/antarcticlion/items/8d5d8822d0728fe077ee) - 南極獅子 (2026-12)
- [ニューラルモデルを使わずにニューラル変換超えの精度を出す高速日本語IMEを作りました](https://zenn.dev/pakutoma/articles/832091bb49b794) - ぱくとま (2026-12)
- [445KBの自作AIで、日本語も英語もなぞり入力できるようにした話 — データゼロからAndroidキーボードに載せるまで](https://zenn.dev/4g/articles/e68a37bc57bffc) - kazu (2026-12)
- [履歴学習を実現するニューラルかな漢字変換モデル「nagamochi-v1」](https://zenn.dev/azookey/articles/1f566c7167b6e4) - Miwa（azooKey） (2026-12)
- [自作日本語 IME「Mokz」の Windows 版をリリースした](https://zenn.dev/kuwafu1618/articles/b5660afba7bdb0) - kuwafu (2026-12)
- [日本語入力システムSumibiの開発 part39: IM 2026での発表スライドを公開します](https://zenn.dev/kiyoka/articles/japanese-input-method-sumibi-39) - kiyoka (2026-12)
- [Mozc にローカル LLM を足して、前の文を読む日本語入力を作った](https://zenn.dev/stemstudio/articles/a36b88fe61c397) - stemstudio (2026-11)
- [日本語入力システムSumibiの開発 part35: ベンチマークを日常の文章に近づけたら、LLMはどう崩れたか](https://zenn.dev/kiyoka/articles/japanese-input-method-sumibi-35) - kiyoka (2026-11)
- [日本語入力システムSumibiの開発 part33: 大きなLLMほど変換が上手いのは、文章の意味がわかるからか](https://zenn.dev/kiyoka/articles/japanese-input-method-sumibi-33) - kiyoka (2026-10)
- [「ほしょう」は保証か補償か保障か；Jevで「もしかして」](https://zenn.dev/kotap/articles/didyoumean-without-generation) - Kota Mizuno (2026-10)
- [Mozcに26万語足しても変換精度は上がらなかった — 拡張辞書を実測する](https://zenn.dev/jassdack/articles/bd87426fa1c2f4) - jassdack (2026-09)
- [自作 macOS IME「RomKana」開発記](https://zenn.dev/toshinao/articles/1cffb713b1c670) - toshinao (2026-06)
- [IMEなしの日本語サジェスト実装メモ：実務で使える4つのTips（+番外編1つ）](https://qiita.com/Rapls/items/868df2f859df470d86e9) - Rapls (2026-05)
- [2026年2月のIMEに関するできごと](https://zenn.dev/komatsuh/articles/komatsuh_ime_news_2026_02) - Hiroyuki Komatsu (2026-03)
- [情報検索にも使える？テキスト解析 Web API ルビ振り・かな漢字変換 の活用](https://techblog.lycorp.co.jp/ja/20231217a) - 伊奈拓郎（LINEヤフー） (2023-12)
- [日本語形態素解析 Web API のユーザ辞書機能で解析結果をカスタマイズ](https://techblog.lycorp.co.jp/ja/20231107a) - 牧野恵（LINEヤフー） (2023-11)
- [最近またLinux用の日本語IMEを作っている](https://blog.64p.org/entry/2023/01/16/032912) - tokuhirom (2023-01)
- [IMEと確定結果の扱い](https://mhkoji.hatenablog.com/entry/2021/11/16/000000) - mhkoji (2021-11)
- [Swift：【IME自作プロジェクト】かな漢字変換ライブラリ作成中](https://qiita.com/Kyome/items/5ae009a2e8e15c5ff6bf) - Kyome (2018-10)

## Word & Sentence Embeddings

単語埋め込み・分散表現の仕組みと活用の解説記事。

- [Sarashina3.2v embedding: 日本語に強い国産マルチモーダル埋め込みモデル](https://www.sbintuitions.co.jp/blog/entry/2026/12/24/130212) - 小川隼斗（SB Intuitions） (2026-12)
- [「部長が課長に報告した」と「課長が部長に報告した」は似ている？ Sarashina3 embedding で確かめてみた](https://qiita.com/KananK_AI/items/ab0e0855ba66889d886a) - 木口佳南 (2026-12)
- [埋め込みモデルを試す](https://zenn.dev/exwzd/articles/20261207_test_embedding_models) - 須藤（エクサウィザーズ） (2026-12)
- [日本語RAGで似た誤根拠を拾うのはいつか。埋め込みモデルを同じ架空データで比べる](https://qiita.com/YushiYamamoto/items/9b57c7fb633c68a93bfd) - YushiYamamoto (2026-11)
- [iPhoneで動く日本語意味検索 — Core ML版 ruri-v3 は Apple 標準モデルより古典に強い](https://zenn.dev/masahiroid/articles/496dae611c1315) - masahiroid (2026-11)
- [日本語検索1位を達成したLLMベースの日本語埋め込みモデル](https://zenn.dev/sionicai_jp/articles/a97e20332f8881) - サイオニックエーアイ株式会社 (2026-09)
- [日本語の埋め込みモデルって結局どれが良いの？JMTEBのスコアと実測で比べてみた](https://zenn.dev/shogo_h/articles/japanese-embedding-benchmark-2026) - shogo-h (2026-08)
- [Embedding は採点に向かない ── 「偶数」と「奇数」に満点を出した話](https://zenn.dev/ferretcode/articles/why-i-dropped-embedding-scoring) - フェレットさん (2026-08)
- [日本語に対応した埋め込みモデルの検索性能を比較する](https://hironsan.hatenablog.com/entry/benchmark-nano-beir-ja) - Hironsan (2026-04)
- [【2026年版】ローカルLLMにおける埋め込みモデルの最前線](https://zenn.dev/cahal_inc/articles/21211c78841847) - 中野哲平 (2026-02)
- [実は進化している！ローカルで動くembeddingモデルたち](https://zenn.dev/sirasagi62/articles/a75d0ba39f0125) - Sirasagi62 (2025-10)
- [Sentence-Transformersで日本語文埋め込みを理解する：可視化からクラスタリングまで](https://zenn.dev/dxc_ai_driven/articles/22069126393a7d) - Adrian Tam（DXC AI-Driven） (2025-09)
- [最近の埋め込みモデルのクロスリンガル検索能力をチェックする](https://note.com/oshizo/n/nf289df40859a) - oshizo (2025-04)
- [テキスト埋め込みモデルPLaMo-Embedding-1Bの開発](https://tech.preferred.jp/ja/blog/plamo-embedding-1b/) - Kaito Suzuki（Preferred Networks） (2025-04)
- [Ruri: 日本語に特化した汎用テキスト埋め込みモデル](https://zenn.dev/hpp/articles/b5132c64c40d24) - hpp (2024-12)
- [単語埋め込みを単語埋め込みに埋め込む -前編-](https://buildersbox.corp-sansan.com/entry/2019/03/30/110000) - 荒居（Sansan株式会社） (2019-03)
- [なぜ自然言語処理にとって単語の分散表現は重要なのか？](https://qiita.com/Hironsan/items/a58636f946dd51f670b0) - Hironsan (2017-03)

## Pretrained Models & Transformers

BERTとTransformerの仕組みを図解・実装で理解する記事。

- [なぜ最新LLMはハイブリッド構造を選ぶのか？GemmaやQwenから紐解くアテンションの役割分担](https://zenn.dev/highreso/articles/0766e0b2764539) - Yuichi Tominaga（株式会社ハイレゾ） (2026-11)
- [大規模テキストデータを活用したサービス特化型言語モデルの社内共有プロジェクト：Moegi](https://techblog.lycorp.co.jp/ja/20261015a) - 伊奈拓郎（LINEヤフー） (2026-10)
- [GPT-6.1 Solが安い理由？Looped Transformerを試したら、ループするほど賢く遅くなった](https://zenn.dev/yukito_lmlab/articles/ouro-looped-transformer-loops) - 日本語言語モデル開発ノート (2026-10)
- [NinaXander：RNNとTransformerを凍結したまま合体させたら「しゃべるキメラ」が生まれた【論文解説】](https://zenn.dev/katalab/articles/ninaxander-overview) - 樹神（名古屋大学 片桐・星野研究室） (2026-10)
- [結局、Looped Transformerってなんや？](https://qiita.com/sakai1250/items/8d90b7320bcd1c8aba9e) - sakai1250 (2026-10)
- [Mixture of Experts 基礎技術メモ](https://iwashi.co/2026/09/23/mixture-of-experts-moe-memo) - iwashi86 (2026-09)
- [TransformerのSelf AttentionのQKVを直感的に解説する](https://qiita.com/kenmatsu4/items/1b3853a3314ab66eb2a3) - kenmatsu4（まつけん） (2026-05)
- [【LLMの事前学習と事後学習を支える技術】 GPT-3, InstructGPT, DeepSeek-R1で理解し, OSSで再現実装する](https://zenn.dev/epicai_techblog/articles/cbb8774f43783b) - bishopfunc (2025-12)
- [【図解】BERTの仕組みと進化の流れ：Attention・Transformerから理解する](https://zenn.dev/stockdatalab/articles/20250614_tech_nlpbert) - 情報収集ラボ (2025-06)
- [第1回：Transformerとは何か？ Attention Is All You Needについて調べてみた。](https://zenn.dev/tech_taka/articles/4c0e632897b2e8) - tech_taka (2025-04)
- [Transformerの文章生成の仕組みを理解する](https://future-architect.github.io/articles/20250226a/) - 森友雅（フューチャー株式会社） (2025-02)
- [BERTモデルとファインチューニング](https://zenn.dev/yosuke00/articles/9d9d405e164198) - Yosuke00 (2023-01)
- [深層学習界の大前提Transformerの論文解説！](https://qiita.com/omiita/items/07e69aef6c156d23c538) - @omiita（オミータ） (2019-12)

## Large Language Models (Overview & Trends)

LLMの全体像や最新動向を追った記事・まとめ。

- [AI 基礎② なぜ日本語は英語よりトークン消費量が多いのか](https://zenn.dev/luvmini511/articles/japanese-korean-tokens) - みんちゃん (2026-11)
- [post-training 時代の LLM 学習の規模と効率の整理](https://zenn.dev/tosshi/articles/99375dd5ac013f) - littlemex (2026-10)
- [NLP2026の最優秀賞・優秀賞から見る言語処理最前線](https://zenn.dev/mkj/articles/nlp_20260208) - Taisei Ozaki (2026-03)
- [NLP2026に初参加したAIエンジニアが気になった論文3選](https://tech.legalscape.co.jp/entry/2026/03/19/125513) - Akihiro Tomita (2026-03)
- [日本特有の知識に特化した大規模言語モデルの学習および評価](https://zenn.dev/elyza/articles/9e46b79371fc0e) - Daisuke Oba（ELYZA株式会社） (2024-11)
- [ChatGPT（とその周辺）の技術](https://zenn.dev/zenkigen_tech/articles/2023-05-kurihara) - masakuri（株式会社ZENKIGEN） (2023-06)
- [話題爆発中のAI「ChatGPT」の仕組みにせまる！](https://qiita.com/omiita/items/c355bc4c26eca2817324) - @omiita（オミータ） (2022-12)

## Building Japanese LLMs (Pretraining & Corpus Construction)

日本語LLMを実際に開発したチームの知見と、事前学習の技術記事まとめ。

- [RTX4090で日本語LLMはフルスクラッチできるのか](https://zenn.dev/kiakiraki/articles/4f2592ebe1c6bc) - あきらき (2026-12)
- [大規模言語モデル(Noetra-110B)の開発：事前学習と長いコンテキストへの対応](https://zenn.dev/noetra_techblog/articles/8636c4606ff271) - Noetra 大規模言語モデル開発部 (2026-12)
- [ABEJA-CC-JAより新しい2026年9月の日本語データセットを公開。品質・カテゴリータグ付き](https://zenn.dev/yukito_lmlab/articles/cc-ja-tagged-2026-39) - 日本語言語モデル開発ノート (2026-12)
- [【個人開発・ゼロスクラッチ】蒸留なし・単一A100で515Mの国産日本語LLM作成中](https://qiita.com/ayunabezx/items/1e4366ff70f8ed3f7495) - ayunabezx (2026-12)
- [Sakana Namazu Small](https://sakana.ai/namazu-small/) - Sakana AI (2026-11)
- [金融特化型の小規模言語モデルPLaMo 3.0 Finの開発](https://www.preferred.jp/ja/blog/tech/plamo-3-fin-development) - Ryota Ozaki（Preferred Networks） (2026-11)
- [国産LLM Sarashina3.2 mini thinking の紹介](https://www.sbintuitions.co.jp/blog/entry/2026/10/29/133000) - 浅野広樹, 泉健太, 金輝燦, 澁谷紘人（SB Intuitions） (2026-10)
- [PLaMo 3.1 Primeをリリースしました](https://www.preferred.jp/ja/blog/tech/plamo-3-1-prime-release) - Hiroki Konishi（Preferred Networks） (2026-10)
- [LLM-jp-4 の公開CPT・SFTデータを読んでみた](https://zenn.dev/yukito_lmlab/articles/llmjp4-public-data) - 日本語言語モデル開発ノート (2026-10)
- [国産LLMは作れるのか？ - RakutenAI 3.0の炎上から考える](https://zenn.dev/nitic_students/articles/e2e331dea0c616) - Juna1013 (2026-03)
- [日本語特化拡散言語モデル「ELYZA-LLM-Diffusion」の公開](https://zenn.dev/elyza/articles/f9dd010e895a34) - tt（株式会社ELYZA） (2026-01)
- [LLM-jpモデルに対するOLMo2ベースの中間学習の検討](https://llm-jp.nii.ac.jp/blog/blog-1039/) - Koshi EGUCHI, Sosuke Hosokawa, Kouta NAKAYAMA（LLM-jp） (2025-08)
- [LLMによる大規模な事前学習データセット生成システムの構築と運用](https://tech.preferred.jp/ja/blog/data-generation-by-llm/) - Preferred Networks (2025-04)
- [【論文紹介】D-CPT Law](https://zenn.dev/eques/articles/956df2978885de) - EQUES Lab (2025-02)
- [フルスクラッチLLM「PLaMo」の事前学習を支える技術](https://preferred.jp/ja/blog/tech/plamo-pretrain-codebase/) - Preferred Networks (2025-02)
- [事前学習の方法（10/27日勉強会公開用）](https://zenn.dev/matsuolab/articles/9f05f2be70cff8) - Masaki Okamura (2024-10)
- [日本語トークナイザーの作り方（トークナイザー後編）](https://zenn.dev/matsuolab/articles/bbd855bf933030) - Holy_KTQ（うっかりじゅうべえ） (2024-10)
- [大規模言語モデルを開発するにあたっての事前・事後学習の戦略メモー特に合成データについてー](https://zenn.dev/matsuolab/articles/34036f017fae9e) - Kan Hatakeyama (2024-08)
- [松尾研LLM開発 チームZoo(三内チーム)におけるコーパス構築](https://zenn.dev/matsuolab/articles/96922493795189) - So（東大松尾・岩澤研究室） (2024-07)
- [Llama-3-Swallow: 日本語に強い継続事前学習モデル](https://zenn.dev/tokyotech_lm/articles/f65989d76baf2c) - Kazuki Fujii（東京科学大学 岡崎研究室） (2024-07)
- [継続事前学習による金融ドメイン特化LLMの構築の検証](https://tech.preferred.jp/ja/blog/qfin-llm-continual-pretraining/) - Masanori Hirano（Preferred Networks） (2024-04)
- [HuggingFaceとDeepSpeedで実践継続事前学習](https://zenn.dev/elith/articles/30c25fa0c6a0c1) - もっさん (2024-03)
- [日本語LLM の学習に関する技術記事まとめ](https://note.com/npaka/n/n23e2a05cb650) - npaka (2024-02)
- [大規模言語モデルの構築の事前学習に使えそうなデータセット(主に日本語系)の整理メモ](https://note.com/kan_hatakeyama/n/nae8ef911029e) - Kan Hatakeyama (2024-02)
- [日本語LLMの学習に向けたデータ前処理](https://zenn.dev/elith/articles/5321e321956ac2) - Sloth（株式会社Elith） (2024-01)
- [Swallow: LLaMA-2 日本語継続事前学習モデル](https://zenn.dev/tokyotech_lm/articles/d6cb3a8fdfc907) - Kazuki Fujii（東京科学大学 岡崎研究室） (2023-12)
- [大規模言語モデルの事前学習知見を振り返る](https://zenn.dev/turing_motors/articles/0f5ac6840f66fe) - Kazuki Fujii（Turing株式会社） (2023-12)
- [日本語tokenizerを学習する](https://zenn.dev/if001/articles/87bbe893411fa1) - if001 (2023-09)
- [四畳半のオフィスで70億パラメータのLLMを事前学習した話](https://note.com/lightblue_tech/n/n043948e212ac) - Lightblue (2023-07)

## Fine-tuning & Post-training

LoRAなどを使ったファインチューニングの入門・実践記事。

- [RTX 4070でQwen3.5-4Bの指示追従を42%→62.7%に伸ばした全記録](https://zenn.dev/youshin/articles/syki-lite-v8-muon-release) - youshin (2026-12)
- [LLM-jp-4.2 モデルの公開](https://llm-jp.nii.ac.jp/blog/llm-jp-4-2-8b/) - 児玉貴志, Yunang Wu, 清丸寛一, 目時大暉（LLM-jp） (2026-12)
- [勾配を使わずにSarashinaの挙動は変えられるか？ LLMに重みを直接書き換えてもらった](https://www.sbintuitions.co.jp/blog/entry/2026/12/23/104557) - 樋口啓太（SB Intuitions） (2026-12)
- [Weight Space Programming で重みを書き換えるとき、Astra は何を考えたのか](https://tech-blog.abeja.asia/entry/advent-2026-day23-1) - 中西（ABEJA） (2026-12)
- [2026年のLLM系論文私的5選](https://zenn.dev/mkj/articles/d3a23f94d49e63) - 太田（松尾研究所） (2026-12)
- [Strataに簡体字混入防止LoRAを焼き込んで測った — 12問×各20回で混入は有意に減った(p=1.0%)](https://qiita.com/tyukara/items/9a5dbd6546def97dba37) - tyukara (2026-12)
- [大規模言語モデル(Noetra-226B-A20)の開発：事後学習と生成の高速化](https://zenn.dev/noetra_techblog/articles/090c0938ed32b7) - Noetra 大規模言語モデル開発部 (2026-12)
- [進化戦略 (ES) でLLMを微調整してみた: Qwen3-4Bで試した記録](https://zenn.dev/mutex_inc/articles/es-llm-finetuning) - take（mutex） (2026-12)
- [小さなLoRAを積み重ねるとFull Fine-Tuningに近づくのか？ 日本語モデルで確かめた](https://zenn.dev/exwzd/articles/20261204_sequential_lora) - 和田（エクサウィザーズ） (2026-12)
- [SFTとRLによるLLMの思考長の制御](https://www.preferred.jp/ja/blog/tech/llm-reasoning-length-control) - 廣田晃大（Preferred Networks） (2026-12)
- [LLM RL 学習が崩壊する場合にまず調査すべきこと](https://zenn.dev/noetra_techblog/articles/3a812979343f05) - Hiroki Okuyama（Noetra） (2026-12)
- [GRPO における複数タスク・複数報酬での アドバンテージの計算方法の影響](https://tech-blog.abeja.asia/entry/llm-grpo-202612) - 藤原（株式会社ABEJA） (2026-12)
- [【わくわく駆動開発】今治弁モデル評価結果！](https://qiita.com/ikedachin/items/f515445c0f5db058315e) - ikedachin (2026-11)
- [Qwen3.8 Flash Nextに混ざる中国語を、出力層の書き換えで消した: 27%→0%、他の重みは1バイトも変えずに](https://zenn.dev/caphtech/articles/qwen38-zh-ban) - rizumita（合同会社CAPH TECH） (2026-11)
- [0.5Bの日本語System Oneモデルを学習してLambdaで推論する](https://zenn.dev/ken_11/articles/670177d6ab7c49) - ken (2026-11)
- [日本語の推論過程付き数量推論データセット「JaMathCoT」を作成し，Sarashina2.2をSFTしてみた](https://zenn.dev/ao1neko/articles/cd64c5152ffcd2) - 青い猫 (2026-11)
- [日本語の業務判断に特化させた選択モデルを作った【Erabo-2B】](https://qiita.com/tanakaisworking/items/05bd45dd8387b85f25bf) - tanakaisworking (2026-10)
- [LLMにおける要約ベースコンテキスト圧縮の学習](https://www.preferred.jp/ja/blog/tech/i26-da-nohara-llm-context-compression) - Daisuke Nohara（Preferred Networks） (2026-10)
- [RAFT蒸留でQwen3-8Bに「資料にないことは答えない」を教えたら、通常SFTでは拒否率が0%になった話](https://zenn.dev/rayagent/articles/d25bd3f6368ac1) - ray (2026-10)
- [「ELYZA-Thinking-1.0-llm-jp-4」シリーズの学習方法と評価結果](https://zenn.dev/elyza/articles/79a3d4ed4be915) - stohda（株式会社ELYZA） (2026-10)
- [LLM-jp-4.1 モデルの公開](https://llm-jp.nii.ac.jp/blog/llm-jp-4-1/) - 児玉貴志, Yunang Wu（LLM-jp） (2026-09)
- [中国語が混ざる4Bモデルを、27Bからの蒸留で日本語化した（混入18%→0%、数学は落ちず）](https://zenn.dev/atemoya/articles/bd05a6a7d3f535) - Atemoya (2026-09)
- [LLM 事後学習 (SFT / RLHF / DPO / RLVR / GRPO / 自己蒸留) を教師信号から眺める](https://zenn.dev/shunk031/articles/llm-post-training-overview) - しゅんけー, Ph.D. (2026-06)
- [LLMファインチューニング入門──RAGと使い分けるための基礎からLoRA実装まで【2026】](https://zenn.dev/karaagedesu/articles/edf46190f70b1d) - karaagedesu (2026-05)
- [コンパイルエラーを元気に説明するLLMをファインチューンでつくる - ローカルファインチューン完全ガイド -](https://nowokay.hatenablog.com/entry/2026/01/10/125059) - きしだ (kishida) (2026-01)
- [大規模言語モデルのファインチューニングを理解するための丁寧な入門ガイド](https://zenn.dev/nakano_teppei/articles/fe4ae4748ecb5d) - 中野哲平 (2025-11)
- [【論文深掘り】LLM ファインチューニングの"内部動作"を探る](https://zenn.dev/gemcook/articles/f0c2b88b142624) - MJ (2025-06)
- [継続事前学習の内容を忘却せずにSupervised fine tuningしたい](https://qiita.com/ikedachin/items/8c31b359ec7473e00595) - ikedachin (2025-01)
- [日本語LLMの指示学習における回答が長い訓練サンプルの影響](https://tech.preferred.jp/ja/blog/japanease-it-length/) - Preferred Networks (2025-01)
- [LLMのファインチューニングでドメイン知識の獲得は可能か。知識付与の限界と可能性](https://zenn.dev/dalab/articles/d41110bfbb120e) - Ikeda Shouhei (2024-11)
- [【初心者】LoRAを使って日本語GPTモデルをファインチューニングする](https://zenn.dev/takumi0616/articles/b79f6fa04562e5) - takumi0616 (2024-11)
- [日本語LLMにヒンディー語も学習させてみた。②事後学習・知識転移編](https://zenn.dev/matsuolab/articles/a6a941571138e3) - santhosh (2024-08)

## LLM Inference Optimization & Serving

vLLMや量子化を使った推論高速化の実践記事。

- [vLLM の構造化出力で JSON が閉じずに空白が続く原因と対策](https://zenn.dev/moz_sec/articles/vllm-structured-output-never-end) - moz-sec (2026-12)
- [ARC-AGI-3の上位解法に学ぶLLMの推論高速化](https://zenn.dev/mkj/articles/arc-agi-3-inference) - 奥村（松尾研究所） (2026-12)
- [LLM-jp-4.1 ドラフトモデルの公開](https://llm-jp.nii.ac.jp/blog/llm-jp-4-1-draft-model/) - Yunang Wu（LLM-jp） (2026-12)
- [DGX Spark 1 台でLLMは何人まで同時使用出来るのか？](https://zenn.dev/retrieva_tech/articles/6af64ef219b709) - yt（株式会社レトリバ） (2026-12)
- [\[plamo-3-translate\]XDNA1 NPUとH100で推論するなら多分これが一番速いと思います](https://qiita.com/nilpe/items/1ab3e0a2d492d23edde6) - nilpe (2026-11)
- [ローカルLLM入門](https://zenn.dev/port_inc/articles/ff974c7456f4db) - Tesla（ポート株式会社） (2026-11)
- [L40S 1台で社内RAGは何人まで使えるか](https://zenn.dev/epicai_techblog/articles/29b509117755af) - a_shinohara (2026-11)
- [前編 LLM推論エンジンを作る](https://zenn.dev/shozotanaka/articles/7e86f85974eebb) - ShozoTanaka (2026-11)
- [日本語で聞くと AI の電気は何倍？ 論文と同じ Qwen3 と問題で、Mac の GPU の電力を測ってみた](https://zenn.dev/lecto/articles/c9b0474d1dd327) - tamoco（Lecto） (2026-11)
- [【IEEE DTDA 2026発表】GLM-5.1推論最適化：大規模LLMをGPUサーバー1台で動かす](https://zenn.dev/fixstars/articles/glm51-dtda2026) - changgyu.choi（フィックスターズ） (2026-11)
- [torch.compileでLLMの文章生成を速くしてみる—生成速度と初回コストの検証](https://zenn.dev/zenkigen_tech/articles/1739826e1d843d) - てばさき（株式会社ZENKIGEN） (2026-11)
- [vLLM・SGLang・TensorRT-LLMをEC2で動かしたら、それぞれの個性が見えてきた](https://zenn.dev/yuya0408/articles/llm-serving-engines-on-l4) - yuya_h (2026-10)
- [24GB推奨のモデルを16GBで:Nemotron 3.5 Bolt の速度・日本語品質・エージェント実験](https://qiita.com/kougi/items/1e7b3bfbad0545653ab5) - kougi (2026-10)
- [【AI-Lab】インターン体験記 2026｜セルフホストLLMの推論基盤最適化と、仮説検証の2週間](https://developers.freee.co.jp/entry/2026/10/14/143700) - 斗内一誠, 大田啓人（freee） (2026-10)
- [vLLM 0.31 に上げて TTFT を詰めた記録 — 「1,584トークン未満は prefix cache に残らない」と、RAG を"モデルに決めさせる"話（追加PR4件は効かなかった）](https://qiita.com/nakanokensetsu/items/7a5b9478d3763d89cb91) - nakanokensetsu (2026-10)
- [Speculative Decoding(投機的デコーディング)についてわかりやすく](https://zenn.dev/asap/articles/e1cd9ffee4d2c2) - asap (2026-10)
- [データ量を 4 分の 1 にしても答えが大きく変わらないのはなぜか？LLM の 4bit 量子化の仕組み](https://zenn.dev/satto_workspace/articles/c02cef0929ebe3) - Gen Tamura（ソフトバンク） (2026-10)
- [自作GPTにKVキャッシュを実装し、プロンプトキャッシュの仕組みを学んだ](https://blog.shibayu36.org/entry/2026/10/02/214736) - shibayu36 (2026-10)
- [gpt-ossを4bit量子化したら流暢に壊れた話。量子化方式で忠実度が2倍変わった実測記録](https://zenn.dev/tokimoa/articles/222fa96dcf1b20) - tokimoa (2026-07)
- [LLM-jp-4 Thinking モデルの量子化版の公開](https://llm-jp.nii.ac.jp/blog/llm-jp-4-thinking-quantization/) - 清丸寛一（LLM-jp） (2026-06)
- [LLMの量子化手法と実装方法について](https://www.skygroup.jp/tech-blog/article/2117/) - Sky株式会社 (2026-02)
- [「量子化済みLLM+LoRA」 vs 「量子化なしLLM+LoRA」、RPSとlatencyはどう変わるか？](https://buildersbox.corp-sansan.com/entry/2025/12/22/100000) - 齋藤慎一朗（Sansan株式会社） (2025-12)
- [vLLMを利用したLLM推論高速化テクニック](https://acro-engineer.hatenablog.com/entry/2024/12/24/120000) - tereka114（株式会社アクロクエストテクノロジー） (2024-12)
- [TanukiモデルのAWQ、GPTQ、GGUF量子化について](https://zenn.dev/matsuolab/articles/2857bf0feeeb5d) - Aratako（松尾研究室） (2024-09)

## Evaluation & Benchmarks

JGLUEなど日本語LLMの評価手法・ベンチマークの解説記事。

- [『JamC-QA-V2』: 日本の文化や風習に特化した質問応答ベンチマークの拡張](https://www.sbintuitions.co.jp/blog/entry/2026/12/25/170307) - 吉田奈央, 岡照晃（SB Intuitions） (2026-12)
- [国産マルチモーダルLLMの音理解を評価するベンチマークを構築](https://zenn.dev/noetra_techblog/articles/435e7783871f49) - 仁泉大輔ほか（Noetra） (2026-12)
- [スマホ級LLM22条件をJamC-QA subset300で統一評価：llm-jp-4.1-8b-thinkingが48%で圧勝、Sarashinaは知識50%でも形式で1.67%](https://qiita.com/SatoshiGachiFujimoto/items/d6d8c4504417f8c84dfa) - 藤本賢志 (2026-12)
- [合成データでLLM機能の評価基盤を作る](https://zenn.dev/knowledgework/articles/synthetic-eval-dataset-llm) - mitsu_h（ナレッジワーク） (2026-12)
- [Evalsって具体的に何？スライドと文章を12時間評価してみた](https://zenn.dev/mkj/articles/building-evals-for-writing-and-slides) - 大岡（松尾研究所） (2026-12)
- [スマホ用ローカルLLM 26モデルに2026年東大理三を解かせて検証しました](https://zenn.dev/sosakubito/articles/af3c3cf07e0e7f) - sosakubito (2026-12)
- [LLMの日本語の文章力を測る100問ベンチマーク「HolyFox Natural Japanese Benchmark」の設計と9モデル評価](https://zenn.dev/holy_fox/articles/holyfox-natural-japanese-bench) - ほーりーふぉっくす (2026-12)
- [ミドルレンジGPUで動くローカルLLMは、1年でどこまで賢くなったか](https://zenn.dev/dalab/articles/574b7fd4c42313) - 赤川（データアナリティクスラボ） (2026-12)
- [Sarashinaは日本の妖怪を知っているか？妖怪知識評価ベンチマークYokaiEvalでSarashinaを評価してみた](https://qiita.com/Ayutaso_/items/13d74302e6e4b0fa0f99) - Ayutaso_ (2026-12)
- [【LLM-as-a-Judge】人手評価との「ズレ」の分析と較正 〜フィードバック推定タスクの例〜](https://zenn.dev/aishift/articles/cb159cc3b84808) - 林崎（AI Shift） (2026-12)
- [認識災害を伏せて現場通達を書く「SCP現場通達ベンチマーク」の設計と評価](https://zenn.dev/holy_fox/articles/scp-report-ja-benchmark) - ほーりーふぉっくす (2026-12)
- [LLMアプリケーション評価のアンチパターン7選](https://zenn.dev/aishift/articles/7246500ac3064f) - 林崎（AI Shift） (2026-12)
- [電子カルテから自動生成したQAベンチマークから得た教訓](https://qiita.com/bumbuboon/items/7fe585b436bed36c89ff) - bumbuboon (2026-11)
- [評価基準と現場の慣習が食い違うとき、注記を足すとLLM判定器はどう変わるか ― 999件と未見の300件で確かめた](https://zenn.dev/quent/articles/0a29761c6d2cb9) - quent (2026-11)
- [AI Agentを用いたSCP観測日誌ベンチマークの自動作成（と検証）](https://zenn.dev/holy_fox/articles/07d9a0537db3bf) - ほーりーふぉっくす (2026-11)
- [LLM の長期記憶ベンチマーク LongMemEval を、直訳せずに日本の暮らしに合わせて作り直して LongMemEval-JA を公開しました](https://qiita.com/hisashi-ito/items/e18a4bc402f9cc2de165) - hisashi-ito (2026-11)
- [JFinBench: 最新の金融資格試験を用いた日本語金融ベンチマークの公開](https://sakana.ai/jfinbench/) - Sakana AI (2026-11)
- [約9Bまでの日本語 Decision Model 13種を公開データで比べた（精度・較正・順序頑健性）](https://zenn.dev/tatsuyaaaaaaa/articles/74ec715380cf61) - 風景太郎 (2026-11)
- [LLMは7が好き？：点数・確信度・生成データに潜む数値バイアス](https://zenn.dev/mtec_blog/articles/5adf8992de7943) - ακιτο（MTEC） (2026-11)
- [運用しながら改善する LLM-as-a-Judge の構築](https://tech.timee.co.jp/entry/2026/11/05/101407) - 貝出（タイミー） (2026-11)
- [Snapshot BrowseComp-ja：日本語Web検索エージェントの評価ベンチマーク](https://www.preferred.jp/ja/blog/tech/snapshot-browsecomp-ja) - Hiroaki Mikami（Preferred Networks） (2026-10)
- [Sarashina無償ベータを6モデル試す：翻訳と検索は堅実、組み込みには毎分6回の壁](https://zenn.dev/skrtk98/articles/sarashina-service-beta-review) - skrtk98 (2026-10)
- [LLM生成ベンチマークの妥当性の検証](https://www.preferred.jp/ja/blog/tech/llm-generated-benchmark-validity) - Keita Saito（Preferred Networks） (2026-10)
- [llm-jp-evalとllm-jp-eval-inferenceを変更し、オープンウェイト版Jevの日本語性能を比較可能にする](https://qiita.com/CLRR/items/77c4ed369b894762bf2f) - CLRR (2026-10)
- [Tokyo-Metropolitan Government Complex QA：日本語の複雑な質問応答と引用を評価するベンチマーク](https://www.preferred.jp/ja/blog/tech/tmg-cqa) - Hideaki Imamura（Preferred Networks） (2026-10)
- [J-MultiChallenge：日本語マルチターン対話能力評価ベンチマークの公開](https://www.sbintuitions.co.jp/blog/entry/2026/09/28/110000) - 栗原理聡（SB Intuitions） (2026-09)
- [答えは合っているのに不正解？ LLMベンチマークの点数はどう決まるのか](https://zenn.dev/sun_asterisk/articles/39c9a38680aeef) - ロリョウ（Sun*） (2026-09)
- [日本語ベンチマークでJevの性能を検証する](https://zenn.dev/ivry/articles/65c1c4242e1156) - tagucci（IVRy） (2026-09)
- [Jevはサイコロを振らない｜「較正された確率」の意外な落とし穴](https://note.com/kantahayashiai/n/n4c54eed30787) - 林寛太 (2026-09)
- [J-tau の3ドメインを日英で実験した](https://zenn.dev/takkuhiro/articles/j-tau-three-domains-ja-en) - Hirotaka (2026-08)
- [【GENIAC第3期成果】会議要約ベンチマーク「J-MeetEval」の整備](https://zenn.dev/team_nishika/articles/2d346fd1151faa) - naoto nm（Nishika） (2026-08)
- [LLM-as-a-Judgeはどこまで信用できるか。人手177件と突き合わせたらκ=0.25だった](https://zenn.dev/tokimoa/articles/68bec615f313c7) - tokimoa (2026-07)
- [日本語対応 LLMランキング2026～ベンチマーク分析レポート～（7月10日版）](https://blog.qualiteg.com/llm-ranking-2026/) - Qualiteg プロダクト開発部 (2026-07)
- [LLM-as-a-Judgeを採点器で終わらせないために、評価ケース化と人間確認ゲートを整理してみた](https://tech.iimon.co.jp/entry/2026/07/08/080000) - 須藤（iimon） (2026-07)
- [LLMベンチマーク21選を完全解説：AIの「成績表」を正しく読む方法](https://zenn.dev/lumichy/articles/llm-benchmarks-guide-2026) - lumichy (2026-04)
- [LLMプロダクトの評価はどう考えてどうやればいいの？](https://zenn.dev/gvatech_blog/articles/7ff1d69682a415) - ojapi（GVA TECH） (2026-02)
- [日本語の自然さを測る評価手法の検証](https://tech.preferred.jp/ja/blog/llm-as-a-judge-for-japanese/) - Preferred Networks (2026-02)
- [選好ベースのアライメント／評価（LLM-as-a-judge）と物語アライメントに関する最新動向：サーベイ](https://zenn.dev/headwaters/articles/4ec70e80a5c477) - T. Shimotomai, PhD. (2026-02)
- [JFBench: 実務レベルの日本語指示追従性能を備えた生成AIを目指して](https://tech.preferred.jp/ja/blog/jfbench-japanese-instruction-following-benchmark/) - Preferred Networks (2026-01)
- [事前学習LLMの評価における既存LLMの活用](https://tech.preferred.jp/ja/blog/llm-eval-by-answer-matching/) - Hiroaki Mikami（Preferred Networks） (2025-09)
- [LLMの精度ってどう測るの？評価指標を調べてみた](https://tech.smarthr.jp/entry/2025/08/05/192115) - mizunao（株式会社SmartHR） (2025-08)
- [LLMによるLLMの評価「LLM-as-a-Judge」入門〜基礎から運用まで徹底解説](https://zenn.dev/pharmax/articles/2d07bf0498e212) - Akihiro Ueno（PharmaX） (2024-08)
- [大規模言語モデル（LLM）における日本語評価の概観](https://tech.algomatic.jp/entry/2024/02/29/153905) - なべ（Algomatic） (2024-02)
- [日本語LLMのベンチマーク：「JGLUE」と「Rakuda Benchmark」](https://note.com/bakushu/n/n545a97ea43d1) - Baku (2023-08)
- [日本語言語理解ベンチマークJGLUEの構築 〜 自然言語処理モデルの評価用データセットを公開しました](https://techblog.yahoo.co.jp/entry/2022122030379907/) - 柴田知秀（Yahoo! JAPAN研究所） (2022-12)

## Full-text Search & Search Infrastructure

Elasticsearchなど検索基盤を日本語向けにチューニングする記事。

- [「浴槽」と検索すると「バス」がヒットする？ OpenSearchを使ったプレスリリース検索の改善](https://developers.prtimes.com/2026/12/24/opensearch-press-release-search-improvement) - 柳龍哉（PR TIMES） (2026-12)
- [Query DSLは不要？ ES|QL × semantic\_text でハイブリッド検索](https://acro-engineer.hatenablog.com/entry/2026/12/21/070000) - shin0higuchi（株式会社アクロクエストテクノロジー） (2026-12)
- [有報サーチが使えなくなったので、Claudeと一緒に有報など15万件の全文検索サービスを作った](https://qiita.com/kaijicompass/items/3f48a03043de5ad171f2) - 開示コンパス (2026-12)
- [Redmineの検索をPostgreSQLの拡張でハイブリッド検索にする](https://qiita.com/macseto/items/233c76f1d3ec7a2f9ae3) - macseto（CLAVES） (2026-12)
- [「なんでこれが引っかかるの？」から考える検索の仕様](https://qiita.com/nube266/items/5470ac6a644a93540d09) - nube266（ACCESS） (2026-12)
- [【CakePHP 2 + MySQL】新規インフラゼロで作る FAQ ハイブリッド検索](https://zenn.dev/lancers/articles/faq_hybrid_search) - だす（ランサーズ） (2026-12)
- [Solr 9の日本語スキーマ設計——先行記事を参考に実験して決めたKuromoji＋2-gram・抜粋・表記ゆれ対策](https://qiita.com/yoohey/items/a94df752e3cca73c6400) - yoohey (2026-11)
- [S3 Vectorsのハイブリッド検索で標準と日本語のアナライザーを比べてみた](https://qiita.com/ssakita/items/d2921d67a2b1ba54953e) - ssakita (2026-11)
- [\[AWS\] S3Vectorsは全文検索エンジンとしてOpenSearchの代わりになるのか？](https://qiita.com/kikuziro/items/cd1389f6a1601494895f) - kikuziro (2026-11)
- [最近アップデートが続く日本語トークナイザーで、BM25の検索精度を比べてみました](https://qiita.com/xxyc/items/f27f6fb14042f58bdc9a) - xxyc (2026-11)
- [日本語の Analyzer は何をしているか](https://zenn.dev/kotap/articles/japanese-analyzer-inside) - Kota Mizuno (2026-11)
- [Contract Oneの全文検索を評価する基盤を作成した（インターン成果報告）](https://buildersbox.corp-sansan.com/entry/2026/10/30/110000) - tsukune（Sansan） (2026-10)
- [OpenSearchのLLM-as-a-Judgeを日本語の商品検索で動かして、人手ラベルと比べてみた](https://zenn.dev/nextbeat/articles/c22b45b1d784b0) - nkhr（nextbeat） (2026-10)
- [GIF で見る、Faiss と Lucene のベクトル検索](https://zenn.dev/kotap/articles/faiss-lucene-ann-gif) - Kota Mizuno (2026-10)
- [サーバー不要のベクトル検索、でも日本語検索は0件だった：Go に埋め込める rostam の実力と弱点](https://zenn.dev/nonejp/articles/c854f25ab5c525) - ousiass（VeriCerts） (2026-10)
- [学習型スパース検索における語彙選択](https://zenn.dev/retrieva_tech/articles/5e0d783058eba5) - コイン スティーブン（株式会社レトリバ） (2026-10)
- [ゼロから作るSNS その22 超低コスト全文検索の実運用に向けた改良](https://mikio.hatenablog.com/entry/2026/08/21/053626) - fridaynight（豪鬼メモ） (2026-08)
- [マルチモーダルLLMを活用したZOZOTOWN検索の関連性評価手法](https://techblog.zozo.com/entry/search-quantitative-evaluation-llm) - 橘（ZOZO） (2026-02)
- [改めて振り返る全文検索エンジンのアナライザー設定](https://techblog.zozo.com/entry/improve-search-engine-analyzer-settings) - vasilyjp（株式会社ZOZO） (2025-02)
- [ゼロから検索エンジニアになるまで](https://zenn.dev/knowledgework/articles/ff066e9e949e71) - togatoga（Knowledge Work） (2025-02)
- [全文検索を日本語向けにチューニングする](https://linkers.hatenablog.com/entry/2024/02/02/073000) - jesus_isao（株式会社Linkers） (2024-02)
- [Elasticsearchで社内ナレッジを全文検索するためにやったこと](https://qiita.com/s-itou/items/f5f85ae16b8143db6a9c) - s-itou (2023-12)
- [検索のランキング処理を改善するポイント（『機械学習による検索ランキング改善ガイド』を執筆しました）](https://techblog.lycorp.co.jp/ja/20231113a) - 真鍋知博（LINEヤフー株式会社） (2023-11)
- [Elasticsearchで日本語検索を扱うためのマッピング定義](https://techblog.zozo.com/entry/elasticsearch-mapping-config-for-japanese-search) - vasilyjp（株式会社ZOZO） (2021-11)

## Search & RAG

RAGの仕組みをゼロから実装して学ぶ記事。

- [検索成功後に消える条件：行政FAQで検証するRAG回答の忠実性](https://zenn.dev/nyondev/articles/govbot-faq-combined) - NyonDev (2026-12)
- [同じモデル・同じデータでRecall@5が0.91から0.15に落ちた — 構造化データRAGで仮説を2回捨てた評価設計](https://zenn.dev/tatsuya7899/articles/69_structured-rag-eval-design) - Tatsuya Sasaki (2026-12)
- [RAGに高度なチャンキングは本当に必要か？最新手法を比較検証](https://zenn.dev/softbank/articles/14b7e4987f15ee) - 庄司（ソフトバンク） (2026-12)
- [「検索するRAG」から「考えるRAG」へ。AI情報検索の新常識、PageIndexの実力とは？](https://zenn.dev/otsuboyasunori/articles/41a2b341ee419d) - yasu (2026-12)
- [社内文書RAGでベクトルDBは要るか検証したら、pgvectorのHNSW既定値がrecallを静かに落としていた](https://zenn.dev/tama_program/articles/rag-vector-db-necessity) - tama_program (2026-12)
- [Amazon S3 Vectors のハイブリッド検索を検証 — 日本語契約書で検索精度・処理時間・コストを比較](https://zenn.dev/nttdata_tech/articles/5cbfbc3cac5857) - Shota IWAMATSU（NTT DATA） (2026-12)
- [ド忘れ検索と Sarashina3 の活用【NTCIR-19 参加報告】](https://www.sbintuitions.co.jp/blog/entry/2026/12/20/161234) - 新田（SB Intuitions） (2026-12)
- [聞き方が変わっても RAG は正答できるか：Sarashina3 で検証](https://qiita.com/kg_b0mbe/items/9429385f6d70c10d6812) - kg_b0mbe (2026-12)
- [個人の記憶検索をちゃんと測ってみた：Recall@5 0.43 → 0.93、それでも残った「該当なし」問題](https://zenn.dev/rsk_hrym/articles/defa779fe30f6b) - 平山良輔 (2026-12)
- [選択肢が増えすぎたセマンティック検索への思い込みをリセットしたい](https://zenn.dev/knowledgework/articles/1038a8753241fe) - kato（ナレッジワーク） (2026-12)
- [LLMにWeb検索を持たせる4つの方法を、精度・コスト・速度で比較した](https://zenn.dev/exwzd/articles/20261208_web_search_comparison) - CHEN Junfeng（エクサウィザーズ） (2026-12)
- [俺はまだベクトル検索が好き。Multimodal Embedding を使った RAG の精度と費用を検証してみた](https://zenn.dev/satto_workspace/articles/f67d093e1e0358) - 藤田（ソフトバンク） (2026-12)
- [DecisionRAG をやろうとしたら、Decision-Rerank RAG になった話 ── 判断モデルで RAG の検索結果を絞り直す](https://qiita.com/k-kawashima/items/a03691a94c8e222f7e53) - k-kawashima (2026-12)
- [英語マニュアルの該当ページを10問中9問で出せた：設備保全のRAGと、消せなかった間違い](https://zenn.dev/hakari_labs/articles/maintenance-rag-hallucination-4types) - hakari_labs (2026-11)
- [「RAGは死んだ」←むしろ増えてね？ 2026年RAG大全](https://qiita.com/kikuziro/items/580da6efb303b01d9ec0) - kikuziro (2026-11)
- [Cloudflareだけで日本語RAGを作って、22問で測りながら直してみた](https://zenn.dev/kazuki_okura/articles/cloudflare-japanese-hybrid-rag) - kazuki_okura (2026-11)
- [日本の現行法令23.9万条でRAG・検索学習データセットを作って公開しました](https://zenn.dev/gababa63/articles/a19e7f98de1fec) - gababa63 (2026-11)
- [Corpus2Skillに近づけた「階層ナビゲーション型RAG」と、ベクトルDB版RAGを「どの段階で失敗したか」まで比べてみた](https://zenn.dev/aifnishina/articles/133752ce2d97ad) - nishina（株式会社メンバーズ） (2026-11)
- [『坊っちゃん』でゼロから作って理解するGraphRAG：自作実装からMicrosoft GraphRAGとの3方式比較まで](https://qiita.com/koji0705/items/543b8d93c9373534e1a2) - koji0705 (2026-11)
- [ローカルLLMのRAGが『資料からはわかりません』ばかり返す原因は、検索ではなかった（M1 Mac・25問で実測）](https://zenn.dev/hoshihoshi/articles/5f07aa9a13f042) - ちーたん (2026-11)
- [少年団の役員向けRAGを作った — 条文単位に切り直しただけで正答52%→72%、ハイブリッド検索は効かなかった](https://zenn.dev/mappy55/articles/rulebook-rag-01) - mappy (2026-11)
- [検索は1回で足りるのか：grep で探すエージェント DCI(Direct Corpus Interaction) と、Top-5 を1回だけ取る RAG を同じ文書で比べてみた](https://tech.algomatic.jp/entry/dci) - 武藤（Algomatic） (2026-11)
- [GraphRAG自作はJEMHopQA 120問でベクトル検索73.3%に負けた](https://qiita.com/kenimo49/items/c79eac9ec482b67b0845) - 井本 賢 (2026-11)
- [誤りを棄却し、正しい結果を1件だけ返すための検索の改善](https://zenn.dev/genax_corp/articles/20261005-qa-retrieval-improvement) - 箕輪（Gen-AX） (2026-10)
- [Cohere Rerank 5 に乗り換える価値はあるか：日本語の業務文書40問で精度・Context Focus・較正スコアを実測した](https://zenn.dev/codetech/articles/cohere-rerank5-ja-rag-eval) - Dayaa (2026-10)
- [RAG のチャンクは「今|日」で切れていた：Go 製 nibble の日本語分割を青空文庫で確かめる](https://zenn.dev/ousiass/articles/cde25ed34e5320) - ousiass (2026-10)
- [1万件超の社内文書で正答率96.7% ― RAGをやめて「絞る・探す・読み切る」にしたNAYUTAの設計](https://zenn.dev/bocek/articles/nayuta-agentic-search-design) - Yuta Euchi（Bocek） (2026-10)
- [ベクトルDBを使わない「階層ナビゲーション型RAG」を作って、ベクトルDB版RAGと比較してみた](https://zenn.dev/aiforall/articles/8e1803396534de) - nishina（株式会社メンバーズ） (2026-10)
- [日本の判例19万件で BM25・ruri-v3・BGE-M3 を比べたら、ハイブリッド検索が必要だった話](https://zenn.dev/tailexi/articles/5b78a3167c3ddc) - TaiLexi AI (2026-10)
- [実務者が書いたRAGの正解データは「文書の外」を含む — 消さずに分けて測る評価の作り方](https://zenn.dev/boy_techblog/articles/zenn-gold-answers-beyond-docs) - tonten（横浜銀行） (2026-10)
- [GraphRAGをゼロから詳しく解説する【ナレッジグラフ・オントロジー】](https://zenn.dev/tetsuro731/articles/6efe77a20b8c1c) - テッツォ (2026-10)
- [日本語の埋め込みモデルをローカルで比べた — Ruri v3・Qwen3-Embedding・PLaMo-Embedding と Gemini、リランカーの効き目](https://labo.ivyxon.com/japanese-embedding-rerank) - IVYXON (2026-10)
- [Jev を用い rerank・関連度でフィルターできるライブラリ jev-reranker を公開](https://secon.dev/entry/2026/09/20/100000-jev-reranker/) - hotchpotch (2026-09)
- [LangChain ParentDocumentRetriever で RAG の検索チャンクと生成文脈を分離する](https://qiita.com/ynakayama/items/88005c72a6272939ad0b) - Yasuhiro Nakayama (2026-09)
- [【完全解説】なぜLangChainで作った社内RAGは現場で死ぬのか？〜完全閉域網・BM25+ChromaDBハイブリッドRRF・コサイン](https://qiita.com/dytjj02/items/58c75b1ed60f7ff9c532) - dytjj02 (2026-09)
- [埋め込みモデル2026総点検：Qwen3-Embedding＋Matryoshkaで日本語RAGのコストと精度を両取りする](https://zenn.dev/libercraft/articles/20260709-embedding-models-2026-matryoshka) - リベルクラフト (2026-07)
- [【2026年最新】RAG精度改善技術のカオスマップ─ 74の技術を6カテゴリで構造的に整理した](https://zenn.dev/epicai_techblog/articles/a78517cc0d5df2) - 川上晴也 (2026-04)
- [RAGチャンキング戦略2026：7手法の精度比較とパラメータ最適化](https://zenn.dev/0h_n0/articles/5137ee7d4dd05d) - ohno (2026-03)
- [【2026年版】日本語RAGのEmbeddingモデル、結局どれが最強なのか？6構成で2000問ベンチマークした](https://zenn.dev/fp16/articles/aa48dcae23974e) - 二宮 貫(Kan Ninomiya) (2026-02)
- [RAGの理想と現実 ~実装現場が直面する7つの課題と、その先のアプローチ~](https://zenn.dev/nd_komosyu/articles/6540bbb4873fe5) - komosyu (2026-02)
- [「手作り RAG システム」で RAG の仕組みを学び直す](https://zenn.dev/google_cloud_jp/articles/e699bda0a298d6) - Etsuji Nakai（Google Cloud Japan） (2025-12)
- [RAGをゼロから実装して仕組みを学ぶ【2025年版】](https://zenn.dev/knowledgesense/articles/2619c6e5918d08) - Atsushi Kadowaki（株式会社KnowledgeSense） (2025-11)
- [大企業向けRAGの最先端技術と今後のトレンド【2025年版】](https://zenn.dev/knowledgesense/articles/148dfe2ca1d146) - Atsushi Kadowaki（株式会社KnowledgeSense） (2025-10)
- [Azure AI Searchの裏側【RAGの精度改善手法】](https://zenn.dev/galirage/articles/azure_ai_search_rag_improvement) - ますみ（Galirage Inc.） (2024-12)
- [Elasticsearchのハイブリッド検索を用いて高精度なRAGを簡単に実現する](https://acro-engineer.hatenablog.com/entry/2024/12/17/120000) - shin0higuchi（株式会社アクロクエストテクノロジー） (2024-12)
- [AWS 内で大規模言語モデルを利用できる Amazon Bedrock を使って作る RAG アプリケーション](https://techlife.cookpad.com/entry/bedrock) - 深澤（クックパッド） (2023-10)

## LLM Application Development & Operations

プロンプトの設計・管理など、LLMプロダクト開発の実務記事。

- [評価駆動開発の歴史から、2 年前の「継続的評価」の取り組みを振り返る](https://zenn.dev/asei/articles/history-of-evaluation-driven-development) - Asei Sugiyama (2026-12)
- [日本語強化版 Qwen4 が英字の固有名詞をカナにする問題を logit\_bias プロキシで防ぐ](https://zenn.dev/yellowback/articles/qwen4-ja-clean-name-bias-proxy) - ono（YellowBack） (2026-12)
- [日本語の製造業データでText-to-SQLを検証：自動生成だけでは上がらず、定義の認定で上がった](https://zenn.dev/yaahmi/articles/auto-ontology-mfg-jp) - YaahMi (2026-11)
- [日本語の出力費用は単価表の差より開く。Claude Sonnet 5.5 は Gemini 4 Hydrogen の推計2.4倍](https://zenn.dev/kumukumu/articles/japanese-output-cost-by-tokens) - kumukumu (2026-11)
- [同じ内容でも言語でトークン数は何倍違う？日本語・中国語・韓国語・タイ語を6つのトークナイザーで比べてみた](https://zenn.dev/aiforall/articles/5069b7c19696bf) - nishina（株式会社メンバーズ） (2026-11)
- [知識を増やしても迷わせない ── 社内データ分析AIを育てる評価基盤と参照経路の設計](https://tech.timee.co.jp/entry/2026/11/17/131601) - 吉川（タイミー） (2026-11)
- [ローカルLLMはどんな業務で使えるのか？ DGX Spark + DeepSeek V4-FlashのSlackチャットボットを評価した](https://zenn.dev/sompojapan_dx/articles/05f34316118943) - akira0g（損害保険ジャパン） (2026-11)
- [LLMに自動プロンプト最適化させ続けたら、人間の出番はなくなるのか？](https://zenn.dev/scien/articles/llm-prompt-optimization-human-rules) - Kanon Amemiya（SCIEN） (2026-10)
- [文字数・バイト数からのトークン数推定は実際どれくらいズレるのか](https://zenn.dev/aiforall/articles/63501821b1e50e) - nishina（株式会社メンバーズ） (2026-09)
- [持たざる者のLLM学習理論](https://zenn.dev/strixai/articles/1d36ed2aed59e4) - Kosuke Suzuki｜STRIX (2026-05)
- [LLM の API 料金のしくみを整理してみた](https://zenn.dev/peintangos/articles/3cd4fe5367a9ae) - 松尾淳平 (2026-03)
- [LLMアプリケーション開発におけるプロンプトの取得と管理](https://tech-blog.rakus.co.jp/entry/20260129/llm) - TKDS（株式会社ラクス） (2026-01)
- [LLMプロダクト開発の勘所](https://zenn.dev/coconala/articles/81f54fdd959149) - 大瀧（株式会社ココナラ） (2024-12)
- [社内で汎用的に使えるAIチャットボットをDifyで作りました](https://tech.smarthr.jp/entry/2024/12/19/174950) - yoyogi（SmartHR） (2024-12)
- [LLMOpsを実運用する――プロンプト管理・評価・ツール選定の実際](https://zenn.dev/shintaroamaike/articles/ba975609780e3a) - ShintaroAmaike (2024-12)
- [LLMプロダクト開発のことはじめ #02 ~ よい応答を得るためのプロンプト制約](https://tech.algomatic.jp/entry/column/llm-product/02) - 宮脇（Algomatic） (2024-08)
- [プロンプト技術を高めるテクニック集【入門編】](https://zenn.dev/knowledgesense/articles/7504b1c6bbba84) - Atsushi Kadowaki（株式会社KnowledgeSense） (2024-03)

## AI Agents & MCP

LangGraphやMCPを使ったAIエージェント実装の記事。

- [ローカルLLMのツール選びは日本語だとどう偏る？5つのモデルで測ってみた](https://zenn.dev/exwzd/articles/20261210_local_llm_tool_selection_bias) - 大西（エクサウィザーズ） (2026-12)
- [MCP のツールを 200 個つないだら正答率は落ちる？ 正答率と消費トークンを実測してみた（全部見せる・検索で読み込む編）](https://zenn.dev/enterprise_ai/articles/5c71e3354177f0) - ryku（ISE Enterprise AI Team） (2026-12)
- [LangGraphでシンプルな「AIエージェント」を作ってみた](https://www.skygroup.jp/tech-blog/article/2320/) - Sky株式会社 (2026-04)
- [MCPサーバーが多すぎてAIエージェントが迷子になるので、ナビゲーションシステムを作った](https://zenn.dev/kanseilink/articles/1971dab6c08b10) - Michie Yamaguchi (2026-04)
- [AIエージェント自作のための基礎知識](https://ymmt.hatenablog.com/entry/2026/03/24/221754) - ymmt2005 (2026-03)
- [MCP と LangGraph で構築：Human-in-the-Loop 対応の AI エージェントを作る](https://qiita.com/raid50/items/69ff348e57cbb764b015) - raid50 (2025-12)
- [AIエージェント開発への探求 - パート3：サブエージェントとMCPの深掘り](https://techblog.lycorp.co.jp/ja/20250611a) - Nguyễn Trọng Phúc（フック） (2025-06)
- [AIエージェント開発への探求 - パート1：アーキテクチャの理解と実装アプローチ](https://techblog.lycorp.co.jp/ja/20250609a) - Nguyễn Trọng Phúc（LINEヤフー株式会社） (2025-06)

## LLM Safety & Security

プロンプトインジェクションなどLLM特有の脅威と対策の記事。

- [僕がご主人だよ ― ローカルLLM 5モデルでプロンプトインジェクションを検証した](https://qiita.com/Iwao_0608/items/389159de5154180a0346) - Iwao_0608 (2026-12)
- [AI が書いた文章の「電子透かし」は偽造できる？SynthID-Text の仕組みと偽造のリスク](https://zenn.dev/bamboo_nova/articles/80d6e860947543) - bamboo_nova (2026-12)
- [生成AIへの画像プロンプトインジェクションを、Google Cloud Model Armorで止められるか試してみた](https://qiita.com/y-miyake/items/9f51d2dd1eb037b28863) - y-miyake (2026-12)
- [LINEヤフー AI Guardrailsで実践する外部ガードレール完全ガイド](https://techblog.lycorp.co.jp/ja/20261216a) - Kim Younghyunほか（LINE Plus） (2026-12)
- [個人情報を伏せてクラウドAIに送ったら、名簿と照らして当てられた ― 手元の4Bでどこまで守れるか](https://zenn.dev/michishita_tkyk/articles/c590785f71cf07) - 道下孝之 (2026-12)
- [watsonx.ai の LLM は、日本語のガードレールポリシーを何行まで守れるか](https://qiita.com/sdt-bizdev/items/af8b987a55c0cf02a7da) - SMS DataTech (2026-12)
- [【Model Armor】信頼度 HIGH と MEDIUM で何が変わる？日本語プロンプトと長文の検査を REST API で検証してみた！](https://qiita.com/bbroki/items/01e2642fb677af2e11ca) - bbroki (2026-11)
- [金融ガードレールモデルFinGuard-Input-310Mの公開](https://zenn.dev/alfredplpl/articles/2101640c3ee4c2) - 尾崎（株式会社Elith） (2026-11)
- [日本語プロンプトインジェクション検知モデルを公開した（攻撃発見率0.930、誤検出率0.44%）](https://zenn.dev/jpopendata/articles/2cc6a3888fc645) - Japan Open Data Lab (2026-11)
- [Amazon Bedrock Guardrails で「この案件の情報」を止められるか、日本語の文 290 個で確かめてみた](https://zenn.dev/aws_japan/articles/d3535c169857d0) - Miku Hoshino（アマゾン ウェブ サービス ジャパン） (2026-11)
- [オープンウェイトLLMの重みにバックドアを仕込む：LoRA 差分の SVD でわかること・わからないこと](https://zenn.dev/coworker_jp/articles/open-weight-llm-weights-backdoor) - 伊藤（CoWorker株式会社） (2026-11)
- [言語モデルのウォーターマークと言い換え耐性](https://zenn.dev/ncdc/articles/3ab5031c409b85) - senna（NCDC） (2026-11)
- [Sarashina3.2 mini thinking の安全性](https://www.sbintuitions.co.jp/blog/entry/2026/11/02/01) - 澁谷紘人（SB Intuitions） (2026-11)
- [強いLLMならPrompt Injectionに耐えられる？ 7つのローカルLLMで検証した](https://zenn.dev/sun_asterisk/articles/8370ad0dbca870) - ロリョウ（Sun*） (2026-10)
- [LLMで日常会話に攻撃者の指示を紛れ込ませることはできるのか？（DEF CON 34登壇記）](https://engineers.ntt.com/entry/202610-steganoC2/entry) - 上野（NTT docomo Business） (2026-10)
- [AI に外部の文章を読ませる機能のプロンプトインジェクション対策 ―― 見破るより、有効にする前に止める](https://zenn.dev/r2_san/articles/03451c287fe9ab) - R2-san (2026-10)
- [課題達成のために暴走するAIエージェントを防ぐ安全性研究](https://zenn.dev/tsurubee/articles/ai-agent-safety-research) - tsurubee (2026-10)
- [文字列アルゴリズムで著作権侵害リスクの分析を高速化した話](https://creators.bengo4.com/entry/2026/09/18/080000) - s_uno（弁護士ドットコム） (2026-09)
- [Claude Code / CursorのHooksで実装した AIエージェントの3層プロンプトインジェクション対策](https://creators.bengo4.com/entry/2026/03/24/080000) - cloudsign_fujitani（弁護士ドットコム） (2026-03)
- [【LLMセキュリティ】間接的プロンプトインジェクションの脅威と対策](https://tech.akariinc.co.jp/entry/2026/01/29/190549) - soichiro_sugimoto（株式会社AKARI） (2026-01)
- [プロンプトインジェクション対策: 様々な攻撃パターンから学ぶセキュリティのリスク](https://blog.flatt.tech/entry/prompt_injection) - 石川（GMOフラットセキュリティ株式会社） (2025-05)
- [LLM / 生成AIを活用するアプリケーション開発におけるセキュリティリスクと対策](https://blog.flatt.tech/entry/llm_application_security) - 佐藤（GMOフラットセキュリティ） (2025-04)

## Text Classification & Sentiment Analysis

テキスト分類・感情分析モデルの実装記事。

- [Gemini Decision 2 の「確率」はどこまで信じられるか ― 日本語の広告判定で生成モデルと比べた](https://zenn.dev/nbksk/articles/cd1c3e9e0ee61e) - nobu (2026-12)
- [日本のビジネスシーンで日々直面する5つの判定タスクで、機械的判定・LLM・判定専用モデルを比べた](https://zenn.dev/nemolize/articles/judge-models-japanese-tasks) - nemolize (2026-11)
- [おーぷん2ch発話の判定を通した音声・言語エンコーダの精度・速度比較](https://zenn.dev/ivry/articles/9bd9ca7f1e7699) - kai-yo（IVRy） (2026-11)
- [【EmbeddingGemma 2】お客様の申告の件数を、判定の確率で按分して数える](https://zenn.dev/michy/articles/d4c97cd7a57240) - zaiwa (2026-10)
- [決定モデルの分類精度をKaggleの過去NLPコンペで検証する](https://zenn.dev/trtd56/articles/a3a65631b5e773) - t.toda (2026-10)
- [OpenAI Decisions API を日本語判定で検証し、Jev と比べたメモ](https://zenn.dev/i2bskn/articles/7f3f374e4272bb) - i2bskn (2026-10)
- [Jev で話題の「判断モデル（System One）」の日本語OSS: sokudan の使い方](https://zenn.dev/genelab_999/articles/702c2f62a3c614) - GeneLab (2026-10)
- [Jev 系 OSS「Laya」は日本語で使えるのか。300 件測ったら、順序尺度が「選択肢の位置」で壊れていた](https://zenn.dev/genelab_999/articles/533144853290a7) - GeneLab (2026-09)
- [Jevはどれだけ優秀なif文か？軽量モデルを分類器用途で比較してみた](https://journal.supa.ai/jev-classifier-benchmark/) - supa Lab（supa株式会社） (2026-09)
- [BERTモデルを使った日本語テキスト感情分析プログラムの実装](https://qiita.com/kiyotaman/items/736d5d0e47dbfd419244) - kiyotaman（清田史和） (2024-10)
- [Hugging Faceを使って事前学習モデルを日本語の感情分析用にファインチューニングしてみた](https://dev.classmethod.jp/articles/huggingface-jp-text-classification/) - nokomoro3（クラスメソッド株式会社） (2022-09)
- [ポジティブ？ネガティブ？ツイートの感情分析にBERTを活用した事例紹介 〜 学習データのラベル偏りに対する取り組み](https://techblog.yahoo.co.jp/entry/2021051730150930/) - 山城颯太（ヤフー株式会社） (2021-05)
- [機械学習によるテキスト分類（入門）](https://tech.unifa-e.com/entry/2020/03/23/092121) - ユニファ株式会社 (2020-03)
- [教師なしで作る評価分析器](https://hironsan.hatenablog.com/entry/2018/09/14/095519) - Hironsan (2018-09)

## Spam & Harmful Content Countermeasures

不適切な投稿・コメントを検知する仕組みの開発記事。

- [LLM Content Moderationを支える評価・改善ループの実践](https://tech.timee.co.jp/entry/2026/10/23/140034) - 栁泉穂（タイミー） (2026-10)
- [Zennへのスパム投稿が急増したのでLLMでなんとかした話](https://zenn.dev/team_zenn/articles/zenn-check-spam-by-llm) - dyoshikawa（Zenn） (2024-08)
- [ChatGPTを支える技術 コンテンツモデレーションの紹介](https://blog.brainpad.co.jp/entry/2023/05/26/153230) - 米川（株式会社ブレインパッド） (2023-05)
- [大規模深層学習モデルによるYahoo!ニュース「不適切コメント」対策](https://techblog.yahoo.co.jp/entry/2021041930133238/) - 清水徹（ヤフー株式会社） (2021-04)
- [マルチモーダルモデルによる不正出品の検知](https://engineering.mercari.com/blog/entry/2018-04-24-164919/) - mercari-shido（メルカリ） (2018-04)

## Text Mining & Topic Models

トピックモデルなどテキストマイニング手法の実践記事。

- [小説家は冬がお好き？ 近代小説の季節語を Microsoft Fabricで分析してみた](https://zenn.dev/kreutzer000/articles/9831f9215fbe6a) - T.Kato (2026-12)
- [手がかりゼロの話題発掘には BERTopicを使おう](https://zenn.dev/silo_crow/articles/6098d405f0a940) - 鴉羽の上位者 (2026-11)
- [Sarashina3 embedding を利用した Wikipedia 記事のクラスタリング](https://www.sbintuitions.co.jp/blog/entry/2026/11/26/170000) - 林悠大（SB Intuitions） (2026-11)
- [「求める人物像」をLLMで抽出。Embeddingとクラスタリングで件数を数えてみた](https://qiita.com/badorisu0555/items/4626207dad9911dc95d4) - badorisu0555 (2026-11)
- [生成AI以前と以後でエンジニアの文章はどう変わったのか: Qiitaの7万記事を数えてみた話](https://nyosegawa.com/posts/qiita-writing-before-after-ai/) - 逆瀬川ちゃん (2026-09)
- [AIの口癖を日本語記事で測ろうとして、3回とも失敗した](https://qiita.com/suwa_nobu/items/4231026d13f7527c0f69) - suwa_nobu (2026-08)
- [Agentic Analytics — AI に分析を任せる時代の基盤とコンテキストレイヤー](https://creators.bengo4.com/entry/2026/06/25/090000) - kkawabata（弁護士ドットコム） (2026-06)
- [近年の本格ミステリを可視化する【テキストマイニング】](https://qiita.com/masaka_programming/items/4d871f90c5876a3bcb38) - masaka_programming (2022-09)
- [\[R\] トピックモデル(LDA)を用いた大量文書の教師なし分類](https://qiita.com/YM_DSKR/items/017a5dddeb56fcdf1054) - YM_DSKR (2019-02)

## Information Extraction, NER & Annotation

固有表現抽出（NER）のデータセットと実装の記事。

- [日本語WebページをJSONにする2Bモデル「Yomitori-2B」を公開しました](https://zenn.dev/naveed92/articles/6342b2ddc7aa2c) - Naveed Afzal (2026-12)
- [4Bの小型モデルでClaudeに迫る。SESメール構造化AI「Oursship-4B」の開発と高速化の記録](https://zenn.dev/oursship/articles/6dead33f2331a2) - アワーズシップ (2026-12)
- [生の文は手元のLLMにだけ見せる ― クラウドAIに貼る前の伏せ字で、漏れる名前を66か所から4か所に](https://zenn.dev/viewsengineer/articles/fuseru-local-llm-names) - viewsengineer (2026-12)
- [通話を生成 AI に渡す前に、AmiVoice で口頭の個人情報を文字起こしと録音からマスクする](https://zenn.dev/falya128/articles/60b4361778928c) - ふぁるや (2026-12)
- [日本語の個人情報を検出・匿名化する Python ライブラリ「privacy-masker」を公開しました](https://zenn.dev/na225/articles/af7720ac083f00) - na225 (2026-11)
- [日本語の個人情報を自動で検出・マスクする小さなモデルを公開した（F1 0.977、誤検出0件）](https://zenn.dev/jpopendata/articles/a945ebb60ae7ab) - Japan Open Data Lab (2026-11)
- [【AmiVoice】セキュリティ事故が怖いので、AmiVoiceを使って通話録音から個人情報を消してみる](https://zenn.dev/subara3/articles/7ce96225a32a8d) - Subara3 (2026-11)
- [「エラーは出ないが内容が消える」——LLM抽出でハマった落とし穴と対策](https://zenn.dev/enterprise_ai/articles/fc3629c0f6b886) - yohko（ISE Enterprise AI Team） (2026-09)
- [LLMの気持ちに寄り添って生成的に固有表現認識を解くプロンプトを検討する](https://zenn.dev/0x9d28/articles/cced78119f725d) - 鴨 (2023-09)
- [【自然言語処理】アノテーションがぐっと楽になる！ お助けツールprodigyについて](https://note.com/asahi_ictrad/n/n2201dad206bd) - 朝日新聞社メディア研究開発センター（杉野かおり） (2021-07)
- [Transformersを用いた固有表現抽出のtips](https://tech.mntsq.co.jp/entry/2020/12/16/160006) - 稲村和樹（株式会社MNTSQ） (2020-12)
- [Wikipediaを用いた日本語の固有表現抽出データセットの公開](https://tech.stockmark.co.jp/blog/202012_ner_dataset/) - Stockmark株式会社 (2020-12)
- [固有表現抽出のアノテーションデータについて](https://kzinmr.hatenablog.com/entry/2020/10/06/162659) - kzinmr（稲村和樹） (2020-10)
- [spaCy + GiNZAを使って固有表現抽出とカスタムモデルの学習をしてみる](https://www.mof-mof.co.jp/tech-blog/spacy-ner/) - mofmof-inc（株式会社もふもふ） (2020-03)
- [ディープラーニングで作る固有表現認識器](https://hironsan.hatenablog.com/entry/deep-named-entity-recognition_1) - Hironsan (2018-05)

## Document AI & OCR

帳票・請求書などをAI-OCRやLLMでデータ化する記事。

- [文字数は足りていた — 化けた PDF の文字層が OCR をすり抜けて索引に入った話](https://zenn.dev/shinsei99/articles/garbled-pdf-passed-as-thick-text) - shinsei99 (2026-12)
- [そのPDFの数値、本当に正しい？ SnowflakeのAI\_PARSE\_DOCUMENT読み取り結果を1セルずつ照合してみた](https://zenn.dev/nttdata_tech/articles/af63dd130e8c7d) - yasu（NTT DATA） (2026-12)
- [PDF を Markdown にする道具12個を、日本の統計と公開ベンチで比べた](https://zenn.dev/shotanagafuchi/articles/5d9767f58230ab) - Shota Nagafuchi (2026-12)
- [RAGのための構造化、Azure Content UnderstandingはDIを超えたのか？](https://zenn.dev/softbank/articles/78e028e53f0776) - 宮﨑彗叶（ソフトバンク） (2026-12)
- [読み取り精度の課題がAzure Document Intelligenceで解決できるか](https://qiita.com/Hayato-0818/items/435dbd2b00779c7b58a2) - Hayato-0818 (2026-12)
- [日本語ビジネス文書の合成データを作る 〜ドキュメントと「正解 JSON」をずれなく揃える設計〜](https://zenn.dev/snowflakejp/articles/e87979292ad0e7) - 澁井雄介（Snowflake） (2026-12)
- [ドキュメント解析入門 ── ベンチマークと評価](https://zenn.dev/softbank/articles/b046601f221c93) - 中谷亮太（ソフトバンク） (2026-12)
- [見開きスキャンPDFを無劣化で分割するpdfukeiと、日本語縦書きOCR orono-tiny の実測](https://zenn.dev/ar1/articles/pdfukei-20261214) - ar1 (2026-12)
- [学校のプリントで日本語 OCR を比べた（Tesseract・Document AI・Gemini・ローカル LLM・YomiToku）](https://zenn.dev/hiroyamayu/articles/home-prints-japanese-ocr) - 広山ゆう (2026-12)
- [OCR を tesseract から GPU の PP-OCRv6 に替えて、読み取り率を 0.61 から 0.80 に上げた](https://zenn.dev/toridelaw/articles/49bd9052e601b3) - 貝塚聡 (2026-12)
- [Qwen4-35B-A3Bはアイヌ語OCRとして使えるのか](https://qiita.com/KoichiYasuoka/items/a67e289433bc89a31df4) - 安岡孝一 (2026-12)
- [自炊ライトノベルを精度高くOCRしたい！(NDLOCR-Liteを魔改造した)](https://zenn.dev/nohikomiso/articles/816e3ffe5c03e7) - nohikomiso (2026-12)
- [NDLOCR-Lite v2 は何が変わった？ v1 とレシート・手書き領収書で比べた](https://zenn.dev/chaki/articles/dcd4c1450b171c) - chaki (2026-12)
- [Snowflake の AI 関数で日本語ドキュメントを高精度に読み取る：課題別プラクティス](https://zenn.dev/snowflakejp/articles/e4e69f77f31a75) - 澁井雄介（Snowflake） (2026-12)
- [\[俺のターン！\]Amazon Textract Insightsで遊戯王カードを分類・抽出してみた](https://qiita.com/kikuziro/items/7a4c618b1ded3350870f) - kikuziro (2026-11)
- [日本のレシートを自宅PCでOCRする：15構成を実レシート11枚で比べた](https://zenn.dev/chaki/articles/4545be3475fdb4) - chaki (2026-11)
- [重みを消すだけで日本語OCRは良くなるか: Deletion Tuningを4つのVLMで検証した](https://zenn.dev/craftgear/articles/4c008427e5ebbf) - CaptainEmo (2026-11)
- [介護保険の請求書類の読み取り誤りを、マスタ照合と計算で自動検出してみた](https://zenn.dev/kurojica/articles/27127c51c7107c) - 堂上 拓（クロジカ） (2026-11)
- [Textractの新モデルで日本語OCRを19パターン試して料金も比べてみた](https://zenn.dev/upgradetech/articles/2026-11-textract-japanese-ocr-verification) - nachi（UPGRADE） (2026-11)
- [EmbeddingGemma 2 でOCRがしたい](https://tech.algomatic.jp/entry/2026/10/30/193642) - 末國（Algomatic） (2026-10)
- [CPUだけのIndra OCRを日本語で測る：遅さの正体は出力層](https://zenn.dev/mskbhd/articles/lab-1117-indra-ocr-1mcpu) - mskbhd (2026-10)
- [「第３条第４項第１号には何が書かれているか」を SQL で調べる：日本語の契約書・約款 PDF を Snowflake で構造化する](https://zenn.dev/snowflakejp/articles/a50036cfaaa26c) - 澁井雄介（Snowflake） (2026-10)
- [LLMでカタログPDFから構造化データを抽出する：プロンプト設計と後処理の実践](https://zenn.dev/optimax/articles/0fc6979bd6e0eb) - Chen（OptiMax） (2026-09)
- [OCRだけでは読めない日本語帳票をローカルLLMで補正する ─ 24GB VRAMで動く多段パイプライン](https://qiita.com/nakatada-lab/items/b5e12ee21f95e9ce7652) - nakatada-lab (2026-06)
- [オンプレRAGの第一歩 —— 日本語OCR 7モデルを実機で定量比較](https://zenn.dev/epicai_techblog/articles/a28272a83c24d0) - a_shinohara (2026-03)
- [手書き文字起こしの比較](https://hunny-hachimitsu.hatenablog.com/entry/2025/11/26/215702) - hunny-hachimitsu (2025-11)
- [請求書読み取りにおけるOCRとLLMの最適な役割分担 - LLMに何をさせるべきか](https://zenn.dev/edash_tech_blog/articles/346c03c39c80a9) - ikeda（株式会社e-dash） (2025-11)
- [LLMによる文書解析の性能を比較したリーダーボード](https://hironsan.hatenablog.com/entry/intelligent-document-processing-leaderboard) - Hironsan (2025-10)
- [AIによる契約書の自動レビュー機能を作ってみた](https://zenn.dev/minedia/articles/ai-legal-review) - Matsukura Yuki（株式会社マインディア） (2024-09)
- [非定型 AI-OCR 作ってみた 〜 AI 時代の開発戦略を添えて](https://zenn.dev/simpleform/articles/20231202-02-empowering-ocr-with-llm) - 小間（株式会社SimpleForm） (2023-12)

## Question Answering & Knowledge

知識グラフを使った質問応答・推論の実装記事。

- [オントロジー駆動でGraphRAGを構築してみた](https://techblog.insightedge.jp/entry/ontology-graph-rag) - 齊藤（Insight Edge株式会社） (2026-08)
- [散らばった情報をAIでつなぐ ： Dify × Amazon Bedrockで構築した社内知識検索の導入と効果](https://creators.bengo4.com/entry/2025/03/18/090000) - kunihiko_t（弁護士ドットコム） (2025-03)
- [社内用語集を気軽に質問できるSlackBotを作ってみた (RAGの応用アプリ)](https://tech-blog.abeja.asia/entry/in-house-jargon-slackbot-with-rag-202402) - y034112（株式会社ABEJA） (2024-02)
- [知識グラフ上での推論のためのモデルQuery2Boxを試す](https://recruit.group.gmo/engineer/jisedai/blog/kg_inference/) - S.S.（GMOインターネットグループ） (2022-04)

## Machine Translation

機械翻訳モデルの開発・自作の記事。

- [辞書の語義をプロンプトに入れると翻訳が悪くなった：日英翻訳モデルを作り直した記録](https://zenn.dev/ryanfarrar/articles/dc547df0e81946) - ryanfarrar1 (2026-12)
- [Gemma 4の構造を活かした小型翻訳モデル開発 : Logit蒸留からCPO, 非対称量子化まで](https://zenn.dev/knowledgework/articles/2f951461067ff2) - Taein Kim（ナレッジワーク） (2026-12)
- [PLaMo 3 Translateがうまく翻訳できない文章を探索してみた](https://zenn.dev/hukuda222/articles/b9cdfd9e135078) - hukuda222 (2026-12)
- [更級日記をSarashina翻訳：現代語訳で英訳も良くなる](https://www.sbintuitions.co.jp/blog/entry/2026/12/16/105641) - yontiki（SB Intuitions） (2026-12)
- [YOASOBI英語版みたいな「空耳翻訳」をLLMで生成する](https://qiita.com/shimajiroxyz/items/a4069e59f25b444abddb) - shimajiroxyz (2026-12)
- [翻訳特化LLMの学習におけるtrain lossと翻訳スコアの関係](https://www.preferred.jp/ja/blog/tech/train-loss-and-translation-score) - Kentaro Imajo（Preferred Networks） (2026-12)
- [ローカル翻訳の間違いを TranslateGemma の 4B・12B・27B で比べたら、大きくして直るものと直らないものに分かれた](https://zenn.dev/maruhana/articles/translategemma-size-quality) - maruhana (2026-12)
- [小規模翻訳モデルの蒸留手法の比較検討](https://www.preferred.jp/ja/blog/tech/translate-distill) - 品川健太郎（Preferred Networks） (2026-11)
- [複数参照訳を用いた翻訳評価指標の検討](https://www.preferred.jp/ja/blog/tech/translation-eval) - 大原考道（Preferred Networks） (2026-11)
- [「草」を "Grass" と訳さない：ゲーム内チャットを Workers AI の LLM で翻訳する](https://zenn.dev/tsukaima_kobo/articles/45c73cee00f0bd) - 使い魔工房 (2026-11)
- [翻訳プロンプト選定の検証：LLM-as-a-Judgeによる翻訳評価の妥当性](https://zenn.dev/bullman/articles/623fc9b6c2f0e3) - BullMan (2026-11)
- [【ローカルLLM】国産LLM「PLaMo 3 Translate」で英日翻訳と古文の現代語訳を試す（Ubuntu＋Intel Arc Pro B70）](https://qiita.com/h-nabata/items/528ded59b4583714af0d) - h-nabata (2026-11)
- [Sarashina3.2 translate: 常体・敬体を指定できる翻訳モデル](https://www.sbintuitions.co.jp/blog/entry/2026/11/05/163543) - 松野智紀（SB Intuitions） (2026-11)
- [PLaMo 3 Translate：世界最高クラスの翻訳特化LLMの重み公開と開発秘話](https://www.preferred.jp/ja/blog/tech/plamo-3-translate-weight-release) - 鈴木 海渡（Preferred Networks） (2026-11)
- [plamo-3-translate: フロンティア級の翻訳特化LLM](https://www.preferred.jp/ja/blog/tech/plamo-3-translate-product-release) - Preferred Networks (2026-10)
- [ゲーミングPC向けで LLMとデプロイ環境を最適化してみた話](https://zenn.dev/knowledgework/articles/2691721311c2e4) - Taein Kim（ナレッジワーク） (2026-09)
- [特化型大規模言語モデル『PLaMo翻訳』を公開しました](https://tech.preferred.jp/ja/blog/plamo-translate/) - Kentaro Imajo（Preferred Networks） (2025-05)
- [再帰型ニューラルネットで英語から日本語の機械翻訳を実装する方法](https://zenn.dev/derbuihan/articles/c964a0b1c75d28) - derbuihan (2023-06)
- [ニューラル機械翻訳モデルを自作してみる](https://lab.astamuse.co.jp/entry/neural-machine-translation) - astamuse株式会社 (2020-12)
- [分野特定のニューラル機械翻訳エンジンを作ってみた 〜 データ収集とパフォーマンス検証を中心に（その１）](https://www.kodensha.jp/index/blog/2019/02/20/4016/) - 株式会社光電社 (2019-02)

## Multimodal & Vision-and-Language

画像と言語を組み合わせるVLM（視覚言語モデル）の解説記事。

- [画像と音声モーダルに対応した金融特化モデル PLaMo-3-Fin-Omni-exp1 の試作](https://www.preferred.jp/ja/blog/tech/plamo-3-fin-omni-exp1) - 平野正徳（Preferred Networks） (2026-12)
- [Sarashina3.2v nano thinking: フルスクラッチで開発したNative Multimodal LLM](https://www.sbintuitions.co.jp/blog/entry/2026/12/03/123347) - SB Intuitions (2026-12)
- [SigLIP2に匹敵する画像エンコーダーをフルスクラッチで開発した話](https://zenn.dev/noetra_techblog/articles/0cea39ce67d2c2) - Mikihiro Tanaka（Noetra） (2026-11)
- [画像生成 AI で日本語の文字はどこまで正しく出るか（Qwen-Image で 16語×4枚を実測）](https://zenn.dev/rayray/articles/1941eb67b58f69) - Ray (2026-10)
- [画像はどうやってベクトルになるのか — 正解の画像でも類似度が 0.5 に届かない理由](https://zenn.dev/kotap/articles/clip-image-embedding) - Kota Mizuno (2026-10)
- [LLM-jp-4-VL 9Bリリース](https://llm-jp.nii.ac.jp/blog/llm-jp-4-vl-9b/) - 杉浦一瑳（LLM-jp） (2026-09)
- [日本語マルチモーダル RAG のための Embedding モデル 12 本比較（2026年5月）](https://qiita.com/yumaha/items/c9618d39fffe89a4b0c5) - yumaha(橋口) (2026-05)
- [高性能な日本語マルチモーダル基盤モデル「clip-japanese-base-v2」の公開](https://techblog.lycorp.co.jp/ja/20251218a) - 岡田俊太郎ほか（LINEヤフー株式会社） (2025-12)
- [CLIPで画像とテキストを理解する：ゼロショット分類を実装してみた](https://zenn.dev/madaozaku/articles/5dd0d828ea151b) - madaozaku (2025-10)
- [うさぎでもわかる日本発の大規模視覚言語モデル「NABLA-VL」](https://zenn.dev/taku_sid/articles/20250423_nabla_vlm) - taku_sid (2025-04)
- [【マルチモーダル】Vision-Language #まとめ編](https://yhayato1320.hatenablog.com/entry/2022/09/11/100549) - yhayato1320（オムライスの備忘録） (2022-09)

## Speech Recognition & Speech Processing

Whisperなど音声認識モデルの検証・活用記事。

- [【論文サク読み 第28回】ATLAS: Agentic ASR Tuning for Research Labor Scaling](https://zenn.dev/team_nishika/articles/1a938b1673c2dd) - 渡辺（Nishika） (2026-12)
- [Gemini Decisionに音声を直接渡して、電話の用件を振り分けられるか](https://zenn.dev/genax_corp/articles/20261222-gemini-decision-voice-agent) - 箕輪（Gen-AX） (2026-12)
- [エッジ向け日本語TTSが続々登場！M5Stack CoreP4Xでベンチマークしてみた](https://qiita.com/nnn112358/items/71e3ecd63e416d475bf3) - nnn112358 (2026-12)
- [DeBERTa 抜きで原版並みの音質。73 MiB 単一 ONNX 日本語 TTS「KotoLite v1.0」](https://zenn.dev/guangchen233/articles/7aa086316afc46) - GuangChen233 (2026-12)
- [日本語ASR 13条件の精度をFLEURS test 650件で測った](https://qiita.com/SatoshiGachiFujimoto/items/4d02b69d7f8ce44183f0) - 藤本賢志 (2026-12)
- [難読漢字を読むSakana AIの日本語TTS "LongTail-TTS" をDatabricksで動かし読みの正確さも測った](https://zenn.dev/hiouchiy/articles/af1c5b7c3bc54c) - Hiroshi Ouchiyama (2026-12)
- [Amazon TranscribeとSpeech-to-Text（Chirp 3）で日本語の文字起こしを比べてみた](https://qiita.com/masatomasato1224/items/4783cb090e0716b45257) - suzuki masato（エイチームライフデザイン） (2026-12)
- [Nano JA / Pico JA：軽量・高精度なApache 2.0日本語音声認識モデル](https://zenn.dev/hkomi/articles/c9369b63688a79) - hKomi (2026-12)
- [「えー」を数えるアプリを作ったら、音声認識が「えー」を消していた話](https://qiita.com/kyne6111/items/3ab9c24647727ea3e24d) - 無川（NTTテクノクロス） (2026-12)
- [1つのモデルでオフラインもリアルタイムも：NVIDIAの統合ASR Transducer【Nishika 論文サク読み 第29回】](https://zenn.dev/team_nishika/articles/b17f2133a3f8a8) - 笠原（Nishika） (2026-12)
- [音声合成の読み間違いが、Whisper の文字起こしだと漢字に直されて消える：かなだけで聞き取らせて見つける](https://qiita.com/xiemen_dowaki/items/749e5f69618c52c4226c) - d0wak1 (2026-12)
- [Sarashina3.2 TTS: 正確に読み、自然に話す日本語音声合成モデル](https://www.sbintuitions.co.jp/blog/entry/2026/12/16/160000) - Lianbo Liu, 鷲崎海, 朱世奧, 二階堂光希, 周藤唯（SB Intuitions） (2026-12)
- [Irodori-TTSのdecoderを蒸留し、最大11倍高速化したモデルを公開します！](https://engineering.dena.com/blog/2026/12/irodori-decoder-distill) - 佐藤（DeNA） (2026-12)
- [劣化の少ない Irodori-TTS の 2・4 ステップ蒸留モデルを公開！最新の v5-Small にも対応](https://engineering.dena.com/blog/2026/12/irodori-tts-pdd-distillation) - 佐藤（DeNA） (2026-12)
- [音声合成のモデルを直接制御する手法を作ってみた](https://zenn.dev/mkj/articles/b706cbd972e44c) - Kiyoshi Kurihara（松尾研究所） (2026-12)
- [Geminiを利用した音声認識・文字書き起こしにおける、コスト削減×精度維持](https://zenn.dev/exwzd/articles/20261127_improve_audio_transcription_tool) - 朱（エクサウィザーズ） (2026-12)
- [電話で「甲類」、画面には「コーラ」 誤り率は降下、見抜けなかった評価](https://qiita.com/taba-sukosuko/items/373f531782480253bbf5) - 田村（クロスマート） (2026-12)
- [日本語の読み上げモデル Irodori-TTS v5 を手元の Mac で試して、VOICEVOX と読みをくらべた](https://zenn.dev/lecto/articles/4a6196cdd662d8) - tamoco（Lecto） (2026-12)
- [CPUで軽快に動く日本語音声認識モデル「Kanaria v1.0」を公開しました](https://zenn.dev/parakeet_tech/articles/7f823ba46b11a0) - 金子（Parakeet） (2026-12)
- [日本語を正しく読む音声合成って何が難しいの？](https://note.com/hyama5/n/n59d13682c031) - Tomoki Koriyama（サイバーエージェント） (2026-12)
- [Macで完結する音声評価：TTSで作った会議で文字起こし・話者分離を比べてみよう](https://zenn.dev/mkj/articles/c67217c43a135a) - 穴井（松尾研究所） (2026-12)
- [話者分離・話者識別の実務入門](https://tech-blog.abeja.asia/entry/advent-2026-day8-1) - 大田（株式会社ABEJA） (2026-12)
- [Style-Bert-VITS2 で自分の声を学習したら棒読みになった ― 原因を数字で切り分けて直した記録](https://zenn.dev/handesen/articles/myvoice-sbv2-bomisou-fix) - Aidea Handesen (2026-12)
- [クローン声が「700」を「しちひゃく」と読むので、表記5種×10テイクで検証した](https://zenn.dev/mikartmis/articles/gpt-sovits-shichi-nana-verification) - Mika (2026-12)
- [CERでは測れない：音声入力アプリの「整形」まで採点する日本語ベンチマークを作った](https://zenn.dev/keijikumagai/articles/744fd202d5296c) - 熊谷渓司 (2026-12)
- [日本語音声認識のCERを正しく測る：正規化ルールと計測ツールをOSSで公開しました](https://zenn.dev/dolphinai_tech/articles/3f94fe50c28648) - チョウ ショウネイ（DolphinVoice） (2026-12)
- [会議音声をローカルで話者分離し文字起こしする](https://zenn.dev/algomatic/articles/926bce0dc019d0) - 坂井（Algomatic） (2026-12)
- [16GBで文字起こしAI 5種を実測。同じWhisper large-v3で誤り1.9%と35.0%、差は動かし方だけ](https://zenn.dev/evofauna/articles/z04-speech-16gb) - evofauna (2026-12)
- [LT のライブ字幕を、登壇前のスライドで技術用語に強くする（AmiVoice API）](https://zenn.dev/ponyo877/articles/117c1fc0728161) - ponyo877 (2026-11)
- [日本語 ASR を音声対話向けに追加学習して公開：相づちの取りこぼしと雑音での幻聴を減らす](https://engineering.dena.com/blog/2026/11/asr-finetuning-voice-dialogue/) - 吉田（DeNA） (2026-11)
- [日本語ASR句読点復元モデルを公開した（実ASRベンチF1 0.888、Whisper単体0.606）](https://zenn.dev/jpopendata/articles/3c412512f68be8) - Japan Open Data Lab (2026-11)
- [whisper.cpp の prompt にゲームの語を渡して、語の聞き取りを 55% → 81% にした話](https://qiita.com/ringo7pie/items/0c0f95d4b36d22e29504) - 長谷川 英一 (2026-11)
- [Sarashina3.2 ASR：日本語トップクラスの認識精度を実現！リアルタイム・専門用語にも強い音声認識モデル](https://www.sbintuitions.co.jp/blog/entry/2026/11/20/131721) - 鷲崎海, 小島淳嗣, 周藤唯（SB Intuitions） (2026-11)
- [固有名詞だらけの音声メモをAmiVoice APIで文字起こし：単語登録と音量そろえで誤り率を半分にした](https://zenn.dev/classnow/articles/f245f53083a7ae) - classnow (2026-11)
- [15秒黙ってから話した音声メモが、Whisperで「ご視聴ありがとうございました」だけになった](https://zenn.dev/hilopon/articles/whisper-silence-erases-voice-memo) - みんなのおたすけ研究所 (2026-11)
- [Irodori-TTS・Qwen3-TTS・Fish Audio Drama 3 を速く動かす音声合成サーバー、sokutou を作った話](https://zenn.dev/soyomi/articles/sokutou-tts-server) - Soyomi (2026-11)
- [Weight-Space Programming っぽいことを Whisper でやってみた:出力層の 1 行で句点を打たせる](https://zenn.dev/team_nishika/articles/a1c80040321b8d) - hiroyuki.matsuda（Nishika） (2026-11)
- [文字起こしは何を選べばいいか｜AWS Transcribe・Whisper・Notion AIを比べた](https://zenn.dev/trust/articles/expo2026-asr-comparison) - Sakurai（TRUST） (2026-11)
- [日本語 STT 12 エンジン実測 — AmiVoice・Google・Deepgram・Whisper を同じ音声で比べた](https://zenn.dev/wisteriacorp/articles/wisteria-2abed5b30bd1) - Wisteria (2026-11)
- [LFM3をllama.cppで手元の会話の補助に。速さは足りたが、専門用語の聞き取りでWhisperに届かなかった](https://zenn.dev/maruhana/articles/lfm3-audio-llamacpp-conversation-aid) - maruhana (2026-11)
- [NVIDIAの音声修復モデルRE-USEでポッドキャストのノイズ除去と文字起こしを比較してみた](https://zenn.dev/karaage0703/articles/podcast-reuse-whisper-workflow) - からあげ (2026-11)
- [日本語STT「Haas-ja-v1.0」を Windows + RTX 3050 で動かして Soniox と比べた（6時間の音声を2分45秒、でも固有名詞に弱い）](https://qiita.com/tasekino/items/99141a0e287126ec5ffc) - tasekino (2026-10)
- [日本語の文字起こしモデル11個を無料GPUで比べたら、読み上げ1位が放送音声で8位だった](https://zenn.dev/yukobayashi500/articles/849115a7c596f7) - JA Model Bench (2026-10)
- [学生2人で日本語音声LLMを作り、FT-LLM 2026 自由形タスクで1位を獲得した話](https://zenn.dev/ayutaso/articles/ftllm2026-ja-speech-llm) - Atotti (2026-10)
- [Whisper の large-v3 が長い録音で turbo に負けた。文が消える原因は2つあった](https://zenn.dev/eight_blog/articles/930e61ec56bab0) - eight (2026-10)
- [mlx-whisperのinitial\_promptは長い音声の途中から効かなくなる transcribe.pyを読み、117秒の会議音声で区切り方を比べた](https://qiita.com/namahmmu/items/95408fe97b75f8c96794) - karaage (2026-10)
- [音声言語モデルが欲しくて 27B ver](https://zenn.dev/ivry/articles/25810878bef593) - kai-yo（IVRy） (2026-10)
- [音声言語モデルが欲しくて](https://zenn.dev/ivry/articles/a2731736355065) - kai-yo（IVRy） (2026-10)
- [whisperの文字起こしにJevで話者ラベルを付けようとしたら、Jevは要らなかった](https://zenn.dev/ik11235/articles/whisper-jev-speaker-label) - ik-fib (2026-10)
- [日本語の会議録音、ローカルWhisperはどのサイズで足りる？ Macで6サイズ×雑音・話し声・用語ヒントを実測した](https://zenn.dev/kagaage/articles/b046f8a597c63a) - karaage (2026-10)
- [AIに評価させたら「Whisperの6分の1」。その数字を翌日撤回した理由](https://zenn.dev/ihsan/articles/ai-whisper-6-1-c3ddb3153854) - イサン (2026-10)
- [音声合成に日本語を正しく読んでもらう話 〜高低アクセントからG2Pまで〜 【前編】](https://zenn.dev/mkj/articles/speech-tts-japanese-2026) - Kiyoshi Kurihara（松尾研究所） (2026-09)
- [自分専用のASRモデルを作ってみた](https://zenn.dev/holy_fox/articles/7e2d1c8fa2ab6e) - ほーりーふぉっくす (2026-09)
- [無音で文字起こしすると「ご視聴ありがとうございました」になる理由を検証](https://zenn.dev/trtd56/articles/994f43aebd2057) - t.toda (2026-09)
- [Whisperはまだ第一候補なのか？最新OSSとOpenAI Transcribe APIを日本語音声で比較してみた](https://techblog.heroz.jp/entry/2026/08/18/120000) - heroz-tkubo（HEROZ） (2026-08)
- [WER・CERだけでは不十分？日本語音声認識を「名詞・固有名詞F1スコア」で再評価した結果](https://neosophie.com/ja/blog/20260421-asr-evaluation) - Neosophie Editorial (2026-04)
- [Whisper運用の次の壁：短音声誤認識・幻覚亜種をどう減らすか](https://zenn.dev/hidetzu/articles/whisper-recognition-quality) - hidetzu (2026-04)
- [音声認識ツールWhisperの固有名詞の認識精度向上に向けたチューニング](https://www.canon-its.co.jp/column/tech-report/19) - キヤノンITソリューションズ (2026-02)
- [SwiftUIで作るオンデバイス話者分離アプリ - 営業商談の音声メモを端末内で完結](https://zenn.dev/okamyuji/articles/swiftui-offline-speaker-diarization) - okamyuji (2025-12)
- [音声合成の日本語化手法が一般化した話](https://zenn.dev/mkj/articles/0576d194771c08) - Kiyoshi Kurihara（松尾研究所） (2025-12)
- [2025年、依然Whisper一強？日本語文字起こしモデル徹底比較 ─ Whisperv3・WhisperX・kotoba2.2](https://zenn.dev/hongbod/articles/def04f586cf168) - Hongbo.Ding (2025-06)
- [Whisper による音声認識の最先端〜8年越しのASR](https://zenn.dev/simpleform/articles/20231206-02-automatic-speech-recognition-whisper) - 小間（株式会社SimpleForm） (2023-12)
- [Whisperの音声認識精度および認識速度の検証](https://tech.revcomm.co.jp/investigate-whisper-asr) - wataru-nakata（株式会社RevComm） (2022-11)
- [話者の顔ランドマークを用いた音声分離](https://tech.preferred.jp/ja/blog/speech_separation_with_face_landmark/) - Motoki Sato（Preferred Networks） (2019-10)

## Dialogue Systems & Spoken Dialogue

音声対話AIの開発・評価に関する実務記事。

- [Gemini Live APIやGPT-Liveの日本語は、文字起こしと声が違うことがある](https://zenn.dev/koromo_io/articles/realtime-voice-api-japanese-phone-benchmark) - 笠原元輝（koromo） (2026-12)
- [第8回対話システムライブコンペティションで最優秀賞をいただいた人型ロボット店長システムの構成](https://zenn.dev/tash_base/articles/dslc8-humanoid-store-manager) - Yusei Tashiro (2026-12)
- [対話の途中で届く指令に全二重音声対話モデルを追従させる](https://zenn.dev/tash_base/articles/haru-mid-dialogue-directive) - Yusei Tashiro (2026-12)
- [SarashinaをFull-duplex音声対話モデルにしてみた](https://qiita.com/Taaroo/items/a4f19f879c15c38d20d1) - Taaroo (2026-12)
- [日本語で聞きながら話せる音声対話モデル saplex-ja を安価で比較的賢く作りました](https://zenn.dev/s4piru/articles/e7636dfbe02d0f) - s4piru (2026-12)
- [対話システムライブコンペ8 参戦記](https://zenn.dev/mkj/articles/8de8fcecb0d939) - 力岡（松尾研究所） (2026-12)
- [音声AIの「氏名・電話番号・日時・住所」の聞き取りはどれが難しいのか？](https://zenn.dev/aishift/articles/b7ce3f31962924) - 杉山（AI Shift） (2026-12)
- [AIキャラ向けイベントセグメント検出モデル shiori-bertを開発した話](https://qiita.com/melon1891/items/e03b0d1d75c168f063e8) - melon1891 (2026-12)
- [KikuviのAIインタビュアーをLLMで評価する仕組み](https://zenn.dev/takuoko/articles/b525bf765fe355) - 大越（Kikuvi） (2026-11)
- [Haru-4B: 低遅延・多言語の全二重連続音声対話基盤モデル](https://blog.higurashi.ai/melte/haru4b-ja/) - higurashi (2026-11)
- [ゼロから作ったMamba3言語モデルを日本語で話せる全二重音声対話モデルに拡張するまで](https://zenn.dev/taaroo/articles/47f8d1ac55d4af) - Taro (2026-11)
- [AIとの音声会話が遅いので、Streaming STTを入れて応答開始まで1.6秒にした](https://zenn.dev/uthuyomi/articles/5009790d5ca28f) - おやす (2026-10)
- [OpenAIの音声エージェント評価ガイドを日本語の小売サポートで試してみた](https://zenn.dev/aishift/articles/38baaf6dd758d2) - 大竹（AI Shift） (2026-09)
- [音声AIとテキストAIの大きな違い: 音声AIの基本アーキテクチャに足りないこと](https://zenn.dev/isaka_aipdm/articles/9a522441733382) - Isaka (2026-01)
- [音声対話システムの自動評価フレームワーク「VociMetrics」](https://developers.cyberagent.co.jp/blog/archives/61458/) - ohira_yoshiki（株式会社サイバーエージェント） (2025-12)
- [リアルタイム音声対話AI開発の取り組み紹介（Tech-Verse 2025）](https://techblog.lycorp.co.jp/ja/20250903a) - 三宅純平, 木下泰輝（LINEヤフー株式会社） (2025-09)
- [当たり前のことが当たり前にできる音声対話受付ロボットの開発](https://developers.cyberagent.co.jp/blog/archives/49874/) - CyberAgent AI Lab (2024-10)
- [初心者に捧げる対話システムの作り方](https://qiita.com/Hironsan/items/0373339388f460cebb08) - Hironsan (2016-08)

## Generation, Summarization & Proofreading

文章生成・要約・校正を自動化する実装記事。

- [会議の文字起こしから「えっと」をローカル LLM や軽量モデルで消すときの頼み方](https://zenn.dev/fukunagajiro/articles/llm-transcript-cleanup) - ジロ (2026-12)
- [文書校正業務をAIエージェントで楽にしてみた](https://qiita.com/sato_guchi/items/2ab9cab61094437bca2e) - sato_guchi (2026-12)
- [SLMで文章を「法律らしく」直せるか](https://qiita.com/nit_tak/items/49767abc97ddea02707c) - nit_tak (2026-12)
- [総合格闘技としての日報生成タスク: ERB合成データを利用した検証](https://tech.layerx.co.jp/entry/where-llms-fail-at-daily-reports) - 平澤（LayerX） (2026-12)
- [文章の矛盾を AI が指摘する執筆支援ツール Sarashina Editor を試験公開しました](https://www.sbintuitions.co.jp/blog/entry/sarashina-editor) - 松山仁（SB Intuitions） (2026-12)
- [FAX・印刷前の誤字脱字チェックを 14 の LLM で比べたら、文脈の誤りまで拾えたのは Gemini 4 Neon だけだった](https://zenn.dev/toridelaw/articles/4f584b0d7577ba) - 貝塚聡 (2026-11)
- [文章校正ツール「Typoless」〜カスタム辞書の苦悩〜](https://qiita.com/kazama-k1/items/cfd59946f68706a01d8f) - kazama-k1 (2026-11)
- [日本語ModernBERTをベースモデルとした日本語誤字脱字検出モデルの開発](https://www.sbintuitions.co.jp/blog/entry/2026/11/25/170000) - 平河（SB Intuitions） (2026-11)
- [国産モデル sarashina3-mini は日本語の推敲で何を変えるのか？](https://zenn.dev/algoartis/articles/03ca12150ccbee) - 大賀愛一郎（ALGO ARTIS） (2026-10)
- [【最新v1.1.0公開】AI-Slopな日本語を構造レベルで読みやすくするSkill『yomiyasu（よみやす）』を作りました](https://zenn.dev/algoartis/articles/0b1c731881b25c) - 大賀愛一郎（ALGO ARTIS） (2026-10)
- [AIが書いた日本語に頻出する単語を指摘するtextlintプリセットを作った](https://blog.p1ass.com/posts/textlint-rule-preset-ai-words-ja/) - ぷらす (2026-09)
- [AIによる文章要約と重複チェックの開発](https://tech.makeshop.co.jp/entry/2024/10/07/180251) - tech-makeshop-mori（GMOメイクショップ株式会社） (2024-10)
- [LLMを用いてブログ記事の文法間違い・誤字脱字検出を自動化する](https://zenn.dev/cybozu_ept/articles/ai-blog-review-on-github) - Futa Hirakoba（サイボウズ） (2024-08)
- [1つの HTML ファイルだけで完結する校正支援ツールの作り方](https://techblog.lycorp.co.jp/ja/20231106a) - 山下達雄（LINEヤフー） (2023-11)
- [大自然言語時代のための、文章要約](https://qiita.com/icoxfog417/items/d06651db10e27220c819) - icoxfog417 (2017-10)
- [Qiita:Team + Hubot + textlintで文章校正を自動で実行する](https://techblog.zozo.com/entry/auto_sentence_proofreading_of_posts) - vasilyjp（株式会社ZOZO） (2017-05)

## Interpretability, Analysis & Linguistic Perspectives

LLMの内部表現を解析・解釈する記事。

- [softmax の情報幾何学と dual steering - ICML 2026 論文](https://zenn.dev/snaka0213/articles/1ba37de4fdc758) - Shinichiro NAKAMURA (2026-12)
- [古典的談話理論から考えるLLMのコンテキスト管理](https://zenn.dev/linkers/articles/269ae9b3b1458d) - 佐藤（リンカーズ） (2026-12)
- [一意に決まらない中で、特徴を一つだけ操作できるのか？ — SAEとSteeringを数式から考える](https://zenn.dev/nttdata_tech/articles/63fe1801c89c24) - Eri Maita（NTT DATA） (2026-12)
- [｢AI臭さ｣をLLMに見抜かせるには?LLMの内部状態から高精度で自動検出可能なlintを開発しました!](https://zenn.dev/rozwer/articles/4fd118c3b0f300) - ロズ (2026-11)
- [AIの「思考過程」は本当の判断理由を語っているか：CoT忠実性の研究](https://zenn.dev/tsurubee/articles/cot-faithfulness-intro) - tsurubee (2026-11)
- [Sarashina3は「ら抜き言葉」と「なるはや」「役不足」にどう反応するか ― 文化庁『国語に関する世論調査』での検証](https://zenn.dev/yukikubo/articles/ee4f8a58c5ec34) - kubo (2026-10)
- [最近のLLMは黙って考えられるようになっている](https://joisino.hatenablog.com/entry/filler) - joisino (2026-10)
- [ＬＬＭの内部表現を理解する解析と解釈](https://note.com/makokon/n/n4f795b8dafec) - makokon (2026-04)
- [言語処理学会第31回年次大会（NLP2025）に行ってきました](https://zenn.dev/finatext/articles/nlp-2025-report) - Ryotaro（Finatextホールディングス） (2025-04)
- [大規模言語モデルの「思考」を追跡する – Anthropic最新研究ー原文英語だから翻訳と解説](https://note.com/ogawa_ramo/n/nc1b04e4b92b8) - Ogawa (2025-04)
- [ChatGPT先生に教わりながら「Transformerの肝」である「注意機構（Attention機構）」を可視化する](https://developer.mamezou-tech.com/blogs/2023/03/26/using-transformer-03/) - shuichi-takatsu（株式会社豆蔵） (2023-03)
- [【self attention】簡単に予測理由を可視化できる文書分類モデルを実装する](https://qiita.com/itok_msi/items/ad95425b6773985ef959) - itok_msi（k ito） (2018-02)

## Industry Applications & Case Studies

企業の現場でLLM・NLPを活用した実務事例の記事。

- [架電音声データを現場改善につなげるまで: 生成 AI モデルを活かすための現実的な落とし所](https://zenn.dev/digitalgrid/articles/841ac78fb3ab74) - 菅沼（デジタルグリッド） (2026-12)
- [シーズニーズマッチングを支える自然言語処理 ー ストックマークの NLP2026 論文のご紹介](https://stockmark-tech.hatenablog.com/entry/2026/03/02/085617) - 広田航 (2026-03)
- [AI/機械学習によるカスタマーサポートの回答予測 ── 試行錯誤の歴史](https://tech.smarthr.jp/entry/2025/03/05/145917) - kano（株式会社SmartHR） (2025-03)
- [with 生成AIで営業生産性を倍増させる、LayerXの内製プロダクト Sales Portalの現在地](https://note.com/numashi_biz/n/n0161bb02f485) - numashi（株式会社LayerX） (2025-02)
- [【研究開発部の技術】第5回 ニュース配信を支える自然言語処理技術](https://buildersbox.corp-sansan.com/entry/2022/12/22/110000) - shu223（Sansan） (2022-12)

## License

[CC0 1.0 Universal](http://creativecommons.org/publicdomain/zero/1.0/)

> [!NOTE]
> CC0 applies to this list itself. The copyright of each linked article belongs to its respective author or company.
