## Powerlineをインストールする
### 必要なものをインストールする
pythonとpipをインストールする。<sup>[1](#user-content-warn1)</sup>

Linux Mint
```sh
$ sudo apt-get install python pip
```

CentOS
```sh
$ sudo yum install python python-pip
```

### pipでインストールする
この方法だと一発でインストールできて簡単だが、`$HOME/.local/lib/pythonXXX ...`にインストールされてパスにPythonのバージョンが入る。そうなると、`.tmux.conf`に記述する設定ファイルのパスが環境に依存してしまうことになり面倒なので、半手動でインストールしたほうがいいかもしれない。

```sh
$ pip install --user powerline-status
```
実行時に`--user`をつけると、`$HOME/.local/lib/...`にインストールされる。つけないと管理者権限が必要になるが、おそらく`/usr/local`などにインストールされる。その場合は環境への依存はなくなると思われる。

### 半手動でインストールする
powerlineをGitからcloneしてインストールする。これにより環境ごとの違いをなくせる。
```sh
$ cd {repo_root} # {repo_root}はcloneするディレクトリ
$ git clone https://github.com/powerline/powerline.git
$ pip install --user --editable={repo_root}/powerline
```
これで設定ファイルのパスは`{repo_root}/powerline/powerline/bindings/tmux/powerline.conf`とすればよいので、環境依存がなくなり複数の環境で使いまわせる。<sup>[2](#user-content-warn2)</sup>

### psutilモジュールをインストール
powerlineでCPUやメモリの使用率を表示するのに必要な`psutil`モジュールをインストールする。無くても表示されないだけなので環境次第でどうするか選択する。

```sh
$ pip install --user psutil
```
オプションの`--user`は、Powerlineインストール時につけたならつける形で。

* * *

<a name="warn1">[1]</a>Python2.6以上でないとダメなので、それよりバージョンが低い場合は手動でビルドしなければならない。その場合は[ここ](http://qiita.com/a_yasui/items/5f453297855791ed648d)を参照。

<a name="warn2">[2]</a>半手動でインストールしても、`$HOME/.local/lib...`に一部のファイルが生成される。

<!-- vim:set ts=8 sts=2 sw=2 tw=0 wrap expandtab: -->
