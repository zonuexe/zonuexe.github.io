---
title: 最近作っている純粋オブジェクト指向言語toss
description: メッセージパッシングを軸に、言語コアをどこまで小さく保てるかを試しています。Tossの設計思想や現在動く範囲、examplesの見どころを紹介します。
date: 2026-12-27
tags:
- programming
- language
outline: [2, 3]
---

# 最近作っている純粋オブジェクト指向言語toss

**Toss**は、私が2026年秋に作り始めた「純粋オブジェクト指向」を標榜する動的プログラミング言語です。

ここでいう「純粋」とは、すべての値がオブジェクトであり、すべての相互作用がメッセージ（メソッド呼び出し）として表現され、それを読み書きしやすくするための最小限のコア構文だけを持つことを指しています。加えて、その基盤の上でユーザーが読み書きしやすいDSLを構築できるよう、マクロ機構も備えています。

処理系はJavaScriptへコンパイルされ、Denoとブラウザの両方で動作します。現在は`0.1.0`の開発版で、仕様は今後変わる可能性があります。JSRでは`jsr:@tosslang/toss@0.1.0`として公開しています。

> すべては辞書であり、すべてはメッセージ。予約語はゼロ。

ソースコードとexamplesはGitHubで公開しています。ライセンスはMPL-2.0です。

