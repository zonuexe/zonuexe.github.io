---
title: 最近作っている純粋オブジェクト指向言語toss
description: メッセージパッシングを軸に、言語コアをどこまで小さく保てるかを試している。Tossの設計と、いま動く範囲、examplesの歩き方を書く。
date: 2026-12-27
tags:
- programming
- language
outline: [2, 3]
---

# 最近作っている純粋オブジェクト指向言語toss

**Toss**は、私が2026年秋に作り始めた「純粋オブジェクト指向」を標榜する動的プログラミング言語です。

「純粋」とはどういうことでしょうか。設計者の私が意図しているところは、すべての値はオブジェクトで、すべての相互作用はメッセージ（メソッド）で、その相互作用を読み書きしやすくする少数のコア構文だけを持つということです。加えて、その基盤の上でユーザーが読み書きしやすくなるDSLの基盤となるマクロを表現できるようにしています。

処理系はJavaScriptへコンパイルし、Denoとブラウザで動きます。いまは0.1.0の開発版で、仕様はまだ変わります。公開入口は`jsr:@tosslang/toss@0.1.0`です。

> すべては辞書であり、すべてはメッセージ。予約語はゼロ。

処理系とexamplesの置き場はGitHubです。ライセンスはMPL-2.0です。

[GitHub - zonuexe/toss](@:https://github.com/zonuexe/toss)

[@tosslang/toss](@:https://jsr.io/@tosslang/toss)

## メッセージパッシングを軸に、コアを小さく保つ

メッセージパッシングを言語の中心に据えたとき、言語コアをどこまで小さく保てるかを試しています。読みやすさのための専用構文を足す前に、メッセージとブロックとリテラルだけで、既存の言語構造をどこまで置き換えられるかを見ます。

C言語族の短いループを見てみます。

```c
for (i = 0; i < 3; i++) {
    puts("Hello");
}
```

この数行に、`for`文、変数への代入、数値の大小比較、インクリメント、関数呼び出しが入っています。加えて`0`や`3`の数値リテラル、`"Hello"`の文字列リテラルがあります。

同じことをオブジェクト指向で書くと、Rubyではこうなります。

```ruby
3.times { puts "Hello" }
```

`3`というオブジェクトに、ブロック付きで`times`を送ります。含まれるのはメソッド呼び出し、ブロック構文、リテラルです。

Tossでも、同じ発想で繰り返しを書きます。

```toss
3 times: { 'Hello' print }.
```

`3`に`times:`を送り、`{ 'Hello' print }`を3回走らせます。`print`は文字列を表示するメッセージで、文の終わりは`.`です。引数なしの`print`を単項メッセージ、`times:`のようにコロンと引数を取るものをキーワードメッセージと呼びます。

条件分岐も、真偽値へのメッセージです。

```toss
($True ifTrue: { 'yes' } ifFalse: { 'no' }) print.
```

`$True`は真を表す既定の値です。`$`の意味は、あとで束縛の節で書きます。`ifTrue:ifFalse:`は、真なら前者、偽なら後者のブロックを走らせます。

制御は、オブジェクトがメッセージを受け取ってブロックを走らせる規則に寄せています。

設計の出発点は、ほとんどの言語要素がメッセージ式とマクロからなる言語です。Smalltalkのメッセージ式、Lispのマクロ、JavaScriptのプロトタイプを組み合わせます。

## コアに残す形

メッセージ、ブロック、リテラルに加えて、次の形はコア構文として残しています。

- 括弧によるグループ化
- 文末の`.`
- ブロックの`{ }`
- パイプライン`|>`

文の終わりは、ピリオドで示します。パイプラインを複数行に分けて書くとき、明示的な終端があると扱いやすいからです。

ブロックはクロージャです。`value`や`value:`を送ると、本体が走ります。引数は`x -> ...`で書きます。

```toss
{ 'Hello' print } value.
```

この例は、ブロックへ`value`を送り、本体の`'Hello' print`を走らせます。

## シンボル、環境、`$foo`

`#symbol`は、Lispのクォートされたシンボルに近い構文です。変数を、オブジェクトへのメッセージだけで表す方法は一つではありません。Tossでは、環境がシンボルへ値を束縛する見方を採ります。

```toss
#foo bind: 42.
```

`#foo`というシンボルに、`bind:`メッセージで`42`を送ります。結果として、変数`foo`が`42`に束縛されます。

値の取り出しは、束縛より頻繁に起きます。そのため`#foo fetch.`のようなメッセージを繰り返す代わりに、短い書き方として`$foo`を置いています。束縛はメッセージの形を残し、参照だけ短い専用構文にします。いまの言語では、参照は`$foo`で書きます。

`$foo`と、引数なしのメッセージ`foo`は、見た目から区別できます。参照は`$`、束縛のキーは`#`、と役割が分かれています。

パイプラインは、左辺の結果を、右辺のキーワードメッセージの最後の引数として渡します。

```toss
'Hello'
    |> #greeting bind:
    |> #copy bind:.
$greeting print.
$copy print.
```

`'Hello' |> #greeting bind:`は、`#greeting bind: 'Hello'.`と同じです。`bind:`の最後の引数を、左辺から受け取ります。

名前付きのブロックは、こう書けます。

```toss
#makeReader bind: { name -> { $name } }.
#read bind: ($makeReader value: 'Captured').
$read value print.
```

`$makeReader`へ`'Captured'`を渡すと、内側のブロックが`$name`を覚えます。あとから`$read value`すると、`'Captured'`が返ります。

## 数式は`$()`の内側で書く

多くの言語は、読み書きのために`1 + 2 * 3`のような数値処理を、関数の外側の二項演算子として持っています。Smalltalkも、記号による二項メッセージを特別扱いしています。Tossでは、数式を組み込みマクロ`$()`の内側で書きます。

純粋なメッセージ式だけで書くと、数式はこうなります。

```toss
(1 add: (2 multiplyBy: 3)) print.
```

人間が読み書きするには重いです。一方で、変数参照と二項演算は、プログラム上に何度も出てくる手続きだと認めています。そのためTossは、マクロによる言語拡張を標準機能として残しています。計算の軸はメッセージパッシングのままで、マクロは頻出する書き方をコアの外側で支えます。

```toss
$(1 + 2 * 3) print.
```

将来は、ユーザー定義のマクロでも同じ`$()`を書けるようにします。いまの`$()`は組み込みで、再定義できません。中の`+`や`*`は、コンパイル時に`add:`や`multiplyBy:`へ落ちます。Smalltalkの二項メッセージは優先順位がなく、`1 + 2 * 3`が左から計算されて`9`になる癖があります。`$()`の側で`*`を先に組めば、数学の慣習どおり`7`になります。

`$()`は、括弧の内側だけを数式として読みます。オペランドは、数値、`$name`の参照、算術の括弧、入れ子の`$()`です。演算子は`+`、`-`、`*`、`/`、剰余の`%`です。比較は`<`、`<=`、`>`、`>=`、`==`、`!=`で、括弧なしの算術グループでは比較を一つまで書けます。

## マクロはユーザーが拡張できる構文

マクロは、ユーザーが任意に拡張できる構文です。Lispが好きで、ユーザーが言語を強く拡張する道具が必要だと考えています。JavaScriptでも、テンプレートリテラルとタグ付きテンプレートによって、拡張可能なDSLをホストしやすくなりました。この採用も、マクロを標準機能として残す後押しになっています。

[テンプレートリテラル (テンプレート文字列) - JavaScript | MDN](@:https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Template_literals)

いまの約束では、`#name`は常にシンボル、`%name(...)`はマクロ呼び出しです。同じ名前のマクロがあっても、シンボルの解釈は変わりません。算術の中の`%`は剰余のままで、名前付きマクロの接頭辞とは別の役割です。

マクロの入力はトークン木です。RustやLispのマクロに近い扱いです。`%`のあとにバッククォートと括弧を書いた形を、準クォートと呼びます。準クォートはコードの雛形で、`%,(...)`の位置に、マクロへ渡した構文が入ります。

```toss
%macro(#show, { syntax ->
    %`((%,($syntax)) print)
}).

