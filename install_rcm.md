## rcmをインストールする
（参考）ドットファイル管理ツール [rcm](https://github.com/thoughtbot/rcm)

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

<!-- vim:set ts=8 sts=2 sw=2 tw=0 wrap expandtab: -->
