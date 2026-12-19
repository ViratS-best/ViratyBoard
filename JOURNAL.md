# REJECTED FROM HALF-LIFE!

Hello!

I started development on my dev board! I still have the keyboard PCB left to design, but the dev board is coming close to being finished!

First, I started off by doing some research on what a dev board is and what it is meant to do:

<img width="1324" height="586" alt="image" src="https://github.com/user-attachments/assets/1a1d52a7-87a6-4c19-b101-0eed873722a9" />


Then I continued by looking over the build-a-devboard GitHub repository, and I followed the guide as well.

Next, I looked over the datasheet for the RP2040, hopefully to find the same image the GitHub repository referenced that showed the result.

However, it was unavailable:

<img width="751" height="608" alt="image" src="https://github.com/user-attachments/assets/0cce3073-e259-4d10-a893-919a2a077ef9" />


link: https://datasheets.raspberrypi.com/rp2040/hardware-design-with-rp2040#minimal-design-example

So I started developing the board.

First, I set up the decoupling capacitors:

<img width="945" height="286" alt="image" src="https://github.com/user-attachments/assets/9d957b42-419b-4260-8502-6241e3a35f15" />


Then I continued by labling the whole RP2040:

<img width="455" height="515" alt="image" src="https://github.com/user-attachments/assets/6a6b4b39-3899-470b-b942-cbb8f4f50174" />


I also added the USB power source and programmer:

<img width="700" height="565" alt="image" src="https://github.com/user-attachments/assets/7a4540fe-e988-48ca-99eb-bd21276ccb81" />


Then I added the crystal oscillator to make the RP2040 actually work:

<img width="378" height="183" alt="image" src="https://github.com/user-attachments/assets/56eeadc0-3c7e-4788-b46c-d4aa6a112bcc" />


As well as the flash storage:

<img width="339" height="321" alt="image" src="https://github.com/user-attachments/assets/03bf9716-690c-492a-b599-e1dde48c1a72" />


And lastly made the pin headers:

<img width="267" height="344" alt="image" src="https://github.com/user-attachments/assets/d24e85c1-cdac-40b6-ac52-ac995ed4e732" />


OH NO!!!

I kept the wrong voltage regulator!!

Thankfully it was an easy fix:

<img width="232" height="227" alt="image" src="https://github.com/user-attachments/assets/0b714f31-9263-4192-b99f-689be6830d4b" />


But then I thought I should also add something original, like battery power instead of USB... so I added that:

<img width="693" height="562" alt="image" src="https://github.com/user-attachments/assets/465b9fa9-7bba-41e0-b914-c5d1397e2053" />


So... now it accepts both BATTERY AND USB!!!

Plug in BOTH: The USB power instantly turns the MOSFET OFF, completely disconnecting the AA batteries so they don't get accidentally charged or drained!

Next I attached all the footprints:

<img width="621" height="432" alt="image" src="https://github.com/user-attachments/assets/4912add8-e47b-4c49-b139-64b775f3b70d" />


and looked at my final schematic:

<img width="935" height="573" alt="image" src="https://github.com/user-attachments/assets/ee2970ec-e8a5-41b3-bf6a-8432b0115aee" />


Only routing and PCB design left!

First, I positioned everything on the pcb: I sadly didnt take a great screenshot so see what there is:

<img width="619" height="539" alt="image" src="https://github.com/user-attachments/assets/b703ca12-2ac9-48cf-889e-d524b8c4d6dd" />


Next, I started routing, and it went horribly... I spent so much time, trying to route it but I got stuck over and over again:

<img width="397" height="551" alt="image" src="https://github.com/user-attachments/assets/34384ee9-c19a-4f33-bf4f-80b8778a9026" />


I kept on getting weird stuff aswell:

<img width="141" height="217" alt="image" src="https://github.com/user-attachments/assets/efe11ea8-150d-4eb7-b4c5-3b78b8207e15" />


Like this:

<img width="387" height="359" alt="image" src="https://github.com/user-attachments/assets/b2e93aa1-98ed-4a0a-b2e1-8c3360d7b06f" />


So I changed to 4 layers:

<img width="959" height="582" alt="image" src="https://github.com/user-attachments/assets/617e5114-3777-4d72-bb9b-a5ba5e5bcb8c" />


Tried routing it but it didnt work:

<img width="354" height="562" alt="image" src="https://github.com/user-attachments/assets/16f2baad-a28a-457b-b3be-17064b6e8ce5" />


I even sent it to autorouter but it didnt work...

I was so confused that I asked experts on reddit:

<img width="745" height="501" alt="image" src="https://github.com/user-attachments/assets/3bff0529-1c65-4344-a307-a2d0ede2c45e" />


Thankfully this guy replied:

<img width="724" height="239" alt="image" src="https://github.com/user-attachments/assets/aaa08dc3-5291-4539-ab64-a4a3d270d462" />


So I finally got good progress:

<img width="412" height="521" alt="image" src="https://github.com/user-attachments/assets/c2585487-2b73-4987-bfed-57592bbbb098" />


But I ran into an issue on the last unrouted thing:

<img width="618" height="464" alt="image" src="https://github.com/user-attachments/assets/bf437372-2892-4568-9977-faeb4d967e6a" />


So the only way to fix it was using:

<img width="751" height="252" alt="image" src="https://github.com/user-attachments/assets/d340243e-014c-47a4-885f-4d83e6d640a9" />


But I fogot to change clerance:

<img width="1064" height="729" alt="image" src="https://github.com/user-attachments/assets/34589288-fd98-4c01-a773-eb74437594fd" />


Final Result:

<img width="459" height="528" alt="image" src="https://github.com/user-attachments/assets/54678aca-1c76-43d4-8211-c807864c05c1" />


After failing routing multiple times:

<img width="657" height="513" alt="image" src="https://github.com/user-attachments/assets/5e14631f-d558-4a2c-ba25-bb3c0d39472c" />

Now I had to keep it on JLCPCB:

<img width="813" height="1143" alt="image" src="https://github.com/user-attachments/assets/d22ab696-a327-4bbd-8e94-4751b0eb3403" />


There was a lot of unmatched parts thats why I had to find all:

<img width="529" height="351" alt="image" src="https://github.com/user-attachments/assets/f1f7e0ce-931b-4372-9745-41b86f40d0d6" />

I also placed and found all the right parts to assemble:

<img width="422" height="279" alt="image" src="https://github.com/user-attachments/assets/d3fabe40-0926-42a9-8128-550e115169d3" />


I am done!

Thanks, Virat Sisodiya
