[[Home]] > [[利用方|Usage]]

# 利用方

プロパティとメソッドの一覧は [[機能|API]]、要素の持ち方は [[設計|Design]]、コマンドで使うときは [[サンプル一覧|Samples]] を見てください。
例は IO_Matroska のディレクトリで、`test/` のファイルを使って動かしたものです。

## 要素を読む

要素は `Segment/Info/Title` のように名前を `/` でつないだパスで探します。`find()` は最初の 1 つ、`findAll()` はすべてを返し、`getValue()` は値 (無ければ第 2 引数) を返します。
要素からも、その要素からの相対パスで同じように探せます。

```php
require_once 'IO/Matroska.php';

$mkv = new IO_Matroska();
$mkv->parse(file_get_contents('test/vp9-flac.mkv'));
echo $mkv->getValue('EBML/DocType'), " ", $mkv->getValue('Segment/Info/Title'), PHP_EOL;
$scale = $mkv->getValue('Segment/Info/TimestampScale', 1000000);
echo "duration: ", $mkv->getValue('Segment/Info/Duration') * $scale / 1e9, " sec", PHP_EOL;
foreach ($mkv->findAll('Segment/Tracks/TrackEntry') as $entry) {
    echo $entry->getValue('TrackNumber'), ": ", $entry->getValue('CodecID');
    if ($video = $entry->find('Video')) {
        echo " ", $video->getValue('PixelWidth'), "x", $video->getValue('PixelHeight');
    }
    if ($audio = $entry->find('Audio')) {
        echo " ", $audio->getValue('SamplingFrequency'), "Hz ", $audio->getValue('Channels'), "ch";
    }
    echo " lang:", $entry->getValue('Language', 'eng'), PHP_EOL;
}
```

```
matroska IO_Matroska test
duration: 1 sec
1: V_VP9 64x48 lang:und
2: A_FLAC 8000Hz 1ch lang:jpn
```

Duration は TimestampScale (ナノ秒) 単位の float です。まとめて知りたいときは `getInfo()` が便利です ([[サンプル一覧|Samples]] の matroskainfo.php)。

## ブロックとフレームを読む

`getBlocks()` は SimpleBlock と、BlockGroup の中の Block を、ファイルの順に返します。トラック番号で絞れます。
`getFrames()` はレーシングをほどいたフレームのバイト列の配列を返します。

```php
require_once 'IO/Matroska.php';

$mkv = new IO_Matroska();
$mkv->parse(file_get_contents('test/vp8-opus.webm'));
foreach (array_slice($mkv->getBlocks(1), 0, 3) as $b) {
    $block = $b['Element']->block;
    $frames = $mkv->getFrames($b['Element']);
    echo "time:", $b['Cluster'] + $block['Timecode'], " key:", $block['Keyframe'],
         " frames:", count($frames), " bytes:", strlen($frames[0]), PHP_EOL;
}
```

```
time:0 key:1 frames:1 bytes:1109
time:100 key:0 frames:1 bytes:294
time:200 key:0 frames:1 bytes:288
```

時刻は TimestampScale 単位 (この例では 1 ミリ秒) です。

## 編集して書き出す

値は `value` を書き換えます。`setChildValue()` は子の要素があれば書き換え、無ければ作ります。
`remove()` はパスに合う要素をすべて消します。`build()` は SeekHead などの位置と CRC-32 を新しい配置に合わせて直します。

```php
require_once 'IO/Matroska.php';

$mkv = new IO_Matroska();
$mkv->parse(file_get_contents('test/vp9-flac.mkv'));
$info = $mkv->find('Segment/Info');
$info->setChildValue('Title', 'A new and much longer title');  // 既存の Title を書き換え
$info->setChildValue('DateUTC', 0);                             // 無ければ作る (2001-01-01T00:00:00Z)
$mkv->find('Segment/Tracks/TrackEntry/Language')->value = 'eng';
$mkv->remove('Segment/Tags');
$out = $mkv->build();

$mkv2 = new IO_Matroska();
$mkv2->parse($out);
$seg = $mkv2->find('Segment');
foreach ($seg->findAll('SeekHead/Seek') as $seek) {
    $id = hexdec(bin2hex($seek->getValue('SeekID')));
    $target = IO_Matroska_Schema::getByID($id)['name'];
    $pos = $seek->getValue('SeekPosition');
    $elem = $seg->find($target);
    echo "$target: $pos ", ($elem->offset - $seg->dataOffset === $pos) ? "ok" : "NG", PHP_EOL;
}
echo strlen($out), " ", $mkv2->getValue('Segment/Info/Title'), PHP_EOL;
```

```
Info: 146 ok
Tracks: 265 ok
Chapters: 491 ok
Attachments: 580 ok
Cues: 7183 ok
7263 A new and much longer title
```

元は 7480 バイトです。消した Tags を指していた Seek はなくなり、残りの Seek は新しい位置を指しています。
要素を新しく作るときは `new IO_Matroska_Element('名前', 値)` を `appendChild()` で足します。

## サイズ不明・途中で切れたファイル

ライブ配信の WebM のように Segment や Cluster のサイズが不明でも読めます。途中で切れたファイルは、読めたところまでを木にして `warnings` に記録します。

```php
require_once 'IO/Matroska.php';

$mkv = new IO_Matroska();
$mkv->parse(file_get_contents('test/live.webm'));
$segment = $mkv->find('Segment');
echo "Segment unknownSize:", var_export($segment->unknownSize, true), " dataSize:", $segment->dataSize, PHP_EOL;
$mkv->parse(substr(file_get_contents('test/vp8-opus.webm'), 0, 3000));
foreach ($mkv->warnings as $w) {
    echo $w, PHP_EOL;
}
echo count($mkv->findAll('Segment/Cluster/SimpleBlock')), " blocks", PHP_EOL;
```

```
Segment unknownSize:true dataSize:4086
Segment at offset:36 truncated (size:6842 > 2952)
Cluster at offset:704 truncated (size:6158 > 2290)
SimpleBlock at offset:2766 truncated (size:292 > 231)
14 blocks
```

切れたファイルを build すると、切れたところまでの長さでデータサイズを書きます。
