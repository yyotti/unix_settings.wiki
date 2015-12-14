# ログインシェルをzshに変更する
Linux MintもCentOSもインストール直後はbashなので、zshに変更する。

## インストールされているか確認
既にzshがインストールされているか確認する。面倒ならとりあえず[インストール](#user-content-zshをインストールする)を試みるでもいいと思う。  
確認方法はOSによって異なるので注意。
* [Linux Mintの場合](#user-content-linux-mintの場合)
* [CentOSの場合](#user-content-centosの場合)

### Linux Mintの場合
CentOSなら`chsh`コマンドでインストールされているシェルの一覧が見られるが、Ubuntu系の`chsh`は見れないようなので、`/etc/shells`を見てみる。
```sh
$ cat /etc/shells
# /etc/shells: valid login shells
/bin/sh
/bin/dash
/bin/bash
/bin/rbash
```
ここに`/usr/bin/zsh`や`/bin/zsh`が入っていればログインシェルを変更をやればいい。

### CentOSの場合
CentOSなら`chsh`コマンドでインストールされているシェルの一覧が見られる。
```sh
$ chsh -l
/bin/sh
/bin/bash
/sbin/nologin
/bin/dash
/bin/tcsh
/bin/csh
```
ここに`/usr/bin/zsh`や`/bin/zsh`が入っていればログインシェルを変更をやればいい。

なお、CentOSでもLinux Mintと同じく
```sh
$ cat /etc/shells
/bin/sh
/bin/bash
/sbin/nologin
/bin/dash
/bin/tcsh
/bin/csh
```
これでもいける。

## zshをインストールする
パッケージマネージャでインストールする。

Linux Mint
```sh
$ sudo apt-get install zsh
```

CentOS
```sh
$ sudo yum install zsh
```

## ログインシェルを変更する
シェルの変更は、Linux MintもCentOSも同じ。  
念のために[インストールされたパスを確認](#user-content-インストールされているか確認)しておく。
```sh
$ chsh -s /usr/bin/zsh    # 例：/usr/bin/zshにインストールされている場合
```
ログインしなおして、変更されていることを確認する。

<!-- vim:set ts=8 sts=2 sw=2 tw=0 wrap expandtab: -->
