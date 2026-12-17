+++
title = "もっと学ぶ静岡大学学生証"
create = "2026-12-18T00:00:00+09:00"
update = ""
license = "なし"
+++

# もっと学ぶ 静岡大学学生証

> [!TIP]
> この記事は[ITソルーション室 Advent Calendar 2026](https://adventar.org/calendars/13472) 18日目のために執筆されました。

> [!IMPORTANT]
> この記事は[やさしく学ぶ 静岡大学学生証](https://qiita.com/pf_packet/items/9a50d9f3b1f478930b02)を参考にしています。
> また、その記事を読んでいることを前提としています。まだお読みでない方は先にお願いします。

[とりあえず中身が知りたい方](#学生証の中身)

<details><summary>目次</summary>

## 目次

- [もっと学ぶ 静岡大学学生証](#もっと学ぶ-静岡大学学生証)
  - [目次](#目次)
  - [学生証はどうやって読むのか](#学生証はどうやって読むのか)
  - [セキュリティー](#セキュリティー)
  - [学生証の中身](#学生証の中身)
    - [システム `0x048B`](#システム-0x048b)
      - [サービス `0x010B`](#サービス-0x010b)
      - [サービス `0x200B`](#サービス-0x200b)
      - [サービス `0x300B`](#サービス-0x300b)
    - [システム `0xFE00`](#システム-0xfe00)
      - [サービス `0x1A8B`](#サービス-0x1a8b)
      - [サービス `0x50CB`](#サービス-0x50cb)
      - [サービス `0x50CF`](#サービス-0x50cf)
      - [サービス `0x50D7`](#サービス-0x50d7)
    - [変数まとめ](#変数まとめ)
  - [まとめ](#まとめ)

</details>

## 学生証はどうやって読むのか

ご存知の通り Felica

今までは[nfcpy](https://github.com/nfcpy/nfcpy)が主に Felica の解析に使われていましたが、[felica-rs](https://github.com/soltia48/felica-rs)の登場により Python だけでなく Rust でも解析・エミュレーションが行えるようになりました。

以下のプログラムは私が動作を確認しています。(Ubuntu 26.04 / RC-S380/S)

<details><summary>Pythonでのプログラムと実行例</summary>

```py
import nfc

def on_connect(tag):
    dump = tag.dump()
    for line in dump:
        print(line)
    return True

def main():
    clf = nfc.ContactlessFrontend('usb')

    try:
        clf.connect(rdwr={'on-connect': on_connect})
    finally:
        clf.close()

if __name__ == '__main__':
    main()
```

```bash
user@localhost:~/tmp/card$ python3 -m venv .venv
user@localhost:~/tmp/card$ source .venv/bin/activate
(.venv) user@localhost:~/tmp/card$ python -m pip install --upgrade pip
(.venv) user@localhost:~/tmp/card$ python -m pip install nfcpy==1.0.4
(.venv) user@localhost:~/tmp/card$ python ./dump.py
$ python nfc_dump.py # 出力は一部非表示にしています
System 048B (unknown)
Area 0000--FFFE
  Area 0100--01FF
    Random Service 4: write with key & read w/o key (0x0108 0x010B)
     0000: 30 4d 53 56 53 30 31 30 30 30 30 30 30 30 30 30 |0MSVS01000000000|
     0001: 30 30 30 31 ** ** ** ** ** ** ** ** 30 30 30 30 |0001********0000|
     0002: 30 30 30 30 30 30 30 30 30 30 30 30 30 30 30 30 |0000000000000000|
    Area 2000--2FFF
    Random Service 128: write with key & read w/o key (0x2008 0x200B)
     0000: 31 ** ** ** ** ** ** ** ** 30 ** 30 30 30 30 30 |1********0*00000|
     0001: ** ** ** ** ** ** ** ** ** ** ** ** ** ** ** ** |****************|
    Area 3000--3FFF
    Random Service 192: write with key & read w/o key (0x3008 0x300B)
     0000: 30 30 30 30 30 30 30 30 30 30 30 ** 30 30 30 30 |00000000000*0000|
     0001: ** ** ** ** ** ** ** ** ** ** ** ** ** ** ** ** |****************|
System FE00 (Common Area)
Area 0000--FFFE
  Area 1A80--1AFF
    Area 1A81--1AFF
      Random Service 106: write with key & read w/o key (0x1A88 0x1A8B)
       0000: 30 31 ** ** ** ** ** ** ** ** 00 00 00 00 ** 31 |01********....*1|
       0001: ** ** ** ** ** ** ** ** ** ** ** ** ** ** ** ** |****************|
       0002: 32 32 30 31 30 30 34 32 ** ** ** ** ** ** ** ** |22010042********|
       0003: ** ** ** ** ** ** ** ** ** ** ** ** ** ** ** ** |****************|
      Area 50C0--50FF
      Area 50C1--50FF
        Random Service 323: write with key & read w/o key (0x50C8 0x50CB)
         0000: ** ** ** ** ** ** 04 00 00 00 00 00 00 00 00 00 |******..........|
         0001: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 |................|
         *     00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 |................|
         0005: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 |................|
        Cyclic Service 323: write with key & read w/o key (0x50CC 0x50CF)
         0000: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 |................|
         *     00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 |................|
         0009: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 |................|
        Purse Service 323: direct with key & decrement with key & read w/o key (0x50D0 0x50D4 0x50D7)
         0000: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 |................|
```

</details>

<details><summary>Rustでのプログラムと実行例</summary>

```bash
user@localhost:~/tmp$ git clone https://github.com/soltia48/felica-rs.git
user@localhost:~/tmp$ cd felica-rs/
user@localhost:~/tmp/felica-rs$ cargo run --example dump # 出力は一部非表示にしています
(略)
   Compiling felica v1.0.6 (/home/user/tmp/felica-rs)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 6.18s
     Running `target/debug/examples/dump`

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  FeliCa Card Dump
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
  Reader      SONY RC-S380/S (NFC Port-100 v0.06)
  Data rate   424F (424 kbps)
  Systems     2

▐ System 0x048B
──────────────────────────────────────────────────────────────────
  IDm         ****************
  PMm         033242828247AAFF
  System key  key[AES 0x0001 DES 0x0001]

  Structure
  └─ Area 0x0000 (max service 0xFFFE)  key[AES 0x0001 DES 0x0001]
     ├─ Area 0x0100 (max service 0x01FF)  key[AES 0x0001 DES 0x0001]
     │  └─ Service group 0x0004 (2 services)
     │     ├─ Service 0x0108 [auth] Random read/write with key  key[AES 0x0001 DES 0x0001]
     │     ├─ Service 0x010B [open] Random read-only without key  key[AES 0x0000 DES 0x0000]
     │     └─ data (3 blocks)
     │          0 │ 30 4D 53 56 53 30 31 30  30 30 30 30 30 30 30 30 │ 0MSVS01000000000
     │          1 │ 30 30 30 31 ** ** ** **  ** ** ** ** 30 30 30 30 │ 0001********0000
     │          2 │ 30 30 30 30 30 30 30 30  30 30 30 30 30 30 30 30 │ 0000000000000000
     ├─ Area 0x2000 (max service 0x2FFF)  key[AES 0x0001 DES 0x0001]
     │  └─ Service group 0x0080 (2 services)
     │     ├─ Service 0x2008 [auth] Random read/write with key  key[AES 0x0001 DES 0x0001]
     │     ├─ Service 0x200B [open] Random read-only without key  key[AES 0x0000 DES 0x0000]
     │     └─ data (2 blocks)
     │          0 │ 31 ** ** ** ** ** ** **  ** 30 ** 30 30 30 30 30 │ 1********0*00000
     │          1 │ ** ** ** ** ** ** ** **  ** ** ** ** ** ** ** ** │ ****************
     └─ Area 0x3000 (max service 0x3FFF)  key[AES 0x0001 DES 0x0001]
        └─ Service group 0x00C0 (2 services)
           ├─ Service 0x3008 [auth] Random read/write with key  key[AES 0x0001 DES 0x0001]
           ├─ Service 0x300B [open] Random read-only without key  key[AES 0x0000 DES 0x0000]
           └─ data (2 blocks)
                0 │ 30 30 30 30 30 30 30 30  30 30 30 ** 30 30 30 30 │ 00000000000*0000
                1 │ ** ** ** ** ** ** ** **  ** ** ** ** ** ** ** ** │ ****************

▐ System 0xFE00  —  共通領域 (Edy / nanaco / WAON / QUICPay など)
──────────────────────────────────────────────────────────────────
  IDm         ****************
  PMm         033242828247AAFF
  System key  key[AES 0x0000 DES 0x0000]

  Structure
  └─ Area 0x0000 (max service 0xFFFE)  key[AES 0x0000 DES 0x0000]
     ├─ Area 0x1A80 (max service 0x1AFF)  key[AES 0x0000 DES 0x0000]
     │  └─ Area 0x1A81 (max service 0x1AFF)  key[AES 0x0000 DES 0x0000]
     │     └─ Service group 0x006A (2 services)
     │        ├─ Service 0x1A88 [auth] Random read/write with key  key[AES 0x6122 DES 0x6122]
     │        ├─ Service 0x1A8B [open] Random read-only without key  key[AES 0x0000 DES 0x0000]
     │        └─ data (4 blocks)
     │             0 │ 30 31 ** ** ** ** ** **  ** ** 00 00 00 00 ** 31 │ 01********....*1
     │             1 │ ** ** ** ** ** ** ** **  ** ** ** ** ** ** ** ** │ ****************
     │             2 │ 32 32 30 31 30 30 34 32  ** ** ** ** ** ** ** ** │ 22010042********
     │             3 │ ** ** ** ** ** ** ** **  ** ** ** ** ** ** ** ** │ ****************
     └─ Area 0x50C0 (max service 0x50FF)  key[DES 0x0000]
        └─ Area 0x50C1 (max service 0x50FF)  key[DES 0x0000]
           └─ Service group 0x0143 (7 services)
              ├─ Service 0x50C8 [auth] Random read/write with key  key[DES 0x0001]
              ├─ Service 0x50CB [open] Random read-only without key  key[DES 0x0000]
              ├─ Service 0x50CC [auth] Cyclic read/write with key  key[DES 0x0001]
              ├─ Service 0x50CF [open] Cyclic read-only without key  key[DES 0x0000]
              ├─ Service 0x50D0 [auth] Purse direct with key  key[DES 0x0001]
              ├─ Service 0x50D4 [auth] Purse decrement with key  key[DES 0x0001]
              ├─ Service 0x50D7 [open] Purse read-only without key  key[DES 0x0000]
              └─ data (6 blocks)
                   0 │ ** ** ** ** ** ** 04 00  00 00 00 00 00 00 00 00 │ ******..........
                   1 │ 00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00 │ ................
                   2 │ 00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00 │ ................
                   3 │ 00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00 │ ................
                   4 │ 00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00 │ ................
                   5 │ 00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00 │ ................
```

</details>

## セキュリティー

元の記事にもこの項目があったので書いてみると、悪用は不可能ではないといったところです。カード自体を見なくても学籍番号や静大 ID、名前、生協組合員番号を読み取ることができます。(学生証の券面には最近は静大 ID は書かれてないですし。)

また、どの領域も鍵を用いないと書き込みはできないですが読み取りは全部できます。学生証を用いた認証や購入などに鍵を用いない読み取りのみで行われていると偽装が非常に容易です。

学生証を放置したとなるとそれは放置した側が悪いですが独自の学生証認証機構を作りましたと言ってデータを盗むこともできてしまいます。

過去には何か学生証で問題も起きているらしい...

## 学生証の中身

データはすべて Shift JIS です(`0`=0x30、`ｱ`=0xB1)。

ただし変数は大文字英字で、null 文字(0x00)は`.`で書いています。

2023 年度入学と 2026 年度入学のみを確認しています。差異のある部分は参考程度にしてください。

### システム `0x048B`

静大 ID が書き込まれていることなどから大学使用領域と推測される。

#### サービス `0x010B`

|Block|Data|備考|
|:--:|:--:|--|
|0|`0MSVS01000000000`|固定値|
|1|`0001AAAAAAAA0000`|A: 学籍番号|
|2|`0000000000000000`| |

#### サービス `0x200B`

|Block|Data|備考|
|:--:|:--:|--|
|0|`1AAAAAAAA0B00000`|B: 発行回数|
|1|`CCCCCCCCDDDDDDDD`|C: 特定の日付、D: 静大ID|

- 発行回数は初期を 1 として一度再発行(紛失)すると 2 となる。
- 日付は発行年度(入学年度もしくは紛失後再発行を受けたとき)の 6 年後の 3 月 30 日(2021xxxx 発行→20270330)

#### サービス `0x300B`

|Block|Data|備考|
|:--:|:--:|--|
|0|`00000000000B0000`| |
|1|`CCCCCCCCEEEEEEEE`|E: 下記|

- E は入学年度により異なる
  - 2023 年度入学の場合は静大 ID
  - 2026 年度入学の場合は学籍番号

### システム `0xFE00`

大学生協の組合員番号の記載や他のかたの解析より大学生協使用領域と推測される。

#### サービス `0x1A8B`

|Block|Data|備考|
|:--:|:--:|--|
|0|`01AAAAAAAA....B1`| |
|1|`FFFFFFFFFFFFFFFF`|F: 名前|
|2|`22010042GGGGGGGG`|G: 入学日|
|3|`CCCCCCCCHHHHHHHH`|H: `a1317001`?|

- 名前は半角カタカナで姓と名の間には半角スペース(` `, 0x20)、余白は null 文字(0x00)。
- 入学日は入学年度の 4 月 1 日(留学生を調べていないためそこはわからない)。
- H はほとんどの人が`a1317001`だったが異なる人もいた(その人はここに記載したサービス以外にも領域が存在するなど不思議な点が多かった)。

#### サービス `0x50CB`

|Block|Data|備考|
|:--:|:--:|--|
|0|`IIIIII*.........`|I: 組合員番号、\*: 0x04|
|1|`................`| |
|2|`................`| |
|3|`................`| |
|4|`................`| |
|5|`................`| |

- 組合員番号は大学生活協同組合の組合員番号。ここだけ 16 進そのままである。
  - 例えば 0123456789AB の場合は 0x01 0x23 0x45 0x67 0x89 0xAB となる。
- [大学生協 Felica の仕様](https://gist.github.com/oboenikui/ee9fb0cb07a6690c410b872f64345120)では他の領域にもデータが存在するが静大生協では決済処理をオンラインに移行済みのためデータがない。ただし移行は最近のため数年前までは使用されていたかもしれない。

#### サービス `0x50CF`

Cyclic サービス

|Block|Data|備考|
|:--:|:--:|--|
|0|`................`| |
|1|`................`| |
|2|`................`| |
|3|`................`| |
|4|`................`| |
|5|`................`| |
|6|`................`| |
|7|`................`| |
|8|`................`| |
|9|`................`| |

- サービス `0x50CB`と同様

#### サービス `0x50D7`

Purse サービス

|Block|Data|備考|
|:--:|:--:|:--:|
|0|`................`| |

- サービス `0x50CB`と同様

### 変数まとめ

|変数名|サイズ(Byte)|中身|
|:--:|:--:|--|
|A|8|学籍番号|
|B|1|発行回数|
|C|8|[特定の日付](#サービス-0x200b)|
|D|8|静大ID|
|E|8|[静大IDもしくは学籍番号](#サービス-0x300b)|
|F|最大16|名前|
|G|8|入学日|
|H|8|a1317001?|

## まとめ

学生証の中身をほぼ全て出しました。残念ながら自由に書き込める領域は存在しませんでしたがこれだけ知れたので満足です。

解析・利用するなら怒られない程度にね...?
