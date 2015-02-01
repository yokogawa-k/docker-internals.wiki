# docker の使用例

## これは何？

docker がどういうものかを知ってもらうためのメモです。

daemontools はよく知ってるけど、docker についてあまり知らない人に**なんとなく**わかってもらうために daemontools の代わりに docker を使ったらどういう感じになるかを説明しています。

## 注意事項

- docker の使い方の極々一例です。
- 使い方の説明です。どのように実現されているかの説明ではありません。
- ディレクトリ構成は [DSAS](http://d.hatena.ne.jp/keyword/DSAS) に合わせています。
- 変なところとか、説明不足なところがあるかもしれませんが仕様です。
- 読者に疑問が発生すれば多分勝ちです（何が

## 説明の流れ

今回の例では memcached をセットアップして動かします。

daemontools や docker のセットアップはすでにされていることを前提とします。

- daemontools で構成した場合
  - パッケージのインストール
  - セットアップ方法
  - 実行方法
- docker で構成した場合
  - セットアップ方法
  - 実行方法

## daemontools で構成した場合

### パッケージのインストール

```console
# apt-get install memcached
```

### セットアップ方法

```console
# mkdir -pv /usr/klab/daemon/memcached/log/main
# vi /usr/klab/daemon/memcached/run
# vi /usr/klab/daemon/memcached/log/run
```

### 実行、停止

```console
# # 実行
# ln -snvf /usr/klab/daemon/memcached /service/
# # 停止
# svc -d /service/memcached
```

### ログの確認

```console
# tail /service/memcached/log/main/current | tain64local
```

## docker で構成した場合

手順書として `Dockerfile` を作る

```txt:Dockerfile
FROM debian:latest
MAINTAINER Kazuya Yokogawa "yokogawa-k@klab.ocm"

ENV DEBIAN_FRONTEND noninteractive
RUN apt-get update \
    && apt-get -y install memcached \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists

CMD /usr/bin/memcached -u root -vv
```        

### セットアップ方法

```console
$ docker build -t yokogawa/memcached ./
```

`Dockerfile` の CMD の前までが実行されて rootfs ができます。

### 実行、停止

```console
$ # 実行
$ docker run -d --name="memcached" yokogawa/memcached
$ # 停止
$ docker stop memcached
```

### ログの確認

```console
$ docker logs memcached
slab class   1: chunk size        96 perslab   10922
slab class   2: chunk size       120 perslab    8738
slab class   3: chunk size       152 perslab    6898
```

## 何が嬉しいか

- Dockerfile が手順書になる（github などで簡単に管理できる）
- ホストのLinuxディストリビューションに依存しない手順書が作れる

