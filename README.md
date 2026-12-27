# Auto-Pilot Design Documents

業務自動化・グルーコード統治基盤 **Auto-Pilot** の設計思想、全体構造、および構想・分析資料をまとめた公開ドキュメントリポジトリです。

* **初版公開日**：2026年12月27日
* **本体リポジトリ・ライセンス**：[maosa-gontin/auto-pilot-rpa](https://github.com/maosa-gontin/auto-pilot-rpa)（AGPL）

## 収録資料（PDF）

* [Auto-Pilotの設計思想と全体構造 — 何を目指し、なぜこの形なのか](https://github.com/maosa-gontin/auto-pilot-doc/blob/main/Auto-Pilot%E3%81%AE%E8%A8%AD%E8%A8%88%E6%80%9D%E6%83%B3%E3%81%A8%E5%85%A8%E4%BD%93%E6%A7%8B%E9%80%A0%20%E2%80%94%20%E4%BD%95%E3%82%92%E7%9B%AE%E6%8C%87%E3%81%97%E3%80%81%E3%81%AA%E3%81%9B%E3%82%99%E3%81%93%E3%81%AE%E5%BD%A2%E3%81%AA%E3%81%AE%E3%81%8B.pdf)
  * 原理原則（低エントロピー設計）、人間とAIの協働モデル（AICP）、責務分離（L5〜L1）、保守・構造化ログの実例、用語集
* [Auto-Pilot 構想・分析資料](https://github.com/maosa-gontin/auto-pilot-doc/blob/main/Auto-Pilot%20%E6%A7%8B%E6%83%B3%E3%83%BB%E5%88%86%E6%9E%90%E8%B3%87%E6%96%99.pdf)
  * グルーコードの定義と課題、仮想OS内蔵ミドルウェアの2層構造、DryRunガード（業務ツイン）、運用価値と適用スコープ

## 主要な構成要件（キーワード）

* 低エントロピー設計 / LEA / LEBC（5工程）
* AICP（AI Collaboration Protocol）/ EDDP（Excel-Driven Dispatcher Pattern）/ PEDD（ローカル完結原則）
* 仮想OS内蔵ミドルウェア（外向き境界層・エアロック / 内向きRuntime & DSE）
* AIの知性と進行・実行・承認権限の分離（DSE多段コンパイラ・決定論的検証 / HSE承認ゲート）
* 状態分離（「完了」「失敗」「結果不明」の区別）とDryRunガード（業務ツイン）
* 構造化ログ・診断スナップショット（三重サニタイズ・Gate 1・データ契約による差分修復）

## プロジェクト構成・関連リンク

本プロジェクトは、実行環境（Runtime）とエンジニアリング基盤（DSE）のペアで構成されています。すべての公開リポジトリ・設計資料・解説記事の一覧は以下のとおりです。

| 区分 | リポジトリ / 記事 | 内容 |
| :--- | :--- | :--- |
| **ランタイム本体（AGPL）** | [auto-pilot-rpa](https://github.com/maosa-gontin/auto-pilot-rpa) | Auto-Pilot 実行環境ソースコード |
| **全体・ランタイム設計資料** | [auto-pilot-doc](https://github.com/maosa-gontin/auto-pilot-doc) | 設計思想・全体構造PDF、構想・分析資料PDF |
| **DSE 設計・運用資料** | [auto-pilot-dse-doc](https://github.com/maosa-gontin/auto-pilot-dse-doc) | DSE v4.0（Digital Systems Engineer / AI副官）設計・運用概要PDF |
| **解説記事（全体像編）** | [組織にはびこる「効率化」という名の呪いを解くために（Qiita）](https://qiita.com/maosagontin/items/4f19442c8f79a0b388a1) | 現場の課題から俯瞰する Runtime と DSE の繋がり |
| **解説記事（ランタイム編）** | [グルーコード統治と低エントロピー設計（Qiita）](https://qiita.com/maosagontin/items/52c5b9dfa5142037cd3d) | グルーコード統治と低エントロピー設計の解説 |
| **解説記事（DSE編）** | [Auto-Pilot DSE v4.0 の設計記録（Qiita）](https://qiita.com/maosagontin/private/fc41e8987fcb8a11f504) | LLMを安全に保守へ使うためのハーネス設計の解説 |

## 公開の目的

本リポジトリは、Auto-Pilot DSE の設計思想・構成要件・運用標準の先行記録（防衛公開）および設計共有を目的として公開しています。
