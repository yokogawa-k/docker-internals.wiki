NetworkNamespace を使う例
=========================

fixme は裏付けをとってないもの

NetworkNamespace って何？
-------------------------

Linux kernel 2.6.26 以降(fixme)追加されたネットワーク仮想化機能

lxc や docker で使われてる技術の一つ

Namespace には以下のがある模様 fixme

- mount
- uts
  - hostname
  - domainname...
- pid
- ipc
- uid
- network

今回作る構成
------------

![Smaple01.png](img/LinuxNetworkNamespace-Sample01.png "Sample01")

### 今回必要なもの

- 対応した kernel
- iproute2

### 分離されるもの(fixme)
- Network device
- ip address
- routing table
- filtering table
- port numver
- /proc/net
- etc..

bridge 作成
-----------

![Smaple02.png](img/LinuxNetworkNamespace-Sample02.png "Sample02")

```console
# ip link add testbr type bridge
# ip link set testbr up
# ip addr add 192.168.1.1/24 dev testbr
```

veth の追加
-----------

![Smaple03.png](img/LinuxNetworkNamespace-Sample03.png "Sample03")

```console
ip link add host-veth01 type veth peer name guest-veth01
ip link set dev host-veth01 master testbr
ip link add host-veth02 type veth peer name guest-veth02
ip link set dev host-veth02 master testbr
bridge link show
```

name space
----------

### testns01 の作成
![Smaple04.png](img/LinuxNetworkNamespace-Sample04.png "Sample04")

```console
ip netns
ip netns add testns01
ip link set guest-veth01 netns testns01
ip netns exec testns01 ip link add 192.168.1.11/24 dev guest-veth01
ip netns exec testns01 ip link add 192.168.1.11/24 dev guest-veth01
ip netns exec testns01 /bin/bash
```

### testns02 の作成
![Smaple05.png](img/LinuxNetworkNamespace-Sample05.png "Sample05")

```console
ip netns
ip netns add testns02
ip link set guest-veth02 netns testns02
ip netns exec testns02 ip link show
ip netns exec testns02 /bin/bash
```

参考にしたサイト
----------------
- [ipコマンドとnetnsでお手軽なテストクライアント作成 - φ(・・*)ゞ ｳｰﾝ　カーネルとか弄ったりのメモ](http://kernhack.hatenablog.com/entry/2014/12/09/000827)
- [Network bridge (日本語) - ArchWiki](https://wiki.archlinux.org/index.php/Network_bridge_%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)
- [第2回　コンテナの仕組みとLinuxカーネルのコンテナ機能［1］名前空間とは？：LXCで学ぶコンテナ入門 －軽量仮想化環境を実現する技術｜gihyo.jp … 技術評論社](http://gihyo.jp/admin/serial/01/linux_containers/0002)
