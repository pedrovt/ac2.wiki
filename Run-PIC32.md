# Run PIC32

## Contents
* Support
* About
* First Usage Help
* Help
* Exit Codes

## Support
Contact pedro.teix@ua.pt if you find any bugs.

## About 
Script that allows DETPIC32 scripts to be used on [Windows Subsystem for Linux](https://docs.microsoft.com/en-us/windows/wsl/install-win10).

***
## First Usage Help
If it's the first time you use the script, follow these steps:
1. Install DETPIC32 Tools, if they are not already installed.

2. Connect DETPIC32 to the computer.

3. Open Windows Device Manager. Under Ports (COM & LPT), there will be a device named USB Serial Port (COM[number]). That number will be needed for the next step.

4. Edit the file `/root/.profile` (for example, using the command`sudo vi /root/.profile`) and add the following lines of code to the beginning of the file:

```sudo chmod 666 /dev/ttyS[number]

stty -F /dev/ttyS[number] -a &> ~/.runpic32.log

stty -F /dev/ttyS[number] sane 9600 &> ~/.runpic32.log

export PIC32PORT='[number]' ```

where [number] is the number from the previous step.

5. Edit the file `~/.bashrc` (for example, using the command `vi ~/.bashrc`) and add the following line of code:

`export PATH=$PATH:[path to the script]`

On Bash for Windows, if the script is for example on the folder `C:\Users\Username\Downloads`, the corresponding command will be

`export PATH=$PATH:/mnt/c/Users/Username/Downloads`

6. To run the script, you must use the Bash with administrative rights:

`sudo -s`

`runpic32 <file>` or `runpic32 -l <file>` [Linux only]

Without using `sudo -s` before running the script for the first time in the current session, the script won't work.

***
## Help
Usage: `runpic32 [option] <main .s or .c file/.hex file> [auxiliar files]`

### Available options:
* `runpic32     <files>` 
Runs PIC32 program (.c/.s) located at the given path

* `runpic32 -l  <files>` Runs PIC32 program (.c/.s) located at the given path (for Linux)
* `runpic32 -w  <files>` : Runs PIC32 program (.c/.s) located at the given path without opening pterm
* `runpic32 -r  <file>`  : Runs PIC32 program (.hex)  located at the given path
* `runpic32 -rw <file>`  : Runs PIC32 program (.hex)  located at the given path without opening pterm
* `runpic32 -clean`      : Cleans all temporary files (.elf, .hex, .map, .o)
* `runpic32 -h`          : Shows help
* `runpic32 -first-use`  : Shows instructions if it's the first run of the script

### Examples:
* Compile and run a C Source File named prog1.c which requires an auxiliary source file named aux.c:
     `runpic32 progr1.c aux.c`

* Run a HEX file called prog1.hex:
     `runpic32 -r progr1.hex`

 * Examples above but without opening pterm:
     `runpic32 -w  progr1.c aux.c`
     `runpic32 -rw progr1.hex`

### Important Notes:
* The path to the file must include the `.s`, `.c` or `.hex` extension.
* Auxiliar files needed for compilation can be provided as arguments.
The first file is the one which will be run on DETPIC32.
* All options, excepting `-l`, only work on Bash on Windows.
* If needed, `pcompile`, `ldpic32` and `pterm` can be run separately.
* To use these commands on Bash on Windows:
    - pcompile : The usage of pcompile on Bash on Windows is similar to the Linux's usage.
    - ldpic32  : `ldpic32 <path to hex file> -p /dev/ttyS[port number]`
    - pterm    : `pterm -p /dev/ttyS[port number]`
    - To determine the [port number], please follow the steps available at runpic32 -first-use.

***
## Exit Codes
* `0` : Run successfully
* `1` : Run successfully   : Showed help or first usage help
* `2` : Run successfully   : Clean option
* `10` : File Error        : At least one of the given files does not exist
* `11` : I/O Error         : The device was not found
* `12` : Compilation Error : The compilation was not successful
* `13` : Transfer Error    : The transfer to the device was not successful