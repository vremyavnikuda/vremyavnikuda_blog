---
title: "This Week in Rust 679"
description: "今週のクレートは i_overlay です。多角形や折れ線に対する幾何演算を、すべて整数演算で実行できます。"
pubDate: 2026-11-25
updatedDate: 2026-11-25
draft: false
lang: ja
source: twir
sourceUrl: "https://this-week-in-rust.org/blog/2026/11/25/this-week-in-rust-679/"
externalId: "tag:this-week-in-rust.org,2026-11-25:/blog/2026/11/25/this-week-in-rust-679/"
issueNumber: 679
license: "CC BY-SA 4.0"
importMode: mirror
---

<p>こんにちは、<em>This Week in Rust</em> の新しい号へようこそ！
<a href="https://www.rust-lang.org/">Rust</a> は、誰もが信頼性が高く効率的なソフトウェアを構築できるようにするプログラミング言語です。
これは、その進捗とコミュニティの週刊サマリーです。
取り上げてほしいトピックがありますか？Bluesky の
<a href="https://bsky.app/profile/thisweekinrust.bsky.social">@thisweekinrust.bsky.social</a>、または
mastodon.social の <a href="https://mastodon.social/@thisweekinrust">@ThisWeekinRust</a> をタグ付けするか、
<a href="https://github.com/rust-lang/this-week-in-rust">プルリクエストをお送りください</a>。
参加してみませんか？<a href="https://github.com/rust-lang/rust/blob/main/CONTRIBUTING.md">貢献を大歓迎しています</a>。</p>
<p><em>This Week in Rust</em> は <a href="https://github.com/rust-lang/this-week-in-rust">GitHub</a> でオープンに開発されており、アーカイブは <a href="https://this-week-in-rust.org/">this-week-in-rust.org</a> で閲覧できます。
今週の号に誤りを見つけた場合は、<a href="https://github.com/rust-lang/this-week-in-rust/pulls">PR を提出してください</a>。</p>
<p>TWIR をメールで受け取りたいですか？<a href="https://this-week-in-rust.us11.list-manage.com/subscribe?u=fd84c1c757e02889a9b08d289&id=0ed8b72485">こちらから購読できます</a>。</p>
<h2 id="updates-from-rust-community"><a class="toclink" href="#updates-from-rust-community">Rustコミュニティからの最新情報</a></h2>

<h3 id="official"><a class="toclink" href="#official">公式</a></h3>
<ul>
<li><a href="https://blog.rust-lang.org/2026/11/12/Rust-1.100.0/">Rust 1.100.0 リリースのお知らせ</a></li>
<li><a href="https://blog.rust-lang.org/inside-rust/2026/11/23/all-hands-2027/">Rust All Hands 2027</a></li>
</ul>
<h3 id="foundation"><a class="toclink" href="#foundation">Foundation</a></h3>
<ul>
<li><a href="https://rustfoundation.org/media/needles-haystacks-and-numbers-between-0-and-1/">干し草の山と針、そして 0 と 1 の間の数</a></li>
</ul>
<h3 id="newsletters"><a class="toclink" href="#newsletters">ニュースレター</a></h3>
<ul>
<li><a href="https://scientificcomputing.rs/monthly/2026-11">Scientific Computing in Rust 第24号（2026年11月）</a></li>
<li><a href="https://www.theembeddedrustacean.com/p/the-embedded-rustacean-issue-85">The Embedded Rustacean 第85号</a></li>
</ul>
<h3 id="projecttooling-updates"><a class="toclink" href="#projecttooling-updates">プロジェクト／ツールの最新情報</a></h3>