[GitHub - zonuexe/toss](@:https://github.com/zonuexe/toss)

[@tosslang/toss](@:https://jsr.io/@tosslang/toss)

## メッセージパッシングを軸に、コアを小さく保つ

この言語では、メッセージパッシングを中心に据えたとき、言語コアをどこまで小さく保てるかを試しています。読みやすさのための専用構文を足す前に、メッセージ、ブロック、リテラルだけで既存の言語構造をどこまで置き換えられるかを探るのが狙いです。

たとえば、C言語風の短いループを見てみましょう。

```c
for (i = 0; i < 3; i++) {
    puts("Hello");
}
```

この数行の中だけでも、`for`文、変数への代入、数値の大小比較、インクリメント、関数呼び出しといった要素が入り混じっています。さらに`0`や`3`の数値リテラル、`"Hello"`の文字列リテラルもあります。

同じ処理をオブジェクト指向で書くと、Rubyでは次のようになります。

```ruby
3.times { puts "Hello" }
```

`3`というオブジェクトに対して、ブロック付きで`times`メッセージを送る形です。ここに含まれるのは、メソッド呼び出しとブロック構文、そしてリテラルだけです。

Tossでも、これと同じ発想で繰り返しを書きます。

```toss
3 times: { 'Hello' print }.
```

`3`に`times:`を送り、`{ 'Hello' print }`というブロックを3回評価します。`print`は文字列を表示するメッセージで、文の終わりはピリオド（`.`）で示します。引数なしの`print`を単項メッセージ、`times:`のようにコロンと引数を取るものをキーワードメッセージと呼びます。

条件分岐も同様に、真偽値オブジェクトへのメッセージとして表します。

```toss
($True ifTrue: { 'yes' } ifFalse: { 'no' }) print.
```

`$True`は真を表す組み込みの値です（`$`の意味については後述の束縛の節で説明します）。`ifTrue:ifFalse:`は、レシーバが真なら前者、偽なら後者のブロックを評価します。

このように、制御構造はすべて「オブジェクトがメッセージを受け取ってブロックを評価する」という規則に寄せています。

設計の出発点にあるのは、ほとんどの言語要素をメッセージ式とマクロだけで構成する言語です。Smalltalkのメッセージ式、Lispのマクロ、JavaScriptのプロトタイプという3つの要素を組み合わせています。

## コアに残す形

メッセージ、ブロック、リテラルに加えて、以下の構文だけをコアとして残しています。

- 括弧によるグループ化
- 文末の`.`
- ブロックの`{ }`
- パイプライン`|>`

文の終わりをピリオドで示すようにしたのは、パイプラインを複数行に分けて書く際など、明示的な終端があったほうが構文として扱いやすいためです。

ブロックはクロージャとして振る舞い、`value`や`value:`メッセージを送ることで本体が評価されます。引数を取る場合は`x -> ...`のように書きます。

```toss
{ 'Hello' print } value.
```

この例では、ブロックに`value`を送り、本体の`'Hello' print`を評価しています。

## シンボル、環境、`$foo`

`#symbol`は、Lispのクォートされたシンボルに近い構文です。変数をオブジェクトへのメッセージだけで表現する方法はいくつか考えられますが、Tossでは「環境がシンボルに対して値を束縛する」というモデルを採っています。

```toss
#foo bind: 42.
```

`#foo`というシンボルに`bind:`メッセージで`42`を送ることで、変数`foo`が`42`に束縛されます。

値の参照は束縛よりもはるかに頻繁に現れるため、`#foo fetch.`のようなメッセージを毎回書く代わりに、短い専用構文として`$foo`を用意しています。束縛にはメッセージの形を残しつつ、参照だけを簡潔に書けるようにした形です。

これにより、変数参照の`$foo`と引数なしメッセージの`foo`を見た目から明確に区別できます。参照は`$`、束縛のキーは`#`と、それぞれの役割を分けています。

パイプライン`|>`は、左辺の式の結果を、右辺のキーワードメッセージの最後の引数として渡します。

```toss
'Hello'
    |> #greeting bind:
    |> #copy bind:.
$greeting print.
$copy print.
```

たとえば`'Hello' |> #greeting bind:`は、`#greeting bind: 'Hello'.`と同じ意味になります。`bind:`が取る最後の引数を、左辺から受け取る仕組みです。

名前付きのブロック（関数のようなもの）は次のように定義できます。

```toss
#makeReader bind: { name -> { $name } }.
#read bind: ($makeReader value: 'Captured').
$read value print.
```

`$makeReader`へ`'Captured'`を渡すと、内側のブロックが`$name`をレキシカルに捕捉します。あとから`$read value`を評価すると、捕捉していた`'Captured'`が返ります。

## 数式は`$()`の内側で書く

多くの言語は、読み書きのしやすさのために`1 + 2 * 3`のような演算を特別な二項演算子として備えています。Smalltalkも記号による二項メッセージを特別扱いしていますが、Tossでは数式を組み込みマクロ`$()`の中に隔離して書く方針を採りました。

純粋なメッセージ式だけで数式を書くと、次のようになります。

```toss
(1 add: (2 multiplyBy: 3)) print.
```

さすがにこれでは人間が読み書きするには冗長です。一方で、変数参照や四則演算はプログラム中に何度も登場する定型表現でもあります。そこでTossでは、マクロによる言語拡張を標準機能として用意し、計算モデル自体はメッセージパッシングのまま、頻出する記法をコアの外側で支えることにしました。

```toss
$(1 + 2 * 3) print.
```

将来的にはユーザー定義のマクロでも同じ`$()`を定義できるようにする予定ですが、現在の`$()`は組み込み実装で再定義はできません。内部の`+`や`*`は、コンパイル時に`add:`や`multiplyBy:`といったメッセージ呼び出しへ変換されます。Smalltalkの二項メッセージには優先順位がなく、`1 + 2 * 3`が左から評価されて`9`になるという癖がありますが、`$()`側で`*`の優先順位を高く組んでいるため、通常の算術の慣習どおり`7`になります。

`$()`は括弧の内側だけを数式として解釈します。オペランドには数値、`$name`の参照、算術の括弧、入れ子の`$()`が使えます。演算子は`+`、`-`、`*`、`/`、剰余の`%`に対応しており、比較演算子（`<`、`<=`、`>`、`>=`、`==`、`!=`）も括弧なしの算術グループ内で1つまで記述できます。

## マクロはユーザーが拡張できる構文

マクロは、ユーザーが任意に構文を拡張するための仕組みです。私自身がLisp好きということもあり、ユーザーが言語を強力に拡張できる道具は必要だと考えています。近年のJavaScriptでも、テンプレートリテラルやタグ付きテンプレートによってDSLをホストしやすくなっており、そうした流れもマクロを標準機能に据える後押しになりました。

[テンプレートリテラル (テンプレート文字列) - JavaScript | MDN](@:https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Template_literals)

現在の仕様では、`#name`は常にシンボル、`%name(...)`はマクロ呼び出しとして解釈されます。ある名前がマクロとして定義されていても、同名のシンボルの解釈には影響しません。また、数式内の`%`は剰余演算子のまま機能し、名前付きマクロの接頭辞とは区別されます。

マクロの入力は、RustやLispのマクロに近いトークン木です。`%`のあとにバッククォートと括弧を続けた形を「準クォート（quasiquote）」と呼びます。準クォートはコードの雛形として機能し、`%,(...)`の位置にマクロへ渡された構文が展開されます。

```toss
%macro(#show, { syntax ->
    %`((%,($syntax)) print)
}).

