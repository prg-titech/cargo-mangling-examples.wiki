# この問題は他言語で歴史的にどう扱われてきたのか？

この問題は根本的には次の緊張から生じる。
- **配布/再利用の視点**: *global coherencyの強制は困難*。あるパッケージの新しい実装の受け入れは、しばしば上流依存パッケージの調整とそれに伴う下流パッケージのソースコード修正が必要であり、特に現在の巨大エコシステムで全員が同期的に実行するのは難しい。
- **言語処理系（コンパイラ/VM）の視点**：*global coherencyが保たれてほしいほしい*。あるパッケージの異なる実装の共存を許すと、そのパッケージから提供されるAPI(モジュール, 型, トレイト, 関数, マクロなど)の各出現に期待される実装の同一性が破壊される。その結果、コンパイル時・実行時エラーが生じることがある。

原理的には、プログラマがプログラムの挙動が壊れないと保証可能なら、異なる実装の共存を許可しても問題ないはずである。その条件とは、*あるパッケージの特定の実装を要求する計算が、同パッケージの他の実装の非互換な前提と分離された実行パスを持つ*こと。

ここで問題なのは、現代の***パッケージ管理システムから言語処理系へと互換性を通知する手段が、パッケージの名前以外に存在しない***ことである。
- 今日のソフトウェアシステムで同一パッケージの別リソースを1バイナリ/1プロセス/1VM/1コンテナの中で共存させる仕組みは、実プログラムの大部分が互換なリソース同士であっても、パッケージの***名前***を変えて区別する。
- しかし、現代の言語処理系における同一性判定の基盤はシンボル名 + 由来 (ローダやパッケージIDなど)で決定される***名前***である。基本的に同じ名前(例えば`length`, `i32`)のソースコード上での出現は互換性(大抵は同一性)が期待され、その前提の元でコーディングやソフトウェア保守が行われる。

したがって、言語処理系の外のシステム(例: パッケージ管理システム)が行うパッケージ名の変更は、そのパッケージが提供するシンボルの各出現に期待される互換性を全て失わせてしまう。実際にはメジャーアップデートであっても多くのパッケージの大部分の実装は完全互換なことを考えれば、この戦略は保守的すぎると言える。

パッケージ名変更に依存する異リソース共存戦略の代案として、理想的には以下のような仕組みが欲しい。
1. パッケージ管理システムは同一パッケージの複数のリソースの共存を許し、
2. パッケージ管理システムから言語処理系へとシンボル毎に互換・非互換性を通知可能で、
3. 言語処理系が非互換性由来の実行時エラーや保守性リスクにつながるプログラムを検知する。

cargoは
1. をデフォルト挙動として組み込んでいる点で特異的。しかし、
2. 互換な実装も名前変更に巻き込まれる。
3. このような仕組みは持たない。(型検査で名前情報から逆引きしてnoteが出るのが精々。)

