[[Home]] > [[サンプル一覧|Samples]]

# サンプル一覧

`sample/` にあるスクリプトです。composer で入れた場合は `vendor/yoya/io_matroska/sample/` にあります。
ファイルを出力するものは、結果を標準出力に書くのでリダイレクトして使います。
例は IO_Matroska のディレクトリで、`test/` のファイルを使って動かしたものです。

| スクリプト | 使い方 | 内容 |
|---|---|---|
| `matroskadump.php` | `-f <file> [-h] [-v]` | 要素木を表示する。`-h` で binary の要素の 16 進ダンプも、`-v` で全要素の位置とサイズも |
| `matroskainfo.php` | `<file>` | 要約 (トラック、チャプター、添付ファイル、タグ) を表示する |
| `matroskaedit.php` | `-f <file> [-s <path>=<value>]... [-d <path>]...` | 値を書き換え (無ければ作る)、要素を消したファイルを出力する |
| `matroskaextract.php` | `-f <file> (-t <track> \| -a <name>)` | トラック (VP8, VP9, AV1 は IVF) か添付ファイルを出力する |
| `matroskarebuild.php` | `<file>` | parse して、そのまま build したファイルを出力する |

## matroskadump.php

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
(omit)
        SimpleBlock(0xA3): track:2 timecode:0 keyframe frame:69
        SimpleBlock(0xA3): track:1 timecode:0 keyframe frame:1109
(omit)
```

master 要素には位置 (`offset`) とデータのサイズ (`size`) を、値の要素には値を表示します。
SeekID は指している要素の名前を、SimpleBlock と Block はヘッダ (トラック番号、タイムコード、フラグ、フレームのバイト数) を表示します。
`-v` を付けると、値の要素にも位置とサイズが付きます。

```
% php sample/matroskadump.php -v -f test/vp9-flac.mkv
(omit)
Segment(0x18538067) offset:40 size:7428
    SeekHead(0x114D9B74) offset:52 size:95
        CRC-32(0xBF): (4 bytes) 19 45 e7 99 (offset:57 size:4)
        Seek(0x4DBB) offset:63 size:11
            SeekID(0x53AB): 0x1549A966 (Info) (offset:66 size:4)
            SeekPosition(0x53AC): 161 (offset:73 size:1)
(omit)
```

`-h` を付けると、binary の要素の後に 16 進ダンプが入ります (位置はファイルの先頭から)。

```
% php sample/matroskadump.php -h -f test/vp9-flac.mkv
(omit)
        SegmentUUID(0x73A4): (16 bytes) 3e 50 7f 97 f2 21 8e e8 dd 13 88 8d 40 8b 51 eb
             0  1  2  3  4  5  6  7   8  9  a  b  c  d  e  f  0123456789abcdef
0x00000110                                    3e 50 7f 97 f2             >P   
0x00000120  21 8e e8 dd 13 88 8d 40  8b 51 eb                 !      @ Q 
(omit)
```

サイズ不明の要素は `size:unknown(実際の長さ)` と表示します。

```
% php sample/matroskadump.php -f test/live.webm | grep -E '^Segment|^    Cluster'
Segment(0x18538067) offset:36 size:unknown(4086)
    Cluster(0x1F43B675) offset:419 size:3709
```

## matroskainfo.php

```
% php sample/matroskainfo.php test/vp9-flac.mkv
DocType: matroska
DocTypeVersion: 4
Title: IO_Matroska test
MuxingApp: Lavf63.1.102
WritingApp: Lavf63.1.102
TimestampScale: 1000000
Duration: 1
Clusters: 1
Cues: 1
Track 1:
(omit)
Track 2:
    TrackUID: 7201986529839753734
    TrackType: audio
    CodecID: A_FLAC
    Language: jpn
    FlagDefault: 0
    DefaultDuration: 128000000
    SamplingFrequency: 8000
    Channels: 1
    BitDepth: 16
    Blocks: 8
    Frames: 8
    Bytes: 3316
Chapters:
    0.000 First
    0.500 Second
Attachments:
    note.txt (text/plain, 14 bytes)
Tags:
    [50] ENCODER: Lavf63.1.102
    [50 track:1291200067237498998] ENCODER: Lavc63.1.102 libvpx-vp9
    [50 track:1291200067237498998] DURATION: 00:00:01.000000000
    [50 track:7201986529839753734] ENCODER: Lavc63.1.102 flac
    [50 track:7201986529839753734] DURATION: 00:00:01.000000000
```

Duration は秒です。Blocks, Frames, Bytes は、そのトラックのブロック数、フレーム数 (レーシングをほどいた数)、フレームのバイト数の合計です。
Tags の `[50 track:...]` は TargetTypeValue と TagTrackUID です。

## matroskaedit.php

`-s <path>=<value>` で値を書き換えます。最後の要素が無ければ作ります (その親は要ります)。`-d <path>` でパスに合う要素をすべて消します。
どちらも何回でも指定できます。binary の値は `0x` に続けて 16 進で渡します。

```
% php sample/matroskaedit.php -f test/vp9-flac.mkv -s Segment/Info/Title=Sample -s Segment/Tracks/TrackEntry/Name=Video -d Segment/Tags > out.mkv
% php sample/matroskainfo.php out.mkv | grep -E 'Title|Name|Tags'
Title: Sample
    Name: Video
% php sample/matroskaedit.php -f test/vp9-flac.mkv -d Segment/Foo > /dev/null
Error: Segment/Foo not found
```

エラーのときは終了コード 1 で終わります。

## matroskaextract.php

`-t` でトラックを取り出します。V_VP8, V_VP9, V_AV1 は IVF (タイムベース 1/1000 秒) にし、それ以外はフレームをつなげて出力します。
`-a` で添付ファイルを名前で取り出します。

```
% php sample/matroskaextract.php -f test/av1.mkv -t 1 > out.ivf
% ffprobe -v error -count_frames -show_entries stream=codec_name,width,height,nb_read_frames -of compact out.ivf
stream|codec_name=av1|width=64|height=48|nb_read_frames=5
% php sample/matroskaextract.php -f test/vp9-flac.mkv -t 2 > out.flac.frames
% php sample/matroskaextract.php -f test/vp9-flac.mkv -a note.txt
attached text
% php sample/matroskaextract.php -f test/vp9-flac.mkv -t 9
Error: track 9 not found
```

ContentEncodings のあるトラックは取り出しません (エラー)。

## matroskarebuild.php

```
% php sample/matroskarebuild.php test/live.webm > out.webm
% cmp out.webm test/live.webm && echo same
same
```

`test/` のファイルは、すべて元と同じバイト列になります。