%show(1 add: 2).
```

上の`%show(1 add: 2)`は、`(1 add: 2) print`に展開されます。

展開用のブロックは、まだ評価していない構文を受け取り、式一つの構文を返します。生成した束縛は、呼び出し側の変数を黙って捕まえません。これを衛生的と呼びます。共有したい定義は、マクロ専用ファイルに書いて`%macroImport`します。

文マクロは将来の構文です。次のような形を考えています。

```toss
%let x = 100.
%const secret = 42.
```

文の先頭で使い、括弧の外にあるピリオドまでを引数にする案です。`%regex`も同じ層の将来構文です。

## 辞書をcloneしてオブジェクトを作る

オブジェクトは辞書で、新しいオブジェクトは既存のものを`clone`して作ります。プロトタイプベースで、スロットに入ったブロックをメソッドと呼びます。

`%extend`の中は、`キー: 値`の並びです。`base: 10`はデータ、`'add:'`はキーワードメッセージ用のキーです。メソッドの中の`$self`は、メッセージを受け取ったオブジェクトです。`$self base`で`10`を取り、`$n`を足します。

```toss
#counter bind: ($Object clone |> %extend(
  base: 10,
  'add:': { n -> $self base add: $n }
)).
($counter add: 3) print.
```

`$Object`は、どのファイルでも使える起点の辞書です。`clone`で子を作り、`%extend`でスロットを足します。子は、自分で上書きするまで親のスロットが見えます。`%extend`は、スロットをまとめて定義するための組み込みマクロです。

親の実装は`%super()`で呼びます。引数は明示します。専用演算子を増やさないため、マクロにしています。

動的にメッセージを選びたいときは`perform:`を使います。文字列キーとシンボルキーは別物です。`$Symbol generateUnique`で作ったユニークシンボルは、名前から作り直せません。名前を知らない側は、そのスロットを呼べません。

モジュールは、ファイルごとカプセル化します。ファイル内の束縛はそのファイルの環境に閉じ、公開する値は`%export`で一つです。Tossのコメントは`//`から行末までです。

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