### 「複数バージョン仕様時」に下流パッケージの開発者が手動で別名をつける
- [Go modules](https://go.dev/blog/v2-go-modules)/[Go](https://go.dev/):
  - 同一パッケージの異なるリソースを共存可能にする技術: [Semantic Import Versioning](https://research.swtch.com/vgo-import)
  - バージョン付与の意味的基準: Semantic versioning
  - 言語処理系によるリソースの同一性判定の基準: `import`の引数の path
  - 基準の管理責任(上流): モジュール作者が `go.mod` の `module` 宣言と タグ付け（v2.0.0 など）、ディレクトリ配置（`/v2`）を管理。
  - 基準の管理責任(下流): 利用者（アプリ側）は `import` 文を `/v2` へ更新して採用可否を明示。ツールチェイン（`go` コマンド）が規則を解決。
  - 異なるリソースが共存可能な最小単位: 同一ビルド/同一バイナリ内で併存可
  - 異なるリソースから提供される同一シンボルの処理: 非互換。パスが異なる場合は別のモジュールとして見做される。値の受け渡しには明示的なブリッジが必要。
- [cabal](https://cabal.readthedocs.io/en/latest/index.html)/[Haskell](https://www.haskell.org/):
  - 同一パッケージの異なるリソースを共存可能にする技術: [Package-qualified imports](https://downloads.haskell.org/ghc/9.10.3/docs/users_guide/exts/package_qualified_imports.html)か[BackPackのMixin](https://cabal.readthedocs.io/en/latest/how-to-use-backpack.html)。標準では同一ビルド内の多重リソース共存を想定しない。
  - バージョン付与の意味的基準: [Haskell PVP](https://pvp.haskell.org/)
  - 言語処理系によるリソースの同一性判定の基準: [UnitId](https://ghc.gitlab.haskell.org/-/ghc/-/jobs/1837125/artifacts/docs/libraries/Cabal-syntax-3.11.0.0-inplace/Distribution-Types-UnitId.html) + Module名
  - 基準の管理責任(上流): パッケージ作者（.cabal と版付け）
  - 基準の管理責任(下流): Cabal/Stack が解決し、GHC が UnitId で型同一性を判定
  - 異なるリソースが共存可能な最小単位: 同一ビルド/同一実行系で併存可 
  - 異なるリソースから提供される同一シンボルの処理: 非互換 
- [dune](https://dune.build/)/[OCaml](https://ocaml.org/):
  - 同一パッケージの異なるリソースを共存可能にする技術: `vendored_dirs` in dune + module aliasing。標準では同一ビルド内の多重リソース共存を想定せず。
  - バージョン付与の意味的基準: [なし](https://github.com/ocaml/opam-repository/tree/master/governance/policies)。ただし、[opamバージョンの順序はDebian定義に従って処理される](https://opam.ocaml.org/doc/Manual.html#version-ordering)。
  - 言語処理系によるリソースの同一性判定の基準: モジュール/パッケージ名のみ。
  - 基準の管理責任(上流): opam パッケージ作者が新しいバージョンをリリース。
  - 基準の管理責任(下流): 開発者が opam switch で環境を分離し、必要に応じて vendoring で別名モジュール化。
  - 異なるリソースが共存可能な最小単位: スイッチ単位で共存可能。同一ビルド内併存は原則困難だが、vendoring 時は可能。
  - 異なるリソースから提供される同一シンボルの処理: 基本共存不可。vendoringによる名前変更時は非互換。
- [Maven Shade Plugin](https://maven.apache.org/plugins/maven-shade-plugin/index.html) and [Gradle Shade Plugin](https://gradleup.com/shadow/configuration/relocation/)/Java
  - 同一パッケージの異なるリソースを共存可能にする技術: クラス名の機械的書換え
  - バージョンの意味的基準: なし。（実質 SemVer 慣行）
  - 言語処理系によるリソースの同一性判定の基準: Fully Qualified Class Name (FQCN), リロケート後は別FQCN
  - 基準の管理責任(上流): ライブラリ作者は通常公開
  - 基準の管理責任(下流): アプリのビルド設定でリロケーション指定・適用
  - 異なるリソースが共存可能な最小単位: 同一クラスパス/同一JAR 内で併存可
  - 異なるリソースから提供される同一シンボルの処理: 非互換
- Scalaも同じらしい。

### 「コンパイル時」に自動的に別名をつける
- [cargo](https://doc.rust-lang.org/cargo/) + rustc/[Rust](https://rust-lang.org/):
  - 同一パッケージの異なるリソースを共存可能にする技術: cargoの同一クレートの複数リソース共存可能な依存性解決アルゴリズム
  - バージョン付与の意味的基準: Semantic Versioning (SemVer), ただし非強制。
  - 言語処理系によるリソースの同一性判定の基準: クレートID（crate名 + メタファイル）
  - 基準の管理責任(上流): クレート作者が `Cargo.toml` とバージョニング方針を管理
  - 基準の管理責任(下流): `Cargo/rustc` が依存解決。アプリは解決結果に従う
  - 異なるリソースが共存可能な最小単位: 同一ビルド/同一バイナリ内で併存可 (cargoによるname mangling)
  - 異なるリソースから提供される同一シンボルの処理: 非互換

### 「実行時」に別名をつける
- [OSGi](https://docs.redhat.com/en/documentation/red_hat_fuse/6.2.1/html/managing_osgi_dependencies/bcl)/Java: 
  - 同一パッケージの異なるリソースを共存可能にする技術: バンドル単位のクラスローダ分離
  - バージョンの意味的基準: とくになし。バンドル/パッケージの版
  - 言語処理系によるリソースの同一性判定の基準: クラスローダ + Fully Qualified Class Name (FQCN), ローダが違えば別の型
  - 基準の管理責任(上流): バンドル作者（Manifest 記述）
  - 基準の管理責任(下流): OSGi フレームワークが解決・隔離を実施
  - 異なるリソースが共存可能な最小単位: 同一JVM 内で別バンドルとして併存
  - 異なるリソースから提供される同一シンボルの処理: 非互換
- [AssemblyLoadContext](https://learn.microsoft.com/ja-jp/dotnet/core/dependency-loading/understanding-assemblyloadcontext)/.Net (C#, F#, Visual Basic):
  - 同一パッケージの異なるリソースを共存可能にする技術: AssemblyLoadContext による実行時分離
  - バージョンの意味的基準: アセンブリID（名前＋版＋公開鍵トークン）
  - 言語処理系によるリソースの同一性判定の基準: 型名 + 所属アセンブリ + ロードコンテキスト
  - 基準の管理責任(上流): パッケージ作者（アセンブリ版の管理）
  - 基準の管理責任(下流): ランタイム/ALC 設定（分離）
  - 異なるリソースが共存可能な最小単位: 同一プロセス内で別 ALC として併存可
  - 異なるリソースから提供される同一シンボルの処理: 非互換 (ALC 跨ぎはキャスト不可, ドキュメントに明示)




この矛盾を解決するには、名前以外の手段で実装の「由来」を言語処理系に伝達する手段が必要なことがわかります。

前者の視点では、name manglingは開発のmodularityをもたらします。これは古典的なversion locking問題を部分的に避けられるためです。もしこれがなければ、パッケージ依存性の上流パッケージのメンテナが依存性管理を適切に行わないと大変なことになります。下流パッケージのメンテナは、特定のバージョンの組み合わせのパッケージを受け入れられなくなります。具体的には、新しいパッケージや更新後のバージョンが既存のパッケージとコンフリクトした際に、それを解決するアプリケーションサイドでの適切な解決策がない場合があります。
後者の視点では、name manglingはプログラムの意味を破壊します。開発者は通常、ソースコード中の型やトレイトは、名前で区別しています。しかし、依存性解決によって名前が勝手に変わると、その期待される意味や同一性は破壊されます。そのため、結局上流依存性全体でバージョンの調整を行う必要があります。


したがって、名前のidentityを破壊せずに、同一パッケージの別リソースを共存させる合理的な方法が必要だと言うことが言えるでしょう。



### Haskell
- [The dreaded diamond dependency problem](https://www.well-typed.com/blog/2008/04/the-dreaded-diamond-dependency-problem/)
- Well-typed - How we might abolish Caball Hell
  - [Part 1](https://www.well-typed.com/blog/2014/09/how-we-might-abolish-cabal-hell-part-1/)
  - [Part 2](https://www.well-typed.com/blog/2015/01/how-we-might-abolish-cabal-hell-part-2/)
- [Semver violations are common, better tooling is the answer](https://predr.ag/blog/semver-violations-are-common-better-tooling-is-the-answer/)