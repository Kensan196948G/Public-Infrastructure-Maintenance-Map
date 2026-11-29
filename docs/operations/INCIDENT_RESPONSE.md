# 🚨 インシデント対応 Runbook

> 📌 対象: 本番の可用性・データ・セキュリティに影響する事象

## 🔢 重大度分類

| 重大度 | 定義 | 例 | 目標初動 |
| --- | --- | --- | --- |
| P1 Critical | サービス全面停止・データ喪失・秘密漏えい | API 全 5xx、DB 障害、トークン漏えい | 10 分以内 |
| P2 High | 主要機能の一部停止・広範囲エラー | geocode 502、取込連続失敗 | 30 分以内 |
| P3 Medium | 機能低下・UX 劣化 | 検索遅延、表示崩れ | 24 時間以内 |
| P4 Low | 軽微・運用上の気付き | ログ不足、ドキュメント誤り | 次回リリース |

## 🧭 本番の実体トポロジ（2026-11-29 更新）

```
API クライアント → Cloudflare (pimm-api.mirai-dx-platform.com)
                     └─ cloudflared トンネル (pimm-api-cloudflared.service)
                          └─ ローカル Node API (pimm-api.service :18802)
                               └─ ローカル Postgres (pimm)

ブラウザ → Cloudflare (pimm.mirai-dx-platform.com) → Cloudflare Pages (Web 静的)
```

- **HTTP 530 は cloudflared トンネルの停止**（Cloudflare がオリジンへ到達できない）を意味する。旧 Workers ホスト `api.pimm.mirai-dx-platform.com` は DNS に存在しないため使わない。
- Web が PASS で API だけ 530 のときは、Pages ではなく **API トンネルだけ**が落ちている。
- 復旧はオリジン側ホストで `systemctl status pimm-api-cloudflared` を確認し、停止していれば起動する。`systemctl is-enabled` が `disabled` だと再起動後に復帰しないため、`enable` まで確認する（DL-034）。

## 🧭 切り分けフロー

```mermaid
flowchart TD
  A["🚨 異常検知"] --> B{"Web は応答?"}
  B -->|No| C["📡 DNS/Pages 確認"]
  B -->|Yes| D{"API /health は 200?"}
  D -->|No| E["⚙️ HTTP 530 なら cloudflared トンネル確認（その他は API ログ）"]
  D -->|Yes| F{"DB 件数・鮮度は正常?"}
  F -->|No| G["🗄️ ローカル Postgres 確認・PITR 検討"]
  F -->|Yes| H["🔍 機能別切り分け（geocode/export/管理API）"]
  C --> I["📋 原因特定・対応"]
  E --> I
  G --> I
  H --> I
  I --> J["✅ 復旧確認・証跡記録"]
```

## ⚡ 初動チェックリスト

1. **影響範囲の特定**: `/api/v1/health`、`/api/v1/assets/summary`、`/sources` を curl で確認
2. **切り分け**: 公開 API が HTTP 530 → `systemctl status pimm-api-cloudflared`（トンネル）／ それ以外 → `journalctl -u pimm-api`（API）と Postgres の状態
3. **直近変更の確認**: 最新のデプロイ・PR・Cron 実行時刻
4. **判断**: トンネル／API の再起動で戻るか、`git revert` + 再起動が必要か
5. **連絡**: 影響がある場合はプロジェクト管理者へ GitHub Issue／メールで報告
6. **復旧確認**: スモーク（`pnpm smoke:cloudflare`）＋利用者向け URL の確認
7. **記録**: `docs/DECISION_LOG.md` と GitHub Issue に経緯・原因・再発防止を記録

## 🔐 セキュリティインシデント

- 秘密（API トークン・接続文字列）の漏えい疑い → **直ちにローテーション**（各ダッシュボードで再発行）
- 影響範囲の調査（アクセスログ・デプロイ履歴）→ 報告 → 再発防止
- 詳細は [MAINTENANCE.md](./MAINTENANCE.md) のローテーション手順を参照

## 📞 連絡先（2026-08-05 時点）

| 対象 | 連絡先 | 備考 |
| --- | --- | --- |
| プロジェクト管理者 | GitHub `Kensan196948G` | 一次対応・最終判断 |
| Cloudflare | ダッシュボードのサポート窓口 | アカウント所有者: kensan1969@gmail.com |
| Neon | ダッシュボードのサポート窓口 | プロジェクト: `pimm-production` |

## 📝 データ訂正

- 誤データの訂正は **理由・影響範囲・検証方法を Issue 化**し、承認後に実施
- 公開済みデータの大量訂正は PITR 復元または再取込（`pnpm ingest --source <slug> --publish`）で実施
