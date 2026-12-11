[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# NextIoT

**状況：計画とリポジトリのひな型のみ。実装、デプロイ、研究成果、調達の実績を示すものではありません。初回パイロットは機関と倫理の承認を前提にハラン大学を予定し、まず合成データを用い、その後農業者に任意参加を呼びかけます。**

## 目的
大学、農場、将来のスマート環境で再利用できるデバイス、ゲートウェイ、センサー基盤。

## 構成と対象範囲
機器台帳、ゲートウェイ登録、時系列観測、接続と稼働状態、校正・品質・単位、カメラのメタデータ、承認済みの規則と安全なアクチュエーター指令。

## 議論・研究上の問い
- どのオープンプロトコルとゲートウェイ設計で、ベンダーロックインを減らし、農村の不安定な接続に対応できるか。
- 実際の変化をドリフト、センサー故障、欠測、重複・遅延メッセージからどう区別するか。
- ローカルの安全インターロック、人による承認、監査、オフライン時の代替手段を自動化とどう両立するか。

## 境界と責任
機器の識別と生テレメトリを担当。NextIntegration は外部システムとのアダプター、NextMonitor は物理観測でなくサービスの稼働状態、NextData は許可されたデータストリームの目録、各領域のモジュールは測定値の解釈を担当する。NextVision は画像推論を担当する。AI が無制限にアクチュエーターを操作できる経路は設けない。

## 最初のマイルストーン案
隔離されたキャンパスと農場のテナントに合成機器を2台登録する。気温、土壌水分、インバーターの測定値、通信断をシミュレートし、単位と品質状態付きで表示し、NextNotify を通じて模擬アラートを1回送る。最初のリリースでは物理機器に指令を出さない。

## 評価と受け入れ基準の案
テナント間アクセスと無効な単位をすべて拒否し、注入したオフラインイベントを100%検知する。30分間の通信断を再生しても永続化するイベント ID は重複させない。p50/p95 遅延、データ完全性、保守負担を記録し、農業者または運用担当者の作業時間を手書き記録との比較で測る。

## 設計上の依存先（実行時の連携ではない）
[NextIntegration](https://github.com/human-centered-computing/nextintegration) · [NextData](https://github.com/human-centered-computing/nextdata) · [NextRole](https://github.com/human-centered-computing/nextrole) · [NextConfig](https://github.com/human-centered-computing/nextconfig) · [NextFlow](https://github.com/human-centered-computing/nextflow) · [NextNotify](https://github.com/human-centered-computing/nextnotify) · [NextMonitor](https://github.com/human-centered-computing/nextmonitor) · [NextLog](https://github.com/human-centered-computing/nextlog)

**想定利用先:** [NextEnergy](https://github.com/human-centered-computing/nextenergy) · [NextVision](https://github.com/human-centered-computing/nextvision) · [NextWater](https://github.com/human-centered-computing/nextwater) · [NextAgro](https://github.com/human-centered-computing/nextagro) · [NextGeo](https://github.com/human-centered-computing/nextgeo)

## 関連する取り組みと参考資料
- 独立した製品リポジトリ: [NextIoT](https://github.com/human-centered-computing/nextiot)
- 正本となる分析: [NIOT-A01](https://github.com/human-centered-computing/nextroadmap/blob/main/NextIoT/ANALYSIS.md)
- 研究の議論: [NextAgora / NextIoT](https://github.com/human-centered-computing/nextagora/tree/main/discussions/next-iot)
- フレームワーク仕様: [NextIoT](https://github.com/human-centered-computing/nextlife-framework/tree/main/NextIoT)

関連する文書のプルリクエストが一通りレビュー・マージされた後、main の正本へのリンクが利用可能になります。

**参考資料（2026-12-06に確認。候補であり承認済みの版ではない）:**
- [OASIS MQTT 5.0](https://www.oasis-open.org/standard/mqtt-v5-0-os/)
- [Eclipse Mosquitto](https://mosquitto.org/)
- [OGC SensorThings API](https://www.ogc.org/standards/sensorthings/)

実装前に、責任を負うメンテナーと独立したレビュアーを記録します。AI の支援を利用して作成しました。研究上の問いと受け入れ目標は提案であり、研究結果ではありません。

HCC のソフトウェアの既定ライセンスは AGPL-3.0 です。モデル、データセット、取り込む素材には別のライセンスや許可が適用される場合があります。第三者のコードやデータは複製していません。
