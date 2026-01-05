# Soft Task

Soft Task は、ニューモーフィズム（Neumorphism）デザインを採用した、洗練された UI と高い操作性を備えた PWA 対応のタスク管理アプリケーションです。

## 🚀 主な機能

-   **洗練された UI/UX**: 最新のニューモーフィズムデザインを採用し、直感的で心地よい操作感を提供します。
-   **PWA (Progressive Web App) 対応**: スマートフォンや PC にインストールして、アプリ感覚で使用できます。オフライン環境でも動作可能です。
-   **ダークモード**: 環境や好みに合わせて、ライトモードとダークモードを切り替えられます。
-   **ダッシュボード統計**: 「完了」「期限切れ」「アクティブ」なタスクの状況を一目で把握できます。
-   **テンプレート機能**: 繰り返し発生するルーチン作業をテンプレートとして登録し、一括でタスクを生成できます。
-   **カレンダー連携**: 直感的なカレンダーインターフェースからタスクの期限を設定できます。
-   **カテゴリフィルタリング**: 「Work」「Personal」などのカテゴリでタスクをフィルタリングし、優先順位を整理できます。
-   **Supabase によるクラウド同期**: リアルタイムでデータベースと同期され、複数のデバイスから同じタスクにアクセス可能です。

## 🛠 技術スタック

-   **Frontend**: Vanilla HTML5, CSS3 (Custom Properties), JavaScript (ES6+)
-   **Database/Auth**: [Supabase](https://supabase.com/)
-   **PWA**: Service Workers, Web App Manifest
-   **Icons**: [Font Awesome 6](https://fontawesome.com/)

## 📝 セットアップ

このプロジェクトを自身の環境で動かすには、Supabase のプロジェクトが必要です。

### 1. Supabase の設定

Supabase コンソールで新しいプロジェクトを作成し、以下のテーブルを作成します：

#### `tasks` テーブル
- `id`: int8 (Primary Key)
- `task_title`: text
- `is_completed`: int2 (0 or 1)
- `priority`: text (high, medium, low)
- `category`: text (none, work, personal)
- `limit_date`: date
- `creator_id`: int8 (References `users.id` 等)

#### `task_templates` テーブル
- `id`: int8 (Primary Key)
- `template_name`: text
- `creator_id`: int8

#### `template_items` テーブル
- `id`: int8 (Primary Key)
- `template_id`: int8 (Foreign Key to `task_templates.id`)
- `title`: text
- `priority`: text
- `category`: text
