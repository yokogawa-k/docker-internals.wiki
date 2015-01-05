NetworkNamespace を使う例
=========================

fixme は裏付けをとってないもの

NetworkNamespace って何？
-------------------------

Linux kernel 2.6.26 以降(fixme)追加されたネットワーク仮想化機能

lxc や docker で使われてる技術の一つ

### 以下のものが分離される(fixme)

- Network device
- ip address
- routing table
- filtering table
- port numver
- /proc/net
- etc..

### Namespace には以下のがある模様(fixme)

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

bridge 作成
-----------

![Smaple02.png](img/LinuxNetworkNamespace-Sample02.png "Sample02")

```console
# ip link add testbr type bridge
# ip link set testbr up
# # bridge に ip を振る意味はない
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
ip netns exec testns01 ip link set guest-veth01 up
ip netns exec testns01 ip addr add 192.168.1.22/24 dev guest-veth01
ip netns exec testns01 ip link show
```

### testns02 の作成

![Smaple05.png](img/LinuxNetworkNamespace-Sample05.png "Sample05")

```console
ip netns
ip netns add testns02
ip link set guest-veth02 netns testns02
ip netns exec testns02 ip link set guest-veth02 up
ip netns exec testns02 ip addr add 192.168.1.32/24 dev guest-veth02
ip netns exec testns02 ip link show
ip netns exec testns02 /bin/bash
ping 192.168.1.22
```

まくおさんを使った例
--------------------

テストで行うスクリプト

```bash
#!/bin/bash

BRIGDE_NAME="testbr"
# ip link add ${BRIGDE_NAME} type bridge
# ip link set ${BRIGDE_NAME} up
# ip addr add 192.168.1.1/24 dev ${BRIGDE_NAME}
for i in {1..20};do
  set -x
  NUM=$(printf "%02d" ${i})
  IPADDRESS=192.168.1.${i}2
  HOST_DEV=host-veth${NUM}
  GUEST_DEV=guest-veth${NUM}
  NS_NAME=testns${NUM}
  ip link add ${HOST_DEV} type veth peer name ${GUEST_DEV}
  ip link set dev ${HOST_DEV} master ${BRIGDE_NAME}
  ip link set ${HOST_DEV} up
  ip netns add ${NS_NAME}
  ip link set ${GUEST_DEV} netns ${NS_NAME}
  ip netns exec ${NS_NAME} ip addr add ${IPADDRESS}/24 dev ${GUEST_DEV}
  ip netns exec ${NS_NAME} ip link set ${GUEST_DEV} up
  ip netns exec ${NS_NAME} ip route add 224.0.0.0/24 dev ${GUEST_DEV}
  ip netns exec ${NS_NAME} /opt/local/app/makuosan/sbin/makuosan -b /opt/local/contents/ -U /opt/local/var/makuosan/makuo${NUM}.sock
  # debug:
  #  ip netns exec ${NS_NAME} /bin/bash
  set +x
done
```

結果

