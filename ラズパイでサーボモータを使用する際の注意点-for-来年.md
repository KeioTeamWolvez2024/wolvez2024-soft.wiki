# 結論
**使用するライブラリに注意**
---
# サーボモータ以外のセンサやタイヤ用のモータ等に使用しがちなライブラリ
## 使用するべきでないライブラリ`RPI.GPIO`
- タイヤに使用するモータや，焼き切り，LEDなどは，上記ライブラリを使用することによってピンに書ける電圧の制御を行なっている．
- サーボモータに関しても，同ライブラリを使用して動作させることは可能であり，回路の確認やプロトタイプの作成程度であれば問題はない
### 問題点
- 制御ループを構築していった際，同ライブラリを使用すると制御周期で**ジッター**と呼ばれる振動現象を発生する．  
  - この現象は，コード的には指定したピンに入る電圧を0にしていても制御周期で**ノイズ的に微弱な電圧**がかかってしまい，振動現象を発生するのだと考えられる．
### 例：焼き切りに使用するコード
```py
import RPi.GPIO as GPIO
import time

pin1 = 8
pin2 = 22
pin3 = 24

GPIO.setmode(GPIO.BCM)
GPIO.setup(pin1,GPIO.OUT) #焼き切り用のピンの設定

try:
    GPIO.output(pin1,1) #電圧をHIGHにして焼き切りを行う
    time.sleep(10) #継続時間を指定
    GPIO.output(pin1,0) #電圧をLOWにして焼き切りを終了する
    GPIO.cleanup()

except:
    GPIO.output(pin1,0) #電圧をLOWにして焼き切りを終了
    GPIO.cleanup()
```
## 使用するべきライブラリ`pigpio`
- このライブラリは`RPI.GPIO`とは異なり，デフォルトの状態からは使用することができない．  
  ターミナルから以下のシステム設定を行うことによって使用することが可能になる．  
  ```
  sudo systemctl start pigpiod
  ```
- 上記を行うことによって初めてpythonコード上で`import pigpio`が可能となる．
- **上記コマンドでは再起動した場合に設定が戻ってしまう**ため，以降使用し続けるのであれば以下コマンドも同時に叩く必要がある．
  ```
  sudo systemctl enable pigpiod
  ```
- もし使用することが決定しているのであれば，`requirments.sh`（バッシュファイル）に書き加えておくことを推奨する．
### 例：サーボモータに使用するコード
```py
import pigpio as pg
import sys
import time

# 電圧値の指定範囲：500~2500

class ArmPg():
	def __init__(self,servo_pin):
		self.servo_pin = servo_pin

	def setup(self):
		self.pi = pg.pi()
		self.pi.set_mode(self.servo_pin,pg.OUTPUT)　　# 使用するピンの指定

	def up(self,buff=0):
		self.pi.write(self.servo_pin,1)  # ピンをHIGHに設定
		self.pi.set_servo_pulsewidth(self.servo_pin,1950)  # 指令値の受け渡し
		time.sleep(1)
		self.pi.set_servo_pulsewidth(self.servo_pin,0)  # サーボモータ制御OFF
		self.pi.write(self.servo_pin,0)  # ピンをLOWに設定

	def down(self,buff=0):
		self.pi.write(self.servo_pin,1)
		self.pi.set_servo_pulsewidth(self.servo_pin,1400)
		time.sleep(0.5)
		self.pi.set_servo_pulsewidth(self.servo_pin,0)
		self.pi.write(self.servo_pin,0)

	def move(self,ref):
		self.pi.write(self.servo_pin,1)
		self.pi.set_servo_pulsewidth(self.servo_pin,ref)
		time.sleep(0.5)
		self.pi.set_servo_pulsewidth(self.servo_pin,0)
		self.pi.write(self.servo_pin,0)

	def stop(self):
		self.pi.stop()

	def calibration(self):
		return
```