`#offset`は`math.toss`の中で使います。exportしたブロックは、定義元の環境を保持したまま外へ出ます。

言語の書き方と将来設計は、リポジトリのToss Language Tourにまとめています。この文書は未実装の例も載せていて、実装済みの範囲はREADMEにあります。

[Toss Language Tour](@:https://github.com/zonuexe/toss/blob/master/docs/tour.md)

## まず動くアプリケーションをホストする

処理系はTypeScriptとDenoで始めます。まず動くアプリケーションをホストできることを優先したからです。

現状の切り分けは次のとおりです。

- コンパイラの実装言語はTypeScript
- 開発と実行のホストはDeno
- 生成物のターゲットはJavaScript。DenoとブラウザのESモジュールを対象にします

「すべては辞書」は共通のオブジェクトモデルです。

JavaScriptとの境界は、明示します。

```toss
#n bind: 3.
%js(
  x = $n;
  Math.max(x, 7)
) print.
```

`%js(...)`の中はJavaScriptの式一つです。Tossの値は`x = $n`のように渡します。JavaScriptのモジュールは`%jsImport`で読みます。TossのブロックをJavaScriptのコールバックに渡すときは、`asJSCallback`を明示します。これは、ブロックをJavaScriptから呼べる関数へ変換するメッセージです。非同期は`%async(...)`でブロックを作り、値を待つときは`%await(...)`を使います。

`--format esm`でコンパイルすると、エントリの`%export`がJavaScriptのdefault exportになります。既存のJavaScriptアプリに、Tossで書いた処理を差し込む使い方を想定しています。

## いま書けること

0.1.0の開発版として、次の範囲が動きます。

言語コアは、単項メッセージ、キーワードメッセージ、ブロック、マクロ、パイプラインです。値は、文字列、数値、真偽値、Nil、配列、名前付きシンボル、ユニークシンボルです。Nilは、値がないことを表す既定の値です。オブジェクトはclone、委譲、`%extend`、`$self`、`%super`、`perform:`まであります。配列は`map:`、`filter:`、`reduce:with:`、`filterMap:`、`flatMap:`、`join:`、`concat:`、`includes:`、`indexOf:`、`reverse`、`slice:to:`、`first`、`last`、`isEmpty`、`each:`、`find:`、`any:`、`all:`を受け取ります。文字列は`length`、`at:`、`split:`、`concat:`、`includes:`、`startsWith:`、`endsWith:`、`indexOf:`、`trim`、`toUpper`、`toLower`、`replace:with:`、`slice:to:`、`isEmpty`を受け取ります。数値、文字列、真偽値、Nil、配列、オブジェクト、名前付きシンボル、ユニークシンボル、ブロックは`repeat:`を受け取り、同じレシーバを並べた新しい配列を作れます。JS参照と非同期結果は`repeat:`を受け取りません。オブジェクトの`repeat:`スロットは標準の定義より優先します。

道具としては、端末REPL、ブラウザREPL、ブラウザ内コンパイラ、事前コンパイルしたブラウザ実行があります。Honoの小さなアプリと、Vueのカウンターも、examplesに入っています。

## examplesを歩く

リポジトリの`examples`は、言語機能の確認用と、ホストへの載せ方の確認用に分かれています。本文で出した概念ごとに、代表のファイルと、そこで新しく出る行を見ます。

### 入口

Hello Worldはこれだけです。

```toss
'Hello, Toss!' print.
```

`examples/hello.toss`です。文字列に、引数なしのメッセージ`print`を送っています。`print`は、起動時に読み込まれる標準の定義が用意しているメッセージです。

JSRから固定版を使うなら、こう試せます。

```sh
printf "'Hello, Toss!' print.\n" > hello.toss
deno run --allow-read --allow-write jsr:@tosslang/toss@0.1.0/cli hello.toss -o hello.js
deno run hello.js
```

リポジトリをcloneしてあるなら、こう試せます。Denoのバージョンはmiseで揃えます。

```sh
mise install
mise exec -- deno task compile examples/hello.toss -o out/hello.js
mise exec -- deno run out/hello.js
```

生成された`hello.js`には標準の定義とランタイムが入っていて、追加のimportは要りません。`display.toss`は、`print`、`dump`、`inspect`の違いを見せます。

### 数値、制御、配列

READMEの短い例は、束縛、配列、パイプラインを一度に見せます。

```toss
#baseRate bind: 10.
([1, 2, 3, 4, 5] filter: { x -> $($x % 2 == 0) })
    map: { x -> $($x * $baseRate) }
    |> #results bind:.
$results print.
```

偶数だけ残して`baseRate`を掛け、結果を`#results`に束縛しています。`$($x % 2 == 0)`は、`$()`の内側で剰余と比較を書いています。

`repeat:`は、数値、文字列、真偽値、Nil、配列、オブジェクト、名前付きシンボル、ユニークシンボル、ブロックが受け取ります。結果は、同じレシーバを指定回数並べた新しい配列です。回数は0以上の安全な整数です。キーワード引数のあとに単項メッセージを続けると回数側に付くので、`(3 repeat: 2) print.`と括弧します。

```toss
(3 repeat: 2) print.
([1, 2] repeat: 2) print.
```

`(3 repeat: 2)`は`[3, 3]`、`([1, 2] repeat: 2)`は`[[1, 2], [1, 2]]`です。配列を受け取ったときは、その配列そのものを要素として並べます。

`flatMap:`は、各要素から配列を受け取り、その中身を順につなげます。

```toss
([1, 2, 3] flatMap: { n -> $n repeat: $n }) print.
```

`1`は`[1]`、`2`は`[2, 2]`、`3`は`[3, 3, 3]`になり、結果は`[1, 2, 2, 3, 3, 3]`です。

いまの`repeat:`は配列を返します。将来の版でジェネレータを返す変更を入れる場合、結果へ`at:`や`map:`や`length`を送るコード、`print`や`dump`や`inspect`で表示するコード、マクロ評価中に`inspect`するコード、`perform:withArguments:`の引数配列として渡すコード、JavaScriptへ配列として渡すコードが動かなくなるので、破壊的変更として変更履歴と移行手順を残します。

配列の`join:`は、各要素の`toString`を文字列の区切りでつなぎます。`examples/array-join.toss`です。

```toss
(['red', 'green', 'blue'] join: ', ') print.
([1, 2] concat: [3]) dump.
```

文字列の`split:`は、空でない区切りで分け、空の要素も残します。`examples/string-split.toss`です。

```toss
('red,green,blue' split: ',') dump.
(' Toss ' trim) print.
('ab' concat: 'cd') print.
```

### オブジェクト

`extend.toss`は、`%extend`とcloneによる継承を見せます。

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

`$Dog bark`は`Pochi`を表示し、`$Child bark`は`Child`を表示します。子が`name`を上書きしても、親の`$Dog`は`Pochi`のままです。

### モジュールとマクロ

`modules/math.toss`と`modules/main.toss`が、ファイル内の束縛と一つのexportを見せます。`macros.toss`は、式マクロ、準クォート、衛生の確認用です。

対話用の短いファイルも`examples/repl/`にあります。`math.toss`は`increment:`をexportし、`macros.toss`は`%increment`を定義します。

### JavaScriptとHono

`javascript.toss`は`%js`の境界です。Tossの値を渡し、JavaScriptの式を評価し、配列の変更が共有されるところまで見ます。

Honoのアプリ本体は`lib/hono/`のアダプタを使います。`hono/imports.toss`と`hono/callbacks.toss`は、生のJavaScript境界を説明するファイルです。

```toss
#adapter bind: %import('../../lib/hono/adapter.toss').
#app bind: ($adapter create).

$app get: '/hello/:name' handle: { context ->
  #name bind: ($context param: 'name').
  $context text: ($adapter join: ($adapter join: 'Hello, ' with: $name) with: '!')
}.
```

文字列には`concat:`があります。このHono例は、アダプタの`join:with:`を二段にしています。`hono/app.toss`は、`GET /hello/:name`と`POST /echo`、ミドルウェア、エラー処理を持ちます。ルートや入力検証はアプリ側、Contextの操作はアダプタ側です。

### ブラウザとREPL

Vueのカウンターは`examples/vue/`です。Vueが描画と状態を持ち、Tossは`asJSCallback`した関数として呼ばれます。TossのブロックをJavaScriptのオブジェクトへ載せてexportします。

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

事前にコンパイルしたJavaScriptを配るので、ブラウザがTossコンパイラを動かす必要はありません。

`examples/browser/`は、事前コンパイルしたJavaScriptをブラウザで走らせ、メッセージ、モジュール、コールバック、非同期ブロック、CSPをPASS/FAILで確認する検証ページです。CSPは、ページが読み込めるスクリプトを制限する仕組みです。`examples/browser-compiler/`は、ブラウザ内でTossをコンパイルし、生成JavaScriptを表示・ダウンロードします。生成したコードの実行はしません。`examples/browser-repl/`は、Workerの中でセルを評価します。

端末のREPLは、こう始めます。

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

入力の終わりは、ファイルと同じくピリオドです。束縛、オブジェクト、クロージャ、ローカルマクロは、セッションのあいだ残ります。

### examplesの一覧

- 入口: Hello World、`print` / `dump` / `inspect`
- 束縛: `#` / `$`、括弧、パイプライン
- ブロック: クロージャ、複数引数、Nil
- 数値と制御: 算術メッセージ、`$()`、分岐、繰り返し、`repeat:`
- 配列: 添字、`map:` / `reduce:with:` / `filter:` / `flatMap:` / `join:` / `concat:`
- 文字列: `split:` / `concat:` / `trim`
- オブジェクト: clone、メソッド、継承、動的呼び出し、親呼び出し、シンボル
- モジュール: ファイル内の束縛と一つのexport
- マクロ: 式マクロ、準クォート、衛生
- JavaScript連携: `%js`と`%jsImport`
- Hono: 生のJavaScript境界から、アダプタ付きアプリまで
- ブラウザ: Vue、検証、ブラウザ内コンパイル、Worker REPL
- REPL用: 対話セッションからのimport

## まだ書いていないもの

コアを小さく保つ実験は、動く処理系があるところまで来ました。残っている宿題もはっきりしています。

文マクロと`%let` / `%const`は、将来の構文として残しています。`repeat:`の戻り値をジェネレータへ変える案も、入れるなら破壊的変更として扱います。その変更では、結果へ配列メッセージを送るコード、`print`や`dump`や`inspect`で表示するコード、マクロ評価中に`inspect`するコード、`perform:withArguments:`の引数配列として渡すコード、JavaScriptへ配列として渡すコードが移行対象になります。`@name`のannotationと、コロンによる型注釈は、接頭辞や方針だけ決まっていて、宣言や適用の詳細は未決です。型については、基本は動的言語のまま、型推論しやすい設計にします。`$foo`とメッセージを構文で分けたことも、その方向に効きます。エフェクトは、Lispの`unwind-protect`か、Flixのハンドラ寄りで考えています。Toss Language Tourに出てくる`$Effect`や`ensure:`は将来設計で、いまの言語契約には入っていません。エフェクトハンドラと確実な後処理は、ブロックと辞書の上に載せる方向で、同期的な再開が生成コードにどう響くかを測っている段階です。標準ライブラリのパスも、これから決めます。

0.1.0は開発上の区切りです。コンパイラの初期対応環境はmacOSのDeno 2.9.7です。生成JavaScriptはDenoとブラウザESMを対象にします。三つのブラウザでの動作保証は、後のリリースで整える予定です。1.0より前でも、壊す変更には変更履歴と移行手順を付ける約束だけは先に置きました。公開入口は`jsr:@tosslang/toss@0.1.0`です。

設計判断は、Toss Language Tourと`docs/adr/`に残しています。次に触るなら、REPLで`#n bind: 4.`から始めるのが早いです。
