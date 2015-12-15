## gitをインストールする
パッケージマネージャでインストールする方法と、ソースからビルドする方法がある。
 * [パッケージマネージャでインストールする](#user-content-パッケージマネージャでインストールする)
 * [ソースからビルドする](#user-content-ソースからビルドする)

### パッケージマネージャでインストールする
コマンド1つでインストールできるが、バージョンが古い可能性が高い。  
状況により新しめのgitが必要になった場合は、ソースからビルドするしかない。

Linux Mint
```sh
$ sudo apt-get install git
```

CentOS
```sh
$ sudo yum install git
```

### ソースからビルドする
#### 必要なライブラリをインストールする

Linux Mint
```sh
$ # TODO
```

CentOS
```sh
$ sudo yum install \
  curl-devel \
  expat-devel \
  gettext-devel \
  openssl-devel \
  zlib-devel \
  perl-ExtUtils-MakeMaker
```

#### ビルド、インストール
デフォルトでは`/usr`にインストールされる（？）ようだが、何となく嫌だったので`/usr/local`にした。  
デフォルトのままでいいなら、以下のコマンドの`prefix=/usr/local`の部分を無しで実行する。
```sh
$ cd /tmp
$ wget https://github.com/git/git/archive/master.zip
$ unzip master.zip
$ cd git-master
$ make prefix=/usr/local
$ sudo make prefix=/usr/local install
```

<!-- vim:set ts=8 sts=2 sw=2 tw=0 wrap expandtab: -->
