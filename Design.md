[[Home]] > [[設計|Design]]

# 設計

使い方の例は [[利用方|Usage]]、プロパティとメソッドの一覧は [[機能|API]]、サンプルは [[サンプル一覧|Samples]] にあります。

## クラス

| クラス | 役割 |
|---|---|
| `IO_Matroska` | ファイル全体。要素木 (`elements`) の parse / build / dump、パスでの検索と削除、要約 (`getInfo()`)、ブロックとフレームの取り出し |
| `IO_Matroska_Element` | 要素 1 個。ID・名前・型と、値 (`value`) か子要素 (`children`) を持つ |
| `IO_Matroska_Schema` | 要素の定義表 (名前 → ID, 型, 親)。ID や名前から定義を引く |
| `IO_Matroska_Bit` | `IO_Bit` に、EBML の可変長整数 (VINT)・要素 ID・データサイズの読み書きと、値の符号化・復号を足したもの |
| `IO_Matroska_Exception` | IO_Matroska の例外 |
| `IO_Bit` (別パッケージ) | バイト・ビット単位の読み書き |

## 要素 (`IO_Matroska_Element`)

| プロパティ | 内容 |
|---|---|
| `id` | 要素 ID (VINT のマーカーのビットを含んだ値。EBML なら `0x1A45DFA3`) |
| `name` | 要素名 (`Segment`, `Title` など)。定義表に無い ID なら `Unknown` |
| `type` | `master`, `uint`, `int`, `float`, `string`, `utf8`, `date`, `binary` のどれか |
| `value` | 値 (master 以外)。型ごとの持ち方は次の「値の型」 |
| `children` | 子要素の配列 (master のみ) |
| `block` | SimpleBlock / Block のヘッダを解釈したもの (下の「ブロック」)。表示用で、build では使わない |
| `offset` / `dataOffset` | parse したデータの中での、要素の先頭とデータの先頭の位置。作った要素では `null` |
| `sizeLength` | データサイズの VINT のバイト数。build で、収まる限りこの長さで書く |
| `dataSize` | 実際に読んだデータの長さ (切れていれば切れたところまで、サイズ不明なら子要素の終わりまで) |
| `unknownSize` | データサイズが「不明」(全ビット 1) だった |
| `truncated` | データがファイルの終わりで切れていた |

`_` で始まるプロパティ (`_data`, `_origValue`, `_origChildOffsets`, `_newOffset`, `_newDataOffset`) は build のための内部用です。

## 値の型

| 型 | `value` |
|---|---|
| `uint` | int。PHP_INT_MAX を超えるもの (TrackUID など) は 10 進の文字列 |
| `int` | int |
| `float` | float (4 バイトでも 8 バイトでも) |
| `string` / `utf8` | 最初の NUL の手前までの文字列 (後ろの NUL の詰め物は除く) |
| `date` | 2001-01-01T00:00:00Z からのナノ秒 (int)。`IO_Matroska::dateString()` で ISO 8601 の文字列にできる |
| `binary` | バイト列 |

定義表に無い要素と、型どおりに解釈できなかった要素 (長さが 9 バイト以上の uint など) は `binary` として持ちます。後者は `warnings` に記録します。

## ブロック (`block`)

SimpleBlock と Block は、parse のときにヘッダを解釈して `block` に入れます。

| キー | 内容 |
|---|---|
| `TrackNumber` | トラック番号 |
| `Timecode` | Cluster の Timestamp からの相対時刻 (符号付き 16 ビット) |
| `Keyframe` / `Discardable` | SimpleBlock のフラグ (Block では意味を持たない) |
| `Invisible` | フラグ |
| `Lacing` | 0: なし, 1: Xiph, 2: 固定長, 3: EBML |
| `HeaderSize` | ヘッダ (レーシングの情報を含む) のバイト数 |
| `FrameSizes` | 各フレームのバイト数の配列 |

## parse の流れ

1. 先頭 4 バイトが EBML 要素の ID (`1A 45 DF A3`) でなければ例外。
2. 要素 ID とデータサイズを読み、定義表から名前と型を引く。
   - master なら、データの範囲の中で子要素を続けて読む。
   - サイズ不明の master は、その要素の子になれない要素 (定義表の親が違う要素) が現れたところで終わったものとする。知らない ID は子として読む。
   - それ以外は型に従って値を解釈し、元のバイト列も `_data` に覚えておく (binary を除く)。
3. データサイズが親の範囲を越えていたら、範囲の終わりで切り、`truncated` にして `warnings` に記録する。
4. 要素が読めなくなったら (VINT の先頭が 0 など)、その階層の残りを読み飛ばし、`warnings` に記録する。

## build の流れ

1. 要素を先頭から書く。
   - master 以外: 値が元の `_data` を解釈したものと同じなら、`_data` をそのまま書く。違えば型に従って符号化する (uint と int は最短のバイト数、float は元が 4 バイトなら 4 バイト、それ以外は 8 バイト)。
   - データサイズは元の `sizeLength` で書く。収まらなければ最短の長さにする。サイズ不明だった要素はサイズ不明のまま書く。
   - 先頭の子が CRC-32 の master は、残りの子のバイト列から CRC-32 を計算し直す (`crc`)。
2. 各要素を書いた位置を覚え、Segment ごとに次を直す (`fixup`)。直したら 1. からやり直し、変わらなくなるまで繰り返す。
   - SeekHead の SeekPosition: 元の位置にあった要素の新しい位置にする。指していた要素を消していたら、その Seek を消す。
   - Cues の CueClusterPosition と Cluster の Position: その Cluster の新しい位置にする。

位置はすべて Segment のデータの先頭からの相対値です。何も変えなければ、元と同じバイト列になります。

# 既知の制限

- ファイル全体をメモリに読み込む。PHP は 64 ビットが必要 (8 バイトの整数を `pack('J')` で扱う)。
- Composer で入れた場合、`IO/Matroska/Bit.php` はカレントディレクトリの `vendor/autoload.php` を読み、無ければ include_path の `IO/Bit.php` を読む。`vendor/` の無いディレクトリで実行し、include_path にも IO_Bit が無いと読み込みに失敗する。
- 位置を直すのは parse で読んだ SeekPosition, CueClusterPosition, Position だけ。自分で足した Seek や CuePoint の位置は直さない。新しく足した最上位の要素への Seek も作らない。
- Cluster の中身 (ブロック) を変えたときの CueRelativePosition, CueBlockNumber, PrevSize は直さない。
- `block` を書き換えても build には反映されない。ブロックを変えるときは `value` (バイト列) を書き換える。
- ContentEncodings (ヘッダ除去・圧縮・暗号化) は解かない。`getFrames()` は格納されているバイト列のまま返す。
- 要素 ID は 4 バイトまで、データサイズは 8 バイトまで読む (EBMLMaxIDLength, EBMLMaxSizeLength の既定値)。それより長い ID や 0 で始まる VINT に当たると、その階層の残りを読み飛ばして `warnings` に記録する。
- string と utf8 の文字の検査はしない。
- `getInfo()` は、書かれていない値に仕様の既定値を入れる (Language は `eng`、FlagDefault は 1、TimestampScale は 1000000、SamplingFrequency は 8000)。
- `matroskaedit.php` は、コマンドラインに書いた順に関係なく、`-d` (削除) をすべてしてから `-s` (書き換え) をする。
- `matroskaextract.php` の IVF のタイムベースは 1/1000 秒。AV1 は各フレームの前に Temporal Delimiter OBU を足す。IVF にしないトラックはフレームをつなげただけになる。
