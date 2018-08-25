## [newlib](https://sourceware.org/newlib/)対応

[techno/newlib-xv6](https://github.com/techno/newlib-xv6)を使わせてもらって、xv6でnewlibを使えるようにする

### newlib-xv6の導入

- コンパイラの問題

  xv6は32ビット版Ubuntuで構築していたので、そのgccでコンパイルしたが、`newlib-xv6/newlib/libc/machine/i386/memchr.S`で、pushとpopのオペレーションサフィックスが不正というエラーが発生。targetディレクトリに64というディレクトリが作成され、そこに64ビットモードで作成しているようだった。

  [Newlib for xv6](https://github.com/techno/newlib-xv6/blob/xv6/README-xv6.md)にgcc-multilibの32ビットモードではだめで、32ビットコンパイラが必要とあるが、32ビット版Ubuntuのgccもこれに該当するようだ。

  32ビット版Ubuntuに32ビット専用gccを用意するのも何なので、macに32ビットgccを用意した（用意した環境がすでにあった）。

- コンパイル

  32ビットgccではコンパイル例通りで問題なかった。

  ```bash
$ cd newlib-xv6
$ ./configure --target=i386-elf-xv6 \
CC_FOR_TARGET=i386-jos-elf-gcc AS_FOR_TARGET=i386-jos-elf-as LD_FOR_TARGET=i386-jos-elf-ld \
AR_FOR_TARGET=i386-jos-elf-ar RANLIB_FOR_TARGET=i386-jos-elf-ranlib
$ sudo make install
  ```

### xv6のMakefileの編集

起動して稼働確認するために、とりあえず、_init, _sh, _ls, _catをnewlib対応に変更、残りのユーザプログラムは保留。

[変更分](https://github.com/zuki/xv6-public/commit/541adf958bc1c3d88ddd40ee0cdef8cf7cc29837#diff-b67911656ef5d18c4ae36cb6741b7965)。とりあえず意図通りの結果になっているが、もっときれいな方法があるだろう。makeは勉強したことがないのでよくわからない。

### xv6のファイル容量制限の問題

xv6の1ファイルの上限は71,680バイトに制限されている。newlibをスタティックリンクするとこれを超えてしまう。どうするか問題。newlib-xv6の作者の方が以下の2つ解決法を示されている。

1. カーネルにバイナリをスタティックリンクして、exec()を変更する。
2. xv6ファイルシステムを変更する。

宿題ですでに実装していたので、2の方法を採用した。宿題では`fs.c`の`bmap()`を変更したのだが、初期ファイルシステムイメージを作成する`mkfs.c`にも同様な変更が必要であった。

### ユーザプログラムの変更

`ULIB`で定義されている関数をnewlibに置き換える。[`ls.c`の例](https://github.com/zuki/xv6-public/commit/541adf958bc1c3d88ddd40ee0cdef8cf7cc29837#diff-997af96ba91fd11a17f5f4b39d0ea687)。`ULIB`で定義されている`stat()`関数の扱いだけ(`stat.h`の扱いを含む)、まだ良くわからない。この関数は`ls.c`でしか使用されていなかったので名前を変えて`ls.c`に移動させることで、とりあえず回避している。

ヘッダファイルは`types.h`以外は標準ヘッダで置き換える("user.h"は<unistd.h>で置き換える)。



