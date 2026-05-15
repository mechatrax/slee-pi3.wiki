## 概要
Raspberry Pi 5 上での slee-Pi 3 の動作状況をまとめています。  
社内で継続的に動作検証を行っており、安定して動作することを確認しています。    
なお、特定のソフトウェア環境での動作に制限があります。詳細は以下をご覧ください。  

## ハードウェア

ハードウェアに起因する問題は確認されていません。  

### 使用時の注意点
定格出力は 5V / 3A です。  

## ソフトウェア

### 動作確認済み環境

[Raspberry Pi OS Lite](https://www.raspberrypi.com/software/operating-systems/)
> Release date: May 13th 2025  
System: 32-bit / 64-bit  
Kernel version: 6.12  
Debian version: 12 (bookworm)    

### 32-bit 環境での注意点
32-bit 用の rpi-6.12 カーネルでは、slee-Pi 3 に搭載されている [RTC（リアルタイムクロック）](https://github.com/mechatrax/slee-pi3/wiki/ハードウェア#4-リアルタイムクロック)が認識されません。  
これは、カーネルに RTC の認識に必要なモジュールが含まれないためです。  

互換性のあるカーネルモジュールを deb パッケージとして提供・維持することが現実的ではないと判断し、非対応としています。  
そのため、32-bit 環境をご利用の方にはご不便をおかけしますが、以下のいずれかをご検討ください。  
- 64-bit 環境への移行  
- apt-pinning によるカーネルの自動アップグレード抑止  

### 64-bit 環境での注意点
APT アップグレード時にパッケージの依存関係が不整合になると、以下の問題が起こる場合があります。  
- RTC が認識されない  
- sleepi3alarm コマンドが失敗する  

このような場合は、次のコマンドをお試しください。  
```
sudo apt full-upgrade
```

## 他製品の動作確認状況

4GPi は[こちら](https://github.com/mechatrax/4gpi/wiki/Raspberry-Pi-5)  

ADPi Pro は[こちら](https://github.com/mechatrax/adpipro/wiki/Raspberry-Pi-5)  
