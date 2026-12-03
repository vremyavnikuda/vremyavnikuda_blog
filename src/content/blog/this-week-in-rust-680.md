---
title: "This Week in Rust 680"
description: "今週のクレートは relativedelta です。日付ルールを扱うためのクレートで、jiff および time と互換性があります。"
pubDate: 2026-12-02
updatedDate: 2026-12-02
draft: false
lang: ja
source: twir
sourceUrl: "https://this-week-in-rust.org/blog/2026/12/02/this-week-in-rust-680/"
externalId: "tag:this-week-in-rust.org,2026-12-02:/blog/2026/12/02/this-week-in-rust-680/"
issueNumber: 680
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
<p>TWIR をメールで受け取りたいですか？<a href="https://this-week-in-rust.us11.list-manage.com/subscribe?u=fd84c1c757e02889a9b08d289&amp;id=0ed8b72485">こちらから購読できます</a>。</p>
<h2 id="updates-from-rust-community"><a class="toclink" href="#updates-from-rust-community">Rustコミュニティからの最新情報</a></h2>


<h3 id="official"><a class="toclink" href="#official">公式</a></h3>
<ul>
<li><a href="https://blog.rust-lang.org/2026/11/27/Rust-1.100.1/">Rust 1.100.1 リリースのお知らせ</a></li>
</ul>
<h3 id="projecttooling-updates"><a class="toclink" href="#projecttooling-updates">プロジェクト／ツールの最新情報</a></h3>


