## 01_BubbleRob_Tutorial:_BubbleRob_V5_(Repair_V3)
修正V3版本問題：
因自訂物件名稱和對應 Tutorial 所提供的 code 不一樣，遂 V3 感測器無法就對應的回傳直改變運動狀態

code into the script editor：

Correct

-8    leftMotor=sim.getObjectHandle("bubbleRob_leftMotor") -- Handle of the left motor
-9    rightMotor=sim.getObjectHandle("bubbleRob_rightMotor") -- Handle of the right motor
-10    noseSensor=sim.getObjectHandle("bubbleRob_sensingNose") -- Handle of the proximity sensor

to

-8    leftMotor=sim.getObjectHandle("BubbleRob_leftMotor") -- Handle of the left motor
-9    rightMotor=sim.getObjectHandle("BubbleRob_rightMotor") -- Handle of the right motor
-10    noseSensor=sim.getObjectHandle("BubbleRob_sensingNose") -- Handle of the proximity sensor

[國立虎尾科技大學_機械設計工程系_協同產品設計實習_40423217_BubbleRob_Tutorial_V5_S3](https://youtu.be/GbSTgD-B71Q)