%show(1 add: 2).
```

この例では、`%show(1 add: 2)`が`(1 add: 2) print`に展開されます。

展開用のブロックは未評価の構文を受け取り、1つの式を表す構文を返します。マクロ内で生成した束縛が呼び出し側の変数を意図せず捕捉してしまうことはなく、いわゆる衛生的（hygienic）なマクロになっています。複数のファイルで共有したいマクロ定義は、マクロ専用ファイルに書いて`%macroImport`で読み込みます。

文レベルのマクロは今後の構文として検討しており、以下のような形を想定しています。

```toss
%let x = 100.
%const secret = 42.
```

文の先頭に置き、括弧を使わず末尾のピリオドまでを引数として受け取る案です。正規表現リテラル用の`%regex`も、同じ層の将来構文として考えています。

## 辞書をcloneしてオブジェクトを作る

Tossのオブジェクトは実体としては辞書であり、新しいオブジェクトは既存のオブジェクトを`clone`して作ります。いわゆるプロトタイプベースのモデルで、スロットに格納されたブロックをメソッドと呼びます。

`%extend`の中身は`キー: 値`の並びです。以下の例では、`base: 10`がデータスロット、`'add:'`がキーワードメッセージ用のメソッドになります。メソッド内の`$self`はメッセージを受け取ったレシーバ自身を指し、`$self base`で`10`を取り出して`$n`を加算します。

```toss
#counter bind: ($Object clone |> %extend(
  base: 10,
  'add:': { n -> $self base add: $n }
)).
($counter add: 3) print.
```

`$Object`はどのファイルからでも参照できる起点の辞書です。`clone`で子オブジェクトを作り、`%extend`（複数のスロットをまとめて定義するための組み込みマクロ）でスロットを追加します。子オブジェクトは自分でスロットを上書きするまで、親のスロットを委譲によって参照できます。

親オブジェクトの実装を呼び出したいときは`%super()`を使い、引数を明示して渡します。専用のキーワードや演算子を増やさないため、これもマクロとして提供しています。

実行時に動的にメッセージを選んで送りたいときは`perform:`を使います。なお、文字列キーとシンボルキーは別物として扱われます。`$Symbol generateUnique`で作ったユニークシンボルは名前から再生成できないため、そのシンボル自体を知らない外部のコードからは該当スロットを呼び出せない、といったカプセル化にも使えます。

モジュールはファイル単位でカプセル化されます。ファイル内の束縛はそのファイルの環境に閉じ込められ、外部へ公開する値は`%export`で1つだけ指定します。なお、Tossのコメントは`//`から行末までです。

```toss
// math.toss
#offset bind: 10.
%export($Object clone |> %extend(
  pi: 3.14159,
  'addOffset:': { n -> $n add: $offset }
)).

// main.toss
#Math bind: %import('./math.toss').
($Math addOffset: 3) print.
```

この例では、`#offset`は`math.toss`内部でのみ参照できますが、exportされたオブジェクトのメソッド（ブロック）は定義元の環境を保持したまま外部へ渡ります。

言語の詳しい書き方や将来設計は、リポジトリ内のToss Language Tourにまとめています。なお、Tourには未実装の構想も含まれており、現在実装済みの正確な範囲はREADMEに記載しています。