```
root@Ubuntu-14:~# ps aux|grep [m]akuo
root      6902  0.0  0.0  19020   940 ?        S     2014   0:48 /opt/local/app/makuosan/sbin/makuosan -b /opt/local/contents/ -U /opt/local/var/makuosan/makuo01.sock
root      6919  0.0  0.0  19020   952 ?        S     2014   0:47 /opt/local/app/makuosan/sbin/makuosan -b /opt/local/contents/ -U /opt/local/var/makuosan/makuo02.sock
root      6934  0.0  0.0  19020   948 ?        S     2014   0:47 /opt/local/app/makuosan/sbin/makuosan -b /opt/local/contents/ -U /opt/local/var/makuosan/makuo03.sock
root      6951  0.0  0.0  19020   952 ?        S     2014   0:47 /opt/local/app/makuosan/sbin/makuosan -b /opt/local/contents/ -U /opt/local/var/makuosan/makuo04.sock
root      6967  0.0  0.0  19020   956 ?        S     2014   0:47 /opt/local/app/makuosan/sbin/makuosan -b /opt/local/contents/ -U /opt/local/var/makuosan/makuo05.sock
root      6983  0.0  0.0  19020   956 ?        S     2014   0:47 /opt/local/app/makuosan/sbin/makuosan -b /opt/local/contents/ -U /opt/local/var/makuosan/makuo06.sock
root      6998  0.0  0.0  19020   948 ?        S     2014   0:47 /opt/local/app/makuosan/sbin/makuosan -b /opt/local/contents/ -U /opt/local/var/makuosan/makuo07.sock
root      7015  0.0  0.0  19020   952 ?        S     2014   0:47 /opt/local/app/makuosan/sbin/makuosan -b /opt/local/contents/ -U /opt/local/var/makuosan/makuo08.sock
root      7031  0.0  0.0  19020   956 ?        S     2014   0:47 /opt/local/app/makuosan/sbin/makuosan -b /opt/local/contents/ -U /opt/local/var/makuosan/makuo09.sock
root      7046  0.0  0.0  19020   948 ?        S     2014   0:47 /opt/local/app/makuosan/sbin/makuosan -b /opt/local/contents/ -U /opt/local/var/makuosan/makuo10.sock
root      7063  0.0  0.0  19020   952 ?        S     2014   0:48 /opt/local/app/makuosan/sbin/makuosan -b /opt/local/contents/ -U /opt/local/var/makuosan/makuo11.sock
root      7078  0.0  0.0  19020   956 ?        S     2014   0:47 /opt/local/app/makuosan/sbin/makuosan -b /opt/local/contents/ -U /opt/local/var/makuosan/makuo12.sock
root      7094  0.0  0.0  19020   952 ?        S     2014   0:47 /opt/local/app/makuosan/sbin/makuosan -b /opt/local/contents/ -U /opt/local/var/makuosan/makuo13.sock
root      7110  0.0  0.0  19020   956 ?        S     2014   0:47 /opt/local/app/makuosan/sbin/makuosan -b /opt/local/contents/ -U /opt/local/var/makuosan/makuo14.sock
root      7127  0.0  0.0  19020   952 ?        S     2014   0:49 /opt/local/app/makuosan/sbin/makuosan -b /opt/local/contents/ -U /opt/local/var/makuosan/makuo15.sock
root      7142  0.0  0.0  19020   948 ?        S     2014   0:47 /opt/local/app/makuosan/sbin/makuosan -b /opt/local/contents/ -U /opt/local/var/makuosan/makuo16.sock
root      7159  0.0  0.0  19020   952 ?        S     2014   0:47 /opt/local/app/makuosan/sbin/makuosan -b /opt/local/contents/ -U /opt/local/var/makuosan/makuo17.sock
root      7175  0.0  0.0  19020   956 ?        S     2014   0:47 /opt/local/app/makuosan/sbin/makuosan -b /opt/local/contents/ -U /opt/local/var/makuosan/makuo18.sock
root      7191  0.0  0.0  19020   956 ?        S     2014   0:47 /opt/local/app/makuosan/sbin/makuosan -b /opt/local/contents/ -U /opt/local/var/makuosan/makuo19.sock
root      7205  0.0  0.0  19020   960 ?        S     2014   0:47 /opt/local/app/makuosan/sbin/makuosan -b /opt/local/contents/ -U /opt/local/var/makuosan/makuo20.sock

root@Ubuntu-14:~# /opt/local/app/makuosan/bin/msync -c unix:/opt/local/var/makuosan/makuo20.sock --members
Ubuntu-14 192.168.1.102 (Ver1.3.6)
Ubuntu-14 192.168.1.82  (Ver1.3.6)
Ubuntu-14 192.168.1.62  (Ver1.3.6)
Ubuntu-14 192.168.1.132 (Ver1.3.6)
Ubuntu-14 192.168.1.92  (Ver1.3.6)
Ubuntu-14 192.168.1.182 (Ver1.3.6)
Ubuntu-14 192.168.1.142 (Ver1.3.6)
Ubuntu-14 192.168.1.112 (Ver1.3.6)
Ubuntu-14 192.168.1.72  (Ver1.3.6)
Ubuntu-14 192.168.1.172 (Ver1.3.6)
Ubuntu-14 192.168.1.162 (Ver1.3.6)
Ubuntu-14 192.168.1.192 (Ver1.3.6)
Ubuntu-14 192.168.1.152 (Ver1.3.6)
Ubuntu-14 192.168.1.122 (Ver1.3.6)
Ubuntu-14 192.168.1.52  (Ver1.3.6)
Ubuntu-14 192.168.1.12  (Ver1.3.6)
Ubuntu-14 192.168.1.32  (Ver1.3.6)
Ubuntu-14 192.168.1.42  (Ver1.3.6)
Ubuntu-14 192.168.1.22  (Ver1.3.6)
Total: 19 members

```

参考にしたサイト
----------------
- [ipコマンドとnetnsでお手軽なテストクライアント作成 - φ(・・*)ゞ ｳｰﾝ　カーネルとか弄ったりのメモ](http://kernhack.hatenablog.com/entry/2014/12/09/000827)
- [Network bridge (日本語) - ArchWiki](https://wiki.archlinux.org/index.php/Network_bridge_%28%E6%97%A5%E6%9C%AC%E8%AA%9E%29)
- [第2回　コンテナの仕組みとLinuxカーネルのコンテナ機能［1］名前空間とは？：LXCで学ぶコンテナ入門 －軽量仮想化環境を実現する技術｜gihyo.jp … 技術評論社](http://gihyo.jp/admin/serial/01/linux_containers/0002)
