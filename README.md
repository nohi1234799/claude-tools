# claude-tools

このリポジトリには、ブラウザで動作するシンプルなツール群が含まれています。

## ツール一覧

### ポモドーロ + BGM (`pomodoro-bgm/index.html`)
ポモドーロタイマーとアンビエントBGMを組み合わせたツールです。

- 作業25分 / 短休憩5分 / 長休憩15分のモード切替
- 雨音・カフェ・ホワイトノイズのBGMをWeb Audio APIで生成
- セッション進捗ドット表示

### X ユーザー監視 (`x_user_monitor.html`)
指定したXユーザーの新規ツイートを定期チェックするウィジェットです。

- 監視ユーザーをlocalStorageに自動保存
- チェック間隔を1/2/5/10分から選択
- アラート時に音声通知

### FinancialJuice キーワード監視 (`financialjuice_keyword_monitor.html`)
FinancialJuiceページに指定キーワードが出現したら即座にアラートを鳴らすウィジェットです。

## 使い方

各 `.html` ファイルをブラウザで直接開くか、Claude Code の Preview 機能で表示できます。