<ul>
<li><a href="https://laravel.com/blog/introducing-laravel-for-rust">Laravel Rust の紹介</a></li>
</ul>
<h3 id="observationsthoughts"><a class="toclink" href="#observationsthoughts">考察／意見</a></h3>
<ul>
<li><a href="https://kerkour.com/rust-eliminating-allocations">Rust でアロケーションを排除する：組み込みシステムから高スループットサーバーまで</a></li>
<li><a href="https://www.anthropic.com/research/migrating-api-to-rust">Messages API を Rust へ移行した話</a></li>
<li><a href="https://blog.zortax.de/posts/benchmarking-gui-frameworks">GUI フレームワークのベンチマーク比較</a></li>
<li><a href="https://contextgeneric.dev/blog/incoherent-rust-today/">Context-Generic Programming (CGP) を使って、今すぐ安定版 Rust でインコヒーレントなトレイトを試そう</a></li>
<li><a href="https://cachebag.sh/journal/palindrome/">1.1.1.1 は回文である</a></li>
</ul>
<h3 id="rust-walkthroughs"><a class="toclink" href="#rust-walkthroughs">Rust ウォークスルー</a></h3>
<ul>
<li><a href="https://edvong.com/eliminate-prelude-imports/">「use xxx::prelude::*」を排除する方法</a></li>
<li><a href="https://heikoseeberger.de/2026-12-01-stack-position/">スタックの配置場所によってベンチマーク結果が 50% も変わり得る</a></li>
<li><a href="https://dev.to/axvidev/loco-13-for-laravel-developers-sessions-retries-unique-jobs-and-notifications-side-by-side-4686">Laravel 開発者のための Loco 1.3</a></li>
<li>[動画] <a href="https://youtu.be/M8NT8bw6oCg">Rust API のベストプラクティス</a></li>
<li><a href="https://trifectatech.org/blog/implementing-128-bit-atomics-in-cranelift/">Cranelift における 128 ビットアトミック演算の実装</a></li>
</ul>
<h3 id="miscellaneous"><a class="toclink" href="#miscellaneous">その他</a></h3>
<ul>
<li><a href="https://quin.fyi/posts/how-winhelp-files-work.html">WinHelp ファイルの仕組み</a></li>
<li>[動画] <a href="https://www.youtube.com/watch?v=rRf8lLvQSqk">無人システムの未来は Rust で築かれる</a></li>
</ul>
<h2 id="crate-of-the-week"><a class="toclink" href="#crate-of-the-week">今週のクレート</a></h2>
<p>今週のクレートは <a href="https://crates.io/crates/relativedelta">relativedelta</a> です。日付ルールを扱うためのクレートで、<a href="https://crates.io/crates/jiff">jiff</a> および <a href="https://crates.io/crates/time">time</a> と互換性があります。</p>
<p>自薦してくれた <a href="https://users.rust-lang.org/t/crate-of-the-week/2704/1731">Tim Gorm Kaas-Rasmussen Olsen</a> に感謝します！</p>
<p><a href="https://users.rust-lang.org/t/crate-of-the-week/2704">来週の提案や投票をお願いします</a>！</p>
<h2 id="calls-for-testing"><a class="toclink" href="#calls-for-testing">テストの募集</a></h2>
<p>RFC の実装において重要なステップは、特に安定化の前に、人々が実装を試してフィードバックを提供することです。</p>
<p>機能の実装者で、自分の RFC をこのリストに掲載したい場合は、RFC に <code>call-for-testing</code> ラベルを追加し、テスト手順やテストが必要な機能の側面に関するガイダンスを提供するコメントを添えてください。</p>
<p><em>今週は、<a href="https://github.com/rust-lang/rust/issues?q=state%3Aopen%20label%3Acall-for-testing%20state%3Aopen">Rust</a>、
<a href="https://github.com/rust-lang/cargo/issues?q=state%3Aopen%20label%3Acall-for-testing%20state%3Aopen">Cargo</a>、
<a href="https://github.com/rust-lang/rustup/issues?q=state%3Aopen%20label%3Acall-for-testing%20state%3Aopen">Rustup</a>、または
<a href="https://github.com/rust-lang/rfcs/issues?q=label%3Acall-for-testing%20state%3Aopen">Rust 言語 RFC</a> からのテスト募集はありませんでした。</em></p>
<p>あなたの機能をこのリストの一部として追跡してほしい場合は、<a href="https://github.com/rust-lang/this-week-in-rust/issues">私たちにお知らせください</a>。</p>
<h2 id="call-for-participation-projects-and-speakers"><a class="toclink" href="#call-for-participation-projects-and-speakers">参加の呼びかけ：プロジェクトと講演者</a></h2>
<h3 id="cfp-projects"><a class="toclink" href="#cfp-projects">CFP - プロジェクト</a></h3>
<ul>
<li><a href="https://github.com/rust-lang/this-week-in-rust/issues/9074">このセクションに関する特別なお知らせ</a></li>
</ul>
<h3 id="cfp-events"><a class="toclink" href="#cfp-events">CFP - イベント</a></h3>
<p>新進気鋭の、あるいは経験豊富なスピーカーで、何かクールなことを共有する場をお探しですか？このセクションでは、企画進行中でスピーカーとしての参加応募を受け付けているイベントを紹介します。</p>
<ul>
<li><a href="https://2027.programmingconference.org/home/plrust-2027"><strong>PLRust '27</strong> (First Workshop on Programming Language Exploration into Rust)</a>（‹Programming› '27 併設） | 2026-12-14 AoE（トーク応募締切） | 日本 京都 | 2027-03-15</li>
</ul>