[Toss Language Tour](@:https://github.com/zonuexe/toss/blob/master/docs/tour.md)

## まず動くアプリケーションをホストする

処理系はTypeScriptとDenoで実装を始めました。まずは実際に動くアプリケーションをホストできることを優先したためです。

現在の技術スタックの構成は次のとおりです。

- コンパイラの実装言語: TypeScript
- 開発と実行のホスト: Deno
- コンパイルターゲット: JavaScript（Denoおよびブラウザ向けのESモジュール）

「すべては辞書」というモデルが、言語全体の共通の土台になっています。

JavaScriptとの相互運用の境界は、コード上で明示的に記述します。

```toss
#n bind: 3.
%js(
  x = $n;
  Math.max(x, 7)
) print.
```

`%js(...)`の内部にはJavaScriptの式を1つ書け、Tossの値は`x = $n`のようにバインドして渡します。JavaScriptモジュールの読み込みには`%jsImport`を使います。TossのブロックをJavaScript側のコールバック関数として渡したいときは、`asJSCallback`メッセージを送ってJavaScriptから呼べる関数へ変換します。非同期処理については、`%async(...)`で非同期ブロックを作り、値の待機には`%await(...)`を使います。

`--format esm`オプション付きでコンパイルすると、エントリポイントの`%export`がJavaScriptのdefault exportとして出力されます。既存のJavaScriptアプリケーションに、Tossで書いたロジックを差し込むような使い方も想定しています。

## いま書けること

`0.1.0`の開発版として、現在以下の機能が動作します。

- **言語コア**: 単項メッセージ、キーワードメッセージ、ブロック、マクロ、パイプライン
- **基本的な値**: 文字列、数値、真偽値、Nil（値がないことを表す既定の値）、配列、名前付きシンボル、ユニークシンボル
- **オブジェクト**: `clone`、委譲、`%extend`、`$self`、`%super`、`perform:`
- **配列のメッセージ**: `map:`、`filter:`、`reduce:with:`、`filterMap:`、`flatMap:`、`join:`、`concat:`、`includes:`、`indexOf:`、`reverse`、`slice:to:`、`first`、`last`、`isEmpty`、`each:`、`find:`、`any:`、`all:`
- **文字列のメッセージ**: `length`、`at:`、`split:`、`concat:`、`includes:`、`startsWith:`、`endsWith:`、`indexOf:`、`trim`、`toUpper`、`toLower`、`replace:with:`、`slice:to:`、`isEmpty`
- **繰り返し配列の生成（`repeat:`）**: 数値、文字列、真偽値、Nil、配列、オブジェクト、名前付きシンボル、ユニークシンボル、ブロックに対して`repeat:`を送ると、同じレシーバを指定回数並べた新しい配列を作れます（JS参照と非同期結果は対象外）。オブジェクトに自前の`repeat:`スロットがある場合はそちらが優先されます

ツール周りでは、端末REPL、ブラウザREPL、ブラウザ内コンパイラ、事前コンパイルしたコードのブラウザ実行環境が揃っています。また、Honoを使った小さなWebアプリやVueのカウンターも`examples`に含めています。

## examplesを歩く

リポジトリの`examples`ディレクトリは、言語機能を確認するための例と、ホスト環境への組み込み方を示す例に分かれています。ここまで触れた概念ごとに、代表的なファイルを見ていきます。

### 入口

Hello Worldはこれだけです。

```toss
'Hello, Toss!' print.
```

`examples/hello.toss`の内容です。文字列に対して引数なしの`print`メッセージを送っています。`print`は起動時に読み込まれる標準定義に含まれているメッセージです。

JSRで公開されている固定版を試す場合は、次のように実行できます。

```sh
printf "'Hello, Toss!' print.\n" > hello.toss
deno run --allow-read --allow-write jsr:@tosslang/toss@0.1.0/cli hello.toss -o hello.js
deno run hello.js
```

リポジトリをcloneして手元で動かす場合は、miseでDenoのバージョンを揃えて実行します。

```sh
mise install
mise exec -- deno task compile examples/hello.toss -o out/hello.js
mise exec -- deno run out/hello.js
```

生成された`hello.js`には標準定義とランタイムが同梱されているため、追加のimportなしで単体で動きます。また、`display.toss`では`print`、`dump`、`inspect`の出力の違いを確認できます。

### 数値、制御、配列

READMEに載せている短い例では、束縛、配列、パイプラインをまとめて確認できます。

```toss
#baseRate bind: 10.
([1, 2, 3, 4, 5] filter: { x -> $($x % 2 == 0) })
    map: { x -> $($x * $baseRate) }
    |> #results bind:.
$results print.
```

偶数だけを残して`baseRate`を掛け、その結果を`#results`に束縛しています。`$($x % 2 == 0)`は、`$()`の中で剰余と比較を行っています。

`repeat:`は、数値、文字列、真偽値、Nil、配列、オブジェクト、名前付きシンボル、ユニークシンボル、ブロックが受け取れるメッセージで、レシーバを指定回数（0以上の安全な整数）並べた新しい配列を返します。キーワード引数の後ろにそのまま単項メッセージを続けると回数側に結合してしまうため、`(3 repeat: 2) print.`のように括弧で囲む必要があります。

```toss
(3 repeat: 2) print.
([1, 2] repeat: 2) print.
```

`(3 repeat: 2)`は`[3, 3]`になり、`([1, 2] repeat: 2)`は`[[1, 2], [1, 2]]`になります。配列に`repeat:`を送った場合は中身を展開せず、その配列自体を要素として並べます。

`flatMap:`は、各要素に対してブロックが返した配列の中身を順につなぎ合わせます。

```toss
([1, 2, 3] flatMap: { n -> $n repeat: $n }) print.
```

この例では`1`が`[1]`、`2`が`[2, 2]`、`3`が`[3, 3, 3]`になり、最終的な結果は`[1, 2, 2, 3, 3, 3]`になります。

現在の`repeat:`は配列を返しますが、将来のバージョンでジェネレータを返す仕様に変更することも検討しています（破壊的変更を伴うため、実装する場合は変更履歴と移行手順を残す方針です）。

配列の`join:`は、各要素を`toString`で文字列化したうえで指定の区切り文字で連結します。`examples/array-join.toss`に例があります。

```toss
(['red', 'green', 'blue'] join: ', ') print.
([1, 2] concat: [3]) dump.
```

文字列の`split:`は、空でない区切り文字で分割し、空の要素も保持した配列を返します（`examples/string-split.toss`）。

```toss
('red,green,blue' split: ',') dump.
(' Toss ' trim) print.
('ab' concat: 'cd') print.
```

### オブジェクト

`extend.toss`は、`%extend`と`clone`による継承の挙動を示した例です。

```toss
#Dog bind: ($Object clone |> %extend(
  name: 'Pochi',
  bark: { $self name print }
)).
$Dog bark.
#Child bind: ($Dog clone |> %extend(name: 'Child')).
$Child bark.
$Dog bark.
```

`$Dog bark`は`Pochi`を表示し、`$Child bark`は`Child`を表示します。子オブジェクトが`name`スロットを上書きしても、親である`$Dog`側の`name`は`Pochi`のまま変わりません。

### モジュールとマクロ

`modules/math.toss`と`modules/main.toss`では、ファイル内の閉じた束縛と単一のexportの仕組みを確認できます。`macros.toss`は式マクロ、準クォート、衛生的マクロの動作確認用です。

対話セッションから読み込むための短いファイルも`examples/repl/`に置いています。`math.toss`は`increment:`をexportし、`macros.toss`は`%increment`を定義しています。

### JavaScriptとHono

`javascript.toss`は`%js`による境界の例です。Tossの値を渡してJavaScriptの式を評価し、配列の変更が双方で共有される様子を確認できます。

Honoのアプリ本体は`lib/hono/`以下のアダプタを経由して動作し、`hono/imports.toss`と`hono/callbacks.toss`が生のJavaScript境界の使い方を説明する位置づけになっています。

```toss
#adapter bind: %import('../../lib/hono/adapter.toss').
#app bind: ($adapter create).

$app get: '/hello/:name' handle: { context ->
  #name bind: ($context param: 'name').
  $context text: ($adapter join: ($adapter join: 'Hello, ' with: $name) with: '!')
}.
```

文字列には`concat:`メッセージもありますが、このHonoの例ではアダプタ側の`join:with:`を2段重ねて文字列を組み立てています。`hono/app.toss`には`GET /hello/:name`や`POST /echo`のほか、ミドルウェアやエラー処理も実装されています。ルーティングや入力検証はアプリ側、Honoの`Context`操作はアダプタ側という役割分担です。

### ブラウザとREPL

Vueのカウンター例は`examples/vue/`にあります。描画と状態管理はVue側が担い、Tossは`asJSCallback`で変換したコールバック関数として呼び出されます。以下のように、TossのブロックをJavaScriptのオブジェクトにまとめてexportします。

```toss
#increment bind: { count -> $count add: 1 } asJSCallback.
#reset bind: { 0 } asJSCallback.
#formatCount bind: { count -> $count toString } asJSCallback.
%export(%js(
  increment = $increment,
  reset = $reset,
  formatCount = $formatCount;
  ({ increment, reset, formatCount })
)).
```

事前にコンパイルしたJavaScriptを配信する構成のため、ブラウザ上でTossコンパイラを動かす必要はありません。

`examples/browser/`は、事前コンパイル済みのJavaScriptをブラウザで動かし、メッセージ、モジュール、コールバック、非同期ブロック、CSP（ページが読み込めるスクリプトを制限する仕組み）の動作をPASS/FAILで確認できる検証ページです。`examples/browser-compiler/`ではブラウザ内でTossコードをコンパイルし、生成されたJavaScriptの表示やダウンロードができます（実行は行いません）。`examples/browser-repl/`はWeb Worker上でコードセルを評価するREPLです。

端末のREPLは次のコマンドで起動できます。

```sh
mise exec -- deno task repl
```

```text
toss> #n bind: 4.
=> 4
toss> $n add: 3.
=> 7
toss> {
...>   $n multiplyBy: 2
...> } value.
=> 8
```

入力の終わりはファイルと同じくピリオドです。定義した束縛、オブジェクト、クロージャ、ローカルマクロはセッションのあいだ保持されます。

### examplesの一覧

- 入口: Hello World、`print` / `dump` / `inspect`
- 束縛: `#` / `$`、括弧、パイプライン
- ブロック: クロージャ、複数引数、Nil
- 数値と制御: 算術メッセージ、`$()`、分岐、繰り返し、`repeat:`
- 配列: 添字、`map:` / `reduce:with:` / `filter:` / `flatMap:` / `join:` / `concat:`
- 文字列: `split:` / `concat:` / `trim`
- オブジェクト: `clone`、メソッド、継承、動的呼び出し、親呼び出し、シンボル
- モジュール: ファイル内の閉じた束縛と単一のexport
- マクロ: 式マクロ、準クォート、衛生的マクロ
- JavaScript連携: `%js`と`%jsImport`
- Hono: 生のJavaScript境界から、アダプタ付きアプリまで
- ブラウザ: Vue、動作確認ページ、ブラウザ内コンパイラ、Worker REPL
- REPL用: 対話セッションからのimport

## まだ実装していないもの

言語コアを小さく保つ実験は、実際に動く処理系ができるところまで進みましたが、残っている課題もはっきりしています。

まず、文マクロや`%let` / `%const`は将来の構文として残しています。また、`repeat:`の戻り値を配列からジェネレータへ変更する案も検討中で、導入する場合は破壊的変更として扱う予定です。仮に変更する場合、結果に対して配列メッセージ（`at:`や`map:`、`length`など）を送るコード、`print`、`dump`、`inspect`で直接表示するコード、マクロ評価中に`inspect`するコード、`perform:withArguments:`の引数配列として渡すコード、JavaScriptへ配列として渡すコードなどが移行対象になります。

`@name`によるアノテーションやコロンを使った型注釈については、接頭辞と基本方針だけが決まっており、宣言や適用の詳細は未決定です。型に関しては、ベースは動的言語のまま保ちつつ、型推論しやすい設計を目指しています。`$foo`とメッセージを構文レベルで分けたことも、この方針に効いてきます。

エフェクト機構は、Lispの`unwind-protect`やFlixのエフェクトハンドラに近い方向で検討しています。Toss Language Tourに登場する`$Effect`や`ensure:`はまだ将来構文であり、現在の言語仕様には含まれていません。エフェクトハンドラと確実な後処理はブロックと辞書の上に載せる方針で、同期的な再開が生成コードにどう影響するかを検証している段階です。標準ライブラリの配置パスについても、これから決めていきます。

`0.1.0`はひとまずの開発上の区切りです。コンパイラの初期対応環境はmacOS上のDeno 2.9.7で、生成されるJavaScriptはDenoおよびブラウザESMを対象としています。各種ブラウザでの正式な動作保証は、今後のリリースで順次整えていく予定です。なお、`1.0`より前であっても、破壊的変更を入れる際には必ず変更履歴と移行手順を用意する方針にしています。JSRでの公開パッケージは`jsr:@tosslang/toss@0.1.0`です。

詳細な設計判断はToss Language Tourと`docs/adr/`に残しています。まずは手軽に試してみるなら、REPLを起動して`#n bind: 4.`あたりから触ってみるのがおすすめです。
