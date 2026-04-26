---
layout: ../../layouts/MarkdownPostLayout.astro
title: 'ミニ丸のご紹介'
author: [経験に学ぶ愚者]
tags: ['keyboard','modulo']
image: assets/images/minimaru-cover.jpg
date: '2021-03-30T17:11:55.000Z'
draft: false
---
## moduloの最小構成

moduloアーキテクチャのミニマル実装とはどんなものかと考えると、当然MCU（Micro Controller Unit）は必要として、あとはI/Oエクスパンダが1個I2Cに繋がっていればいいのかなと思います。

こんな感じですね。

![minimaru](../../assets/images/minimaru_01.jpg)

中身はこう。

![minimaru inside](../../assets/images/minimaru_02.jpg)

I/Oエクスパンダとしてmcp23017が1個と、100nFのパスコン、TRRSジャックを都合4つ（内、2個に1μFのパスコン）で構成されています *（諸般の事情によりmcp23017からPCA9555に変更されました）* 。

ペンダントには、Pro Microを使用して、TRRSジャックとリセットスイッチというこれもミニマルな構成です。

## moduloの拡張性

moduloアーキテクチャに従っているので、TRRSケーブルでつないで拡張することができます。

![minimaru x 3](../../assets/images/minimaru_03.jpg)

ただ、これじゃ使いにくいですね。あきらかに。

ということで、ケーブル無しで直結しちゃいましょう。

![minimaru3](../../assets/images/minimaru_04.jpg)

よくある40%キーボードのできあがり。

最大8つまで繋げられるので、最大128キー使えます。

## ミニ丸

ミニ丸はこのように、ミニマルな構成のmoduloキーパッドを連結したり、ケーブルで接続したりするガジェットです。

キーボードとして考えると実用性の面で疑問があるので、ガジェットと称します。用途より先に、「できるかな」「できそうだな」「こんな感じでいけるね」という流れで作っちゃいました。。

![minimaru plates](../../assets/images/minimaru_05.jpg)

![minimaru joint](../../assets/images/minimaru_07.jpg)


## Minimaruの構成

キーパッドになる部品は、下部のI/Oエクスパンダを実装するベースプレートとその下に敷くボトムプレート、キースイッチを実装するアッパープレートの3枚構成で、それをコンスルー（スプリングピンヘッダ）で繋ぎます。

ベースプレートからアッパープレートに繋げられる信号線は、

* 16個の接点
* VCC
* RGBLED用のDIN
* RGBLED用のDOUT
* GND（信号線では無いけど）

なので、アッパープレートは、これらを適切に使用するものであれば、キースイッチ以外のものをいろいろ載せても、moduloデバイスとして利用できます。

いまのところ2Uスペースをもったキーパッドくらいしか作ってませんが、将来的には、トグルスイッチとか、5方向スイッチなどを使ったものも作ってみようかなと考えています。

## ミニ丸の役割

ミニ丸の設計情報（EasyEDAのプロジェクト）は、 [ここ](https://oshwlab.com/kazhida/minimaru4-ext) や、 [ここ](https://oshwlab.com/kazhida/minimaru4) に、MITライセンスで公開されています。

[実物](https://abplus.booth.pm/items/2950831) や [ファームウェア](https://github.com/abplus-lab/qmk_firmware/tree/gabunshitu/keyboards/gabunshitu/minimaru4) も公開されているので、moduloアーキテクチャに興味のある人は楽しんでください。
