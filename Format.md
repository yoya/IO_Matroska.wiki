[[Home]] > [[Matroska 形式|Format]]

# Matroska 形式

Matroska (mkv) と WebM のファイルが、どんな部品でどう並んでいるかを、段階を追って説明します。
はじめての人は「レベル 1」から、形式を知っていて IO_Matroska で読みたい人は「レベル 3」から読んでください。
IO_Matroska での読み方は [[設計|Design]]、[[利用方|Usage]]、[[サンプル一覧|Samples]] にあります。

| レベル | 対象 | 内容 |
|---|---|---|
| 1. 入門 | mkv や WebM を使ったことがある人 | Matroska とは何か、全体の形 |
| 2. 基礎 | バイナリを読んでみたい人 | EBML の要素、VINT、実際のバイト列 |
| 3. 詳細 | パーサを書く・直す人 | 主な要素の ID と型、SeekHead・Cues の位置、SimpleBlock、レーシング |
| 4. 実務 | 実際のファイルを扱う人 | 読む手順、サイズ不明の要素、CRC-32、編集、コーデックごとの決まり、落とし穴、道具 |

例には IO_Matroska の `test/` にあるファイルを使います。`test/vp8-opus.webm` は ffmpeg で作った 1 秒の WebM (VP8 64x48、Opus 48kHz) で、6890 バイトです。

# レベル 1: 入門

## Matroska とは

Matroska は、映像・音声・字幕などをまとめて 1 つのファイルに入れる入れ物 (コンテナ) の形式です。2002 年 12 月に Steve Lhomme らが始め、名前はロシアの入れ子人形マトリョーシカから来ています。
仕様は IETF で標準になっていて、土台の EBML が RFC 8794 (2020 年 7 月)、Matroska 自体が RFC 9559 (2024 年 10 月) です。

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

フレームの時刻は `(Cluster の Timestamp + ブロックの差) × TimestampScale` ナノ秒です。`vp8-opus.webm` のトラック 1 の 2 つ目のブロックは、差が 100 で、TimestampScale が 1000000 なので 0.1 秒です。

## レーシング

1 つのブロックに、同じトラックの小さなフレームをいくつも詰めることをレーシングと呼びます。音声でよく使います。フラグの LACING の 2 ビットで方式を表し、フレームの数 − 1 (1 バイト) の後に、最後以外のフレームの大きさが続きます。

| LACING | 方式 | フレームの大きさの書き方 |
|---|---|---|
| `00` | なし | (1 フレーム) |
| `01` | Xiph | 255 を足していく (255 が続けば次のバイトも足す) |
| `11` | EBML | 最初は VINT、2 つ目からは前との差を符号付きの VINT で |
| `10` | 固定長 | 書かない (残りを等分) |

`test/` のファイルはレーシングを使っていません。IO_Matroska は 3 つの方式をすべてほどけます ([[利用方|Usage]] の「ブロックとフレームを読む」)。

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

`vp8-opus.webm` の Opus のトラックの CodecPrivate は、`4f 70 75 73 48 65 61 64 …` (`OpusHead`) で始まる 19 バイトです。

## よくある落とし穴

- **位置の基準**: SeekPosition などはファイルの先頭からではなく Segment のデータの先頭からです。
- **時刻の単位**: Duration とブロックの時刻は TimestampScale 単位です。Duration は float です。
- **書かれていない値**: 既定値のある要素は省略されることがあります (TimestampScale の 1000000、FlagDefault の 1、Language の `eng` など)。
- **大きな uint**: TrackUID などは 64 ビットいっぱいの値で、符号付きの整数では負になります。IO_Matroska は PHP_INT_MAX を超える値を 10 進の文字列で持ちます。
- **ContentEncoding**: トラックによっては、ブロックの先頭の決まったバイトを省いたり (ヘッダ除去)、zlib で圧縮したりしています。IO_Matroska はこれを解かず、格納されたまま返します。
- **途中で切れたファイル**: 録画の途中で止まったファイルは、最後の要素がデータサイズより短くなります。IO_Matroska は読めたところまでを木にして `warnings` に記録します。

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
