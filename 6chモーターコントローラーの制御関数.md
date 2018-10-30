```
#include <Wire.h>

void Motor(char one, char two, char three, char four, char five, char six){
Wire.beginTransmission(0x14/2);
Wire.write(0x00+one);
Wire.write(0x00+two);
Wire.write(0x00+three);
Wire.write(0x00+four);
Wire.write(0x00+five);
Wire.write(0x00+six);
Wire.write(0);
Wire.endTransmission();
delay(2);
}

void setup(){
  Wire.begin();
}

void loop(){
  Motor(0,0,0,0,0,0);
  //Motor(1番,2番,3番,4番,5番,6番); の順番
}
```
モッパーのロボット研究所さんのプログラムを変更し関数化しました。
> モッパーのロボット研究所: モータードライバー
> http://moparlab.sblo.jp/article/32042991.html