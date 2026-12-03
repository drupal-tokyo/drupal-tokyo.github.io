---
layout: "../../layouts/BlogPost.astro"
title: "Drupal Meetup Tokyo #111"
description: "Drupal Meetup Tokyo #111 が開催されました。"
pubDate: "2026/12/03"
---

## よもやま話

* PHPセキュリティアップデート大変だった  
  * NodeJSも来週に予告あり  
* BOTも攻撃も多いから、Webアプリの前にCDNなり入れないと  
* インフラ：最近コンテナベースの多いよね  
* こういうセキュリティパッチの対応とか、保守大変。  
* AIでDrupalのアップグレード（コード改修）自体は超短縮されたけど、確認は人がやるのと、何を持ってOKとするのか？  
* エストニアの状況  
  * 新人教育と同じようにAIの教育をして、人を切っているが、優秀な人は給料が上がっているので格差が広がっている。  
  * テクノロジーを駆使している会社とそうでない会社で、入札価格に幅が出てきている。  
* AIどう使ってる？  
  * 複数AI使って、お互いにコードレビューさせてる。別のAIでバグ指摘があったりするので有効。  
  * 司令塔エージェント：高LLM、コード書くエージェント：中LLM、調べるエージェント：低LLM　で構成すると、トークン消費量を抑えられる。  
  * herdr：[「Herdr」を使い始めたら、もう他のターミナルには戻れなくなった](https://zenn.dev/dragon1208/articles/45708cc45a7a7c)  
  * hunk コードレビュー：[AI⇔人間 がdiff上にコメントを書き合える「hunk」がすごい](https://qiita.com/kuma_3838/items/14df505c7023f665c585)  
  * TUI：テキストユーザーインターフェース（Text User Interface）で自分用の業務アプリを作ると捗る  
  * Drupal Commerceを使った実装も爆速でできる  
  * ドイツでは、Drupalコアの翻訳をAI使って、200円で全部できた  
    * 日本で同じようにやるには？それを判断する人が必要→ヨーロッパではコミュニティが育っているので、議論と判断の場が存在する  
* Drupalアドベントカレンダー  
  * [https\://qiita.com/advent-calendar/2026/drupal](https://qiita.com/advent-calendar/2026/drupal)  
* 1月に[DrupalAsia Connect India 2027](https://drupalasia.org/)が開催

## テーマ

* Drupal 12 で変わるもの  
  * 来週リリース予定！（12/7）  
  * Drupal 12（Core）はコンテンツタイプなし。空っぽ  
  * ESLintが8ではなくなる  
  * CI/CD早く回したいからRust製のツール使いたい  
  * 今日現在、rc1がでてる  
  * バージョンアップのライフサイクルが短くなっている。8ヶ月でサポートが切れる  
    * [https\://symfony.com/releases](https://symfony.com/releases)  
    * [https\://www\.drupal.org/psa-2026-11-02](https://www.drupal.org/psa-2026-11-02)

## 次回

* 2027/02/04 (木) 19:30 〜 21:00  

