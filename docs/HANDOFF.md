# 引き継ぎ（odai_legal）

次のセッション（別の機械・別の AI も）が、ここだけ読めば続けられるように書く。作業の区切りごとに書き直し、古い記述は消す（履歴は git にある）。

## 今の様子

<!-- 業務ボタンのホームがこの 5 行を読む。形を変えない。段階は 企画・開発中・テスト・審査中・公開中・止めている のどれか。誰待ちは T・AI・なし のどれか -->
- 段階: 公開中
- 誰待ち: なし
- 今: お題ソリティアのサポート・プライバシーポリシー・app-ads.txt を odai.ailattice.jp で公開
- 次: なし（アプリで集める物や売る物が変わったら privacy.html を直す）
- 更新: 2026-12-05

## 今どこか

- 2026-12-05 に作った（T「同じ形で作って公開」）。形は `hodoki_legal`（いとパズル）と同じ: 公開リポジトリ `ailattice/odai_legal` を GitHub Pages で出し、Cloudflare の ailattice.jp に CNAME `odai` → `ailattice.github.io`（DNS のみ）を 1 行置く
- 中身の元は、ゲームのリポジトリ `odai_solitaire` の `docs/store/privacy.md`（下書き）と `docs/store/forms.md`。アプリが集める物（AdMob と Unity In-App Purchasing）が変わったら、両方を直す
- アプリの中の URL は `odai_solitaire` の `BuildConfig.PrivacyPolicyUrl`・`SupportUrl`
