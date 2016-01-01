## Google IME SKKサーバをインストールする
VimでSKK入力するので、入れておいたほうが変換は賢くなる。

### 必要なもの
Rubyとgemが必要。  
ただしgemはRubyをインストールすると勝手にインストールされる？

### サーバをインストール
```sh
$ sudo gem install google-ime-skk
```

上記コマンドで`/usr/loca/bin/google-ime-skk`としてインスールされる。

### サーバを起動
起動するだけなら
```sh
$ google-ime-skk
```
でよい。ただこれだとバックグラウンドで動いてくれないので、後述の手順でサービス実行するようにしたほうがよい。

### サービス実行できるようにする
Linux MintとCentOSで手順が大きく異なる。
 * [Linux Mintの場合](#user-content-linux-mintの場合)
 * [CentOSの場合](#user-content-centosの場合)

#### Linux Mintの場合
`/etc/init/google-ime-skk.conf`を作成して下記のように記述する。
```sh
# google-ime-skk

description    "google-ime-skk"

start on runlevel [2345]
stop on runlevel [!2345]

exec /usr/local/bin/google-ime-skk
```

あとは下記のコマンドでstart/stop
```sh
sudo initctl start google-ime-skk
sudo initctl stop google-ime-skk
```

#### CentOSの場合
`/etc/init.d/google-ime-skk`を作成して下記のように記述する。
```sh
#!/bin/bash
#
# chkconfig: 2345 15 85
# description: test.

# Source function library.
. /etc/rc.d/init.d/functions

google_ime_skk=/usr/bin/google-ime-skk
prog=google_ime_skk
pidfile=${PID_FILE-/var/run/google-ime-skk.pid}
RETVAL=0

start() {
    echo -n $"Starting $prog: "
    #daemon --pidfile=${pidfile} "/usr/bin/ruby $google_ime_skk &"
    /usr/bin/ruby $google_ime_skk > /dev/null &
    pidof ruby > $pidfile
    RETVAL=$?
    echo
    return $RETVAL
}

stop() {
    echo -n $"Stopping $prog: "
    killproc -p ${pidfile} $google_ime_skk
    RETVAL=$?
    echo
    [ $RETVAL = 0 ] && rm -f ${pidfile}
}

case "$1" in
    start)
        start
        ;;
    stop)
        stop
        ;;
    status)
        status -p ${pidfile} $google_ime_skk
        RETVAL=$?
        ;;
    restart)
        stop
        start
        ;;
    *)
        echo $"Usage: google-ime-skk {start|stop|restart}"
esac

exit $RETVAL
```
(これで本当に正しいか不明だが、動いているのでよしとする)

その後、下記のコマンドでサービス登録する。
```sh
sudo chkconfig --add google-ime-skk
```

start/stop
```sh
sudo service google-ime-skk start
sudo service google-ime-skk stop
```



<!-- vim:set ts=8 sts=2 sw=2 tw=0 wrap expandtab: -->
