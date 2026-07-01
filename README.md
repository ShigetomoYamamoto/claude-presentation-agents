# claude-presentation-agents

発表資料（スライド＋原稿）を、役割分担した5つの Claude Code サブエージェントで作るためのエージェント定義集です。

## エージェントとパイプライン

presentation-planner → slide-designer → script-writer → presentation-reviewer → presentation-refiner

| 順 | エージェント | 役割 | 主な出力 |
|----|------------|------|---------|
| 1 | presentation-planner | 目的／聴衆／中心メッセージ／構成を設計 | presentation_outline.md |
| 2 | slide-designer | 各スライドの中身・図・デモ案を作る | slides.md |
| 3 | script-writer | 発表原稿・想定時間・注意点を書く | script.md |
| 4 | presentation-reviewer | 聞き手目線でレビュー（直さない） | review.md |
| 5 | presentation-refiner | 指摘を反映して修正 | refined_slides.md / refined_script.md |

## 導入

`.claude/agents/*.md` を、使いたいプロジェクトの `.claude/agents/`（またはグローバルの `~/.claude/agents/`）に置くだけです。

## 使い方

事例情報（やったこと・Before/After・数値・見せられる画面）を用意し、planner → designer → writer → reviewer → refiner の順に起動します。reviewer→refiner は指摘が無くなるまで数周回すと品質が上がります。

## ライセンス

MIT