<ul>
<li><a href="https://community.nlnetlabs.nl/t/release-roto-v0-14-0/3511">Roto v0.14.0 リリース！</a></li>
<li><a href="https://servo.org/blog/2026/11/25/october-in-servo/">Servo の10月：動画の字幕と inert なコンテンツ</a></li>
<li><a href="https://trifectatech.org/blog/new-name-for-ntpd-rs-statime/">ntpd-rs の新しい名前は Statime</a></li>
</ul>
<h3 id="observationsthoughts"><a class="toclink" href="#observationsthoughts">考察／意見</a></h3>
<ul>
<li><a href="https://donsz.nl/blog/optimizing-rustcs-next-trait-solver">rustc の次世代トレイトソルバーを最適化する</a></li>
<li><a href="https://linebender.org/blog/next-100-guis/">これから Rust で作る100の GUI に向けたアドバイス</a></li>
<li><a href="https://lucumr.pocoo.org/2026/11/25/poisoning/">ロックのポイズニングを廃止しよう</a></li>
<li><a href="https://yoyo-code.com/derive-debug-compile-time-improvements/">derive(Debug) のコンパイル時間を短縮する</a></li>
<li><a href="https://sgued.fr/blog/semver-trick-wait/">semver トリックは適用が遅れると後方互換性を保てない</a></li>
<li><a href="https://edvong.com/stop-generic-type-explosion/">Rust でジェネリック型の組み合わせの爆発を防ぐ方法</a></li>
<li><a href="https://kerkour.com/rust-at-proton">Proton（Mail、VPN など）はどのようにクロスプラットフォームアプリを Rust で書き直し、コストを削減しながら数百万人の利用者のセキュリティを高めているのか</a></li>
<li>[動画] <a href="https://www.youtube.com/watch?v=fP2FiYfyzlk">Rust 1.100 の変更点</a></li>
<li>[動画] <a href="https://www.youtube.com/watch?v=Hhtdf0bQBks">ハードウェアからヒューマンインターフェースまで：Rust で HID デバイスを作る ― Frank Lyaruu</a></li>
<li>[動画] <a href="https://www.youtube.com/watch?v=0M72XNQzkRU">組み込み Rust の最前線から ― Jonathan Pallant</a></li>
<li>[音声] <a href="https://netstack.fm/episodes/axum-with-david-pedersen">David Pedersen と語る Axum</a></li>
<li>[音声] <a href="https://rustacean-station.org/episode/david-cabanis/">David Cabanis と語る Rust による組み込みソフトウェア開発</a></li>
</ul>
<h3 id="rust-walkthroughs"><a class="toclink" href="#rust-walkthroughs">Rust ウォークスルー</a></h3>
<ul>
<li><a href="https://cetra3.github.io/blog/state-of-allocators-2026-finally-stabilised/">2026年のアロケータ事情：ついに安定化！</a></li>
<li><a href="https://rust-projects-write-an-interpreter.github.io/">Rust Projects：インタプリタを書こう（バージョン 1.0.1）</a></li>
<li><a href="https://scherzer.dev/Blog/20261120-rsphp-build-tools">RSPHP パート2：ビルドツール</a></li>
<li><a href="https://heikoseeberger.de/2026-11-24-rolling-upgrades/">tellus のローリングアップグレード：古いコードは新しいデータの形を理解できない</a></li>
<li><a href="https://www.buildyourownpaint.com/en">自分だけのペイントソフトを作ろう</a></li>
<li>[動画] <a href="https://www.youtube.com/watch?v=KznFsjlPCbo">const fn でコンパイル時に処理するための9つのルール ― Carl Kadie</a></li>
<li>[動画] [シリーズ] <a href="https://www.youtube.com/watch?v=zbglU7Ppv10">Rust のリポジトリパターン：トレイト内の async fn、dyn とジェネリクスの比較、Send の問題（Axum + SQLx）</a></li>
<li>[動画] <a href="https://www.youtube.com/watch?v=Yn4i4tRhOdU">コード探訪：uutils の cp</a></li>
</ul>
<h2 id="crate-of-the-week"><a class="toclink" href="#crate-of-the-week">今週のクレート</a></h2>
<p>今週のクレートは <a href="https://crates.io/crates/i_overlay">i_overlay</a> です。多角形や折れ線に対する幾何演算を、すべて整数演算で実行できます。</p>
<p>推薦してくれた <a href="https://users.rust-lang.org/t/crate-of-the-week/2704/1725">Mikolaj Wielgus</a> に感謝します！</p>
<p><a href="https://users.rust-lang.org/t/crate-of-the-week/2704">来週の提案や投票をお願いします</a>！</p>
<h2 id="calls-for-testing"><a class="toclink" href="#calls-for-testing">テストの募集</a></h2>
<p>RFC の実装において重要なステップは、特に安定化の前に、人々が実装を試してフィードバックを提供することです。</p>
<p>機能の実装者で、自分の RFC をこのリストに掲載したい場合は、RFC に <code>call-for-testing</code> ラベルを追加し、テスト手順やテストが必要な機能の側面に関するガイダンスを提供するコメントを添えてください。</p>
<p><em>今週は、<a href="https://github.com/rust-lang/rust/issues?q=state%3Aopen%20label%3Acall-for-testing%20state%3Aopen">Rust</a>、
<a href="https://github.com/rust-lang/cargo/issues?q=state%3Aopen%20label%3Acall-for-testing%20state%3Aopen">Cargo</a>、
<a href="https://github.com/rust-lang/rustup/issues?q=state%3Aopen%20label%3Acall-for-testing%20state%3Aopen">Rustup</a>、または
<a href="https://github.com/rust-lang/rfcs/issues?q=label%3Acall-for-testing%20state%3Aopen">Rust 言語 RFC</a> からのテスト募集はありませんでした。</em></p>
<p>あなたの機能をこのリストの一部として追跡してほしい場合は、<a href="https://github.com/rust-lang/this-week-in-rust/issues">私たちにお知らせください</a>。</p>
<h3 id="rfcs"><a class="toclink" href="#rfcs"><a href="https://github.com/rust-lang/rfcs/issues?q=label%3Acall-for-testing">RFC</a></a></h3>
<h3 id="rust"><a class="toclink" href="#rust"><a href="https://github.com/rust-lang/rust/labels/call-for-testing">Rust</a></a></h3>
<h3 id="rustup"><a class="toclink" href="#rustup"><a href="https://github.com/rust-lang/rustup/labels/call-for-testing">Rustup</a></a></h3>
<p>機能の実装者で、自分の RFC を上記のリストに掲載したい場合は、RFC に新しい <code>call-for-testing</code> ラベルを追加し、テスト手順やテストが必要な機能の側面に関するガイダンスを提供するコメントを添えてください。</p>
<h2 id="call-for-participation-projects-and-speakers"><a class="toclink" href="#call-for-participation-projects-and-speakers">参加の呼びかけ：プロジェクトと講演者</a></h2>
<h3 id="cfp-projects"><a class="toclink" href="#cfp-projects">CFP - プロジェクト</a></h3>
<p>オープンソースプロジェクトに貢献したいとずっと思っていたけれど、どこから始めればよいかわかりませんでしたか？
毎週、Rust コミュニティからあなたが選んで始められるタスクをいくつか紹介しています！</p>
<p>これらのタスクの中にはメンターが利用できるものもあります。詳細についてはタスクページをご覧ください。</p>

<ul>
<li><em>今週は参加の呼びかけの投稿はありませんでした。</em></li>
</ul>
<p>Rust プロジェクトのオーナーで貢献者をお探しの場合は、<a href="https://github.com/rust-lang/this-week-in-rust?tab=readme-ov-file#call-for-participation-guidelines">こちら</a>からタスクを提出するか、<a href="https://github.com/rust-lang/this-week-in-rust">TWiR への PR</a>、または <a href="https://bsky.app/profile/thisweekinrust.bsky.social">Bluesky</a> や <a href="https://mastodon.social/@thisweekinrust">Mastodon</a> からご連絡ください！</p>
<h3 id="cfp-events"><a class="toclink" href="#cfp-events">CFP - イベント</a></h3>
<p>新進気鋭の、あるいは経験豊富なスピーカーで、何かクールなことを共有する場をお探しですか？このセクションでは、企画進行中でスピーカーとしての参加応募を受け付けているイベントを紹介します。</p>

