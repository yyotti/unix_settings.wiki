## tmuxをインストール
パッケージマネージャでインストールする方法と、ソースからビルドする方法がある。
 * [パッケージマネージャでインストールする](#user-content-パッケージマネージャでインストールする)
 * [ソースからビルドする](#user-content-ソースからビルドする)

### パッケージマネージャでインストールする
コマンド1つでインストールできるが、バージョンが古い可能性が高い。<sup>[1](#user-content-warn1)</sup>  
また、CentOSの場合はリポジトリに無いのでソースからビルドするしかない。

Linux Mint
```sh
$ sudo apt-get install tmux
```

### ソースからビルドする
#### 必要なライブラリをインストールする
libeventが必要。  
Linux Mintの場合はパッケージマネージャでインストールできるが、CentOSでは必要なバージョンのもの(2.x)が無いのでビルドする。

##### libeventをパッケージマネージャでインストールする
Linux Mint
```sh
$ sudo apt-get install libevent2
```

##### libeventをソースからビルドする
まず必要なライブラリをインストールする。

Linux Mint
```sh
$ sudo apt-get install libncurses5-dev
```

CentOS
```sh
$ sudo yum install ncurses-devel
```

その後、

```sh
$ cd /tmp
$ wget https://sourceforge.net/projects/levent/files/libevent/libevent-2.0/libevent-2.0.22-stable.tar.gz
$ tar xzf libevent-2.0.22-stable.tar.gz
$ cd libevent-2.0.22-stable
$ ./configure
$ make
$ sudo make install
```
デフォルト以外の場所にインストールしたい場合は、`./configure`のときにインストール先を指定するオプションを加える。

#### tmuxをビルドする
```sh
$ cd /tmp
$ wget http://downloads.sourceforge.net/tmux/tmux-2.0.tar.gz
$ tar xzf tmux-2.0.tar.gz
$ cd tmux-2.0
$ ./configure
$ make
$ sudo make install
```
こちらも同じく、デフォルト以外の場所にインストールしたい場合は、`./configure`のときにインストール先を指定するオプションを加える。

#### エラーが出る場合
libeventをソースからビルドした場合、tmux起動時に下記のようなエラーが出るかもしれない。(CentOS6では出た)
```
tmux: error while loading shared libraries: libevent-2.0.so.5: cannot open shared object file: No such file or directory
```
そのときは、下記のコマンドでシンボリックリンクを生成する。(下記はCentOSの場合)
```sh
$ sudo ln -s /usr/local/lib/libevent-2.0.so.5 /usr/lib64/libevent-2.0.so.5
```

### xselをインストールする
tmuxからLinuxのクリップボードにコピーするためにxselと連携する。

Linux Mint
```sh
$ sudo apt-get install xsel
```

CentOS
```sh
$ # 必要がないので試していない
```

* * *

<a name="warn1">[1]</a>このリポジトリ内にある`tmux.conf`はtmux-2.0のためのものなので、古いと対応していないかもしれない。

<!-- vim:set ts=8 sts=2 sw=2 tw=0 wrap expandtab: -->
