Rust 基本
=================
### プロジェクトを作成方法
`cargo new [プロジェクト名]`<br />
この時作成される[プロジェクト名]/src/main.rsには, Hello world!のソースが入っている<br />

### 作成したプロジェクトへ移動<br />
`cd [プロジェクト名]`<br />

### プロジェクトのビルド
`cargo build`

### プロジェクトのチェック
`cargo check`

### プロジェクトの実行
`cargo run`

### 直接実行
ビルドで生成されたファイルを用いて直接実行を行う<br />
`./target/debug/hello_world`