# Line follower sketches

Choose one sketch before opening the project in the Arduino IDE. Both files define `setup()` and `loop()`. Compiling them in the same sketch folder gives duplicate definitions.

| | [Basic line follower](Basic%20Line%20Follower.ino) | [ESP32 PID](PID_Line_Follower_ESP32.ino) |
| --- | --- | --- |
| Sensors | Two digital inputs, right 4 and left 2 | Five analog QTR inputs in order 26, 27, 14, 12, 13 |
| Motor control | enA 3, in1 6, in2 7, in3 10, in4 11, enB 9 | PWMA 23, AIN1 21, AIN2 22, PWMB 32, BIN1 25, BIN2 33 |
| Serial monitor | 9600 baud | 115200 baud |
| Libraries | Arduino core | L298N, QTRSensors and BluetoothSerial |

## Open and verify

1. Copy **only** the selected file into a separate sketch folder. The folder and sketch names should match, for example `BasicLineFollower/BasicLineFollower.ino` or `PID_Line_Follower_ESP32/PID_Line_Follower_ESP32.ino`. Leave the originals unchanged.
2. Select your board in the IDE. The PID sketch needs an ESP32 target with Bluetooth Classic support. Its motor library must provide the three-argument `L298N(pwm, in1, in2)` constructor.
3. Choose **Verify** to compile without uploading. If the basic sketch reports a missing `BluetoothSerial.h`, check that the ESP32 file is not in the same folder.

## Check sensor readings

For the basic sketch, read the inputs in **right, left** order. The code maps `0,0` to forward, `1,0` to right, `0,1` to left and `1,1` to stop.

The ESP32 sketch turns on the built-in LED during calibration. It prints five thresholds at startup, in the sensor order above. A successful upload alone does not start line following. The sketch starts with `onoff` set to false and reads control values over Bluetooth.
