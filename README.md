# ECP


**AIM**

To write and execute an Embedded C Program for Serial Transfer of Single Byte / Character using 8051 in
keil.

**APPARATUS REQUIRED**

Keil.

Personal Computer

Keil μVision Software

Serial Transfer of Single Byte / Character using 8051 (Keil)



**PROGRAM**

(i) Serial Port Transfer a Single Character

#include<reg51.h>

void main(void)

{

TMOD=0X20;

TH1=0XFA;

SCON=0X50;

TR1=1;

SBUF='A';

while (T1==0);

T1=0;

while(1);

}


(ii) Serial Port to Transfer a Message


#include <reg51.h>

void main(void)

{

unsigned char msg[] = "R S ARJUNKESHAV";

unsigned char i;

TMOD = 0x20; // Timer1 Mode2

TH1 = 0xFD; // 9600 baud rate

SCON = 0x50; // Serial mode1

TR1 = 1; // Start Timer1

for(i = 0; msg[i] != '\0'; i++)

{

SBUF = msg[i];

while(TI == 0);

TI = 0;

}

while(1);

}


**OUTPUT**


(i) Serial Port Transfer a Single Character

<img width="1917" height="1018" alt="Screenshot 2026-08-14 184551" src="https://github.com/user-attachments/assets/ec1f5167-4cc7-4a08-a122-a35d8c8c91f0" />







(ii) Serial Port to Transfer a Message

<img width="1917" height="1018" alt="Screenshot 2026-08-14 190745" src="https://github.com/user-attachments/assets/15337666-8a08-4dfb-985e-366962d21cf3" />









RESULT

Thus the Serial transfer of Single Byte / Character using 8051 KEIL was done and shown the output.