<ul>
<li><em>今週は論文や発表の募集に関する投稿はありませんでした。</em></li>
</ul>
<p>イベントの認知度を高めたいとお考えのイベント主催者の方は、<a href="https://github.com/rust-lang/this-week-in-rust">TWiR への PR</a> または <a href="https://bsky.app/profile/thisweekinrust.bsky.social">Bluesky</a> や <a href="https://mastodon.social/@thisweekinrust">Mastodon</a> を通じてウェブサイトへのリンクをお寄せください！</p>
<h2 id="updates-from-the-rust-project"><a class="toclink" href="#updates-from-the-rust-project">Rustプロジェクトからの最新情報</a></h2>
<p>先週は724件のプルリクエストが<a href="https://github.com/search?q=is%3Apr+org%3Arust-lang+is%3Amerged+merged%3A2026-11-17..2026-11-24">マージされました</a>。</p>
<h4 id="compiler"><a class="toclink" href="#compiler">コンパイラ</a></h4>
<ul>
<li><a href="https://github.com/rust-lang/rust/pull/165366">本体のない関数で引数名の重複を検出する lint を追加</a></li>
<li><a href="https://github.com/rust-lang/rust/pull/164975">LLDB にワイドポインタのビジュアライザを追加</a></li>
<li><a href="https://github.com/rust-lang/rust/pull/165863">不要な場合は <code>FnSig</code> のインスタンス化を省略</a></li>
<li><a href="https://github.com/rust-lang/rust/pull/166084">ThinLTO のバッファが null の場合に不要な LLVM パスを省略</a></li>
<li><a href="https://github.com/rust-lang/rust/pull/165460">よく使われるマーカートレイトの <code>ParamEnv</code> を圧縮</a></li>
<li><a href="https://github.com/rust-lang/rust/pull/161708"><code>hir_typeck</code>：非同期クロージャの戻り値の型を本体に伝播</a></li>
<li><a href="https://github.com/rust-lang/rust/pull/166385">属性の解析処理の一部をインライン化</a></li>
<li><a href="https://github.com/rust-lang/rust/pull/166384">パフォーマンス：<code>DeepResolverIgnoringRegions</code> のキャッシュを削除</a></li>
<li><a href="https://github.com/rust-lang/rust/pull/165396">パフォーマンス：<code>TyKind</code> ごとにフラグ計算とインターン処理の関数を分離</a></li>
<li><a href="https://github.com/rust-lang/rust/pull/166140">インライン化された関数間でより多くのデバッグ情報を共有</a></li>
</ul>
<h4 id="library"><a class="toclink" href="#library">ライブラリ</a></h4>
<ul>
<li><a href="https://github.com/rust-lang/rust/pull/166421">core：<code>float_bits_const</code> を安定化</a></li>
<li><a href="https://github.com/rust-lang/rust/pull/166259">fmt：<code>FormattingOptions</code> の <code>Debug</code> 実装を改善</a></li>
<li><a href="https://github.com/rust-lang/rust/pull/165618"><code>core::range</code> の各型に RangeIntersect を実装</a></li>
<li><a href="https://github.com/rust-lang/rust/pull/165434"><code>char::is_case_ignorable</code>、<code>char::is_cased</code>、および <code>titlecase</code> 機能を安定化</a></li>
<li><a href="https://github.com/rust-lang/rust/pull/164485">チェックなしの <code>nonzero_ops</code> を安定化</a></li>
<li><a href="https://github.com/rust-lang/rust/pull/166194">不安定機能として <code>std::process::abort</code> を const 化</a></li>
</ul>
<h4 id="cargo"><a class="toclink" href="#cargo">Cargo</a></h4>
<ul>
<li><a href="https://github.com/rust-lang/cargo/pull/17782">設定：IncludeConfig を追加</a></li>
<li><a href="https://github.com/rust-lang/cargo/pull/17780">設定：<code>--config</code> にも設定ファイルと同じレイヤーのマージ処理を使用</a></li>
<li><a href="https://github.com/rust-lang/cargo/pull/17770">設定：ドット区切りのキーを TOML のキーとして解析</a></li>
<li><a href="https://github.com/rust-lang/cargo/pull/17762">設定：Serialize を実装して設定スキーマを改善</a></li>
<li><a href="https://github.com/rust-lang/cargo/pull/17769">設定：マージエラーの冗長なコンテキストを削除</a></li>
<li><a href="https://github.com/rust-lang/cargo/pull/17766">設定：マージできないリストでは優先順位の高い定義を保持</a></li>
<li><a href="https://github.com/rust-lang/cargo/pull/17761">設定：レイヤー別に読み込む場合の動作を、マージして読み込む場合と統一</a></li>
<li><a href="https://github.com/rust-lang/cargo/pull/17773">設定：マージ前の設定を優先順位順に表示</a></li>
<li><a href="https://github.com/rust-lang/cargo/pull/17775">コンテキスト：ファイルと <code>--config</code> をレイヤーとしてマージ</a></li>
<li><a href="https://github.com/rust-lang/cargo/pull/17752">git checkout で長いパスを扱う際の不具合を修正</a></li>
<li><a href="https://github.com/rust-lang/cargo/pull/17774">設定：コメントが確実に残らないようにする</a></li>
<li><a href="https://github.com/rust-lang/cargo/pull/17620">wasm64-unknown-emscripten をサポート</a></li>
</ul>
<h4 id="rustdoc"><a class="toclink" href="#rustdoc">Rustdoc</a></h4>
<ul>
<li><a href="https://github.com/rust-lang/rust/pull/153746">検索結果で不安定な項目と非推奨の項目を示す絵文字アイコンを追加</a></li>
<li><a href="https://github.com/rust-lang/rust/pull/165699">インライン化した関連アイテムを、それぞれのパラメータ環境で処理するように修正</a></li>
<li><a href="https://github.com/rust-lang/rust/pull/166420">クレートの内容に変更がなければ同じ検索インデックスが生成されるように修正</a></li>
</ul>
<h4 id="rustfmt"><a class="toclink" href="#rustfmt">Rustfmt</a></h4>
<ul>
<li><a href="https://github.com/rust-lang/rustfmt/pull/6980">where 句の前にコメントがある場合に型境界が重複しないように修正</a></li>
<li><a href="https://github.com/rust-lang/rustfmt/pull/7213"><code>cfg_select!</code> の二重波括弧を使う簡潔な書式でも <code>match_block_trailing_comma</code> 設定を反映</a></li>
</ul>
<h4 id="clippy"><a class="toclink" href="#clippy">Clippy</a></h4>
<ul>
<li><a href="https://github.com/rust-lang/rust-clippy/pull/18086">再帰的な関連型で処理が停止するのを防ぐため、再帰の深さに上限を設定</a></li>
<li><a href="https://github.com/rust-lang/rust-clippy/pull/16880">bool 値の比較に対する <code>single_match</code> の誤った提案を修正</a></li>
<li><a href="https://github.com/rust-lang/rust-clippy/pull/18101">戻り値が暗黙のユニット型である場合の <code>unused_async_trait_impl</code> の提案を修正</a></li>
<li><a href="https://github.com/rust-lang/rust-clippy/pull/18104"><code>unusual_byte_groupings</code>：2進リテラルを lint の対象外に</a></li>
</ul>
<h4 id="rust-analyzer"><a class="toclink" href="#rust-analyzer">Rust-Analyzer</a></h4>
<ul>
<li><a href="https://github.com/rust-lang/rust-analyzer/pull/23681">Josh が push 用に作成する PR の末尾に <code>r? @ghost</code> を追加</a></li>
<li><a href="https://github.com/rust-lang/rust-analyzer/pull/23549">メソッドチェーンのインレイヒントにカスタムのイテレータアダプタを表示</a></li>
<li><a href="https://github.com/rust-lang/rust-analyzer/pull/22211">const の <code>_</code> プレースホルダーに対する <code>extract_type_alias</code> の動作を修正</a></li>
<li><a href="https://github.com/rust-lang/rust-analyzer/pull/23678">型推論の計算量が意図せず二次になる問題を修正</a></li>
<li><a href="https://github.com/rust-lang/rust-analyzer/pull/23685"><code>notable_trait</code> 属性に引数を指定できるように変更</a></li>
<li><a href="https://github.com/rust-lang/rust-analyzer/pull/23689">依存先の lang item を求める際に手続き型マクロのクレートを除外</a></li>
<li><a href="https://github.com/rust-lang/rust-analyzer/pull/23688">コピーしたロックファイルを書き込み可能に</a></li>
<li><a href="https://github.com/rust-lang/rust-analyzer/pull/23694">rust-project.json 内のすべてのクレートで <code>is_workspace_member</code> を反映</a></li>
<li><a href="https://github.com/rust-lang/rust-analyzer/pull/23691">core ライブラリの <code>PartialEq</code> の lang item 属性変更に対応する回避策を導入</a></li>
<li><a href="https://github.com/rust-lang/rust-analyzer/pull/23594">運用：<code>artipacked</code> と <code>template-injection</code> の指摘に対応</a></li>
<li><a href="https://github.com/rust-lang/rust-analyzer/pull/23709">パフォーマンス：宣言的マクロ（MBE）の展開時にマークをキャッシュ</a></li>
</ul>
<h3 id="rust-compiler-performance-triage"><a class="toclink" href="#rust-compiler-performance-triage">Rustコンパイラのパフォーマンストリアージ</a></h3>
<p>今週は型システム、コード生成、デバッグ情報、エンコーディングの各分野で多くの改善がありました。意外かもしれませんが、最も大きな改善をもたらしたのは Cargo サブモジュールの更新です。Cargo で最近、<code>dev</code> プロファイルのデフォルトのデバッグ情報レベルが <code>line-tables-only</code> に変更されたためです。</p>
<p>トリアージ担当は <strong>@panstromek</strong> です。対象リビジョン：<a href="https://perf.rust-lang.org/?start=6ca2b34602bf2f3591ffa7359c166b6409a44b0a&amp;end=5debe6a1244452beced762385f88a51857a915fc&amp;absolute=false&amp;stat=instructions%3Au">6ca2b346..5debe6a1</a></p>
<p><strong>サマリー</strong>:</p>
<table>
<thead>
<tr>
<th style="text-align: center;">(instructions:u)</th>
<th style="text-align: center;">平均</th>
<th style="text-align: center;">範囲</th>
<th style="text-align: center;">件数</th>
</tr>
</thead>
<tbody>
<tr>
<td style="text-align: center;">悪化 ❌ <br /> (プライマリ)</td>
<td style="text-align: center;">1.3%</td>
<td style="text-align: center;">[0.2%, 11.1%]</td>
<td style="text-align: center;">65</td>
</tr>
<tr>
<td style="text-align: center;">悪化 ❌ <br /> (セカンダリ)</td>
<td style="text-align: center;">4.1%</td>
<td style="text-align: center;">[0.2%, 12.1%]</td>
<td style="text-align: center;">79</td>
</tr>
<tr>
<td style="text-align: center;">改善 ✅ <br /> (プライマリ)</td>
<td style="text-align: center;">-5.2%</td>
<td style="text-align: center;">[-38.3%, -0.2%]</td>
<td style="text-align: center;">136</td>
</tr>
<tr>
<td style="text-align: center;">改善 ✅ <br /> (セカンダリ)</td>
<td style="text-align: center;">-3.4%</td>
<td style="text-align: center;">[-24.3%, -0.1%]</td>
<td style="text-align: center;">172</td>
</tr>
<tr>
<td style="text-align: center;">全体 ❌✅ (プライマリ)</td>
<td style="text-align: center;">-3.1%</td>
<td style="text-align: center;">[-38.3%, 11.1%]</td>
<td style="text-align: center;">201</td>
</tr>
</tbody>
</table>
<p>悪化が7件、改善が8件、改善と悪化の両方が見られたものが19件でした。このうち1件はロールアップに含まれています。ビルド成果物の比較は合計235件でした。</p>
<p><a href="https://github.com/panstromek/rustc-perf/blob/e92593db8a8ea7c091e1b6e673349297dd4d6f23/triage/2026/2026-11-23.md">詳細なレポートはこちら</a></p>
<h3 id="approved-rfcs"><a class="toclink" href="#approved-rfcs"><a href="https://github.com/rust-lang/rfcs/commits/main">承認された RFC</a></a></h3>
<p>Rust への変更は Rust <a href="https://github.com/rust-lang/rfcs#rust-rfcs">RFC (コメント募集) プロセス</a>に従います。今週実装が承認された RFC は以下のとおりです:</p>
<ul>
<li><em>今週承認された RFC はありませんでした。</em></li>
</ul>
<h3 id="final-comment-period"><a class="toclink" href="#final-comment-period">最終コメント期間</a></h3>
<p>毎週、<a href="https://www.rust-lang.org/team.html">チーム</a>は決定に近づいている RFC や主要な PR の「最終コメント期間」を発表します。今すぐあなたの意見を表明してください。</p>
<h4 id="tracking-issues-prs"><a class="toclink" href="#tracking-issues-prs">トラッキング Issue と PR</a></h4>
<h5 id="rust_1"><a class="toclink" href="#rust_1"><a href="https://github.com/rust-lang/rust/issues?q=is%3Aopen%20label%3Afinal-comment-period%20sort%3Aupdated-desc%20state%3Aopen">Rust</a></a></h5>
<ul>
<li><a href="https://github.com/rust-lang/rust/pull/161857">インデックスアクセスの境界チェックのたびに、その直後に擬似的な読み取りを生成</a></li>
<li><a href="https://github.com/rust-lang/rust/pull/164898">マクロ展開前に lint 属性を解析する際は診断を出力しないように変更</a></li>
<li><a href="https://github.com/rust-lang/rust/issues/162130">型チームの FCP v2：スーパートレイトのアイテムのシャドーイングを安定化</a></li>
<li><a href="https://github.com/rust-lang/rust/pull/164055">MIR の型検査で曖昧さを無視しないように変更</a></li>
<li><a href="https://github.com/rust-lang/rust/pull/163910">debugger: trim-paths の unremap ファイルロードを安定化する</a></li>
<li><a href="https://github.com/rust-lang/rust/pull/160227">#[rustc_edition_redirect] を追加</a></li>
<li><a href="https://github.com/rust-lang/rust/issues/117222">NEON の FCMA 組み込み関数のトラッキング Issue</a></li>
<li><a href="https://github.com/rust-lang/rust/pull/161531"><code>Arc::downcast</code> から <code>T: Send + Sync</code> の境界を削除</a></li>
<li><a href="https://github.com/rust-lang/rust/issues/163896"><code>rustc</code> における <code>documentation</code> スコープの安定化</a></li>
</ul>
<h5 id="rust-rfcs"><a class="toclink" href="#rust-rfcs"><a href="https://github.com/rust-lang/rfcs/issues?q=state%3Aopen%20label%3Afinal-comment-period%20state%3Aopen">Rust RFC</a></a></h5>
<ul>
<li><a href="https://github.com/rust-lang/rfcs/pull/4016">RFC：レジストリでクレートの配布を保留する仕組み</a></li>
</ul>
<h5 id="cargo_1"><a class="toclink" href="#cargo_1"><a href="https://github.com/rust-lang/cargo/issues?q=is%3Aopen%20label%3Afinal-comment-period%20sort%3Aupdated-desc%20state%3Aopen">Cargo</a></a></h5>
<ul>
<li><a href="https://github.com/rust-lang/cargo/pull/17715">破壊的変更を伴う修正：rlib を最終成果物として配置するのをやめる</a></li>
<li><a href="https://github.com/rust-lang/cargo/issues/17577"><code>-Zmem-stats</code> のトラッキング Issue</a></li>
</ul>
<h5 id="compiler-team-mcps-only"><a class="toclink" href="#compiler-team-mcps-only"><a href="https://github.com/rust-lang/compiler-team/issues?q=label%3Amajor-change%20label%3Afinal-comment-period%20state%3Aopen">Compiler Team</a> <a href="https://forge.rust-lang.org/compiler/mcp.html">(MCP のみ)</a></a></h5>
<ul>
<li><a href="https://github.com/rust-lang/compiler-team/issues/1050">C 互換の型をターゲット仕様に格納</a></li>
</ul>
<h5 id="leadership-council"><a class="toclink" href="#leadership-council"><a href="https://github.com/rust-lang/leadership-council/issues?q=state%3Aopen%20label%3Afinal-comment-period%20state%3Aopen">Leadership Council</a></a></h5>
<ul>
<li><a href="https://github.com/rust-lang/leadership-council/issues/343">必要な Zulip の機能を利用するための予算を割り当てる</a></li>
</ul>
<p><em>今週は、<a href="https://github.com/rust-lang/lang-team/issues?q=is%3Aopen%20label%3Afinal-comment-period%20sort%3Aupdated-desc%20state%3Aopen">Language Team</a>、<a href="https://github.com/rust-lang/reference/issues?q=is%3Aopen%20label%3Afinal-comment-period%20sort%3Aupdated-desc%20state%3Aopen">Language Reference</a>、<a href="https://github.com/rust-lang/unsafe-code-guidelines/issues?q=is%3Aopen%20label%3Afinal-comment-period%20sort%3Aupdated-desc%20state%3Aopen">Unsafe Code Guidelines</a> のいずれでも、最終コメント期間に入った項目はありませんでした。</em>このリストに掲載したい PR、トラッキング Issue、RFC があればお知らせください。</p>
<h3 id="new-and-updated-rfcs"><a class="toclink" href="#new-and-updated-rfcs"><a href="https://github.com/rust-lang/rfcs/pulls">新規および更新された RFC</a></a></h3>
<ul>
<li><a href="https://github.com/rust-lang/rfcs/pull/4032">セキュリティチームの憲章</a></li>
<li><a href="https://github.com/rust-lang/rfcs/pull/4031">CI：<code>zizmor@1.32.0</code> 時点での <code>zizmor</code> の指摘の大半に対応</a></li>
</ul>
<h2 id="upcoming-events"><a class="toclink" href="#upcoming-events">今後のイベント</a></h2>
<p>2026-11-25 〜 2026-12-23 の Rust イベント 🦀</p>
<h3 id="virtual"><a class="toclink" href="#virtual">オンライン</a></h3>
<ul>
<li>2026-11-26 | オンライン | <a href="https://rust.bettercode.eu/">betterCode() Rust</a><ul>
<li><a href="https://rust.bettercode.eu/"><strong>betterCode() Rust 2026</strong></a></li>
</ul>
</li>
<li>2026-11-28 | オンライン (シャーロッツビル, バージニア州, 米国) | <a href="https://www.meetup.com/charlottesville-rust-meetup">Charlottesville Rust Meetup</a><ul>
<li><a href="https://www.meetup.com/charlottesville-rust-meetup/events/317399210/"><strong>Getting Started with Game Development in Rust and Bevy</strong></a></li>
</ul>
</li>
<li>2026-12-01 | オンライン | <a href="https://luma.com/rust-maven">Rust 🦀 Maven</a><ul>
<li><a href="https://luma.com/omlooqv8"><strong>Cursed Rust</strong></a></li>
</ul>
</li>
<li>2026-12-01 | オンライン | <a href="https://www.eventbrite.es/o/erni-30130841744">ERNI</a><ul>
<li><a href="https://www.eventbrite.es/e/memory-safe-by-design-how-rust-strengthens-security-in-medtech-tickets-2003651953931"><strong>Memory-safe by design: How Rust strengthens security in medtech</strong></a></li>
</ul>
</li>
<li>2026-12-01 | オンライン (ロンドン, 英国) | <a href="https://www.meetup.com/women-in-rust">Women in Rust</a><ul>
<li><a href="https://www.meetup.com/women-in-rust/events/316993134/"><strong>Christmas Coding Challenge - Kick Off!</strong></a></li>
</ul>
</li>
<li>2026-12-02 | オンライン (カーディフ, 英国) | <a href="https://www.meetup.com/rust-and-c-plus-plus-in-cardiff/events/">Rust and C++ Cardiff</a><ul>
<li><a href="https://www.meetup.com/rust-and-c-plus-plus-in-cardiff/events/317485117/"><strong>Operating Systems Book Club: Swapping Policies &amp; Complete VM Systems</strong></a></li>
</ul>
</li>
<li>2026-12-02 | オンライン (インディアナポリス, インディアナ州, 米国) | <a href="https://www.meetup.com/indyrs">Indy Rust</a><ul>
<li><a href="https://www.meetup.com/indyrs/events/317404144/"><strong>Indy.rs - with Social Distancing</strong></a></li>
</ul>
</li>
<li>2026-12-03 | オンライン (ベルリン, ドイツ) | <a href="https://www.meetup.com/rust-berlin">Rust Berlin</a><ul>
<li><a href="https://www.meetup.com/rust-berlin/events/316907782/"><strong>Rust Hack and Learn</strong></a></li>
</ul>
</li>
<li>2026-12-04 | ハイブリッド (モスクワ, ロシア) | <a href="https://rustcon.ru/">RustCon RU</a><ul>
<li><a href="https://rustcon.ru/"><strong>RustCon 2026</strong></a></li>
</ul>
</li>
<li>2026-12-05 | オンライン (シャーロッツビル, バージニア州, 米国) | <a href="https://www.meetup.com/charlottesville-rust-meetup">Charlottesville Rust Meetup</a><ul>
<li><a href="https://www.meetup.com/charlottesville-rust-meetup/events/317399385/"><strong>Entities, Components, and Systems: How Bevy Games Work</strong></a></li>
</ul>
</li>
<li>2026-12-06 | オンライン (ダラス, テキサス州, 米国) | <a href="https://www.meetup.com/dallasrust">Dallas Rust User Meetup</a><ul>
<li><a href="https://www.meetup.com/dallasrust/events/316331278/"><strong>Rust Deep Learning: First Sunday</strong></a></li>
</ul>
</li>
<li>2026-12-08 | オンライン (ダラス, テキサス州, 米国) | <a href="https://www.meetup.com/dallasrust">Dallas Rust User Meetup</a><ul>
<li><a href="https://www.meetup.com/dallasrust/events/310254767/"><strong>Second Tuesday</strong></a></li>
</ul>
</li>
<li>2026-12-08 | オンライン (ロンドン, 英国) | <a href="https://www.meetup.com/women-in-rust">Women in Rust</a><ul>
<li><a href="https://www.meetup.com/women-in-rust/events/316993086/"><strong>👋 Community Catch Up</strong></a></li>
</ul>
</li>
<li>2026-12-12 | オンライン (シャーロッツビル, バージニア州, 米国) | <a href="https://www.meetup.com/charlottesville-rust-meetup">Charlottesville Rust Meetup</a><ul>
<li><a href="https://www.meetup.com/charlottesville-rust-meetup/events/317399435/"><strong>Building a Game with Rust and Bevy: Putting It All Together</strong></a></li>
</ul>
</li>
<li>2026-12-15 | オンライン (ワシントン D.C., 米国) | <a href="https://www.meetup.com/rustdc">Rust DC</a><ul>
<li><a href="https://www.meetup.com/rustdc/events/316916636/"><strong>Mid-month Rustful</strong></a></li>
</ul>
</li>
<li>2026-12-16 | ハイブリッド (バンクーバー, カナダ) | <a href="https://www.meetup.com/vancouver-rust">Vancouver Rust</a><ul>
<li><a href="https://www.meetup.com/vancouver-rust/events/315210235/"><strong>Rust Study/Hack/Hang-out</strong></a></li>
</ul>
</li>
<li>2026-12-17 | オンライン (ベルリン, ドイツ) | <a href="https://www.meetup.com/rust-berlin/events/">Rust Berlin</a><ul>
<li><a href="https://www.meetup.com/rust-berlin/events/317328457/"><strong>Rust Hack and Learn</strong></a></li>
</ul>
</li>
<li>2026-12-20 | オンライン (ダラス, テキサス州, 米国) | <a href="https://www.meetup.com/dallasrust/events/">Dallas Rust User Meetup</a><ul>
<li><a href="https://www.meetup.com/dallasrust/events/316563036/"><strong>Rust Deep Learning: Third Sunday</strong></a></li>
</ul>
</li>
<li>2026-12-22 | オンライン (ダラス, テキサス州, 米国) | <a href="https://www.meetup.com/dallasrust/events/">Dallas Rust User Meetup</a><ul>
<li><a href="https://www.meetup.com/dallasrust/events/310254766/"><strong>Fourth Tuesday Rust Bookclub</strong></a></li>
</ul>
</li>
</ul>
<h3 id="asia"><a class="toclink" href="#asia">アジア</a></h3>
<ul>
<li>2026-12-12 | インド バンガロール | <a href="https://hasgeek.com/rustbangalore">Rust Bangalore</a><ul>
<li><a href="https://hasgeek.com/rustbangalore/december-2026-rustacean-meetup/"><strong>December 2026 Rustacean Meetup</strong></a></li>
</ul>
</li>
<li>2026-12-12 | マレーシア シャーアラム | <a href="https://discord.gg/Uz88bnZA3B">Rust Malaysia Meetup</a><ul>
<li><a href="https://forms.gle/2WPUZC3RVLXh21zP9"><strong>Year End Hack (Rust Meetup December 2026)</strong></a></li>
</ul>
</li>
</ul>
<h3 id="europe"><a class="toclink" href="#europe">ヨーロッパ</a></h3>
<ul>
<li>2026-11-25 | オランダ アムステルダム | <a href="https://www.meetup.com/rust-amsterdam-group">Rust Developers Amsterdam Group</a><ul>
<li><a href="https://www.meetup.com/rust-amsterdam-group/events/317381204/"><strong>Rust Meetup @ Reclamefolder</strong></a></li>
</ul>
</li>
<li>2026-11-25 | ドイツ ドルトムント | <a href="https://www.meetup.com/rust-dortmund">Rust Dortmund</a><ul>
<li><a href="https://www.meetup.com/rust-dortmund/events/317393392/"><strong>On-site Rust Ratatui Workshop in Dortmund</strong></a></li>
</ul>
</li>
<li>2026-11-26 | ドイツ ベルリン | <a href="https://www.meetup.com/rust-berlin/events/">Rust Berlin</a><ul>
<li><a href="https://www.meetup.com/rust-berlin/events/317497055/"><strong>Rust Berlin Talks: The next generation</strong></a></li>
</ul>
</li>
<li>2026-11-26 | ドイツ ベルリン | <a href="https://www.meetup.com/rust-berlin/events/">Rust Berlin</a><ul>
<li><a href="https://www.meetup.com/rust-berlin/events/317543387/"><strong>Rust Berlin on location 🏳️‍🌈 – Edition 020</strong></a></li>
</ul>
</li>
<li>2026-11-26 | デンマーク コペンハーゲン | <a href="https://www.meetup.com/copenhagen-rust-community">Copenhagen Rust Community</a><ul>
<li><a href="https://www.meetup.com/copenhagen-rust-community/events/317181792/"><strong>Rust meetup #73 sponsored by Adapt!</strong></a></li>
</ul>
</li>
<li>2026-11-26 | 英国 ロンドン | <a href="https://www.meetup.com/rust-london-user-group">Rust London User Group</a><ul>
<li><a href="https://www.meetup.com/rust-london-user-group/events/317253958/"><strong>Rust London x Zed</strong></a></li>
</ul>
</li>
<li>2026-11-26 | 英国 マンチェスター | <a href="https://www.meetup.com/rust-manchester">Rust Manchester</a><ul>
<li><a href="https://www.meetup.com/rust-manchester/events/317222338/"><strong>Rust Manchester November Code Night</strong></a></li>
</ul>
</li>
<li>2026-11-26 | スウェーデン ストックホルム | <a href="https://www.meetup.com/stockholm-rust">Stockholm Rust</a><ul>
<li><a href="https://www.meetup.com/stockholm-rust/events/317161063/"><strong>Rust Meetup @Lovable</strong></a></li>
</ul>
</li>
<li>2026-11-28 | スウェーデン ストックホルム | <a href="https://www.meetup.com/stockholm-rust">Stockholm Rust</a><ul>
<li><a href="https://www.meetup.com/stockholm-rust/events/317458938/"><strong>Ferris' Fika Forum #32</strong></a></li>
</ul>
</li>
<li>2026-11-30 | ドイツ アウクスブルク | <a href="https://rust-augsburg.github.io/meetup">Rust Meetup Augsburg</a><ul>
<li><a href="https://rust-augsburg.github.io/meetup/Meetup_22.html"><strong>Rust Meetup #22</strong>: Mert Yildiz: Sleepless in Tokio - Channel your inner actor with Rust</a></li>
</ul>
</li>
<li>2026-12-01 | イタリア ミラノ県ミラノ | <a href="https://www.meetup.com/rust-language-milano/events/">Rust Language Milan</a><ul>
<li><a href="https://www.meetup.com/rust-language-milan/events/317485676/"><strong>Web Applications in Rust with Dioxus &amp; Axum</strong></a></li>
</ul>
</li>
<li>2026-12-01 | フランス パリ | <a href="https://www.meetup.com/rust-paris">Rust Paris</a><ul>
<li><a href="https://www.meetup.com/rust-paris/events/316865676/"><strong>Rust meetup #90</strong></a></li>
</ul>
</li>
<li>2026-12-02 | ドイツ フランクフルト | <a href="https://www.meetup.com/rust-rhein-main">Rust Rhein-Main</a><ul>
<li><a href="https://www.meetup.com/rust-rhein-main/events/317186779/"><strong>From Curiosity to Capability: Build Your Own Device Swarm</strong></a></li>
</ul>
</li>
<li>2026-12-02 | ドイツ ケルン | <a href="https://www.meetup.com/rust-cologne-bonn/events/">Rust Cologne</a><ul>
<li><a href="https://www.meetup.com/rustcologne/events/317564826/"><strong>Rust in December: Streaming Glühwein</strong></a></li>
</ul>
</li>
<li>2026-12-04 | ハイブリッド (モスクワ, ロシア) | <a href="https://rustcon.ru/">RustCon RU</a><ul>
<li><a href="https://rustcon.ru/"><strong>RustCon 2026</strong></a></li>
</ul>
</li>
<li>2026-12-08 | ドイツ ドレスデン | <a href="https://github.com/rust-dresden">Rust Dresden</a><ul>
<li><a href="https://pretix.eu/rust-dresden/on-location-4/"><strong>Meetup 4</strong></a></li>
</ul>
</li>
<li>2026-12-08 | ドイツ ミュンヘン | <a href="https://www.meetup.com/rust-munich/events/">Rust Munich</a><ul>
<li><a href="https://www.meetup.com/rust-munich/events/317565563/"><strong>Rust Munich 2026 / 4 - Hacking Evening</strong></a></li>
</ul>
</li>
<li>2026-12-10 | デンマーク コペンハーゲン | <a href="https://www.meetup.com/copenhagen-rust-community/events/">Copenhagen Rust Community</a><ul>
<li><a href="https://www.meetup.com/copenhagen-rust-community/events/317468202/"><strong>Rust Hack Night #13: Advent of Code, sponsored by PROSA</strong></a></li>
</ul>
</li>
<li>2025-11-13 | スイス ジュネーブ | <a href="https://www.posttenebraslab.ch/wiki/events/monthly_meeting/rust_meetup">Rust Geneva</a><ul>
<li><a href="https://www.posttenebraslab.ch/wiki/events/monthly_meeting/rust_meetup"><strong>Rust Meetup Geneva</strong></a></li>
</ul>
</li>
<li>2026-12-22 | ドイツ ザクセン州ライプツィヒ | <a href="https://www.meetup.com/rust-modern-systems-programming-in-leipzig/events/">Rust - Modern Systems Programming in Leipzig</a><ul>
<li><a href="https://www.meetup.com/rust-modern-systems-programming-in-leipzig/events/313816504/"><strong>Topic TBD</strong></a></li>
</ul>
</li>
</ul>
<h3 id="north-america"><a class="toclink" href="#north-america">北米</a></h3>
<ul>
<li>2026-11-28 | 米国 マサチューセッツ州ボストン | <a href="https://www.meetup.com/bostonrust">Boston Rust Meetup</a><ul>
<li><a href="https://www.meetup.com/bostonrust/events/316924412/"><strong>South Station Rust Lunch, Nov 28</strong></a></li>
</ul>
</li>
<li>2026-12-03 | カナダ モントリオール | <a href="https://www.meetup.com/rust-montreal">Rust Montréal</a><ul>
<li><a href="https://www.meetup.com/rust-montreal/events/317415310/"><strong>December Monthly Social</strong></a></li>
</ul>
</li>
<li>2026-12-04 | 米国 ニューヨーク州ニューヨーク | <a href="https://www.meetup.com/rust-nyc">Rust NYC</a><ul>
<li><a href="https://www.meetup.com/rust-nyc/events/317259308/"><strong>Rust NYC: The UnConf 2026.</strong></a></li>
</ul>
</li>
<li>2026-12-04 | 米国 ニューヨーク州ニューヨーク | <a href="https://www.meetup.com/women-in-rust">Women in Rust</a><ul>
<li><a href="https://www.meetup.com/women-in-rust/events/317383331/"><strong>👋Women in Rust x Rust NYC UnConf 2026</strong></a></li>
</ul>
</li>
<li>2026-12-15 | 米国 カリフォルニア州サンフランシスコ | <a href="https://www.meetup.com/san-francisco-rust-study-group">San Francisco Rust Study Group</a><ul>
<li><a href="https://www.meetup.com/san-francisco-rust-study-group/events/315783990/"><strong>Rust Hacking in Person</strong></a></li>
</ul>
</li>
<li>2026-12-16 | ハイブリッド (バンクーバー, カナダ) | <a href="https://www.meetup.com/vancouver-rust">Vancouver Rust</a><ul>
<li><a href="https://www.meetup.com/vancouver-rust/events/315210235/"><strong>Rust Study/Hack/Hang-out</strong></a></li>
</ul>
</li>
</ul>
<p>Rust のイベントを開催する場合は、<a href="https://www.google.com/calendar/embed?src=apd9vmbc22egenmtu5l6c5jbfc%40group.calendar.google.com">カレンダー</a>に追加してここで紹介されるようにしてください。イベントへのリンクも忘れずに追加してください。アクセスのためには <a href="mailto:community-team@rust-lang.org">Rust コミュニティチーム</a>にメールでお問い合わせください。</p>
<h2 id="jobs"><a class="toclink" href="#jobs">求人</a></h2>
<p><a href="https://www.reddit.com/r/rust/comments/1xzlbqp/official_rrust_whos_hiring_thread_for_jobseekers/">r/rust の最新の求人スレッド</a>をご覧ください</p>
<h2 id="quote-of-the-week"><a class="toclink" href="#quote-of-the-week">今週の言葉</a></h2>
<blockquote>
<p>いい知らせと悪い知らせがあります。</p>
<p>いい知らせは、cargo-semver-checks で取り組んだことが、公開予定のブログ記事3本分もあること。悪い知らせは、Rust が私たちの誰もが思っていたよりも<em>はるかに呪われている</em>とわかったことです。</p>
</blockquote>
<p>– <a href="https://hachyderm.io/@predrag/117672539151294123">Mastodon での Predrag Gruevski の投稿より</a></p>
<p>残念ながら推薦は集まりませんでしたが、呪われた Rust が大好きな llogiq は、自分の選んだ言葉にかなり満足しています。</p>
<p><a href="https://users.rust-lang.org/t/twir-quote-of-the-week/328">来週の言葉の提案や投票をお願いします！</a></p>
<p>This Week in Rust の編集は以下の TWiR Contributors が担当しています（原文・日本語訳ともに <a rel="license" href="https://creativecommons.org/licenses/by-sa/4.0/">CC BY-SA 4.0</a>）。</p>
<ul>
<li><a href="https://github.com/nellshamrell">nellshamrell</a></li>
<li><a href="https://github.com/llogiq">llogiq</a></li>
<li><a href="https://github.com/ericseppanen">ericseppanen</a></li>
<li><a href="https://github.com/extrawurst">extrawurst</a></li>
<li><a href="https://github.com/U007D">U007D</a></li>
<li><a href="https://github.com/mariannegoldin">mariannegoldin</a></li>
<li><a href="https://github.com/bdillo">bdillo</a></li>
<li><a href="https://github.com/opeolluwa">opeolluwa</a></li>
<li><a href="https://github.com/bnchi">bnchi</a></li>
<li><a href="https://github.com/KannanPalani57">KannanPalani57</a></li>
<li><a href="https://github.com/tzilist">tzilist</a></li>
</ul>
<p><em>メーリングリストのホスティングは <a href="https://foundation.rust-lang.org/">The Rust Foundation</a> のスポンサーシップを受けています</em></p>
<p><small><a href="https://www.reddit.com/r/rust/comments/1y69l2r/this_week_in_rust_679/">r/rust で議論する</a></small></p>
