# EXPERIMENT--01-ALP-FOR-8086
# Name : K DHANUSRI POOJA
# Roll no : 212224040068
# Date of experiment : 01.12.2026





## Aim: To Write and execute ALP on fundamental arithmetic and logical operations
## Components required: 8086  emulator 
## Theory 
Running The Emulator (emu8086) Intro 8086 Microprocessor Emulator, also known as EMU8086, is an emulator of the program 8086 microprocessor. It is developed with a built-in 8086 assembler. This application is able to run programs on both PC desktops and laptops. This tool is primarily designed to copy or emulate hardware. These include the memory of a program, CPU, RAM, input and output devices, and even the display screen. There are instructions to follow when using this emulator. It can be executed into one of the two ways: backward or forward. There are also examples of assembly source code included. With this, it allows the programming of assembly language, reverse engineering, hardware architecture, and creating miniature operating system (OS). The user interface of 8086 Microprocessor Emulator is simple and easy to manage. There are five major buttons with icons and titles included. These are “Load”, “Reload”, “Step Back”, “Single Step”, and “Run”. Above those buttons is the menu that includes “File”, “View”, “Virtual Devices”, “Virtual Drive”, and “Help”. Below the buttons is a series of choices that are usually in numbers and codes. At the leftmost part is an area called “Registers” with an indication of either “H” or “L”. The other side is divided into two, which enables users to manually reset, debug, flag, etc. What is 8086 emulator emu8086 is an emulator of Intel 8086 (AMD compatible) microprocessor with integrated 8086 assembler and tutorials for beginners. Emulator runs programs like the real microprocessor in step-by-step mode. it shows registers, memory, stack, variables and flags.


 ## Running the Emulator :
1.	Download and install emu8086 (www.emu8086.com) It is usually installed in C:\EMU8086 subfolder in the “Windows” directory
2.	  Run  emu8086 icon (on the desktop or in the c:\EMU8086 folder of window) It has green color 
 
 
3.		write the code for the appropriate program for ADDITION,SUBTRACTION, MULTIPLICATION,  DIVISION operations 

4.	 Compile the program and check for the errors 
5.	Run (once there is no syntax error) 

6.	Click OK to see/view the output of your program on the Emulator screen. 


7.	After running the program, another menu screen will be displayed, where you have the option to “View” symbol table,
8.	 


![image](https://user-images.githubusercontent.com/36288975/189273263-d65baae9-4b8f-4723-afb3-c0ffa4052b04.png)











9.	Click on emulate to start emulation 








![image](https://user-images.githubusercontent.com/36288975/189273273-9bb36ec1-e2e8-4892-8d35-37707332bfdc.png)








10.	If no errors are found click on run the program and check the status of various flags in the flags tab as shown below 






![image](https://user-images.githubusercontent.com/36288975/189273277-113a2a33-4a40-4ff8-95a5-ecd3a1f504fe.png)







## Programs for arithmetic  operations

## Addition  of 8 bit ALP 
```
MOV AX,1234H
MOV BX,2345H
ADD AX,BX
HLT
```


## Output  

<img width="1916" height="1140" alt="image" src="https://github.com/user-attachments/assets/8d513177-f87d-42ad-a3a9-544d4f4bcf1e" />

## Subtraction   of 8 bit numbers  ALP 
```
MOV AX,5436H
MOV BX,8764H
SUB AX,BX
HLT
```
## Output  

<img width="1917" height="1128" alt="image" src="https://github.com/user-attachments/assets/090d85ac-d674-47a3-ac94-02626f36b810" />

## Multiplication alp 
```
MOV AX,356CH
MOV BX,467DH
MUL BX
HLT
```
 ## Output  

<img width="1910" height="1135" alt="image" src="https://github.com/user-attachments/assets/963a9bfd-4a37-40a5-9a63-2bec97266340" />


## Division alp 
```
MOV AX,5467H
MOV BX,2345H
DIV BX
HLT
```

## Output  

<img width="1917" height="1126" alt="image" src="https://github.com/user-attachments/assets/7c7156fb-8dce-4b40-ace6-93ad3310c859" />

## Programs for logical operations

# AND of 16 bit numbers ALP
```
MOV BX,3527H
MOV CX,2968H
AND BX,CX
RET
```

<img width="1917" height="1130" alt="image" src="https://github.com/user-attachments/assets/376324f2-23b0-4d17-b501-80f07425c96d" />

## NAND of 16 bit numbers ALP
```
MOV BX,3527H
MOV CX,2968H
AND BX,CX
NOT BX
RET
```
## OUTPUT

<img width="1917" height="1135" alt="image" src="https://github.com/user-attachments/assets/ef1a4691-e1cd-4da8-ae45-f3a194fb8b9f" />
## OR of 16 bit numbers ALP
```
MOV BX,3527H
MOV CX,2968H
OR BX,CX 
RET
```
## OUTPUT

<img width="1916" height="1133" alt="image" src="https://github.com/user-attachments/assets/9b62016a-ae25-4c1e-977a-2c7e0fd4ab9f" />
## NOR of 16 bit numbers ALP
```
MOV BX,3527H
MOV CX,2968H
OR BX,CX
NOT BX
RET
```

## OUTPUT

<img width="1917" height="1130" alt="image" src="https://github.com/user-attachments/assets/e81b89df-4158-4626-8ed1-b9672c9588cc" />
## XOR of 16 bit numbers ALP
```
MOV BX,3527H
MOV CX,2968H
XOR BX,CX
RET
```
## OUTPUT


<img width="1917" height="1132" alt="image" src="https://github.com/user-attachments/assets/189954a6-129a-4d18-86d8-8e47f2588701" />

## XNOR of 16 bit numbers ALP
```
MOV BX,3527H
MOV CX,2968H
XOR BX,CX
NOT BX
RET
```
## OUTPUT

<img width="1917" height="1130" alt="image" src="https://github.com/user-attachments/assets/620924c5-7316-48e6-8409-543ad69cacc0" />

## NOT of 16 bit numbers ALP
```
MOV AX,276DH
NOT AX
RET
```
# OUTPUT

<img width="1917" height="1140" alt="image" src="https://github.com/user-attachments/assets/504122f0-185a-4012-96b0-a19158a8b864" />

## Result :
 The execution of ALP on fundamental arithmetic and logical operations is successfully completed.








