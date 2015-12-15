## ドットファイルをインストールする
### rcm<sup>[1](#rcm)</sup>をインストールする

パッケージマネージャでインストールできるが、デフォルトのリポジトリには無いのでリポジトリの追加が必要になる。  
新しいバージョンを使いたければソースからビルドする方法もあるが、試していないので割愛。

[このリポジトリ](https://github.com/yyotti/unix_settings/)で使うには少なくともバージョン1.2.3以上であればよく、パッケージマネージャでインストールできるもので足りる。

Linux Mint
```sh
$ sudo add-apt-repository ppa:martin-frost/thoughtbot-rcm
$ sudo apt-get update
$ sudo apt-get install rcm
```

CentOS
```sh
$ cd /etc/yum.repos.d/
$ sudo wget http://download.opensuse.org/repositories/utilities/CentOS_6/utilities.repo
$ sudo yum install rcm
```

### シンボリックリンクを生成する
まず、このリポジトリをcloneする。
```sh
$ mkdir -p ~/git
$ cd ~/git
$ git clone git@github.com:yyotti/unix_settings.git
```

`rcup`コマンドでドットファイルへのシンボリックリンクを生成する。  
rcupの初回実行時は、~/.rcrcがないはずなので設定ファイルを指定したうえで実行する<sup>[2](#user-content-warn1)</sup>。
```sh
$ env RCRC=$HOME/git/unix_settings/rcrc rcup -v   # $HOME/git/… ではなく ~/git/… だとうまく実行できなかった気がする
```
`-v`をつけると、どのファイルをどうしたか表示されて何となく安心する。

2回目以降の実行は
```sh
$ rcup -v
```
だけでOK。<sup>[3](#user-content-warn2)</sup>

インストールが完了したら、設定を反映するため`source ~/.zshrc`したりターミナルを再起動したりする。`source`する場合、zshenvも忘れずに。

### シンボリックリンクを削除する
生成したシンボリックリンクを削除したい場合は
```sh
$ rcdn
```
とする。<sup>[3](#user-content-warn2)</sup>

* * *

<a name="rcm">[1]</a>ドットファイル管理ツール https://github.com/thoughtbot/rcm

<a name="warn1">[2]</a>初回実行時に普通に`rcup -v`だけやると、~/.dotfiles/rcrcみたいなファイルが勝手に作られてしまううえに、それへのシンボリックリンクが~/.rcrcとして作られる。面倒。


<a name="warn2">[3]</a>~/.rcrcもgithub管理下に置いている場合、`rcdn`でドットファイルをアンインストールすると~/.rcrcも削除されるので、初回実行時と同じ状態になる。なので、もう1度ドットファイルをインストールしたい場合、`rcup -v`ではなく`env RCRC=… rcup -v`の方で実行しなければならない。

<!-- vim:set ts=8 sts=2 sw=2 tw=0 wrap expandtab: -->
