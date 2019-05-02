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

## 02_BubbleRob_R2_V1:_Rough_Sweeping_robot

以 BubbleRob_Tutorial 為基礎自行設計的避障 Rough_Sweeping_robot：

[國立虎尾科技大學_機械設計工程系_協同產品設計實習_40423217_BubbleRob_R2_fall_2019May02](https://youtu.be/4wwJR4eSAHI)
當中執行程式：

function speedChange_callback(ui,id,newVal)
    speed=minMaxSpeed[1]+(minMaxSpeed[2]-minMaxSpeed[1])*newVal/100
end

function sysCall_init()
    -- This is executed exactly once, the first time this script is executed
    bubbleRobBase=sim.getObjectAssociatedWithScript(sim.handle_self) -- this is bubbleRob's handle
    forward_leftMotor=sim.getObjectHandle("BubbleRob_R2_forward_leftMotor") -- Handle of the left motor
    forward_rightMotor=sim.getObjectHandle("BubbleRob_R2_forward_rightMotor") -- Handle of the right motor
    noseSensorF=sim.getObjectHandle("BubbleRob_R2_forward_sensingNose") -- Handle of the proximity sensor
    noseSensorL=sim.getObjectHandle("BubbleRob_R2_left_sensingNose")
    noseSensorR=sim.getObjectHandle("BubbleRob_R2_right_sensingNose")
    minMaxSpeed={50*math.pi/180,300*math.pi/180} -- Min and max speeds for each motor
    backUntilTimeF=-1 -- Tells whether bubbleRob is in forward or backward mode
    -- Create the custom UI:
    backUntilTimeL=-1
    backUntilTimeR=-1
    backwardTime=1.5
        xml = '<ui title="'..sim.getObjectName(bubbleRobBase)..' speed" closeable="false" resizeable="false" activate="false">'..[[
        <hslider minimum="0" maximum="100" onchange="speedChange_callback" id="1"/>
        <label text="" style="* {margin-left: 300px;}"/>
        </ui>
        ]]
    ui=simUI.create(xml)
    speed=(minMaxSpeed[1]+minMaxSpeed[2])*0.5
    simUI.setSliderValue(ui,1,100*(speed-minMaxSpeed[1])/(minMaxSpeed[2]-minMaxSpeed[1]))
end

function sysCall_actuation()

    resultF=sim.readProximitySensor(noseSensorF) -- Read the proximity sensor
    
    -- If we detected something, we set the backward mode:

    sim.setJointTargetVelocity(forward_leftMotor,-speed*2)
    sim.setJointTargetVelocity(forward_rightMotor,-speed*2)

    if (resultF>0) then backUntilTimeF=sim.getSimulationTime()+backwardTime end

    if (backUntilTimeF>=sim.getSimulationTime()) then
        sim.setJointTargetVelocity(forward_leftMotor,speed/2)
        sim.setJointTargetVelocity(forward_rightMotor,speed/2)
        -- When in forward mode, we simply move forward at the desired speed
 --   print(resultF)
    else

    end

    resultR=sim.readProximitySensor(noseSensorR)
    
    if (resultR>0) then backUntilTimeR=sim.getSimulationTime()+backwardTime end

    if (backUntilTimeR>=sim.getSimulationTime()) then
        sim.setJointTargetVelocity(forward_leftMotor,speed/2)
        sim.setJointTargetVelocity(forward_rightMotor,speed/8)
        -- When in forward mode, we simply move forward at the desired speed
    else
--    print(resultR)
    end

    resultL=sim.readProximitySensor(noseSensorL)
    
    if (resultL>0) then backUntilTimeL=sim.getSimulationTime()+backwardTime end

    if (backUntilTimeL>=sim.getSimulationTime()) then
        sim.setJointTargetVelocity(forward_leftMotor,speed/8)
        sim.setJointTargetVelocity(forward_rightMotor,speed/2)
        -- When in forward mode, we simply move forward at the desired speed
    else
        -- When in backward mode, we simply backup in a curve at reduced speed
        
--    print(resultR)
    end
end

function sysCall_cleanup()
	simUI.destroy(ui)
end