<p>イベントの認知度を高めたいとお考えのイベント主催者の方は、<a href="https://github.com/rust-lang/this-week-in-rust">TWiR への PR</a> または <a href="https://bsky.app/profile/thisweekinrust.bsky.social">Bluesky</a> や <a href="https://mastodon.social/@thisweekinrust">Mastodon</a> を通じてウェブサイトへのリンクをお寄せください！</p>
<h2 id="updates-from-the-rust-project"><a class="toclink" href="#updates-from-the-rust-project">Rustプロジェクトからの最新情報</a></h2>
<p>先週は667件のプルリクエストが<a href="https://github.com/search?q=is%3Apr+org%3Arust-lang+is%3Amerged+merged%3A2026-11-24..2026-12-01">マージされました</a>。</p>
<h4 id="compiler"><a class="toclink" href="#compiler">コンパイラ</a></h4>
<ul>
<li><a href="https://github.com/rust-lang/rust/pull/166634">外部マクロ由来のアイテムに対して <code>drop_bounds</code>、<code>dyn_drop</code>、<code>trivial_bounds</code> および const パラメータ名の lint を適用しないように変更</a></li>
<li><a href="https://github.com/rust-lang/rust/pull/166682">外部マクロ由来のアイテムに対して <code>non_camel_case_types</code>、<code>unused_parens</code>、<code>unused_braces</code> および <code>unused_qualifications</code> の lint を適用しないように変更</a></li>
<li><a href="https://github.com/rust-lang/rust/pull/166720"><code>simplify_cfg</code> の細かなパフォーマンス調整とクリーンアップ</a></li>
<li><a href="https://github.com/rust-lang/rust/pull/166061">GPU オフロード：ライブラリ内のジェネリックカーネルに対応</a></li>
<li><a href="https://github.com/rust-lang/rust/pull/166264">パフォーマンス：dead-code 解析における既走査アイテムの参照処理を改善</a></li>
<li><a href="https://github.com/rust-lang/rust/pull/166454">パフォーマンス：<code>TypeRelating</code> のキャッシュを削除</a></li>
<li><a href="https://github.com/rust-lang/rust/pull/166492">rustc-lint：<code>find_duplicated_parameters</code> でのアロケーションと Ident の再構築を回避</a></li>
<li><a href="https://github.com/rust-lang/rust/pull/166759">MIR のステートメントを ThinVec に格納</a></li>
</ul>
<h4 id="library"><a class="toclink" href="#library">ライブラリ</a></h4>
<ul>
<li><a href="https://github.com/rust-lang/rust/pull/166488">core：不安定機能として <code>copy_from_str</code> を const 化</a></li>
<li><a href="https://github.com/rust-lang/rust/pull/166355"><code>OpenOptions::nofollow</code> を実装</a></li>
<li><a href="https://github.com/rust-lang/rust/pull/166741"><code>Result::is_ok_or</code> と <code>Result::is_err_or</code> を実装</a></li>
<li><a href="https://github.com/rust-lang/rust/pull/166663"><code>ArrayWindows::nth</code> を最適化</a></li>
<li><a href="https://github.com/rust-lang/rust/pull/166729">パフォーマンス：<code>char_iter.collect::&lt;String&gt;()</code> から不要なアロケーションを削除</a></li>
<li><a href="https://github.com/rust-lang/rust/pull/166556"><code>Box::into_boxed_slice</code> を削除</a></li>
<li><a href="https://github.com/rust-lang/rust/pull/164252">Vec と VecDeque で retain の実装を共有</a></li>
<li><a href="https://github.com/rust-lang/rust/pull/165624">time：秒より大きい単位を取り出す <code>Duration</code> の抽出メソッドを追加</a></li>
</ul>
<h4 id="cargo"><a class="toclink" href="#cargo">Cargo</a></h4>
<ul>
<li><a href="https://github.com/rust-lang/cargo/pull/17805">clean：実際のクリーン実行時にハードリンクを二重カウントしないように修正</a></li>
<li><a href="https://github.com/rust-lang/cargo/pull/17813">git：<code>-Zgit=checkout</code> で CLI によるチェックアウトに対応</a></li>
<li><a href="https://github.com/rust-lang/cargo/pull/17818">git：競合を避けるため gc をフォアグラウンドで実行</a></li>
<li><a href="https://github.com/rust-lang/cargo/pull/17797">profiles：line-tables-only を nightly 限定に変更</a></li>
<li><a href="https://github.com/rust-lang/cargo/pull/17806">script：フロントマターの解析前に UTF-8 BOM をスキップ</a></li>
<li><a href="https://github.com/rust-lang/cargo/pull/17827">古い <code>build-dir</code> レイアウトのサポートを廃止</a></li>
<li><a href="https://github.com/rust-lang/cargo/pull/17822">設定：<code>Definition</code> の由来を <code>Origin</code> に、優先順位を <code>Scope</code> に委譲</a></li>
<li><a href="https://github.com/rust-lang/cargo/pull/17772">nightly で rustc の terminal-url を有効化</a></li>
<li><a href="https://github.com/rust-lang/cargo/pull/17715">rlib のアップリフト（最終成果物としての配置）を停止</a></li>
</ul>
<h4 id="rustdoc"><a class="toclink" href="#rustdoc">Rustdoc</a></h4>
<ul>
<li><a href="https://github.com/rust-lang/rust/pull/166538"><code>impl MyTrait for !</code> のシンタックスハイライトを修正</a></li>
<li><a href="https://github.com/rust-lang/rust/pull/166414"><code>include_*</code> リテラルの描画にソーススニペットを使用</a></li>
</ul>
<h4 id="clippy"><a class="toclink" href="#clippy">Clippy</a></h4>
<ul>
<li><a href="https://github.com/rust-lang/rust-clippy/pull/18147"><code>needless_bool</code>：cfg 属性がある場合は lint を出力しないように変更</a></li>
<li><a href="https://github.com/rust-lang/rust-clippy/pull/18144"><code>non_zero_suggestions</code>：<code>From::from</code> 以外の呼び出しには lint を出力しないように変更</a></li>
<li><a href="https://github.com/rust-lang/rust-clippy/pull/18133"><code>inline_trait_bounds</code> が誤った提案を行う不具合を修正</a></li>
<li><a href="https://github.com/rust-lang/rust-clippy/pull/18134">すべての lint モジュール宣言を use や他のモジュール宣言より前に移動</a></li>
</ul>
<h4 id="rust-analyzer"><a class="toclink" href="#rust-analyzer">Rust-Analyzer</a></h4>
<ul>
<li><a href="https://github.com/rust-lang/rust-analyzer/pull/23739"><code>ref</code> 付きの非同期クロージャ引数でローカル変数を強制キャプチャしないように修正</a></li>
<li><a href="https://github.com/rust-lang/rust-analyzer/pull/23680">consteval 組み込み関数で整数幅と符号有無を正しく処理</a></li>
<li><a href="https://github.com/rust-lang/rust-analyzer/pull/23716">非 UTF-8 ファイルを一貫して処理</a></li>
<li><a href="https://github.com/rust-lang/rust-analyzer/pull/23332"><code>VFS::set_file_contents</code> 実行時に改行コードを正規化</a></li>
<li><a href="https://github.com/rust-lang/rust-analyzer/pull/23726">hir-expand：手続き型マクロ展開器が見つからない際のエラーを改善</a></li>
</ul>
<h3 id="rust-compiler-performance-triage"><a class="toclink" href="#rust-compiler-performance-triage">Rustコンパイラのパフォーマンストリアージ</a></h3>
<p>今週はベンチマークのカバレッジを回復するため、<code>line-tables-only</code> ではなく <code>full</code> のデバッグ情報でのベンチマークに戻しました。これにより、先週の同規模の改善が打ち消される大きな悪化が計測されています。</p>
<p>それ以外は比較的落ち着いた1週間で、大きな悪化はなく、いくつかの優れた改善がマージされました。主な改善点として、不要になった2つのキャッシュの削除、インライン化された関数のデバッグ情報の共有、次世代トレイトソルバーにおける新たな早期リターンが挙げられます。</p>
<p>トリアージ担当は <strong>@JonathanBrouwer</strong> です。対象リビジョン：<a href="https://perf.rust-lang.org/?start=5debe6a1244452beced762385f88a51857a915fc&amp;end=b2238fc4e6a5d91a6199868df5c3b75694832bd6&amp;absolute=false&amp;stat=instructions%3Au">5debe6a1..b2238fc4</a></p>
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
<td style="text-align: center;">11.6%</td>
<td style="text-align: center;">[0.2%, 59.7%]</td>
<td style="text-align: center;">59</td>
</tr>
<tr>
<td style="text-align: center;">悪化 ❌ <br /> (セカンダリ)</td>
<td style="text-align: center;">9.9%</td>
<td style="text-align: center;">[0.2%, 30.6%]</td>
<td style="text-align: center;">47</td>
</tr>
<tr>
<td style="text-align: center;">改善 ✅ <br /> (プライマリ)</td>
<td style="text-align: center;">-0.7%</td>
<td style="text-align: center;">[-3.3%, -0.1%]</td>
<td style="text-align: center;">135</td>
</tr>
<tr>
<td style="text-align: center;">改善 ✅ <br /> (セカンダリ)</td>
<td style="text-align: center;">-1.9%</td>
<td style="text-align: center;">[-76.8%, -0.1%]</td>
<td style="text-align: center;">168</td>
</tr>
<tr>
<td style="text-align: center;">全体 ❌✅ (プライマリ)</td>
<td style="text-align: center;">3.0%</td>
<td style="text-align: center;">[-3.3%, 59.7%]</td>
<td style="text-align: center;">194</td>
</tr>
</tbody>
</table>
<p>悪化が1件、改善が13件、改善と悪化の両方が見られたものが14件でした。このうち5件はロールアップに含まれています。ビルド成果物の比較は合計210件でした。</p>
<p><a href="https://github.com/rust-lang/rustc-perf/blob/8324e06b6df77580833c61fb05caf849c42ada83/triage/2026/2026-11-30.md">詳細なレポートはこちら</a></p>


