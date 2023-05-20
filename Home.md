Welcome to the MIT-Motor-Control-Directive wiki!
# 1. 指令控制：（1byte=8bit）
	
【1】下发指令：**16bit**(POSITION)+**12bit**(VELOCITY)+**12bit**(KP)+**12bit**(KD)+**12bit**(TORQUE)= ==64bit=8byte==

【2】接收指令：**8bit**(ID)+**16bit**(POSITION)+**12bit**(VELOCITY)+**12bit**(TORQUE)
# 2. stm编写：左移右移，1byte=8bit=2个16进制
# 3. 零位标定：
核心：1：6的减速比+单圈绝对编码器
方法：60度为一组，上电当前位置离最近的零位进行归零