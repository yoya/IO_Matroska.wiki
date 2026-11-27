[[Home]] > [[機能|API]]

# 機能

クラスごとのプロパティとメソッドの一覧です。要素の持ち方や値の型は [[設計|Design]]、コード例は [[利用方|Usage]] にあります。
パス (`$path`) は要素名を `/` でつないだものです (`Segment/Info/Title` など)。

## IO_Matroska

`require_once 'IO/Matroska.php';`

| メソッド | 内容 |
|---|---|
| `parse($matroskadata)` | ファイルを読み、`elements` を作る。先頭が EBML 要素でなければ例外。読めなかった部分は `warnings` に記録する |
| `build($opts = array())` | `elements` からファイルを作って返す。`$opts['fixup']` (既定 true) で SeekPosition, CueClusterPosition, Position を直し、`$opts['crc']` (既定 true) で CRC-32 を計算し直す |
| `dump($opts = array())` | 要素木と `warnings` を表示する。`$opts['hexdump']` で binary の要素を 16 進ダンプし、`$opts['verbose']` で値の要素にも位置とサイズを付ける |
| `find($path)` | 最上位からパスに合う最初の要素。無ければ `null` |
| `findAll($path)` | 最上位からパスに合うすべての要素の配列 |
| `getValue($path, $default = null)` | `find($path)` の値。無ければ `$default` |
| `remove($path)` | パスに合う要素をすべて消し、消した数を返す |
| `getBlocks($trackNumber = null)` | SimpleBlock と Block の一覧。`['Cluster' => その Cluster の Timestamp, 'Element' => 要素, 'BlockGroup' => BlockGroup の要素か null]` の配列 |
| `getFrames($elem)` | SimpleBlock / Block の要素から、レーシングをほどいたフレームのバイト列の配列を返す |
| `getInfo()` | 要約の連想配列 (DocType, Title, Duration (秒), TimestampScale, Tracks, Clusters, Cues, Chapters, Attachments, Tags など) |
| `IO_Matroska::parseBlock($data)` | SimpleBlock / Block のバイト列のヘッダを解釈する ([[設計|Design]] の「ブロック」)。壊れていれば例外 |
| `IO_Matroska::dateString($date)` | date の値 (ナノ秒) を `2001-01-01T00:00:01.5Z` のような文字列にする |

| プロパティ・定数 | 内容 |
|---|---|
| `_matroskadata` | `parse()` に渡したデータ |
| `elements` | 最上位の要素 (EBML, Segment) の配列 |
| `warnings` | parse で記録した警告の文字列の配列 |
| `IO_Matroska::SIGNATURE` | `"\x1A\x45\xDF\xA3"` (EBML 要素の ID) |
| `IO_Matroska::DATE_EPOCH` | 978307200 (2001-01-01T00:00:00Z の UNIX 時刻) |
| `IO_Matroska::$trackTypeName` | TrackType の値 → `video`, `audio`, `subtitle` などの名前 |
| `IO_Matroska::$lacingName` | レーシングの値 → `no`, `Xiph`, `fixed`, `EBML` |

`parseChildren()`, `parseElement()`, `dumpElement()`, `valueString()`, `buildElements()`, `buildElement()`, `fixupPositions()` は parse / dump / build の中で使うものです。

## IO_Matroska_Element

`require_once 'IO/Matroska.php';` で読み込まれます。

| メソッド | 内容 |
|---|---|
| `__construct($nameOrID, $value = null)` | 要素名か要素 ID から要素を作る。知らない名前なら例外、知らない ID なら `Unknown` の binary |
| `isMaster()` | master 要素か |
| `idString()` | ID の 16 進表記 (`0x1549A966` など) |
| `find($path)` / `findAll($path)` / `getValue($path, $default = null)` | この要素からの相対パスで探す (`IO_Matroska` と同じ) |
| `appendChild($elem)` | 子要素を末尾に足し、足した要素を返す |
| `removeChild($elem)` | 子要素を消す (同じオブジェクトのもの)。消せたら `true` |
| `setChildValue($name, $value)` | 名前が `$name` の子要素の値を書き換える。無ければ作って足す。その要素を返す |
| `decodeData($data)` | バイト列を `type` に従って値にする |
| `encodeData()` | `value` をバイト列にする。値が元の `_data` と同じなら `_data` を返す |

プロパティは [[設計|Design]] の「要素」にあります。

## IO_Matroska_Schema

| メソッド・プロパティ | 内容 |
|---|---|
| `IO_Matroska_Schema::getByID($id)` | `['id', 'name', 'type', 'parents']`。無ければ `null` |
| `IO_Matroska_Schema::getByName($name)` | 同上 |
| `IO_Matroska_Schema::isChildOf($id, $parentName)` | `$id` の要素が `$parentName` の子になれるか。知らない ID と、どこにでも置ける要素 (Void, CRC-32) は `true` |
| `IO_Matroska_Schema::$elements` | 要素名 → `array(ID, 型, 親)` の表。親は要素名か、その配列 (`''` は最上位、`'*'` はどこでも) |

## IO_Matroska_Bit

`IO_Bit` のメソッドに加えて、次のものがあります。

| メソッド | 内容 |
|---|---|
| `getVINT()` | VINT を読み、`array(値 (マーカーを除く), バイト数, 全ビット 1 か)` を返す。先頭が 0 なら例外 |
| `getElementID()` | 要素 ID を読み、`array(ID (マーカーを含む), バイト数)` を返す。5 バイト以上なら例外 |
| `getElementSize()` | データサイズを読み、`array(サイズ, バイト数)` を返す。サイズ不明ならサイズは `null` |
| `putElementID($id)` / `putElementSize($size, $length = null)` | 要素 ID とデータサイズを書く |
| `IO_Matroska_Bit::encodeElementID($id)` | 要素 ID のバイト列 |
| `IO_Matroska_Bit::encodeElementSize($size, $length = null)` | データサイズのバイト列。`$length` に収まればその長さ、収まらなければ最短。`$size` が `null` ならサイズ不明 |
| `IO_Matroska_Bit::decodeUnsigned($data)` / `encodeUnsigned($value)` | uint (0〜8 バイト)。PHP_INT_MAX を超える値は 10 進の文字列 |
| `IO_Matroska_Bit::decodeSigned($data)` / `encodeSigned($value)` | int (0〜8 バイト、2 の補数) |
| `IO_Matroska_Bit::decodeFloat($data)` / `encodeFloat($value, $length = 8)` | float (0, 4, 8 バイト) |

## その他

| クラス | 内容 |
|---|---|
| `IO_Matroska_Exception` | IO_Matroska の例外 (`Exception` の派生)。データが足りないときは IO_Bit の `IO_Bit_Exception` が出ることもある |