<h3 id="approved-rfcs"><a class="toclink" href="#approved-rfcs"><a href="https://github.com/rust-lang/rfcs/commits/main">承認された RFC</a></a></h3>
<p>Rust への変更は Rust <a href="https://github.com/rust-lang/rfcs#rust-rfcs">RFC (コメント募集) プロセス</a>に従います。今週実装が承認された RFC は以下のとおりです:</p>
<ul>
<li><a href="https://github.com/rust-lang/rfcs/pull/4036">crates.io のトラッキング Issue へのリンク</a></li>
<li><a href="https://github.com/rust-lang/rfcs/pull/4015">crates.io における限定的なセルフサービス版バージョン削除の RFC</a></li>
<li><a href="https://github.com/rust-lang/rfcs/pull/4016">RFC：レジストリでクレートの配布を保留する仕組み</a></li>
</ul>
<h3 id="final-comment-period"><a class="toclink" href="#final-comment-period">最終コメント期間</a></h3>
<p>毎週、<a href="https://www.rust-lang.org/team.html">チーム</a>は決定に近づいている RFC や主要な PR の「最終コメント期間」を発表します。今すぐあなたの意見を表明してください。</p>
<h4 id="tracking-issues-prs"><a class="toclink" href="#tracking-issues-prs">トラッキング Issue と PR</a></h4>
<h5 id="rust"><a class="toclink" href="#rust"><a href="https://github.com/rust-lang/rust/issues?q=is%3Aopen%20label%3Afinal-comment-period%20sort%3Aupdated-desc%20state%3Aopen">Rust</a></a></h5>
<ul>
<li><a href="https://github.com/rust-lang/rust/pull/166499">すべてのチャンネルで loongarch64-unknown-linux-gnu のデフォルトリンカに lld を使用</a></li>
<li><a href="https://github.com/rust-lang/rust/pull/161154">既知のエイリアス生存期間（liveness）の問題を修正</a></li>
<li><a href="https://github.com/rust-lang/rust/pull/165089">std：windows_unix_domain_sockets を安定化</a></li>
<li><a href="https://github.com/rust-lang/rust/pull/165054">FromUtf8Error に合わせて FromUtf16Error に Clone、PartialEq、Eq を追加</a></li>
<li><a href="https://github.com/rust-lang/rust/pull/161857">インデックスアクセスの境界チェックのたびに、その直後に擬似的な読み取りを生成</a></li>
</ul>
<h5 id="compiler-team-mcps-only"><a class="toclink" href="#compiler-team-mcps-only"><a href="https://github.com/rust-lang/compiler-team/issues?q=label%3Amajor-change%20label%3Afinal-comment-period%20state%3Aopen">Compiler Team</a> <a href="https://forge.rust-lang.org/compiler/mcp.html">(MCP のみ)</a></a></h5>
<ul>
<li><a href="https://github.com/rust-lang/compiler-team/issues/1051"><code>Ty::kind</code> の戻り値の型を <code>&amp;TyKind</code> から <code>TyKind</code> に変更</a></li>
</ul>
<p><em>今週は、<a href="https://github.com/rust-lang/rfcs/issues?q=state%3Aopen%20label%3Afinal-comment-period%20state%3Aopen">Rust RFC</a>、
<a href="https://github.com/rust-lang/cargo/issues?q=is%3Aopen%20label%3Afinal-comment-period%20sort%3Aupdated-desc%20state%3Aopen">Cargo</a>、
<a href="https://github.com/rust-lang/lang-team/issues?q=is%3Aopen%20label%3Afinal-comment-period%20sort%3Aupdated-desc%20state%3Aopen">Language Team</a>、
<a href="https://github.com/rust-lang/reference/issues?q=is%3Aopen%20label%3Afinal-comment-period%20sort%3Aupdated-desc%20state%3Aopen">Language Reference</a>、
<a href="https://github.com/rust-lang/unsafe-code-guidelines/issues?q=is%3Aopen%20label%3Afinal-comment-period%20sort%3Aupdated-desc%20state%3Aopen">Unsafe Code Guidelines</a> のいずれでも、最終コメント期間に入った項目はありませんでした。</em>このリストに掲載したい PR、トラッキング Issue、RFC があればお知らせください。</p>
<h4 id="tracking-issues-prs_1"><a class="toclink" href="#tracking-issues-prs_1">トラッキング Issue と PR</a></h4>


