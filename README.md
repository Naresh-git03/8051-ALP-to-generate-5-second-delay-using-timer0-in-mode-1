# 8051-ALP-to-generate-5-second-delay-using-timer0-in-mode-1

# AIM:
To write an 8051 assembly language program to generate a 5-second delay using Timer 0 in Mode 1, and to toggle Port 2.7 continuously.

# APPARATUS REQUIRED:
![WhatsApp Image 2025-10-25 at 14 42 14_66307220](https://github.com/user-attachments/assets/a3a9a8d2-6c58-4cab-82bc-20c9085c70a1)

# ALGORITHM:
1.	Start the program.

2.	Initialize Timer 0 in Mode 1 (16-bit timer mode) by loading TMOD register with 01H.
	
3.	Set Port 2.7 as output (default).
	
4.	Set P2.7 = 1 (turn ON).
	
5.	Call a delay subroutine that generates a 5-second delay using Timer 0.
	
6.	Clear P2.7 = 0 (turn OFF).
	
7.	Again call the 5-second delay subroutine.
	
8.	Repeat the process continuously using an infinite loop.
	
9.	Stop.



 # PROGRAM:
 ```
ORG 0000H
START:
     MOV P2,#00H  
MAIN_LOOP:
	 ACALL DELAY_5S
	 CPL P2.7
	 SJMP MAIN_LOOP
DELAY_5S:
     MOV R2,#71    
DELAY_LOOP:
     MOV TMOD,#01H
	 MOV TH0,#00H
	 MOV TL0,#00H
	 SETB TR0
WAIT_OVF:
	 JNB TF0,WAIT_OVF
	 CLR TR0
	 CLR TF0
	 DJNZ R2,DELAY_LOOP
	 RET
END
```

# OUTPUT:
<img width="1920" height="2228" alt="output 2" src="https://github.com/user-attachments/assets/d8a28103-10a5-46e9-94b3-b3b0dbde5716" />



# RESULT:
Thus, the 8051 assembly language program to generate a 5-second delay using Timer 0 in Mode 1 and to toggle Port 2.7 continuously was successfully written, assembled, and executed using Keil µVision simulator.

