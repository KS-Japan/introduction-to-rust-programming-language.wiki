PyO3を利用することで、pythonからrustを呼び出すことができる<br>
PyO3を利用するには、ツールチェインのnightly版をインストールする必要があります。
```
rustup install nightly 
rustup default nightly 
rustup toolchain list
```
Cargo.tomlにPyO3の依存関係を追記します。
```
[lib]
name = "eratosthenes"
crate-type = ["cdylib"]

[dependencies.pyo3]
version = "0.13.2"
features = ["extension-module"]
```
ダイナミックライブラリを作成するために、`--release`をつけてビルドします。
```
cargo build --release
```
もし以下の様にエラーが出る場合は、バージョンを新しくすることで解決できる可能性があります。 <br>
参考：https://github.com/rust-osdev/x86_64/issues/234
```
#![cfg_attr(feature = "const_fn", feature(const_in_array_repeat_expressions))]
                                          ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ feature has been removed
```
`cargo build --release`を実行すると、`target/release`内にWindowsであれば`.dll`, <br>
Linuxであれば`.so`、Macであれば`.dylib`が作成されます。<br>
作成されたファイルを以下対応拡張子に変更し、利用するpythonスクリプトと同じディレクトリに格納することでpythonで利用することができます。<br>
|  OS  |  --releaseで作成されるファイル |   pythonで利用するための変更先拡張子  |
| ---- | ---- | ---- |
|  Windows  |  .dll | .pyd |
|  Mac  |  .dylib  | .so |
|  Linux |  .so  | .so |