<h3 id="new-and-updated-rfcs"><a class="toclink" href="#new-and-updated-rfcs"><a href="https://github.com/rust-lang/rfcs/pulls">新規および更新された RFC</a></a></h3>
<ul>
<li><a href="https://github.com/rust-lang/rfcs/pull/4033">RFC 2094 の再借用制約における誤字を修正</a></li>
<li><a href="https://github.com/rust-lang/rfcs/pull/4034">oop_rs に基づくコンパイラ支援のオブジェクト</a></li>
</ul>
<h2 id="upcoming-events"><a class="toclink" href="#upcoming-events">今後のイベント</a></h2>
<p>2026-12-02 〜 2026-12-30 の Rust イベント 🦀</p>
<h3 id="virtual"><a class="toclink" href="#virtual">オンライン</a></h3>
<ul>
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
<li>2026-12-08 | オンライン (ロンドン, 英国) | <a href="https://www.meetup.com/women-in-rust/events/">Women in Rust</a><ul>
<li><a href="https://www.meetup.com/women-in-rust/events/316993086/"><strong>👋 Community Catch Up with Jana &amp; Mara from RustWeek</strong></a></li>
</ul>
</li>
<li>2026-12-12 | オンライン (シャーロッツビル, バージニア州, 米国) | <a href="https://www.meetup.com/charlottesville-rust-meetup">Charlottesville Rust Meetup</a><ul>
<li><a href="https://www.meetup.com/charlottesville-rust-meetup/events/317399435/"><strong>Building a Game with Rust and Bevy: Putting It All Together</strong></a></li>
</ul>
</li>
<li>2026-12-12 | ハイブリッド (サン・カルロス・デ・バリローチェ, アルゼンチン) | <a href="https://luma.com/user/oxidar">Oxidar Org</a><ul>
<li><a href="https://luma.com/a46vcdf4"><strong>Workshop de Embebidos · Bariloche</strong></a></li>
</ul>
</li>
<li>2026-12-12 | ハイブリッド (サンタフェ, アルゼンチン) | <a href="https://luma.com/user/oxidar">Oxidar Org</a><ul>
<li><a href="https://luma.com/s6xjsts6"><strong>Workshop de Embebidos · Santa Fe</strong></a></li>
</ul>
</li>
<li>2026-12-12 | ハイブリッド (サン・ミゲル・デ・トゥクマン, アルゼンチン) | <a href="https://luma.com/user/oxidar">Oxidar Org</a><ul>
<li><a href="https://luma.com/6qoek9ub"><strong>Workshop de Embebidos · Tucumán</strong></a></li>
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
<li>2026-12-28 | オンライン | <a href="https://discord.cot.rs/">Cot.rs</a><ul>
<li><a href="https://discord.gg/QJS9G4AKp?event=1483942519350759444"><strong>Cot.rs Monthly Town Hall</strong></a></li>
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
<li>2026-12-02 | ドイツ フランクフルト | <a href="https://www.meetup.com/rust-rhein-main">Rust Rhein-Main</a><ul>
<li><a href="https://www.meetup.com/rust-rhein-main/events/317186779/"><strong>From Curiosity to Capability: Build Your Own Device Swarm</strong></a></li>
</ul>
</li>
<li>2026-12-02 | ドイツ ケルン | <a href="https://www.meetup.com/rust-cologne-bonn/events/">Rust Cologne</a><ul>
<li><a href="https://www.meetup.com/rustcologne/events/317564826/"><strong>Rust in December: Streaming Glühwein</strong></a></li>
</ul>
</li>
<li>2026-12-03 | 英国 オックスフォード | <a href="https://www.meetup.com/oxford-rust-meetup-group/events/">Oxford ACCU/Rust Meetup.</a><ul>
<li><a href="https://www.meetup.com/oxford-rust-meetup-group/events/317578580/"><strong>Don't Just Unwrap Them: Navigating <code>Result&lt;Gift, Grinch&gt;</code></strong></a></li>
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
<li>2026-12-10 | スイス ジュネーブ | <a href="https://www.posttenebraslab.ch/wiki/events/monthly_meeting/rust_meetup">Rust Geneva</a><ul>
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
<li>2026-12-10 | 米国 ユタ州リーハイ | <a href="https://www.meetup.com/utah-rust/events/">Utah Rust</a><ul>
<li><a href="https://www.meetup.com/utah-rust/events/317606311/"><strong>Three for one Rust talk night!</strong></a></li>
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
<h3 id="south-america"><a class="toclink" href="#south-america">南米</a></h3>
<ul>
<li>2026-12-12 | ハイブリッド (サン・カルロス・デ・バリローチェ, アルゼンチン) | <a href="https://luma.com/user/oxidar">Oxidar Org</a><ul>
<li><a href="https://luma.com/a46vcdf4"><strong>Workshop de Embebidos · Bariloche</strong></a></li>
</ul>
</li>
<li>2026-12-12 | ハイブリッド (サンタフェ, アルゼンチン) | <a href="https://luma.com/user/oxidar">Oxidar Org</a><ul>
<li><a href="https://luma.com/s6xjsts6"><strong>Workshop de Embebidos · Santa Fe</strong></a></li>
</ul>
</li>
<li>2026-12-12 | ハイブリッド (サン・ミゲル・デ・トゥクマン, アルゼンチン) | <a href="https://luma.com/user/oxidar">Oxidar Org</a><ul>
<li><a href="https://luma.com/6qoek9ub"><strong>Workshop de Embebidos · Tucumán</strong></a></li>
</ul>
</li>
</ul>
<p>Rust のイベントを開催する場合は、<a href="https://www.google.com/calendar/embed?src=apd9vmbc22egenmtu5l6c5jbfc%40group.calendar.google.com">カレンダー</a>に追加してここで紹介されるようにしてください。イベントへのリンクも忘れずに追加してください。アクセスのためには <a href="mailto:community-team@rust-lang.org">Rust コミュニティチーム</a>にメールでお問い合わせください。</p>
<h2 id="jobs"><a class="toclink" href="#jobs">求人</a></h2>
<p><a href="https://www.reddit.com/r/rust/comments/1xzlbqp/official_rrust_whos_hiring_thread_for_jobseekers/">r/rust の最新の求人スレッド</a>をご覧ください</p>
<h2 id="quote-of-the-week"><a class="toclink" href="#quote-of-the-week">今週の言葉</a></h2>
<blockquote>
<blockquote>
<p>J・K・ローリングでさえ『ハリー・ポッター』シリーズを Rust で書き直すつもりらしい、とどこかで読んだんだけど。</p>
</blockquote>
<p>第3巻まるごと unsafe ブロックで囲まない限り、逆転時計（タイムターナー）のシーンを借用チェッカーに通せる気がしないな</p>
</blockquote>
<p>– <a href="https://www.reddit.com/r/rust/comments/1y77rwn/serious_question/19tamm4eudfr5/">r/rust で /u/ksceriath に返信した /r/Miguel_Liste の投稿より</a></p>
<p>推薦してくれた <a href="https://users.rust-lang.org/t/twir-quote-of-the-week/328/1852">Maciej Dziardziel</a> に感謝します！</p>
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
<p><small><a href="https://www.reddit.com/r/rust/comments/1ybm9a7/this_week_in_rust_680/">r/rust で議論する</a></small></p>
