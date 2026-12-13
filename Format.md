[[Home]] > [[Matroska 形式|Format]]

# Matroska 形式

Matroska (mkv) と WebM のファイルが、どんな部品でどう並んでいるかを、段階を追って説明します。
はじめての人は「レベル 1」から、形式を知っていて IO_Matroska で読みたい人は「レベル 3」から読んでください。
IO_Matroska での読み方は [[設計|Design]]、[[利用方|Usage]]、[[サンプル一覧|Samples]] にあります。

| レベル | 対象 | 内容 |
|---|---|---|
| 1. 入門 | mkv や WebM を使ったことがある人 | Matroska とは何か、全体の形 |
| 2. 基礎 | バイナリを読んでみたい人 | EBML の要素、VINT、実際のバイト列 |
| 3. 詳細 | パーサを書く・直す人 | 主な要素、ID の範囲と予約値、特別な値、Segment の中の位置、SimpleBlock とフラグ、レーシング、時刻の単位、版、列挙値、要素 ID の全一覧 (273 個) |
| 4. 実務 | 実際のファイルを扱う人 | 読む手順、サイズ不明の要素、CRC-32、編集、推奨される配置、コーデックごとの決まりと CodecID の全一覧、落とし穴、実装の癖と脆弱性、仕様の誤植・食い違い、安全、道具、うんちく |

例には IO_Matroska の `test/` にあるファイルを使います。`test/vp8-opus.webm` は ffmpeg で作った 1 秒の WebM (VP8 64x48、Opus 48kHz) で、6890 バイトです。

# レベル 1: 入門

## Matroska とは

Matroska は、映像・音声・字幕などをまとめて 1 つのファイルに入れる入れ物 (コンテナ) の形式です。2002 年 12 月に Steve Lhomme らが始め、名前はロシアの入れ子人形マトリョーシカから来ています。
仕様は IETF で標準になっていて、土台の EBML が RFC 8794 (2020 年 7 月)、Matroska 自体が RFC 9559 (2024 年 10 月) です。

> **うんちく: 名前と生まれ**
> 2002 年 12 月 7 日、ChristianHJW が Xiph.org の advocacy メーリングリストで Matroska を発表しました。同じ日に Steve Lhomme が flac-dev で補足していて、matroska は matrioshka (マトリョーシカ) を縮めたもの、発案は Lhomme、ロシア語の名前は Frank Klemm が出したものだそうです。IFF の形式と同じように Matroska の要素が Matroska の要素を含む、というのが名前の意味だと説明しています。

| ファイル | 中身 |
|---|---|
| `.mkv` | 映像 (音声・字幕・チャプター・添付ファイルも入れられる) |
| `.mka` | 音声だけ |
| `.mks` | 字幕だけ |
| `.webm` | Matroska の決まりを絞った WebM。映像は VP8・VP9・AV1、音声は Vorbis・Opus だけ |

WebM は 2010 年に、ブラウザで使える動画の形式として発表されました。ファイルの形は Matroska と同じで、EBML ヘッダの DocType が `webm` になっている点と、使える要素やコーデックが絞られている点が違います。

## 全体の形

Matroska のファイルは、**要素** の入れ子です。どの要素も「ID、大きさ、中身」の形で、中身に別の要素を並べられます (XML のタグに似ています)。

