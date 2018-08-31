## [newlib](https://sourceware.org/newlib/)対応

[techno/newlib-xv6](https://github.com/techno/newlib-xv6)を使わせてもらって、xv6でnewlibを使えるようにする

### newlib-xv6の導入

- コンパイラの問題

  xv6は32ビット版Ubuntuで構築していたので、そのgccでコンパイルしたが、`newlib-xv6/newlib/libc/machine/i386/memchr.S`で、pushとpopのオペレーションサフィックスが不正というエラーが発生。targetディレクトリに64というディレクトリが作成され、そこに64ビットモードを作成するが、このアセンブリコードは32ビット用に作成されているため、オペレーションサフィックスが64ビット版push, popには合わないためだと思われる。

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

[変更分](https://github.com/zuki/xv6-public/commit/541adf958bc1c3d88ddd40ee0cdef8cf7cc29837#diff-b67911656ef5d18c4ae36cb6741b7965)。とりあえず意図通りの結果になっているが、もっときれいな方法があるだろう。

### xv6のファイル容量制限の問題

xv6の1ファイルの上限は71,680バイトに制限されている。newlibをスタティックリンクするとこれを超えてしまう。どうするか問題。newlib-xv6の作者の方が以下の2つ解決法を示されている。

1. カーネルにバイナリをスタティックリンクして、exec()を変更する。
2. xv6ファイルシステムを変更する。

宿題ですでに実装していたので、2の方法を採用した。宿題では`fs.c`の`bmap()`を変更したのだが、初期ファイルシステムイメージを作成する`mkfs.c`にも同様な変更が必要であった。

### ユーザプログラムの変更

`ULIB`で定義されている関数をnewlibに置き換える。[`ls.c`の例](https://github.com/zuki/xv6-public/commit/541adf958bc1c3d88ddd40ee0cdef8cf7cc29837#diff-997af96ba91fd11a17f5f4b39d0ea687)。`ULIB`で定義されている`stat()`関数の扱いだけ(`stat.h`の扱いを含む)、まだ良くわからない。この関数は`ls.c`でしか使用されていなかったので名前を変えて`ls.c`に移動させることで、とりあえず回避している。

ヘッダファイルは`types.h`以外は標準ヘッダで置き換える("user.h"は<unistd.h>で置き換える)。

### xv6基本コマンドを戻す

newlibをスタティックリンクしたファイルは、execの読み込みに時間がかかるせいか、やはり遅かった。そのため、xv6のULIBで対応できるxv6基本コマンドはnewlibを使わない元の状態に戻した。

これを実現するために、ULIBを使うプログラムとnewlibを使うプログラムをMakefile内で分けて定義した。また、定義の分割方法がわかったので、ユーザプログラムの生成規則を少し変更した。

```bash
# user library made from *.c
KSOBJS = swtch.o trapasm.o vectors.o

# kernel objects made from *.c
KCOBJS = $(filter-out $(KSOBJS),$(KOBJS))

# user library objects
ULIB = ulib.o usys.o printf.o umalloc.o

# user library made from *.c
UCLIB = $(filter-out usys.o,$(ULIB))

# user objects using user library
UPROGS=\
	init.o\
	sh.o\
	ls.o\

# user objects using newlib library
LPROGS =\
  prog1.o\

UPROGS_NAMES = $(basename $(UPROGS))
LPROGS_NAMES = $(basename $(LPROGS))
OBJS_FROMC = $(KCOBJS) $(UCLIB) $(UPROGS)

$(UPROGS_NAMES): %: %.o $(ULIB)
	$(LD) $(LDFLAGS) -N -e main -Ttext 0 -o $@ $^

$(LPROGS_NAMES): %: %.o
	$(LD) $(LDFLAGS) -N -e main -Ttext 0 -o $@ $< -L. ulib.o -L$(NEWLIB_LIB) -lc -lm -lnosys

$(KSOBJS) usys.o uthread_switch.o: %.o: %.S
	$(CC) -c $(CFLAGS) $< -o $@

$(UPROGS_NAMES): %.o: %.c
	$(CC) -c $(CFLAGS) $< -o $@

$(LPROGS_OBJS): %.o: %.c
	$(CC) -c $(CFLAGS) $(USER_CFLAGS) -I$(NEWLIB_INCLUDE) $< -o $@
```

`mkfs.c`も変更。ユーザプログラムの先頭の下線を除去したため。

```diff
diff --git a/mkfs.c b/mkfs.c
index bd4f598..1cd0975 100644
--- a/mkfs.c
+++ b/mkfs.c
@@ -140,9 +140,11 @@ main(int argc, char *argv[])
     // The binaries are named _rm, _cat, etc. to keep the
     // build operating system from trying to execute them
     // in place of system binaries like rm and cat.
+    /*
     if(argv[i][0] == '_')
       ++argv[i];
-
+    */
+
     inum = ialloc(T_FILE);

     bzero(&de, sizeof(de));
```

[newlib使用時](newlib.png)

[ulib使用時](ulib.png)






