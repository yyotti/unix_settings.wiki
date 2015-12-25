## Vimをインストールする
パッケージマネージャでインストールすると古いので、最新版をソースからビルドする。

### guiltのインストール
```sh
$ cd {repo_root}   # {repo_root}はguiltをcloneするディレクトリ
$ git clone https://github.com/koron/guilt.git
$ cd guilt
$ make install
```

### ソースとkaoriyaパッチを取得する
以降、vimのソースやパッチをcloneする場所を`$VIM_SRC_ROOT`とする。

```sh
$ cd $VIM_SRC_ROOT
$ git clone https://github.com/vim/vim.git
$ git clone https://github.com/koron/vim-kaoriya-patches.git
```

### ソースとパッチのバージョンを合わせる
まず [kaoriya-Vimのリポジトリ](https://github.com/koron/vim-kaoriya)を見る。ファイル一覧に下記のように表示されているので、Vim側とパッチ側のリビジョンが分かる。(下記の例は2015/09/26版のkairoya-Vim)
 * patches @ 5fdc61a
 * vim @ ca63501

リビジョンを確認したら各リポジトリでそのリビジョンに合わせる。ついでにブランチも切っておく。

```sh
$ cd $VIM_SRC_ROOT/vim
$ git checkout -b kaoriya-7.4.884 ca63501

$ cd $VIM_SRC_ROOT/vim-kaoriya-patches
$ git checkout -b 7.4.884 5fdc61a
```

### パッチを適用する
まずVim側のリポジトリでguiltの設定を行う。これはcloneしてきた後で1度だけやればよい。  
ただしVimのバージョンを上げたりする際にブランチ名を変えたら、設定しなおす必要がある。
```sh
$ cd $VIM_SRC_ROOT/vim
$ git config guilt.patchesdir ../vim-kaoriya-patches
```
ここで`guilt init`すると、パッチ側に`$VIM_SRC_ROOT/vim-kaoriya-patches/kaoriya-7.4.844`というディレクトリが作られる。しかしその中身は空なので、パッチファイル一式をコピーするという手順をとることになる。それは何となくスマートじゃないように思えるので、シンボリックリンクを作ることで`guilt init`やファイルコピーをせずにパッチを当てる。
```sh
$ cd $VIM_SRC_ROOT/vim-kaoriya-patches
$ ln -s master kaoriya-7.4.844  # ここはVim側のブランチ名に合わせる
```
設定できたら下記のコマンドでパッチを当てる。
```sh
$ cd $VIM_SRC_ROOT/vim
$ guilt push -a
```

### 必要なライブラリなどをインストール
ビルドツールはインストール済みとして、他に必要なパッケージをインストールする。ビルドの際のオプションと関係するので適宜変更すること。特に、GVimを作るかどうかでも変わってくるため注意。  
また、CentOSの場合は一部がyumでインストールできないので、手動でビルドする必要がある。

Linux Mint
```sh
$ sudo apt-get install \
  gettext \
  libncursed5-dev \
  xorg-dev \
  libgtk2.0-dev \
  liblua5.1 \
  luajit \
  libluajit-5.1-dev \
  python-dev \
  ruby \
  ruby-dev
```

CentOS
```sh
$ sudo yum install \
  gettext \
  ncurses-devel \
  lua-devel \
  python-devel \
  ruby \
  ruby-devel
```

yumにはluajitが無いので、使いたい場合はソースからビルドする必要がある。

```sh
$ cd {repo_root}   # {repo_root}はluajitをcloneするディレクトリ
$ git clone http://luajit.org/git/luajit-2.0.git
$ cd luajit-2.0
$ make clean
$ make
$ make install
```
これでインストール自体は完了するが、環境によってはVimのビルドの際にエラーになる。その場合は、下記の方法でライブラリをパスに追加してやる。

```sh
$ sudo echo "/usr/local/lib/" > /etc/ld.so.conf.d/luajit.conf
$ sudo ldconfig
```
他には`configure`する際に`LIBS=...`で指定してやる方法もあるようだが、よく分からない。

### ビルドする
```sh
$ cd $VIM_SRC_ROOT/vim/src
$ make autoconf
$ cd ../
$ ./configure \
  --with-features=huge \
  --disable-selinux \
  --enable-gui=auto \
  --enable-multibyte \
  --enable-pythoninterp \
  --enable-rubyinterp \
  --enable-luainterp \
  --with-lua-prefix=/usr \
  --with-luajit \
  --enable-fontset \
  --enable-fail-if-missing
```
このリポジトリ内の`install/conf.sh`を実行すれば上記と同じことをする。ただし`$VIM_SRC_ROOT`は`$HOME/vim_src`となっている。  
これだとインストール先が`/usr/local`になる。変更したければ下記のオプションを追加する。また、GVim関係のオプションも適宜修正する。

|オプション   |意味                                                             |備考|
|-------------|-----------------------------------------------------------------|----|
|--prefix     |Vimのファイルをインストールするディレクトリ                      |デフォルトは `/usr/local`|
|--exec-prefix|Vimの実行ファイル(vimやvimdiffなど)をインストールするディレクトリ|デフォルトは --prefix の値|
|--enable-gui |GVimを生成する場合に指定する                                     |指定できるのは auto/no/gtk2/gnome2/motif/athena/neXtaw/photon/carbon で、デフォルトはauto。Xが入ってなければautoで作られないと思うが、作らないことを明示的に示すならnoを指定する。|

あとは
```sh
$ make
$ sudo make install
```

### 起動・プラグインインストール
Vimを起動すれば全てのプラグインが全自動でインストールされる。ただし、先にNeoBundleとvimprocをインストールしておけば、初回起動時から非同期にプラグインをインストールしてくれるので速いかもしれない。
 * [NeoBundle](http://github.com/Shougo/neobundle.vim)
 * [vimproc](http://github.com/Shougo/vimproc.vim)

先にインストールしておく場合、NeoBundleは`git clone`するだけでよいが、vimprocはビルドする必要があることに注意。手順はvimprocのページで確認する。  
また、`~/.cache/neobundle/`内にcloneすること。(`vimrc`内でそのように定義している)

<!-- vim:set ts=8 sts=2 sw=2 tw=0 wrap expandtab: -->
