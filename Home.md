# 紹介

IO_Matroska は、Matroska (mkv) と WebM を解釈・編集する PHP ライブラリです。
EBML の要素木を読み込み、ダンプ、要素の値の書き換えや削除をして、ファイルを作り直せます。
バイナリの読み書きに [IO_Bit](https://github.com/yoya/IO_Bit) を使っています。

ライセンスは MIT です。

# 概要

## インストール

```
% composer require yoya/io_matroska
```

64 ビットの PHP 7.1 以上と IO_Bit (`^4.0`) が必要です。

Composer で入れた場合は `vendor/autoload.php` を読み込み、`vendor/` のあるディレクトリで実行します ([[設計|Design]] の「既知の制限」)。
Composer を使わない場合は、IO_Matroska と IO_Bit のディレクトリを include_path に入れます。

```
% git clone https://github.com/yoya/IO_Bit.git
% git clone https://github.com/yoya/IO_Matroska.git
% php -d include_path=.:IO_Matroska:IO_Bit IO_Matroska/sample/matroskainfo.php IO_Matroska/test/vp8-opus.webm
```

## できること

- EBML ヘッダと Segment の要素木を読む。RFC 8794 (EBML) と RFC 9559 (Matroska) の要素を名前と型で解釈し、知らない要素はバイト列のまま持つ
  - サイズ不明 (unknown size) の要素 (ライブ配信の WebM の Segment や Cluster)
  - 途中で切れたファイル (読めたところまでを木にし、警告を残す)
- SimpleBlock / Block のヘッダ (トラック番号・タイムコード・フラグ) とレーシング (Xiph, EBML, 固定長) を解釈し、フレームを取り出す
- 構造のダンプと要約 (トラックのコーデック・解像度・サンプリング周波数・ブロック数、チャプター、添付ファイル、タグ)
- 編集と作り直し: 値の書き換え、要素の追加と削除。SeekHead・Cues・Cluster の位置と CRC-32 を新しい配置に合わせて直す。編集しなければ元と同じバイト列になる
- 取り出し: VP8, VP9, AV1 のトラックを IVF に、添付ファイルをそのまま

# ページ一覧

| ページ | 内容 |
|---|---|
| [設計](https://github.com/yoya/IO_Matroska/wiki/Design) | クラスの構成、要素の持ち方、値の型、parse / build の流れ、既知の制限 |
| [利用方](https://github.com/yoya/IO_Matroska/wiki/Usage) | 要素を読む・ブロックを読む・編集して書き出すコード例 |
| [サンプル一覧](https://github.com/yoya/IO_Matroska/wiki/Samples) | `sample/` のスクリプト (matroskadump, matroskainfo, matroskaedit, matroskaextract, matroskarebuild) の使い方 |
| [機能](https://github.com/yoya/IO_Matroska/wiki/API) | クラスごとのプロパティとメソッドの一覧 |
| [Matroska 形式](https://github.com/yoya/IO_Matroska/wiki/Format) | Matroska の構造の解説 (入門から実務まで、図付き) |

# テスト

```
% php -d include_path=.:../IO_Bit tests/run.php
```

回帰テストです。IO_Bit は `vendor/` (composer install した場合) か include_path から読みます。失敗すると終了コード 1 を返します。
`test/` のファイル (ffmpeg で作った合成映像・音声) が parse → build で元と同じバイト列になることも確かめます。