![WebM ファイルの全体像](https://raw.githubusercontent.com/wiki/yoya/IO_Matroska/images/mkv-overview.svg)

1. **EBML ヘッダ**: この形式の名前 (DocType) と版。
2. **Segment**: それ以外の全部。中に次の要素が並びます。
   - **SeekHead**: 目次。ほかの要素がどこにあるか。
   - **Info**: 時間の単位、長さ、題名。
   - **Tracks**: トラック (映像・音声・字幕) ごとのコーデックや大きさ。
   - **Cluster**: 映像や音声のデータ。時刻の近いデータをまとめたもので、たくさん並びます。
   - **Cues**: 索引。時刻からその Cluster の位置を引けます。
   - **Chapters**、**Attachments**、**Tags**: チャプター、添付ファイル (フォントなど)、タグ。

# レベル 2: 基礎

## 要素は「ID、データサイズ、データ」

![EBML の要素と VINT](https://raw.githubusercontent.com/wiki/yoya/IO_Matroska/images/mkv-element.svg)

ID とデータサイズは、どちらも **VINT** (可変長の整数) で書きます。VINT は、最初のバイトの先頭の 0 の数 + 1 が全体のバイト数で、最初の 1 (マーカー) より後のビットが値です。

| 先頭のビット | バイト数 | 値のビット数 |
|---|---|---|
| `1xxxxxxx` | 1 | 7 |
| `01xxxxxx` | 2 | 14 |
| `001xxxxx` | 3 | 21 |
| `0001xxxx` | 4 | 28 |
| `00000001` | 8 | 56 |

- **要素 ID** は、マーカーのビットも含めたバイト列を ID として使います (EBML ヘッダなら `1A 45 DF A3`)。よく出てくる小さな要素 (SimpleBlock の `A3` など) には 1 バイトの ID、Segment の直下の大きな要素には 4 バイトの ID が使われています。
- **データサイズ** はマーカーを除いた値です。値のビットがすべて 1 のときは「サイズ不明」を表します (レベル 4)。
- データサイズを必要より長いバイト数で書いてもかまいません。後で書き換えるつもりの要素では、ffmpeg などがわざと 8 バイトで書きます。

数はビッグエンディアン (上の桁のバイトが先) です。

## 値の型

| 型 | 中身 |
|---|---|
| master | 子要素の並び |
| uinteger / integer | 0〜8 バイトの符号無し / 符号付き整数 |
| float | 0, 4, 8 バイトの浮動小数点数 |
| string / utf-8 | ASCII / UTF-8 の文字列。後ろを NUL で埋めてもよい |
| date | 2001-01-01T00:00:00 UTC からのナノ秒 (0 か 8 バイトの符号付き整数) |
| binary | バイト列 |

要素の型は ID ごとに決まっていて、ファイルの中には書かれません。知らない ID の要素は、データサイズを見て読み飛ばせます。

## 実際のバイト列

`vp8-opus.webm` を `xxd` で見ると、先頭はこうなっています。

```
00000000: 1a45 dfa3 9f42 8681 0142 f781 0142 f281  .E...B...B...B..
00000010: 0442 f381 0842 8284 7765 626d 4287 8104  .B...B..webmB...
00000020: 4285 8102 1853 8067 0100 0000 0000 1aba  B....S.g........
00000030: 114d 9b74 ba4d bb8b 53ab 8415 49a9 6653  .M.t.M..S...I.fS
```

- `1a 45 df a3` が EBML ヘッダの ID、`9f` がデータサイズ (1 バイトの VINT、値 31) です。
- その中の `42 86 81 01` は EBMLVersion (ID `42 86`、サイズ 1、値 1)、`42 82 84 77 65 62 6d` は DocType (サイズ 4、`webm`) です。
- 36 (0x24) バイト目の `18 53 80 67` が Segment の ID で、`01 00 00 00 00 00 1a ba` が 8 バイトのデータサイズ (6842) です。
- 48 (0x30) バイト目から SeekHead (`11 4d 9b 74`、サイズ `ba` = 58) が始まります。

## IO_Matroska で見る

`sample/matroskadump.php` は要素木を表示します ([[サンプル一覧|Samples]] の matroskadump.php)。master 要素には位置 (`offset`) とデータサイズ (`size`) を、値の要素には値を出します。

```
% php sample/matroskadump.php -f test/vp8-opus.webm
EBML(0x1A45DFA3) offset:0 size:31
    EBMLVersion(0x4286): 1
    EBMLReadVersion(0x42F7): 1
    EBMLMaxIDLength(0x42F2): 4
    EBMLMaxSizeLength(0x42F3): 8
    DocType(0x4282): webm
    DocTypeVersion(0x4287): 4
    DocTypeReadVersion(0x4285): 2
Segment(0x18538067) offset:36 size:6842
    SeekHead(0x114D9B74) offset:48 size:58
        Seek(0x4DBB) offset:53 size:11
            SeekID(0x53AB): 0x1549A966 (Info)
            SeekPosition(0x53AC): 161
(中略)
    Info(0x1549A966) offset:209 size:67
        TimestampScale(0x2AD7B1): 1000000
        Title(0x7BA9): IO_Matroska test
        MuxingApp(0x4D80): Lavf63.1.102
        WritingApp(0x5741): Lavf63.1.102
        Duration(0x4489): 1008.0
(中略)
    Cluster(0x1F43B675) offset:704 size:6158
        Timestamp(0xE7): 0
        SimpleBlock(0xA3): track:2 timecode:0 keyframe frame:69
        SimpleBlock(0xA3): track:1 timecode:0 keyframe frame:1109
(以下略)
```

# レベル 3: 詳細

## 主な要素

| 要素 | ID | 型 | 親 | 内容 |
|---|---|---|---|---|
| EBML | `1A45DFA3` | master | (最上位) | EBML ヘッダ |
| DocType | `4282` | string | EBML | `matroska` か `webm` |
| Segment | `18538067` | master | (最上位) | 本体 |
| SeekHead | `114D9B74` | master | Segment | 目次 |
| Seek / SeekID / SeekPosition | `4DBB` / `53AB` / `53AC` | master / binary / uint | SeekHead | 指す要素の ID と位置 |
| Info | `1549A966` | master | Segment | |
| TimestampScale | `2AD7B1` | uint | Info | 時刻の単位 (ナノ秒)。既定は 1000000 (1 ミリ秒) |
| Duration | `4489` | float | Info | 長さ (TimestampScale 単位) |
| Tracks / TrackEntry | `1654AE6B` / `AE` | master | | トラックの一覧 / 1 つ |
| TrackNumber | `D7` | uint | TrackEntry | ブロックが使うトラック番号 |
| TrackType | `83` | uint | TrackEntry | 1: 映像、2: 音声、0x11: 字幕 など |
| CodecID | `86` | string | TrackEntry | `V_VP8` `A_OPUS` など |
| CodecPrivate | `63A2` | binary | TrackEntry | コーデックの初期化データ |
| Cluster | `1F43B675` | master | Segment | データのまとまり |
| Timestamp | `E7` | uint | Cluster | この Cluster の時刻 |
| SimpleBlock | `A3` | binary | Cluster | フレーム (下) |
| BlockGroup / Block | `A0` / `A1` | master / binary | Cluster / BlockGroup | 付加情報の付いたフレーム |
| ReferenceBlock | `FB` | int | BlockGroup | 参照するフレームの時刻の差 |
| Cues / CuePoint | `1C53BB6B` / `BB` | master | | 索引 |
| CueTime / CueClusterPosition | `B3` / `F1` | uint | CuePoint の中 | 時刻と、その Cluster の位置 |
| Chapters | `1043A770` | master | Segment | チャプター |
| Attachments | `1941A469` | master | Segment | 添付ファイル |
| Tags | `1254C367` | master | Segment | タグ |
| Void | `EC` | binary | どこでも | パディング (読み飛ばす) |
| CRC-32 | `BF` | binary | どこでも | 親の中身の CRC (レベル 4) |

IO_Matroska は、この表を含む RFC 8794 と RFC 9559 の要素を `IO_Matroska_Schema` に持ち、名前と型で解釈します ([[設計|Design]] の「値の型」)。

要素 ID の全一覧は、このレベルの最後の「要素 ID の全一覧」にあります。

## 要素 ID の決まり

![要素 ID の長さごとの範囲](https://raw.githubusercontent.com/wiki/yoya/IO_Matroska/images/mkv-id-classes.svg)

要素 ID はマーカーを含めた VINT のバイト列そのものです。RFC 8794 は ID に次の決まりを置いています。

- 値のビット (VINT_DATA) が全部 0 か全部 1 の ID は使えません。1 バイトなら `80` と `FF`、2 バイトなら `4000` と `7FFF` です。RFC 9559 の IANA の表でも `FF`、`7FFF`、`3FFFFF`、`1FFFFFFF` が Reserved になっています。
- ID は最短の長さで書きます。`BF` (CRC-32) を `40 3F` と書くのは誤りです。データサイズは長く書いてよいので、ここが ID とサイズの大きな違いです。
- 4 バイトの ID は、壊れたデータの中から Segment や Cluster を探し直す (再同期する) ための目印にもなります。下位 3 バイトが表示可能な ASCII (`20`〜`7E`) になる ID は、登録の手続きが別になっています。
- `1A 45 DF A3` は EBML ヘッダのためだけに予約され、どのスキーマ (DocType) もほかの意味で使えません。
- Matroska は EBMLMaxIDLength を 4 に固定しているので、5 バイトの ID は出てきません。IO_Matroska も ID は 4 バイトまで読みます。

## 特別な値

| 値 | 意味 |
|---|---|
| データサイズの値のビットが全部 1 (`FF`、`7F FF`、… `01 FF FF FF FF FF FF FF`) | サイズ不明。unknownsizeallowed が真の master 要素 (Segment と Cluster) だけに使える (レベル 4) |
| データサイズ 0 | 空の要素。既定値のある要素はその既定値、無い要素は数なら 0、文字列なら空として読む |
| データサイズを長く書く | 許される。`42 86 81 01` を `42 86 88 00 00 00 00 00 00 00 01` と書いても同じ意味 (ID は最短でないといけない) |
| CRC-32 (`BF`) | 親の最初の子にだけ置ける。中身は 4 バイトのリトルエンディアン。初期値 `FFFFFFFF` の IEEE の CRC-32 |
| Void (`EC`) | 中身を捨てる要素。パスは `\(-\)Void` で、どの階層にも置ける |
| float の大きさ | 0、4、8 バイトだけ。0 バイトは 0.0 (既定値があればその値) |
| date | 2001-01-01T00:00:00 UTC (Matroska の元期) からのナノ秒、8 バイトの符号付き |
| TrackNumber などの UID | 多くの UID 要素は範囲が「0 以外」。0 は「指定なし」の意味に使われる (TagTrackUID の既定値 0 は「全トラック」) |
| TagLanguage の既定値 `und` | 言語の指定なし。トラックの Language の既定値は `eng` で、既定値が違う |
| DocType `matroska` と `webm` | RFC 8794 が IANA の DocType の表で予約している名前 |

`tests/data/full.mkv` の Info の DateUTC は `44 61 88 00 00 4e 94 a0 35 …` で、値は 86400250000000 ナノ秒 (2001-01-02T00:00:00.25Z) です。TrackUID は `73 c5 88 ff ff ff ff ff ff ff ff` で、uint の最大値 18446744073709551615 です。

## Segment の中の位置

SeekPosition と CueClusterPosition は、ファイルの先頭からではなく、**Segment のデータの先頭** (Segment の ID とデータサイズの後) から数えた位置です。
`vp8-opus.webm` では Segment のデータが 48 バイト目から始まるので、Info (209 バイト目) の SeekPosition は 161、Cluster (704 バイト目) の CueClusterPosition は 656 です。

```
% php sample/matroskadump.php -v -f test/vp8-opus.webm
(中略)
    Cues(0x1C53BB6B) offset:6868 size:17
        CuePoint(0xBB) offset:6873 size:15
            CueTime(0xB3): 0 (offset:6875 size:1)
            CueTrackPositions(0xB7) offset:6878 size:10
                CueTrack(0xF7): 1 (offset:6880 size:1)
                CueClusterPosition(0xF1): 656 (offset:6883 size:2)
                CueRelativePosition(0xF0): 78 (offset:6887 size:1)
```

## SimpleBlock

![SimpleBlock のバイト配置とフラグ](https://raw.githubusercontent.com/wiki/yoya/IO_Matroska/images/mkv-simpleblock.svg)

| 大きさ | 内容 | IO_Matroska の `block` のキー |
|---|---|---|
| VINT | トラック番号 | `TrackNumber` |
| 2 バイト | Cluster の Timestamp からの差 (符号付き) | `Timecode` |
| 1 バイト | フラグ (図) | `Keyframe` `Invisible` `Lacing` `Discardable` |
| | (レーシングのときはフレームの数と大きさ) | `FrameSizes` |
| 残り | フレームのデータ | `getFrames()` で取り出す |

フラグのバイトは、上位から Keyframe (SimpleBlock のみ)、予約 3 ビット、Invisible、LACING 2 ビット、Discardable (SimpleBlock のみ) です。BlockGroup の中の Block では、Keyframe と Discardable の位置は使わず (RFC 9559 では Block の上位 4 ビットは予約、最下位は未使用)、キーフレームかどうかは ReferenceBlock の有無で表します。

`tests/data/full.mkv` の実例です (ID とサイズの後ろ)。

| バイト列 | 意味 |
|---|---|
| `a3 8d` `81` `00 00` `80` … | トラック 1、時刻 0、Keyframe |
| `a3 87` `83` `00 00` `88` `73 …` | トラック 3、Keyframe と Invisible |
| `a3 8e` `82` `00 28` `85` `02` … | トラック 2、時刻 +40、Keyframe、固定長レーシング、Discardable |
| `a1 8a` `81` `00 28` `00` … | BlockGroup の中の Block。フラグ 0。同じ BlockGroup に ReferenceBlock `fb 81 d8` (−40) |
| `a3 8a` `81` `ff fb` `00` … | 時刻 −5 (Cluster の Timestamp より前)、キーフレームでない |

ブロックの時刻は 16 ビットの符号付きなので、Cluster の Timestamp から −32768〜+32767 Track Ticks の範囲しか書けません。TimestampScale が 1000000 なら約 ±32.7 秒で、これより長い Cluster は作れません。トラック番号は VINT で、RFC 9559 は最短の形を勧めています。

フレームの時刻は `(Cluster の Timestamp + ブロックの差) × TimestampScale` ナノ秒です。`vp8-opus.webm` のトラック 1 の 2 つ目のブロックは、差が 100 で、TimestampScale が 1000000 なので 0.1 秒です。

## レーシング

1 つのブロックに、同じトラックの小さなフレームをいくつも詰めることをレーシングと呼びます。音声でよく使います。フラグの LACING の 2 ビットで方式を表し、フレームの数 − 1 (1 バイト) の後に、最後以外のフレームの大きさが続きます。

| LACING | 方式 | フレームの大きさの書き方 |
|---|---|---|
| `00` | なし | (1 フレーム) |
| `01` | Xiph | 255 を足していく (255 が続けば次のバイトも足す) |
| `11` | EBML | 最初は VINT、2 つ目からは前との差を符号付きの VINT で |
| `10` | 固定長 | 書かない (残りを等分) |

![3 つのレーシングのバイト列](https://raw.githubusercontent.com/wiki/yoya/IO_Matroska/images/mkv-lacing.svg)

- フレームの数は「数 − 1」を 1 バイトで書くので、1 つのブロックに入るのは 256 フレームまでです。
- 1 フレームだけのブロックにレーシングを使ってはいけません (RFC 9559 の 10.3)。
- Xiph レーシングの大きさの書き方は、Ogg (RFC 3533) のセグメントテーブルと同じです。
- EBML レーシングの差分は「符号付き VINT」で、n バイトの VINT の値から 2^(7n−1) − 1 を引きます (1 バイトなら 63、2 バイトなら 8191)。

`test/` のファイルはレーシングを使っていませんが、`tests/data/full.mkv` のトラック 2 は 3 つの方式をすべて使っています。IO_Matroska は 3 つの方式をすべてほどけます ([[利用方|Usage]] の「ブロックとフレームを読む」)。

## 時刻の単位 (Ticks)

RFC 9559 は時刻の値を 3 種類の tick で数えます。

| 単位 | 換算 | 使う要素 |
|---|---|---|
| Matroska Ticks | そのままナノ秒 | DefaultDuration、DefaultDecodedFieldDuration、CodecDelay、SeekPreRoll、DiscardPadding、ChapterTimeStart、ChapterTimeEnd |
| Segment Ticks | 値 × TimestampScale | Cluster の Timestamp、Duration、CueTime、CueDuration、CueRefTime |
| Track Ticks | 値 × TimestampScale × TrackTimestampScale | ブロックの時刻、BlockDuration、ReferenceBlock |

古い文書や実装では時刻を timecode と呼んでいて、Timestamp は Timecode、TimestampScale は TimecodeScale という名前でした (RFC 9559 の 11 節)。IO_Matroska の `block` のキー `Timecode` もこの名残です。

## 版 (DocTypeVersion と DocTypeReadVersion)

要素には、使えるようになった Matroska の版 (minver) があります。SimpleBlock は版 2、CueRelativePosition や Colour は版 4 です。

- DocTypeVersion は、ファイルの中の要素の版の最大値以上にします。
- DocTypeReadVersion は、再生に最低限必要な版です。版 4 の CueRelativePosition はシークを正確にするだけなので、それ以外が版 2 までなら DocTypeReadVersion は 2 のままでよいとされています。
- 版 V に対応した読み手は、DocTypeReadVersion が V 以下なら、DocTypeVersion が V より大きくても読むのを断ってはいけません。知らない要素は読み飛ばします。

`vp8-opus.webm` は DocTypeVersion 4、DocTypeReadVersion 2 です (レベル 2 のダンプ)。

## 列挙値の一覧

値に意味が割り当てられている要素です (ebml_matroska.xml の restriction)。ここに無い値は予約です。

| 要素 | 値 |
|---|---|
| TrackType | 1 映像、2 音声、3 複合、16 ロゴ、17 字幕、18 ボタン、32 制御、33 メタデータ |
| FlagInterlaced | 0 不明、1 インターレース、2 プログレッシブ |
| FieldOrder | 0 プログレッシブ、1 トップが先、2 不明、6 ボトムが先、9 トップが先 (インターリーブ)、14 ボトムが先 (インターリーブ) |
| StereoMode | 0 モノ、1 左右並び (左が先)、2 上下 (右が先)、3 上下 (左が先)、4 市松 (右が先)、5 市松 (左が先)、6 行交互 (右が先)、7 行交互 (左が先)、8 列交互 (右が先)、9 列交互 (左が先)、10 アナグリフ (シアン/赤)、11 左右並び (右が先)、12 アナグリフ (緑/マゼンタ)、13 両目を 1 つの Block にレーシング (左が先)、14 同 (右が先) |
| OldStereoMode (廃止) | 0 モノ、1 右目、2 左目、3 両目 |
| AlphaMode | 0 なし、1 BlockAddID 1 にアルファ |
| DisplayUnit | 0 画素、1 cm、2 インチ、3 表示アスペクト比、4 不明 |
| AspectRatioType (廃止) | 0 自由、1 比を保つ、2 固定 |
| MatrixCoefficients | 0〜14。ITU-T H.273 の表 4 と同じ値 (1 BT.709、2 未指定、9 BT.2020 非定輝度 など) |
| TransferCharacteristics | 0〜18。ITU-T H.273 の表 3 と同じ値 (16 PQ、18 HLG など) |
| Primaries | 0〜12、22。ITU-T H.273 の表 2 と同じ値 (1 BT.709、9 BT.2020、22 EBU Tech. 3213-E) |
| ChromaSitingHorz / Vert | 0 未指定、1 左 (上) にそろえる、2 半画素 |
| Range | 0 未指定、1 放送 (限定) 範囲、2 フルレンジ、3 行列係数と伝達特性で決まる |
| ProjectionType | 0 矩形、1 正距円筒、2 キューブマップ、3 メッシュ |
| Emphasis | 0 なし、1 CD、2 予約、3 CCITT J.17、4 FM 50、5 FM 75、10〜16 レコードの各種カーブ (RIAA、IEC N78、TELDEC、EMI、Columbia LP、LONDON、NARTB) |
| TrackPlaneType | 0 左目、1 右目、2 背景 |
| ContentEncodingType | 0 圧縮、1 暗号化 |
| ContentEncodingScope (ビットの OR) | 1 フレーム、2 CodecPrivate、4 次の ContentEncoding |
| ContentCompAlgo | 0 zlib、1 bzlib、2 lzo1x、3 ヘッダ除去 |
| ContentEncAlgo | 0 なし、1 DES、2 3DES、3 Twofish、4 Blowfish、5 AES |
| AESSettingsCipherMode | 1 AES-CTR、2 AES-CBC |
| ContentSigAlgo / ContentSigHashAlgo (廃止) | 0 なし、1 RSA / 0 なし、1 SHA1-160、2 MD5 |
| ChapProcessCodecID | 0 Matroska Script、1 DVD メニュー |
| ChapProcessTime | 0 チャプター中ずっと、1 再生の前、2 再生の後 |
| ChapterSkipType | 0 飛ばさない、1 オープニング、2 エンディング、3 前回のあらすじ、4 次回予告、5 予告、6 広告、7 休憩 |
| TargetTypeValue | 10 SHOT、20 SUBTRACK / MOVEMENT / SCENE、30 TRACK / SONG / CHAPTER、40 PART / SESSION、50 ALBUM / OPERA / CONCERT / MOVIE / EPISODE、60 EDITION / ISSUE / VOLUME / OPUS / SEASON / SEQUEL、70 COLLECTION |

`tests/data/full.mkv` の字幕トラックは ContentCompAlgo 3 (ヘッダ除去) で、ContentCompSettings `61 62` (`ab`) が各フレームの先頭から省かれています。

## 要素 ID の全一覧

![要素の分類と数](https://raw.githubusercontent.com/wiki/yoya/IO_Matroska/images/mkv-element-groups.svg)

EBML ヘッダの要素 (RFC 8794) と、仕様リポジトリの ebml_matroska.xml にある要素の全部、273 個です。並びは ebml_matroska.xml の順 (親子の順) です。

- 出典の「RFC 9559」は RFC 9559 の本文と IANA の表に載っている 207 個です。
- 「廃止 (付録 A)」は RFC 9559 の付録 A に載っている 43 個で、IANA の表では Reclaimed です。既存のファイルとぶつからないよう、ID は再利用しないよう求められています。
- 「仕様リポジトリのみ」は RFC 9559 には無く、ebml_matroska.xml にある 10 個です (2026 年 12 月時点)。
- 型の uint、int は RFC の uinteger、integer です。出現の「0〜∞」は個数の上限なしです。「(自身の中にも)」は ChapterAtom と SimpleTag のように、自分の子として入れ子にできる要素です。
- IO_Matroska の列は `IO_Matroska_Schema` に登録があるかどうかです。登録の無い要素は `Unknown` の binary として残り、読み飛ばしと書き戻しはできます。

| ID | 名前 | 型 | 親 | 出現 | 内容 | 出典 | IO_Matroska |
|---|---|---|---|---|---|---|---|
| `1A45DFA3` | EBML | master | (最上位) | 1 | EBML ヘッダ。ファイルの先頭に 1 つ | RFC 8794 | 名前で解釈 |
| `4286` | EBMLVersion | uint | EBML | 1 | EBML の版 (1) | RFC 8794 | 名前で解釈 |
| `42F7` | EBMLReadVersion | uint | EBML | 1 | 読むのに必要な EBML の版 (1) | RFC 8794 | 名前で解釈 |
| `42F2` | EBMLMaxIDLength | uint | EBML | 1 | ID の最大バイト数。Matroska では 4 に固定 | RFC 8794 | 名前で解釈 |
| `42F3` | EBMLMaxSizeLength | uint | EBML | 1 | データサイズの最大バイト数。Matroska では 1〜8 | RFC 8794 | 名前で解釈 |
| `4282` | DocType | string | EBML | 1 | `matroska` か `webm` | RFC 8794 | 名前で解釈 |
| `4287` | DocTypeVersion | uint | EBML | 1 | 使っている要素の最も新しい版 | RFC 8794 | 名前で解釈 |
| `4285` | DocTypeReadVersion | uint | EBML | 1 | 再生に最低限必要な版 | RFC 8794 | 名前で解釈 |
| `4281` | DocTypeExtension | master | EBML | 0〜∞ | DocType の拡張の宣言 | RFC 8794 | 名前で解釈 |
| `4283` | DocTypeExtensionName | string | DocTypeExtension | 1 | 拡張の名前 | RFC 8794 | 名前で解釈 |
| `4284` | DocTypeExtensionVersion | uint | DocTypeExtension | 1 | 拡張の版 | RFC 8794 | 名前で解釈 |
| `BF` | CRC-32 | binary | (どこでも) | 0〜1 | 親の残りの中身の CRC-32 (リトルエンディアン 4 バイト) | RFC 8794 | 名前で解釈 |
| `EC` | Void | binary | (どこでも) | 0〜∞ | パディング。中身は捨てる | RFC 8794 | 名前で解釈 |
| `18538067` | Segment | master | (最上位) | 1 | ルート要素。EBML ヘッダ以外の全部 | RFC 9559 | 名前で解釈 |
| `114D9B74` | SeekHead | master | Segment | 0〜2 | トップレベル要素の目次。2 つまで | RFC 9559 | 名前で解釈 |
| `4DBB` | Seek | master | SeekHead | 1〜∞ | 目次の 1 項目 | RFC 9559 | 名前で解釈 |
| `53AB` | SeekID | binary | Seek | 1 | 指す要素の ID (4 バイト) | RFC 9559 | 名前で解釈 |
| `53AC` | SeekPosition | uint | Seek | 1 | 指す要素の Segment Position | RFC 9559 | 名前で解釈 |
| `1549A966` | Info | master | Segment | 1 | Segment の基本情報 | RFC 9559 | 名前で解釈 |
| `73A4` | SegmentUUID | binary | Info | 0〜1 | Segment を識別する 128 ビットの UUID | RFC 9559 | 名前で解釈 |
| `7384` | SegmentFilename | utf-8 | Info | 0〜1 | この Segment のファイル名 | RFC 9559 | 名前で解釈 |
| `3CB923` | PrevUUID | binary | Info | 0〜1 | Linked Segment の前の Segment の UUID | RFC 9559 | 名前で解釈 |
| `3C83AB` | PrevFilename | utf-8 | Info | 0〜1 | 前の Segment のファイル名 | RFC 9559 | 名前で解釈 |
| `3EB923` | NextUUID | binary | Info | 0〜1 | 次の Segment の UUID | RFC 9559 | 名前で解釈 |
| `3E83BB` | NextFilename | utf-8 | Info | 0〜1 | 次の Segment のファイル名 | RFC 9559 | 名前で解釈 |
| `4444` | SegmentFamily | binary | Info | 0〜∞ | Linked Segment で共通の 128 ビットの UID | RFC 9559 | 名前で解釈 |
| `6924` | ChapterTranslate | master | Info | 0〜∞ | チャプターコーデック用の Segment の対応づけ | RFC 9559 | 名前で解釈 |
| `69A5` | ChapterTranslateID | binary | ChapterTranslate | 1 | チャプターコーデックの中でこの Segment を表す値 | RFC 9559 | 名前で解釈 |
| `69BF` | ChapterTranslateCodec | uint | ChapterTranslate | 1 | 対象のチャプターコーデック (ChapProcessCodecID の値) | RFC 9559 | 名前で解釈 |
| `69FC` | ChapterTranslateEditionUID | uint | ChapterTranslate | 0〜∞ | 対象のエディションの UID | RFC 9559 | 名前で解釈 |
| `2AD7B1` | TimestampScale | uint | Info | 1 | Segment Ticks の単位 (ナノ秒)。既定 1000000 | RFC 9559 | 名前で解釈 |
| `4489` | Duration | float | Info | 0〜1 | 長さ (Segment Ticks、float) | RFC 9559 | 名前で解釈 |
| `4461` | DateUTC | date | Info | 0〜1 | 作成日時。2001-01-01 からのナノ秒 | RFC 9559 | 名前で解釈 |
| `7BA9` | Title | utf-8 | Info | 0〜1 | 題名 | RFC 9559 | 名前で解釈 |
| `4D80` | MuxingApp | utf-8 | Info | 1 | 多重化したライブラリ名 | RFC 9559 | 名前で解釈 |
| `5741` | WritingApp | utf-8 | Info | 1 | 書いたアプリケーション名 | RFC 9559 | 名前で解釈 |
| `1F43B675` | Cluster | master | Segment | 0〜∞ | ブロックをまとめる単位 | RFC 9559 | 名前で解釈 |
| `E7` | Timestamp | uint | Cluster | 1 | Cluster の時刻 (Segment Ticks) | RFC 9559 | 名前で解釈 |
| `5854` | SilentTracks | master | Cluster | 0〜1 | この区間で使わないトラックの一覧 | 廃止 (付録 A) | 名前で解釈 |
| `58D7` | SilentTrackNumber | uint | SilentTracks | 0〜∞ | 使わないトラックの番号 | 廃止 (付録 A) | 名前で解釈 |
| `A7` | Position | uint | Cluster | 0〜1 | この Cluster の Segment Position (ライブでは 0) | RFC 9559 | 名前で解釈 |
| `AB` | PrevSize | uint | Cluster | 0〜1 | 前の Cluster の大きさ (バイト) | RFC 9559 | 名前で解釈 |
| `A3` | SimpleBlock | binary | Cluster | 0〜∞ | 付加情報なしのブロック (フラグに Keyframe と Discardable) | RFC 9559 | 名前で解釈 |
| `A0` | BlockGroup | master | Cluster | 0〜∞ | Block と付加情報の組 | RFC 9559 | 名前で解釈 |
| `A1` | Block | binary | BlockGroup | 1 | フレーム本体のブロック | RFC 9559 | 名前で解釈 |
| `A2` | BlockVirtual | binary | BlockGroup | 0〜1 | データの無いブロック | 廃止 (付録 A) | 名前で解釈 |
| `75A1` | BlockAdditions | master | BlockGroup | 0〜1 | ブロックの追加データ (アルファなど) | RFC 9559 | 名前で解釈 |
| `A6` | BlockMore | master | BlockAdditions | 1〜∞ | 追加データ 1 つ | RFC 9559 | 名前で解釈 |
| `A5` | BlockAdditional | binary | BlockMore | 1 | 追加データの中身 | RFC 9559 | 名前で解釈 |
| `EE` | BlockAddID | uint | BlockMore | 1 | 追加データの種類の番号 (1 はコーデック定義) | RFC 9559 | 名前で解釈 |
| `9B` | BlockDuration | uint | BlockGroup | 0〜1 | ブロックの長さ (Track Ticks) | RFC 9559 | 名前で解釈 |
| `FA` | ReferencePriority | uint | BlockGroup | 1 | 参照されるフレームのキャッシュ優先度 | RFC 9559 | 名前で解釈 |
| `FB` | ReferenceBlock | int | BlockGroup | 0〜∞ | 参照するフレームの相対時刻 (Track Ticks)。依存の無いフレームの BlockGroup には置かない | RFC 9559 | 名前で解釈 |
| `FD` | ReferenceVirtual | int | BlockGroup | 0〜1 | 仮想ブロックの代わりのデータの位置 | 廃止 (付録 A) | 名前で解釈 |
| `A4` | CodecState | binary | BlockGroup | 0〜1 | 途中から切り替えるコーデックの状態 | RFC 9559 | 名前で解釈 |
| `75A2` | DiscardPadding | int | BlockGroup | 0〜1 | 末尾の捨てる無音の長さ (ナノ秒、負なら先頭) | RFC 9559 | 名前で解釈 |
| `8E` | Slices | master | BlockGroup | 0〜1 | スライス情報 | 廃止 (付録 A) | 名前で解釈 |
| `E8` | TimeSlice | master | Slices | 0〜∞ | レース内のフレームの時間情報 | 廃止 (付録 A) | 名前で解釈 |
| `CC` | LaceNumber | uint | TimeSlice | 0〜1 | レース内のフレームの逆順の番号 | 廃止 (付録 A) | 名前で解釈 |
| `CD` | FrameNumber | uint | TimeSlice | 0〜1 | このレースから作るフレームの番号 | 廃止 (付録 A) | 未登録 (Unknown) |
| `CB` | BlockAdditionID | uint | TimeSlice | 0〜1 | 対象の BlockAdditional の ID | 廃止 (付録 A) | 未登録 (Unknown) |
| `CE` | Delay | uint | TimeSlice | 0〜1 | 適用する遅延 | 廃止 (付録 A) | 未登録 (Unknown) |
| `CF` | SliceDuration | uint | TimeSlice | 0〜1 | 適用する長さ | 廃止 (付録 A) | 未登録 (Unknown) |
| `C8` | ReferenceFrame | master | BlockGroup | 0〜1 | DivX トリックトラックの直前の参照フレーム | 廃止 (付録 A) | 未登録 (Unknown) |
| `C9` | ReferenceOffset | uint | ReferenceFrame | 1 | 参照フレームまでのバイト差 | 廃止 (付録 A) | 未登録 (Unknown) |
| `CA` | ReferenceTimestamp | uint | ReferenceFrame | 1 | 参照フレームの時刻 | 廃止 (付録 A) | 未登録 (Unknown) |
| `AF` | EncryptedBlock | binary | Cluster | 0〜∞ | 暗号化・署名した SimpleBlock | 廃止 (付録 A) | 名前で解釈 |
| `1654AE6B` | Tracks | master | Segment | 0〜1 | トラックの一覧 | RFC 9559 | 名前で解釈 |
| `AE` | TrackEntry | master | Tracks | 1〜∞ | トラック 1 つ | RFC 9559 | 名前で解釈 |
| `D7` | TrackNumber | uint | TrackEntry | 1 | ブロックが使うトラック番号 (0 以外) | RFC 9559 | 名前で解釈 |
| `73C5` | TrackUID | uint | TrackEntry | 1 | トラックを識別する 64 ビットの UID | RFC 9559 | 名前で解釈 |
| `83` | TrackType | uint | TrackEntry | 1 | 1 映像、2 音声、17 字幕など (下の表) | RFC 9559 | 名前で解釈 |
| `B9` | FlagEnabled | uint | TrackEntry | 1 | 使えるトラックか | RFC 9559 | 名前で解釈 |
| `88` | FlagDefault | uint | TrackEntry | 1 | 自動選択の候補か | RFC 9559 | 名前で解釈 |
| `55AA` | FlagForced | uint | TrackEntry | 1 | 言語設定が合えば強制表示する字幕か | RFC 9559 | 名前で解釈 |
| `55AB` | FlagHearingImpaired | uint | TrackEntry | 0〜1 | 聴覚障害者向けか | RFC 9559 | 名前で解釈 |
| `55AC` | FlagVisualImpaired | uint | TrackEntry | 0〜1 | 視覚障害者向けか | RFC 9559 | 名前で解釈 |
| `55AD` | FlagTextDescriptions | uint | TrackEntry | 0〜1 | 映像の内容を文字で説明するトラックか | RFC 9559 | 名前で解釈 |
| `55AE` | FlagOriginal | uint | TrackEntry | 0〜1 | 作品の元の言語か | RFC 9559 | 名前で解釈 |
| `55AF` | FlagCommentary | uint | TrackEntry | 0〜1 | コメンタリーか | RFC 9559 | 名前で解釈 |
| `9C` | FlagLacing | uint | TrackEntry | 1 | レーシングを使ってよいか | RFC 9559 | 名前で解釈 |
| `6DE7` | MinCache | uint | TrackEntry | 1 | 再生中に保持すべき最小フレーム数 | 廃止 (付録 A) | 名前で解釈 |
| `6DF8` | MaxCache | uint | TrackEntry | 0〜1 | 参照フレーム用の最大キャッシュ | 廃止 (付録 A) | 名前で解釈 |
| `23E383` | DefaultDuration | uint | TrackEntry | 0〜1 | 1 フレームの長さ (ナノ秒) | RFC 9559 | 名前で解釈 |
| `234E7A` | DefaultDecodedFieldDuration | uint | TrackEntry | 0〜1 | デコード後の 1 フィールドの長さ (ナノ秒) | RFC 9559 | 名前で解釈 |
| `23314F` | TrackTimestampScale | float | TrackEntry | 1 | トラックの時間の倍率 | RFC 9559 | 名前で解釈 |
| `537F` | TrackOffset | int | TrackEntry | 0〜1 | ブロックの時刻に足す値 | 廃止 (付録 A) | 名前で解釈 |
| `55EE` | MaxBlockAdditionID | uint | TrackEntry | 1 | BlockAddID の最大値 | RFC 9559 | 名前で解釈 |
| `41E4` | BlockAdditionMapping | master | TrackEntry | 0〜∞ | BlockAdditional の解釈の対応づけ | RFC 9559 | 名前で解釈 |
| `41F0` | BlockAddIDValue | uint | BlockAdditionMapping | 0〜1 | 対象の BlockAddID の値 (2 以上) | RFC 9559 | 名前で解釈 |
| `41A4` | BlockAddIDName | string | BlockAdditionMapping | 0〜1 | 対応づけの名前 | RFC 9559 | 名前で解釈 |
| `41E7` | BlockAddIDType | uint | BlockAdditionMapping | 1 | 登録された対応づけの識別子 | RFC 9559 | 名前で解釈 |
| `41ED` | BlockAddIDExtraData | binary | BlockAdditionMapping | 0〜1 | 対応づけの補助データ | RFC 9559 | 名前で解釈 |
| `536E` | Name | utf-8 | TrackEntry | 0〜1 | トラック名 | RFC 9559 | 名前で解釈 |
| `22B59C` | Language | string | TrackEntry | 1 | 言語 (Matroska の言語コード、既定 `eng`) | RFC 9559 | 名前で解釈 |
| `22B59D` | LanguageBCP47 | string | TrackEntry | 0〜1 | 言語 (BCP 47)。あれば Language は無視 | RFC 9559 | 名前で解釈 |
| `86` | CodecID | string | TrackEntry | 1 | コーデック識別子 (`V_VP8` など) | RFC 9559 | 名前で解釈 |
| `63A2` | CodecPrivate | binary | TrackEntry | 0〜1 | コーデックの初期化データ | RFC 9559 | 名前で解釈 |
| `258688` | CodecName | utf-8 | TrackEntry | 0〜1 | コーデックの名前 (表示用) | RFC 9559 | 名前で解釈 |
| `7446` | AttachmentLink | uint | TrackEntry | 0〜1 | コーデックが使う添付ファイルの UID | RFC 9559 | 名前で解釈 |
| `3A9697` | CodecSettings | utf-8 | TrackEntry | 0〜1 | エンコード設定の文字列 | 廃止 (付録 A) | 名前で解釈 |
| `3B4040` | CodecInfoURL | string | TrackEntry | 0〜∞ | コーデックの情報の URL | 廃止 (付録 A) | 名前で解釈 |
| `26B240` | CodecDownloadURL | string | TrackEntry | 0〜∞ | コーデックの入手先 URL | 廃止 (付録 A) | 名前で解釈 |
| `AA` | CodecDecodeAll | uint | TrackEntry | 1 | 壊れたデータもデコードできるか | 廃止 (付録 A) | 名前で解釈 |
| `6FAB` | TrackOverlay | uint | TrackEntry | 0〜∞ | SilentTracks の隙間に使うトラック | 廃止 (付録 A) | 名前で解釈 |
| `56AA` | CodecDelay | uint | TrackEntry | 1 | コーデック固有の遅延 (ナノ秒) | RFC 9559 | 名前で解釈 |
| `56BB` | SeekPreRoll | uint | TrackEntry | 1 | シーク後に捨てて読むべき長さ (ナノ秒) | RFC 9559 | 名前で解釈 |
| `6624` | TrackTranslate | master | TrackEntry | 0〜∞ | チャプターコーデック用のトラックの対応づけ | RFC 9559 | 名前で解釈 |
| `66A5` | TrackTranslateTrackID | binary | TrackTranslate | 1 | チャプターコーデックの中でこのトラックを表す値 | RFC 9559 | 名前で解釈 |
| `66BF` | TrackTranslateCodec | uint | TrackTranslate | 1 | 対象のチャプターコーデック | RFC 9559 | 名前で解釈 |
| `66FC` | TrackTranslateEditionUID | uint | TrackTranslate | 0〜∞ | 対象のエディションの UID | RFC 9559 | 名前で解釈 |
| `E0` | Video | master | TrackEntry | 0〜1 | 映像の設定 | RFC 9559 | 名前で解釈 |
| `9A` | FlagInterlaced | uint | Video | 1 | 0 不明、1 インターレース、2 プログレッシブ | RFC 9559 | 名前で解釈 |
| `9D` | FieldOrder | uint | Video | 1 | フィールドの順序 | RFC 9559 | 名前で解釈 |
| `53B8` | StereoMode | uint | Video | 1 | 立体視の方式 (0〜14) | RFC 9559 | 名前で解釈 |
| `53C0` | AlphaMode | uint | Video | 1 | BlockAddID 1 にアルファがあるか | RFC 9559 | 名前で解釈 |
| `53B9` | OldStereoMode | uint | Video | 0〜1 | 古い libmatroska が使った誤った StereoMode | RFC 9559 | 名前で解釈 |
| `B0` | PixelWidth | uint | Video | 1 | 符号化した幅 | RFC 9559 | 名前で解釈 |
| `BA` | PixelHeight | uint | Video | 1 | 符号化した高さ | RFC 9559 | 名前で解釈 |
| `54AA` | PixelCropBottom | uint | Video | 1 | 下を切る画素数 | RFC 9559 | 名前で解釈 |
| `54BB` | PixelCropTop | uint | Video | 1 | 上を切る画素数 | RFC 9559 | 名前で解釈 |
| `54CC` | PixelCropLeft | uint | Video | 1 | 左を切る画素数 | RFC 9559 | 名前で解釈 |
| `54DD` | PixelCropRight | uint | Video | 1 | 右を切る画素数 | RFC 9559 | 名前で解釈 |
| `54B0` | DisplayWidth | uint | Video | 0〜1 | 表示の幅 (切った後) | RFC 9559 | 名前で解釈 |
| `54BA` | DisplayHeight | uint | Video | 0〜1 | 表示の高さ | RFC 9559 | 名前で解釈 |
| `54B2` | DisplayUnit | uint | Video | 1 | Display* の単位 (画素、cm、インチ、比など) | RFC 9559 | 名前で解釈 |
| `54B3` | AspectRatioType | uint | Video | 0〜1 | アスペクト比の変え方 | 廃止 (付録 A) | 名前で解釈 |
| `2EB524` | UncompressedFourCC | binary | Video | 0〜1 | 非圧縮映像の画素形式 (FourCC) | RFC 9559 | 名前で解釈 |
| `2FB523` | GammaValue | float | Video | 0〜1 | ガンマ値 | 廃止 (付録 A) | 名前で解釈 |
| `2383E3` | FrameRate | float | Video | 0〜1 | フレームレート (参考値) | 廃止 (付録 A) | 名前で解釈 |
| `55B0` | Colour | master | Video | 0〜1 | 色の情報 | RFC 9559 | 名前で解釈 |
| `55B1` | MatrixCoefficients | uint | Colour | 1 | 行列係数 (ITU-T H.273 の値) | RFC 9559 | 名前で解釈 |
| `55B2` | BitsPerChannel | uint | Colour | 1 | チャンネルあたりのビット数 | RFC 9559 | 名前で解釈 |
| `55B3` | ChromaSubsamplingHorz | uint | Colour | 0〜1 | 色差の水平の間引き | RFC 9559 | 名前で解釈 |
| `55B4` | ChromaSubsamplingVert | uint | Colour | 0〜1 | 色差の垂直の間引き | RFC 9559 | 名前で解釈 |
| `55B5` | CbSubsamplingHorz | uint | Colour | 0〜1 | Cb の追加の水平の間引き | RFC 9559 | 名前で解釈 |
| `55B6` | CbSubsamplingVert | uint | Colour | 0〜1 | Cb の追加の垂直の間引き | RFC 9559 | 名前で解釈 |
| `55B7` | ChromaSitingHorz | uint | Colour | 1 | 色差の水平の位置 | RFC 9559 | 名前で解釈 |
| `55B8` | ChromaSitingVert | uint | Colour | 1 | 色差の垂直の位置 | RFC 9559 | 名前で解釈 |
| `55B9` | Range | uint | Colour | 1 | 値の範囲 (限定範囲かフルレンジか) | RFC 9559 | 名前で解釈 |
| `55BA` | TransferCharacteristics | uint | Colour | 1 | 伝達特性 (PQ、HLG など) | RFC 9559 | 名前で解釈 |
| `55BB` | Primaries | uint | Colour | 1 | 色域の原色 | RFC 9559 | 名前で解釈 |
| `55BC` | MaxCLL | uint | Colour | 0〜1 | 最大の画素輝度 (cd/m²) | RFC 9559 | 名前で解釈 |
| `55BD` | MaxFALL | uint | Colour | 0〜1 | 最大のフレーム平均輝度 (cd/m²) | RFC 9559 | 名前で解釈 |
| `55D0` | MasteringMetadata | master | Colour | 0〜1 | SMPTE ST 2086 のマスタリング情報 | RFC 9559 | 名前で解釈 |
| `55D1` | PrimaryRChromaticityX | float | MasteringMetadata | 0〜1 | 赤の色度 x | RFC 9559 | 名前で解釈 |
| `55D2` | PrimaryRChromaticityY | float | MasteringMetadata | 0〜1 | 赤の色度 y | RFC 9559 | 名前で解釈 |
| `55D3` | PrimaryGChromaticityX | float | MasteringMetadata | 0〜1 | 緑の色度 x | RFC 9559 | 名前で解釈 |
| `55D4` | PrimaryGChromaticityY | float | MasteringMetadata | 0〜1 | 緑の色度 y | RFC 9559 | 名前で解釈 |
| `55D5` | PrimaryBChromaticityX | float | MasteringMetadata | 0〜1 | 青の色度 x | RFC 9559 | 名前で解釈 |
| `55D6` | PrimaryBChromaticityY | float | MasteringMetadata | 0〜1 | 青の色度 y | RFC 9559 | 名前で解釈 |
| `55D7` | WhitePointChromaticityX | float | MasteringMetadata | 0〜1 | 白色点 x | RFC 9559 | 名前で解釈 |
| `55D8` | WhitePointChromaticityY | float | MasteringMetadata | 0〜1 | 白色点 y | RFC 9559 | 名前で解釈 |
| `55D9` | LuminanceMax | float | MasteringMetadata | 0〜1 | 最大輝度 (cd/m²) | RFC 9559 | 名前で解釈 |
| `55DA` | LuminanceMin | float | MasteringMetadata | 0〜1 | 最小輝度 (cd/m²) | RFC 9559 | 名前で解釈 |
| `7670` | Projection | master | Video | 0〜1 | 投影 (360 度映像など) | RFC 9559 | 名前で解釈 |
| `7671` | ProjectionType | uint | Projection | 1 | 0 矩形、1 正距円筒、2 キューブマップ、3 メッシュ | RFC 9559 | 名前で解釈 |
| `7672` | ProjectionPrivate | binary | Projection | 0〜1 | 投影ごとの補助データ | RFC 9559 | 名前で解釈 |
| `7673` | ProjectionPoseYaw | float | Projection | 1 | ヨー回転 (度) | RFC 9559 | 名前で解釈 |
| `7674` | ProjectionPosePitch | float | Projection | 1 | ピッチ回転 (度) | RFC 9559 | 名前で解釈 |
| `7675` | ProjectionPoseRoll | float | Projection | 1 | ロール回転 (度) | RFC 9559 | 名前で解釈 |
| `E1` | Audio | master | TrackEntry | 0〜1 | 音声の設定 | RFC 9559 | 名前で解釈 |
| `B5` | SamplingFrequency | float | Audio | 1 | サンプリング周波数 (Hz)。既定 8000 | RFC 9559 | 名前で解釈 |
| `78B5` | OutputSamplingFrequency | float | Audio | 0〜1 | SBR 後の出力周波数 (Hz) | RFC 9559 | 名前で解釈 |
| `9F` | Channels | uint | Audio | 1 | チャンネル数。既定 1 | RFC 9559 | 名前で解釈 |
| `7D7B` | ChannelPositions | binary | Audio | 0〜1 | チャンネルごとの水平角の表 | 廃止 (付録 A) | 名前で解釈 |
| `6264` | BitDepth | uint | Audio | 0〜1 | 1 サンプルのビット数 | RFC 9559 | 名前で解釈 |
| `52F1` | Emphasis | uint | Audio | 1 | エンファシスの種類 | 仕様リポジトリのみ | 名前で解釈 |
| `E2` | TrackOperation | master | TrackEntry | 0〜1 | ほかのトラックから仮想トラックを作る操作 | RFC 9559 | 名前で解釈 |
| `E3` | TrackCombinePlanes | master | TrackOperation | 0〜1 | 3D 用に組み合わせる映像プレーンの一覧 | RFC 9559 | 名前で解釈 |
| `E4` | TrackPlane | master | TrackCombinePlanes | 1〜∞ | プレーン 1 つ | RFC 9559 | 名前で解釈 |
| `E5` | TrackPlaneUID | uint | TrackPlane | 1 | プレーンのトラックの UID | RFC 9559 | 名前で解釈 |
| `E6` | TrackPlaneType | uint | TrackPlane | 1 | 0 左目、1 右目、2 背景 | RFC 9559 | 名前で解釈 |
| `E9` | TrackJoinBlocks | master | TrackOperation | 0〜1 | ブロックをつなぐトラックの一覧 | RFC 9559 | 名前で解釈 |
| `ED` | TrackJoinUID | uint | TrackJoinBlocks | 1〜∞ | つなぐトラックの UID | RFC 9559 | 名前で解釈 |
| `C0` | TrickTrackUID | uint | TrackEntry | 0〜1 | DivX のトリックトラック (早送り用) の UID | 廃止 (付録 A) | 未登録 (Unknown) |
| `C1` | TrickTrackSegmentUID | binary | TrackEntry | 0〜1 | トリックトラックのある Segment の UUID | 廃止 (付録 A) | 未登録 (Unknown) |
| `C6` | TrickTrackFlag | uint | TrackEntry | 0〜1 | トリックトラックかどうか | 廃止 (付録 A) | 未登録 (Unknown) |
| `C7` | TrickMasterTrackUID | uint | TrackEntry | 0〜1 | 対応する本来の映像トラックの UID | 廃止 (付録 A) | 未登録 (Unknown) |
| `C4` | TrickMasterTrackSegmentUID | binary | TrackEntry | 0〜1 | 本来の映像トラックのある Segment の UUID | 廃止 (付録 A) | 未登録 (Unknown) |
| `6D80` | ContentEncodings | master | TrackEntry | 0〜1 | 圧縮・暗号化の設定の一覧 | RFC 9559 | 名前で解釈 |
| `6240` | ContentEncoding | master | ContentEncodings | 1〜∞ | 圧縮か暗号化 1 つ | RFC 9559 | 名前で解釈 |
| `5031` | ContentEncodingOrder | uint | ContentEncoding | 1 | 適用の順序 | RFC 9559 | 名前で解釈 |
| `5032` | ContentEncodingScope | uint | ContentEncoding | 1 | 対象 (1 ブロック、2 CodecPrivate、4 次の ContentEncoding) | RFC 9559 | 名前で解釈 |
| `5033` | ContentEncodingType | uint | ContentEncoding | 1 | 0 圧縮、1 暗号化 | RFC 9559 | 名前で解釈 |
| `5034` | ContentCompression | master | ContentEncoding | 0〜1 | 圧縮の設定 | RFC 9559 | 名前で解釈 |
| `4254` | ContentCompAlgo | uint | ContentCompression | 1 | 0 zlib、1 bzlib、2 lzo1x、3 ヘッダ除去 | RFC 9559 | 名前で解釈 |
| `4255` | ContentCompSettings | binary | ContentCompression | 0〜1 | 展開に使うデータ (ヘッダ除去なら省いたバイト列) | RFC 9559 | 名前で解釈 |
| `5035` | ContentEncryption | master | ContentEncoding | 0〜1 | 暗号化の設定 | RFC 9559 | 名前で解釈 |
| `47E1` | ContentEncAlgo | uint | ContentEncryption | 1 | 暗号方式 (5 が AES) | RFC 9559 | 名前で解釈 |
| `47E2` | ContentEncKeyID | binary | ContentEncryption | 0〜1 | 鍵の ID | RFC 9559 | 名前で解釈 |
| `47E7` | ContentEncAESSettings | master | ContentEncryption | 0〜1 | AES の設定 | RFC 9559 | 名前で解釈 |
| `47E8` | AESSettingsCipherMode | uint | ContentEncAESSettings | 1 | 1 AES-CTR、2 AES-CBC | RFC 9559 | 名前で解釈 |
| `47E3` | ContentSignature | binary | ContentEncryption | 0〜1 | 署名 | 廃止 (付録 A) | 名前で解釈 |
| `47E4` | ContentSigKeyID | binary | ContentEncryption | 0〜1 | 署名の鍵の ID | 廃止 (付録 A) | 名前で解釈 |
| `47E5` | ContentSigAlgo | uint | ContentEncryption | 0〜1 | 署名の方式 | 廃止 (付録 A) | 名前で解釈 |
| `47E6` | ContentSigHashAlgo | uint | ContentEncryption | 0〜1 | 署名のハッシュ | 廃止 (付録 A) | 名前で解釈 |
| `1C53BB6B` | Cues | master | Segment | 0〜1 | シーク用の索引 | RFC 9559 | 名前で解釈 |
| `BB` | CuePoint | master | Cues | 1〜∞ | 索引の 1 点 | RFC 9559 | 名前で解釈 |
| `B3` | CueTime | uint | CuePoint | 1 | 時刻 (Segment Ticks) | RFC 9559 | 名前で解釈 |
| `B7` | CueTrackPositions | master | CuePoint | 1〜∞ | トラックごとの位置 | RFC 9559 | 名前で解釈 |
| `F7` | CueTrack | uint | CueTrackPositions | 1 | トラック番号 | RFC 9559 | 名前で解釈 |
| `F1` | CueClusterPosition | uint | CueTrackPositions | 1 | Cluster の Segment Position | RFC 9559 | 名前で解釈 |
| `F0` | CueRelativePosition | uint | CueTrackPositions | 0〜1 | Cluster のデータの先頭からブロックまでの位置 | RFC 9559 | 名前で解釈 |
| `B2` | CueDuration | uint | CueTrackPositions | 0〜1 | ブロックの長さ | RFC 9559 | 名前で解釈 |
| `5378` | CueBlockNumber | uint | CueTrackPositions | 0〜1 | Cluster 内のブロックの番号 (1 から) | RFC 9559 | 名前で解釈 |
| `EA` | CueCodecState | uint | CueTrackPositions | 1 | 対応する CodecState の位置 | RFC 9559 | 名前で解釈 |
| `DB` | CueReference | master | CueTrackPositions | 0〜∞ | 参照するブロックのある Cluster | RFC 9559 | 名前で解釈 |
| `96` | CueRefTime | uint | CueReference | 1 | 参照するブロックの時刻 | RFC 9559 | 名前で解釈 |
| `97` | CueRefCluster | uint | CueReference | 1 | 参照するブロックのある Cluster の位置 | 廃止 (付録 A) | 名前で解釈 |
| `535F` | CueRefNumber | uint | CueReference | 0〜1 | 参照するブロックの番号 | 廃止 (付録 A) | 名前で解釈 |
| `EB` | CueRefCodecState | uint | CueReference | 0〜1 | 参照に対応する CodecState の位置 | 廃止 (付録 A) | 名前で解釈 |
| `1941A469` | Attachments | master | Segment | 0〜1 | 添付ファイルの一覧 | RFC 9559 | 名前で解釈 |
| `61A7` | AttachedFile | master | Attachments | 1〜∞ | 添付ファイル 1 つ | RFC 9559 | 名前で解釈 |
| `467E` | FileDescription | utf-8 | AttachedFile | 0〜1 | 説明 | RFC 9559 | 名前で解釈 |
| `466E` | FileName | utf-8 | AttachedFile | 1 | ファイル名 | RFC 9559 | 名前で解釈 |
| `4660` | FileMediaType | string | AttachedFile | 1 | メディアタイプ (`font/ttf` など) | RFC 9559 | 名前で解釈 |
| `465C` | FileData | binary | AttachedFile | 1 | ファイルの中身 | RFC 9559 | 名前で解釈 |
| `46AE` | FileUID | uint | AttachedFile | 1 | 添付ファイルの UID | RFC 9559 | 名前で解釈 |
| `4675` | FileReferral | binary | AttachedFile | 0〜1 | トラックやコーデックが参照する値 | 廃止 (付録 A) | 名前で解釈 |
| `4661` | FileUsedStartTime | uint | AttachedFile | 0〜1 | 最適化フォントが使われ始める時刻 | 廃止 (付録 A) | 名前で解釈 |
| `4662` | FileUsedEndTime | uint | AttachedFile | 0〜1 | 最適化フォントが使われなくなる時刻 | 廃止 (付録 A) | 名前で解釈 |
| `1043A770` | Chapters | master | Segment | 0〜1 | チャプター | RFC 9559 | 名前で解釈 |
| `45B9` | EditionEntry | master | Chapters | 1〜∞ | エディション (チャプターの組) 1 つ | RFC 9559 | 名前で解釈 |
| `45BC` | EditionUID | uint | EditionEntry | 0〜1 | エディションの UID | RFC 9559 | 名前で解釈 |
| `45BD` | EditionFlagHidden | uint | EditionEntry | 1 | 隠すエディションか | 仕様リポジトリのみ | 名前で解釈 |
| `45DB` | EditionFlagDefault | uint | EditionEntry | 1 | 既定のエディションか | RFC 9559 | 名前で解釈 |
| `45DD` | EditionFlagOrdered | uint | EditionEntry | 1 | 順序付きチャプター (この順に再生) か | RFC 9559 | 名前で解釈 |
| `4520` | EditionDisplay | master | EditionEntry | 0〜∞ | エディション名の表示 | 仕様リポジトリのみ | 名前で解釈 |
| `4521` | EditionString | utf-8 | EditionDisplay | 1 | エディション名 | 仕様リポジトリのみ | 名前で解釈 |
| `45E4` | EditionLanguageIETF | string | EditionDisplay | 0〜∞ | エディション名の言語 (BCP 47) | 仕様リポジトリのみ | 名前で解釈 |
| `B6` | ChapterAtom | master | EditionEntry (自身の中にも) | 1〜∞ | チャプター 1 つ。入れ子にできる | RFC 9559 | 名前で解釈 |
| `73C4` | ChapterUID | uint | ChapterAtom | 1 | チャプターの UID | RFC 9559 | 名前で解釈 |
| `5654` | ChapterStringUID | utf-8 | ChapterAtom | 0〜1 | チャプターの文字列の ID (WebVTT の cue 識別子など) | RFC 9559 | 名前で解釈 |
| `91` | ChapterTimeStart | uint | ChapterAtom | 1 | 開始時刻 (ナノ秒) | RFC 9559 | 名前で解釈 |
| `92` | ChapterTimeEnd | uint | ChapterAtom | 0〜1 | 終了時刻 (ナノ秒、その時刻は含まない) | RFC 9559 | 名前で解釈 |
| `98` | ChapterFlagHidden | uint | ChapterAtom | 1 | 隠すチャプターか | RFC 9559 | 名前で解釈 |
| `4598` | ChapterFlagEnabled | uint | ChapterAtom | 1 | 有効なチャプターか | 仕様リポジトリのみ | 名前で解釈 |
| `6E67` | ChapterSegmentUUID | binary | ChapterAtom | 0〜1 | このチャプターで再生する別の Segment | RFC 9559 | 名前で解釈 |
| `4588` | ChapterSkipType | uint | ChapterAtom | 0〜1 | 飛ばせる内容の種類 (オープニング、CM など) | 仕様リポジトリのみ | 名前で解釈 |
| `6EBC` | ChapterSegmentEditionUID | uint | ChapterAtom | 0〜1 | 別 Segment のどのエディションか | RFC 9559 | 名前で解釈 |
| `63C3` | ChapterPhysicalEquiv | uint | ChapterAtom | 0〜1 | 物理的な単位 (DVD 60、SIDE 50 など) | RFC 9559 | 名前で解釈 |
| `8F` | ChapterTrack | master | ChapterAtom | 0〜1 | チャプターを適用するトラックの一覧 | 仕様リポジトリのみ | 名前で解釈 |
| `89` | ChapterTrackUID | uint | ChapterTrack | 1〜∞ | 適用するトラックの UID | 仕様リポジトリのみ | 名前で解釈 |
| `80` | ChapterDisplay | master | ChapterAtom | 0〜∞ | チャプター名の表示 | RFC 9559 | 名前で解釈 |
| `85` | ChapString | utf-8 | ChapterDisplay | 1 | チャプター名 | RFC 9559 | 名前で解釈 |
| `437C` | ChapLanguage | string | ChapterDisplay | 1〜∞ | チャプター名の言語 (既定 `eng`) | RFC 9559 | 名前で解釈 |
| `437D` | ChapLanguageBCP47 | string | ChapterDisplay | 0〜∞ | チャプター名の言語 (BCP 47) | RFC 9559 | 名前で解釈 |
| `437E` | ChapCountry | string | ChapterDisplay | 0〜∞ | 国コード | RFC 9559 | 名前で解釈 |
| `6944` | ChapProcess | master | ChapterAtom | 0〜∞ | チャプターのコマンド | RFC 9559 | 名前で解釈 |
| `6955` | ChapProcessCodecID | uint | ChapProcess | 1 | 0 Matroska Script、1 DVD メニュー | RFC 9559 | 名前で解釈 |
| `450D` | ChapProcessPrivate | binary | ChapProcess | 0〜1 | コマンドのコーデックの補助データ | RFC 9559 | 名前で解釈 |
| `6911` | ChapProcessCommand | master | ChapProcess | 0〜∞ | コマンド 1 つ | RFC 9559 | 名前で解釈 |
| `6922` | ChapProcessTime | uint | ChapProcessCommand | 1 | 0 チャプター中、1 開始前、2 終了後 | RFC 9559 | 名前で解釈 |
| `6933` | ChapProcessData | binary | ChapProcessCommand | 1 | コマンドの中身 | RFC 9559 | 名前で解釈 |
| `1254C367` | Tags | master | Segment | 0〜∞ | メタデータ | RFC 9559 | 名前で解釈 |
| `7373` | Tag | master | Tags | 1〜∞ | メタデータ 1 組 | RFC 9559 | 名前で解釈 |
| `63C0` | Targets | master | Tag | 1 | 対象 (無ければ Segment 全体) | RFC 9559 | 名前で解釈 |
| `68CA` | TargetTypeValue | uint | Targets | 1 | 対象の階層 (10〜70、既定 50) | RFC 9559 | 名前で解釈 |
| `63CA` | TargetType | string | Targets | 0〜1 | 階層の名前 (`MOVIE` など) | RFC 9559 | 名前で解釈 |
| `63C5` | TagTrackUID | uint | Targets | 0〜∞ | 対象のトラックの UID | RFC 9559 | 名前で解釈 |
| `63C9` | TagEditionUID | uint | Targets | 0〜∞ | 対象のエディションの UID | RFC 9559 | 名前で解釈 |
| `63C4` | TagChapterUID | uint | Targets | 0〜∞ | 対象のチャプターの UID | RFC 9559 | 名前で解釈 |
| `63C6` | TagAttachmentUID | uint | Targets | 0〜∞ | 対象の添付ファイルの UID | RFC 9559 | 名前で解釈 |
| `63C7` | TagBlockAddIDValue | uint | Targets | 0〜∞ | 対象の Block Addition Mapping | 仕様リポジトリのみ | 未登録 (Unknown) |
| `67C8` | SimpleTag | master | Tag (自身の中にも) | 1〜∞ | 名前と値の組。入れ子にできる | RFC 9559 | 名前で解釈 |
| `45A3` | TagName | utf-8 | SimpleTag | 1 | 名前 (`TITLE` など) | RFC 9559 | 名前で解釈 |
| `447A` | TagLanguage | string | SimpleTag | 1 | 言語 (既定 `und`) | RFC 9559 | 名前で解釈 |
| `447B` | TagLanguageBCP47 | string | SimpleTag | 0〜1 | 言語 (BCP 47) | RFC 9559 | 名前で解釈 |
| `4484` | TagDefault | uint | SimpleTag | 1 | 既定の言語の値か | RFC 9559 | 名前で解釈 |
| `44B4` | TagDefaultBogus | uint | SimpleTag | 1 | TagDefault の誤った ID の版 | 廃止 (付録 A) | 名前で解釈 |
| `4487` | TagString | utf-8 | SimpleTag | 0〜1 | 値 (文字列) | RFC 9559 | 名前で解釈 |
| `4485` | TagBinary | binary | SimpleTag | 0〜1 | 値 (バイト列) | RFC 9559 | 名前で解釈 |



# レベル 4: 実務

## 仕様どおりの読み方

1. EBML ヘッダの DocType と DocTypeReadVersion を見て、読めるファイルかを確かめる。
2. Segment の初めの SeekHead から、Info・Tracks・Cues などの位置を知る。最初の SeekHead が、後ろに置いた 2 つ目の SeekHead を指していることもある。
3. Info の TimestampScale と、Tracks のトラックごとのコーデックを読む。
4. 再生するときは Cluster を順に読み、途中に飛ぶときは Cues で Cluster の位置を引く。

知らない ID の要素は読み飛ばし、Void は無視します。IO_Matroska は先頭から全体を読み、木として持ちます ([[設計|Design]] の「parse の流れ」)。

## サイズ不明の要素

生放送のように後ろの長さが決まらないまま書き出すときは、Segment や Cluster のデータサイズを「不明」(値のビットがすべて 1) にします。`test/live.webm` の Segment は `01 ff ff ff ff ff ff ff` です。

```
00000020: 4285 8102 1853 8067 01ff ffff ffff ffff  B....S.g........
```

サイズ不明の要素は、その要素の子になれない要素 (たとえば次の Cluster) が出てきたところ、または親やファイルの終わりで終わったものとします。このため、読む側は要素の親子関係の表を持っている必要があります。IO_Matroska は master 要素に限ってこの読み方をし、build でもサイズ不明のまま書きます。

## CRC-32

master 要素の最初の子に CRC-32 要素 (`BF`) を置くと、残りの子要素すべてのバイト列の CRC-32 (ISO 3309、IEEE の CRC と同じ) を、リトルエンディアンの 4 バイトで持てます。
`test/vp9-flac.mkv` の SeekHead は `11 4d 9b 74 df bf 84 19 45 e7 99 …` で、`19 45 e7 99` が続く 89 バイトの CRC-32 です。中身を変えたら計算し直す必要があります。

## 編集するとき

- 要素の大きさが変わると、後ろの要素の位置がずれ、SeekPosition や CueClusterPosition を直す必要があります。直すとまた大きさが変わることがあるので、変わらなくなるまで繰り返します。
- 小さくしたときは、空いた所に Void を置けば、後ろの位置を変えずに済みます。ffmpeg が SeekHead の後に Void を置くのは、後で目次を大きくするための空きです。
- IO_Matroska の `build()` は位置と CRC-32 を直し、何も変えなければ元と同じバイト列を作ります。直すのは parse で読んだ位置だけです ([[設計|Design]] の「既知の制限」)。

## 推奨される配置

RFC 9559 の 25 節は、実装への推奨として次を挙げています。

- Cluster 1 つは 5 秒か 5 MB までにする。
- 最初の SeekHead の後ろに Void を置き、後で Tags、Chapters、Attachments を足したときに目次を広げられるようにする。
- 多重化するときのトップレベル要素の順は SeekHead、Info、Tracks、Chapters、Attachments、Tags、Cluster の列、Cues。Tags を後で書き換えるときは、元の場所を Void にして Tags を最後に移す。
- 生配信では SeekHead と Cues は役に立たないので書かず、Cluster 以外の要素は全部 Cluster より前に置く。

## コーデックごとの決まり

CodecID と CodecPrivate、ブロックの中身の形は、コーデックごとに決まっています (Matroska のコーデックの仕様)。

| CodecID | CodecPrivate | ブロックの中身 |
|---|---|---|
| `V_VP8` | なし | フレームそのまま |
| `V_VP9` | VP9 の機能の一覧 (入れることが強く勧められている) | フレームそのまま |
| `V_AV1` | `av1C` と同じもの | テンポラルデリミタを除いた OBU の列 ([IO_AV1 の AV1 形式](https://github.com/yoya/IO_AV1/wiki/Format)) |
| `V_MPEG4/ISO/AVC` | `avcC` | 長さ前置の NAL ユニット |
| `V_MPEGH/ISO/HEVC` | `hvcC` | 長さ前置の NAL ユニット ([IO_HEVC の HEVC 形式](https://github.com/yoya/IO_HEVC/wiki/Format)) |
| `A_OPUS` | Opus の識別ヘッダ (`OpusHead`) | Opus のパケット |
| `A_VORBIS` | 最初の 3 つのパケット (ヘッダ) | Vorbis のパケット |

`vp8-opus.webm` の Opus のトラックの CodecPrivate は、`4f 70 75 73 48 65 61 64 …` (`OpusHead`) で始まる 19 バイトです。続く `01 01 38 01 80 bb 00 00` は版 1、1 チャンネル、pre-skip `38 01` (リトルエンディアンで 312 サンプル)、入力サンプリング周波数 48000 です。codec の仕様では CodecDelay を `pre-skip × 1000000000 / 48000` ナノ秒にする決まりで、このファイルの CodecDelay は 312 × 1000000000 / 48000 = 6500000 になっています。SeekPreRoll も勧められている値の 80000000 (80 ミリ秒) です。

### CodecID の全一覧

Matroska のコーデックの仕様 (codec_specs) にある 85 個の CodecID です (2026 年 12 月時点。似たものはまとめた)。接頭辞は `V_` 映像、`A_` 音声、`S_` 字幕、`B_` ボタンです。IO_Matroska は CodecID の文字列を読むだけで、コーデックごとの解釈はしません。

| CodecID | コーデック | CodecPrivate |
|---|---|---|
| `V_AV1` | AV1 | AV1CodecConfigurationRecord (`av1C` と同じ) |
| `V_AVS2` | AVS2-P2 (IEEE 1857.4) | なし |
| `V_AVS3` | AVS3-P2 (IEEE 1857.10) | なし |
| `V_CAVS` | AVS1-P2 JiZhun プロファイル | なし |
| `V_DIRAC` | BBC Dirac | なし |
| `V_FFV1` | FFV1 | 版 0、1 は書かない。版 3 以降は FFV1 Configuration Record |
| `V_JPEG2000` | JPEG 2000 | なし |
| `V_MJPEG` | Motion JPEG | なし |
| `V_MPEGH/ISO/HEVC` | HEVC/H.265 | HEVCDecoderConfigurationRecord (`hvcC`) |
| `V_MPEGI/ISO/VVC` | VVC/H.266 | VVCDecoderConfigurationRecord |
| `V_MPEG1` | MPEG-1 Video | なし |
| `V_MPEG2` | MPEG-2 Video | なし |
| `V_MPEG4/ISO/AVC` | AVC/H.264 | AVCDecoderConfigurationRecord (`avcC`)。後ろに `mvcC` の拡張ブロックが付くことがある |
| `V_MPEG4/ISO/AP` | MPEG-4 Part 2 Advanced Profile | なし |
| `V_MPEG4/ISO/ASP` | MPEG-4 Part 2 ASP (DivX5、XviD) | なし |
| `V_MPEG4/ISO/SP` | MPEG-4 Part 2 SP (DivX4) | なし |
| `V_MPEG4/MS/V3` | Microsoft MPEG-4 V3 (DivX3 など) | なし |
| `V_MS/VFW/FOURCC` | Video for Windows のコーデック | BITMAPINFOHEADER (リトルエンディアン) |
| `V_QUICKTIME` | QuickTime の映像 | `stsd` の映像記述の後ろの追加データ |
| `V_PRORES` | Apple ProRes | 種類の FourCC (`apch` など) |
| `V_REAL/RV10` 〜 `RV40` | RealVideo (4 種) | real_video_props_t (ビッグエンディアン) |
| `V_THEORA` | Theora | 最初の 3 パケット (Xiph レーシングで長さを前置) |
| `V_UNCOMPRESSED` | 非圧縮映像 | なし (画素形式は UncompressedFourCC) |
| `V_VC1` | VC-1 | VC1DecSpecStruc |
| `V_VP8` | VP8 | なし |
| `V_VP9` | VP9 | VP9 Codec Feature Metadata (入れることが強く勧められている) |
| `A_AAC` | AAC | AudioSpecificConfig |
| `A_AAC/MPEG2/*`、`A_AAC/MPEG4/*` | AAC のプロファイル別 (9 種) | なし |
| `A_AC3` | AC-3 | なし |
| `A_AC3/BSID9`、`A_AC3/BSID10` | bsid 9、10 の AC-3 | なし (使わないことが推奨されている) |
| `A_ALAC` | Apple Lossless | ALAC の magic cookie |
| `A_ATRAC/AT1` | ATRAC1 | なし |
| `A_DTS`、`A_DTS/EXPRESS`、`A_DTS/LOSSLESS` | DTS (3 種) | なし |
| `A_EAC3` | E-AC-3 | なし |
| `A_FLAC` | FLAC | 最初の音声フレームより前の FLAC のデータ全部 |
| `A_MLP` | MLP | なし |
| `A_MPEG/L1`、`L2`、`L3` | MPEG Audio Layer I、II、III | なし |
| `A_MS/ACM` | Audio Compression Manager のコーデック | WAVEFORMATEX |
| `A_REAL/14_4`、`28_8`、`ATRC`、`COOK`、`RALF`、`SIPR` | RealAudio 系 (6 種) | real_audio_v4_props_t か v5 |
| `A_OPUS` | Opus | Identification Header (`OpusHead`)。必須 |
| `A_PCM/FLOAT/IEEE` | 浮動小数点 PCM | なし |
| `A_PCM/INT/BIG` | 整数 PCM (ビッグエンディアン) | なし |
| `A_PCM/INT/LIT` | 整数 PCM (リトルエンディアン) | なし |
| `A_QUICKTIME`、`A_QUICKTIME/QDMC`、`A_QUICKTIME/QDM2` | QuickTime の音声 | `stsd` の音声記述の後ろの追加データ |
| `A_TRUEHD` | Dolby TrueHD | なし |
| `A_TTA1` | TTA | TTA のヘッダ |
| `A_VORBIS` | Vorbis | 最初の 3 パケット (Xiph レーシングで長さを前置) |
| `A_WAVPACK4` | WavPack | WavpackHeader の版 (16 ビット、リトルエンディアン) |
| `S_ARIBSUB` | ARIB STD-B24 字幕 | コーデックの仕様で定義 |
| `S_DVBSUB` | DVB 字幕 | コーデックの仕様で定義 |
| `S_HDMV/PGS` | Blu-ray の PGS 字幕 | なし |
| `S_HDMV/TEXTST` | Blu-ray のテキスト字幕 | コーデックの仕様で定義 |
| `S_KATE` | Kate | Kate のヘッダ (Xiph レーシング) |
| `S_IMAGE/BMP` | ビットマップ字幕 | なし |
| `S_TEXT/ASS` | Advanced SubStation Alpha | `[Script Info]` とスタイルの節 (下の「仕様の食い違い」) |
| `S_TEXT/ASCII` | ASCII テキスト | なし |
| `S_TEXT/SSA` | SubStation Alpha | `[Script Info]` とスタイルの節 |
| `S_TEXT/USF` | Universal Subtitle Format | あってもよい |
| `S_TEXT/UTF8` | UTF-8 テキスト | なし |
| `S_TEXT/WEBVTT` | WebVTT | 最初の cue より前の部分 |
| `S_VOBSUB` | DVD の VobSub | `.idx` の `palette:` と `size:` の行 |
| `B_VOBBTN` | DVD のボタン | (記載なし) |

`V_MS/VFW/FOURCC` は AVI と相互に移し替えるための ID で、CodecPrivate は Windows の BITMAPINFOHEADER です。`A_MS/ACM` の CodecPrivate は WAVEFORMATEX で、データはリトルエンディアンです。`B_VOBBTN` のフレームは、文字列 `butonDVD` (綴りは仕様のまま) と幅、高さ、予約 4 バイトの後に DVD の PCI パケットが続く形です。

## よくある落とし穴

- **位置の基準**: SeekPosition などはファイルの先頭からではなく Segment のデータの先頭からです。
- **時刻の単位**: Duration とブロックの時刻は TimestampScale 単位です。Duration は float です。
- **書かれていない値**: 既定値のある要素は省略されることがあります (TimestampScale の 1000000、FlagDefault の 1、Language の `eng` など)。
- **大きな uint**: TrackUID などは 64 ビットいっぱいの値で、符号付きの整数では負になります。IO_Matroska は PHP_INT_MAX を超える値を 10 進の文字列で持ちます。
- **ContentEncoding**: トラックによっては、ブロックの先頭の決まったバイトを省いたり (ヘッダ除去)、zlib で圧縮したりしています。IO_Matroska はこれを解かず、格納されたまま返します。
- **途中で切れたファイル**: 録画の途中で止まったファイルは、最後の要素がデータサイズより短くなります。IO_Matroska は読めたところまでを木にして `warnings` に記録します。

## 実装の癖と脆弱性

- ReferenceBlock の値: 仕様リポジトリの定義は、昔の Matroska の書き手が実際に依存するブロックではなく「過去のどれかのブロック」を指す値を書いていた、と注記しています。値 0 は「単独では復号できないが、参照先は分からない」の意味に使えます。
- OldStereoMode (`53B9`): libmatroska 0.9.0 までが使っていた誤った StereoMode の要素で、使ってはいけない (MUST NOT) とされています (maxver は 2)。今は StereoMode (`53B8`) を使います。
- TagDefaultBogus (`44B4`): 仕様リポジトリの定義は「ID の誤った TagDefault (`4484`) の変種」としていて、付録 A に残っています。
- DivX のトリックトラック: Trick で始まる 5 要素と ReferenceFrame、ReferenceOffset、ReferenceTimestamp は、DivX の Smooth FF/RW (早送り・巻き戻し用の映像トラック) のための要素です。RFC 9559 では廃止になりました。IO_Matroska のスキーマにも入っていないので `Unknown` と出ます。
- CVE-2019-13615: VLC が使っていた libebml 1.3.6 より前の版で、`EbmlElement::FindNextElement` にヒープの範囲外読み出しがありました。
- CVE-2019-14970: VLC 3.0.7.1 の mkv モジュール (`mkv::event_thread_t`) で、細工した .mkv によるヒープバッファオーバーフローがありました。RFC 9559 の 26 節は、攻撃の例としてチャプターコーデックがホストで望まないコマンドを実行することも挙げています。

## 仕様の誤植・食い違い

2026 年 12 月時点の文書で確かめたものです。

- RFC 9559 の 7 節に、DocTypeReadVersion を `DocReadTypeVersion` と書いた箇所が 1 つあります。
- RFC 9559 の 10 節は、ブロックのトラック番号を「8 バイトまでの VINT」としていますが、10.1 節の図の説明では長さを 8〜56 ビット (7 バイトまで) と書いています。
- codec_specs の `S_TEXT/ASS` は、説明では「`[V4+ Styles]` があるときに使う」としながら、Initialization では CodecPrivate に `[V4 Styles]` を入れるとしています。`S_TEXT/SSA` は逆で、説明では `[V4+ Styles]` があるときは使わないとしながら、Initialization では `[V4+ Styles]` を入れるとしています。2 つの Initialization の節の名前が入れ違っていると読めます。
- ChapterTrack (`8F`)、ChapterFlagEnabled (`4598`)、EditionFlagHidden (`45BD`) は ebml_matroska.xml に minver なしで載っていますが、RFC 9559 の本文と IANA の表にはありません。RFC だけを見て実装すると、これらは知らない要素になります。

## 安全

Matroska のファイルを読むプログラムでは、次の点に気を付けます。

- **データサイズの検査**: 8 バイトの VINT は非常に大きな値になります。親の範囲やファイルの残りを超えないかを確かめ、そのままメモリの確保に使わないようにします。
- **入れ子の深さ**: master 要素を深く入れ子にしたファイルで、再帰で読むプログラムのスタックがあふれないようにします。
- **レーシングの大きさ**: フレームの大きさの合計がブロックの大きさを超えないか、Xiph の 255 の続きが終わるかを確かめます。
- **圧縮**: ContentCompression の zlib を展開するときは、展開後の大きさに上限を設けます。
- **位置の値**: SeekPosition や CueClusterPosition がファイルの外や、要素の途中を指していることがあります。

## 道具

| 道具 | 使い方 |
|---|---|
| `mkvinfo` (MKVToolNix) | 要素木を表示する |
| `mkvextract` (MKVToolNix) | トラックや添付ファイルを取り出す |
| `ffprobe -show_streams -show_format in.mkv` | トラックとファイルの情報 |
| `xxd in.mkv` | バイト列をそのまま見る |
| `php sample/matroskadump.php -f in.mkv` | IO_Matroska で要素木を出す (`-v` で全要素の位置とサイズ、`-h` で 16 進ダンプ) |
| `php sample/matroskainfo.php in.mkv` | トラックやタグの要約 |

## うんちく

- WebM は DocType の違う Matroska: EBML ヘッダの DocType が `webm` になり、使える要素とコーデックが絞られています。RFC 8794 の DocType の表は `matroska` と `webm` を予約しています。
- 日付の元期が 2001 年: date 型は 2001-01-01 からのナノ秒です。8 バイトの符号付きで、前後約 292 年を表せます。
- CRC は勧められているが: RFC 8794 はトップレベルの master 要素に CRC-32 を付けることを勧めていますが (SHOULD)、RFC 9559 の 26 節は、Tracks の CRC が合わないときの扱いの例で、ほとんどの読み手は確かめもしないと書いています。

## EBML lacing を 03 85 BD C2 から手でほどく

`full.mkv` の SimpleBlock の lace header は `03 85 BD C2` です。先頭の `03` はフレーム数 − 1 なので、フレームは 4 つです。`85` はマーカーを外すと 5 で、これが 1 つ目の長さです。符号付きの差分になるのは続く 2 つだけです。1 バイトの VINT の差分は、下位 7 ビットから 63 を引きます。`BD` は 61 − 63 = −2、`C2` は 66 − 63 = +3 で、長さは 5、3、6 バイトになります。

4 つ目の長さの VINT はありません。ヘッダを除いたフレームデータ全体の 16 バイトから 5 + 3 + 6 を引いた 2 バイトが 4 つ目です。中身は `11111`、`222`、`333333`、`44` です。1 つ目の長さまで符号付きとして読むと、最初の 1 バイトから読み違えます ([RFC 9559 の EBML lacing](https://www.rfc-editor.org/rfc/rfc9559.html#section-10.3.3))。

```mermaid
flowchart TD
A["85 → 5"] --> B["BD → 5 − 2 = 3"]
B --> C["C2 → 3 + 3 = 6"]
C --> E["残り 2 バイト"]
D["全フレームで 16 バイト"] --> E
```

[テストデータ生成コード](https://github.com/yoya/IO_Matroska/blob/master/tests/data/make.php) · [テストの期待値](https://github.com/yoya/IO_Matroska/blob/master/tests/run.php)

## 仕様

- [RFC 8794: Extensible Binary Meta Language](https://www.rfc-editor.org/rfc/rfc8794) (EBML。VINT、要素、型、CRC-32、Void)
- [RFC 9559: Matroska Media Container Format Specification](https://www.rfc-editor.org/rfc/rfc9559) (要素の一覧、ブロックとレーシング、Segment の中の位置)
- [Matroska のコーデックの仕様](https://www.matroska.org/technical/codec_specs.html) (CodecID と CodecPrivate)
- [WebM Container Guidelines](https://www.webmproject.org/docs/container/) (WebM で使える要素とコーデック)
- [ebml_matroska.xml](https://github.com/ietf-wg-cellar/matroska-specification/blob/master/ebml_matroska.xml) (仕様リポジトリの要素の定義。全一覧と列挙値はここから)
- [RFC 8794 の 17 節](https://www.rfc-editor.org/rfc/rfc8794#section-17) (要素 ID の範囲と予約値、DocType の予約)
- [RFC 9559 の付録 A](https://www.rfc-editor.org/rfc/rfc9559#appendix-A) (廃止した要素) と [27 節](https://www.rfc-editor.org/rfc/rfc9559#section-27) (IANA の表)
- [Matroska の発表](https://lists.xiph.org/pipermail/advocacy/2002-December/000455.html) と [Steve Lhomme の補足](https://lists.xiph.org/pipermail/flac-dev/2002-December/001117.html) (Xiph.org のメーリングリスト、2002 年 12 月 7 日)
- [CVE-2019-13615](https://nvd.nist.gov/vuln/detail/CVE-2019-13615)、[CVE-2019-14970](https://nvd.nist.gov/vuln/detail/CVE-2019-14970) (NVD)
