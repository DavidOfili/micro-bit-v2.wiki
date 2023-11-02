### Oh no! It doesn't work! Argh!

What doesn't work this time? Hmm! I guess you were happy to have built your program successfully, but after copying the MICROBIT.hex file to your MicroBit, something unexpected displays. Phew!

Okay! When you see a 500 (e.g., 504, 521, etc.) error or some strange display on your MicroBit after copying the MICROBIT.hex file, you are likely using your MicroBit on a Windows machine, as the problem is more often than not, Windows related. Anyway, there is no cause for alarm. Be cool. :sunglasses:

The first thing you should do is to copy the file again to the MicroBit and see if it works this time. If it doesn't, follow the steps below to fix it. 

### Convert MICROBIT.hex File to A Universal Hex File
There are only four simple steps involved in the process.

**Step 1**:
* Click the following link or copy and paste it into the address bar of a browser and hit the "Enter" key on your keyboard. [https://tech.microbit.org/software/universal-hex-creator/](https://tech.microbit.org/software/universal-hex-creator/). The link will launch the "Universal Hex Creator" page.

**Step 2**:
* Drag and drop the problematic MICROBIT.hex file into the "V1 Intel Hex" box (as shown in the image labelled "1" below), as well as into the "V2 Intel Hex" box. Or click "Select an Intel Hex file from your computer" and your computer will prompt you to select the file from a location on your computer.
* Notice that the file name appears as loaded if done correctly (as shown in the image labelled "2" below).

![Universal Hex Creator Instruction Image](https://github.com/DavidOfili/micro-bit-v2/assets/125293600/126ac58e-83ea-4e05-8c41-2401469a6008)

**Step 3**:
* Click the "Create Universal Hex" button. 
* If your browser is set to start downloads automatically, a new hex file will be downloaded into your set computer location. Otherwise, your computer will prompt you to choose a preferred location for the file.

**Step 4**:
* Copy the newly downloaded hex file into your MicroBit, and voila!
* <ins>Remember</ins>: the file name for the new hex file will look something like this, `universal-hex.hex`.
* You can rename the hex file to anything, following general file-naming best practices and your program will not be affected. However, do not alter the .hex file extension.


***
Hmm! How about giving this document a star in the top right corner of the repo? :thumbsup: [https://github.com/DavidOfili/micro-bit-v2](https://github.com/DavidOfili/micro-bit-v2)