# Introduction

### Path to Image you change

As of 5th Sep, 次の4つのディレクトリ下に画像を格納しています。
- [almose_use](https://github.com/elecshiba/MMM-ImageSlideshow/tree/master/almose_use)
- [before_use](https://github.com/elecshiba/MMM-ImageSlideshow/tree/master/before_use)
- [half_use](https://github.com/elecshiba/MMM-ImageSlideshow/tree/master/half_use)
- [summer_use](https://github.com/elecshiba/MMM-ImageSlideshow/tree/master/summer_use)

スライドショーの画像を変えるには、上記のフォルダ下にある画像を変更する必要があります。

### Naming rules

画像のファイル名は次の3種類しか使えません。これらが順番に呼ばれます。
- 1.png
- 2.png
- 3.png

# How to change images

### Push new images
まずは新しい画像をこのリポジトリにpushしましょう。
On your computer,
1. `git clone git@github.com:elecshiba/MMM-ImageSlideshow.git`
1. 画像を適当に変更してください。
1. `git add . && git commit -m "Change images of slideshow"`
1, `git push origin master`

### Load new images in the Raspberry Pi
次はラズパイに新しい変更を反映します。
ラズパイのターミナルにて、
1. `cd modules/MMM-ImageSlideshow`
1. `git pull origin master`
1. `cd -`
1. `DISPLAY=0; npm start` みたいなやつ





