# 概要

本DLLは、FileSync.exeで使用される動画の視聴に係るプログラムである。

# 導入

本DLLは、オープンソースのマルチメディアフレームワークであるgstreamerとオープンソースのマルチメディア変換ライブラリであるffmpegに依存している。このため、本DLLをビルドするためには、あらかじめそれらの開発環境をセットアップする必要がある。順番にそのセットアップ方法を以下に示す。

## gstreamerの開発環境をセットアップする

[ここ](https://gstreamer.freedesktop.org/download/#windows)からWindows向けの開発者インストーラ（Development installer）をダウンロードし、実行する。

## ffmpegの開発環境をセットアップする

[ここ](https://www.gyan.dev/ffmpeg/builds/)からWindows向けのビルド済みライブラリをダウンロードし、任意の場所に展開する。なお、ダウンロードするffmpegのライブラリは「full」で「shared」が名前に含まれている必要があることに注意する。

本DLLのプロジェクトの設定にffmpegがインストールされている場所を指し示す環境変数FFMPEG_ROOTを参照している箇所がある。そこで、展開後のフォルダのパスを値とする環境変数FFMPEG_ROOTを新たに追加する。例えば、ffmpegを「C:\ffmpeg-7.0.1-full_build-shared」フォルダに展開した場合、環境変数FFMPEG_ROOTの値は「C:\ffmpeg-7.0.1-full_build-shared」となる。

## Visual Studioで本DLLをビルドする

gstreamerとffmpegの開発環境をセットアップし終わった後、本DLLのプロジェクトをクローンし、Visual Studioでビルドする。