結構ハマりどころあるのでメモ

1. ArduinoIDEをいれる
https://www.arduino.cc/en/Main/Software

2. Terminalをひらいて次のコマンドをbashで実行
https://github.com/espressif/arduino-esp32/tree/master/docs/arduino-ide

```
mkdir -p ~/Documents/Arduino/hardware/espressif && \
cd ~/Documents/Arduino/hardware/espressif && \
git clone https://github.com/espressif/arduino-esp32.git esp32 && \
cd esp32 && \
git submodule update --init --recursive && \
cd tools && \
python get.py
```
3. 開発ボードにくっついてるUART用のDriverを入れる
おそらく開発ボードによってココらへんは違うが秋月のやつはこれ
https://jp.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers#mac

これでArduinoでシリアルポートに認識され書き込みができるようになる