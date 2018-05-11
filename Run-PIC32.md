## Contents
* [About](https://github.com/pedrovt/ac2/wiki/Run-PIC32#about)
* [Support](https://github.com/pedrovt/ac2/wiki/Run-PIC32#support)
* [Download](https://github.com/pedrovt/ac2/wiki/Run-PIC32#download)
* [First Usage Help](https://github.com/pedrovt/ac2/wiki/Run-PIC32#first-usage-help)
* [Help](https://github.com/pedrovt/ac2/wiki/Run-PIC32#help)
* [Exit Codes](https://github.com/pedrovt/ac2/wiki/Run-PIC32#exit-codes)

## About 
Script that greatly simplifies the usage of DETPIC32 scripts on [Windows Subsystem for Linux](https://docs.microsoft.com/en-us/windows/wsl/install-win10).

## Support
Contact pedro.teix@ua.pt if you find any bugs.

## Download 
| Version         | Date          | Changes|
| :-------------: |:-------------:| :-------------|
| [4.5](https://github.com/pedrovt/ac2/raw/master/Run%20PIC32/runpic32_v4_5)             | May 11, 2018 | Added support for Terminal Emulator (`pterm`) configuration (`-s` option).<br>Small Bug Fixes.|
| [4.0](https://github.com/pedrovt/ac2/raw/master/Run%20PIC32/runpic32_v4_0)             | March 23, 2018 | Script now exits if `pcompile` or `ldpic32` fails.<br>Small fixes on help and first usage help.<br>Major code refactoring.|
| [3.1](https://github.com/pedrovt/ac2/raw/master/Run%20PIC32/runpic32_v3_1)             | March 13, 2018 | Added `-clean` option. |
| 3.0            | March 03, 2018 | Added file verification.<br>Added `-w`, `-rw` options.<br>Small fixes on help.<br>Added support to multiple files. |
| 2.0             | February 22, 2018 | Added `-r` (run HEX file) option.<br>Fixes on Help.|
| 1.0             | February 20, 2018 | Initial release.|

## First Usage Help
If it's the first time you use the script, follow these steps:
1. Install [DETPIC32 Tools](http://sweet.ua.pt/jla/Sw/pic32-64.tgz) ([how to install](http://sweet.ua.pt/jla/Sw/readme.txt)), if they are not already installed.

2. Connect DETPIC32 to the computer.

3. Open Windows Device Manager. Under Ports (COM & LPT), there will be a device named USB Serial Port (COM[number]). That number will be needed for the next step.

4. Edit the file `/root/.profile` (for example, using the command`sudo vi /root/.profile`) and add the following lines of code to the beginning of the file:

```bash
sudo chmod 666 /dev/ttyS[number]
stty -F /dev/ttyS[number] -a &> ~/.runpic32.log
stty -F /dev/ttyS[number] sane 9600 &> ~/.runpic32.log
export PIC32PORT='[number]'
```

where [number] is the number from the previous step.

5. Edit the file `~/.bashrc` (for example, using the command `vi ~/.bashrc`) and add the following line of code:

```bash
export PATH=$PATH:[path to the script]
```

On Bash for Windows, if the script is for example on the folder `C:\Users\Username\Downloads`, the corresponding command will be

```bash
export PATH=$PATH:/mnt/c/Users/Username/Downloads
```

6. Change the name of the version of the script you downloaded to `runpic32`.

7. To run the script, you must use the Bash with administrative rights:

```bash
sudo -s
runpic32 <file> or runpic32 -l <file> [Linux only]
```

Without using `sudo -s` before running the script for the first time in the current session, the script won't work.

## Help
Usage: `runpic32 [option] <main .s or .c file/.hex file> [auxiliar files]`

### Available options:
| Syntax | Description |
| :------------- |:-------------|
| `runpic32     <files>`  | Runs PIC32 program (.c/.s) located at the given path|
| `runpic32 -l  <files>`   | Runs PIC32 program (.c/.s) located at the given path (for Linux)|
| `runpic32 -w  <files>`   | Runs PIC32 program (.c/.s) located at the given path without opening `pterm`|
| `runpic32 -r  <file>`    | Runs PIC32 program (.hex)  located at the given path|
| `runpic32 -rw <file>`    | Runs PIC32 program (.hex)  located at the given path without opening `pterm`|
| `runpic32 -s  <COM specs> <files>` | Runs PIC32 program (.c/.s) located at the given path.<br>Please read [More About COM Specs](https://github.com/pedrovt/ac2/wiki/Run-PIC32#more-about-com-specs) section.|
| `runpic32 -clean`        | Cleans all temporary files (.elf, .hex, .map, .o)|
| `runpic32 -h`            | Shows help|
| `runpic32 -first-use`    | Shows instructions if it's the first run of the script|

### Examples:
* Compile and run a C Source File named prog1.c which requires an auxiliary source file named aux.c:
```bash
runpic32 progr1.c aux.c
```

* Run a HEX file called prog1.hex:
```bash
runpic32 -r progr1.hex
```

 * Examples above but without opening pterm:
```bash
runpic32 -w  progr1.c aux.c
runpic32 -rw progr1.hex
```

  * Compile and run a C Source File named prog1.c, which requires an auxiliary source file named aux.c,\n     and configure the terminal emulator with the COM Specs <115200, 'N', 8, 1>:
```bash
runpic32 -s 115200 'N' 8 1 progr1.c aux.c
```

### More About COM Specs:
* COM Specs format is: <baud_rate, parity, data_bits, stop_bits> 
* baud_rate is one of the following values: 600, 1200, 2400, 4800, 9600,\n     19200, 38400, 57600, 115200, 230400, 460800, 576000, 921600.
* parity is one of following values: 'N' (none), 'E' (even), 'O' (odd).
* data_bits is one of the following values: 7, 8.
* stop_bits is one of the following values: 1, 2. 

### Important Notes:
* The path to the file must include the `.s` or `.c` extension.
* Auxiliar files needed for compilation can be provided as arguments.
The first file is the one which will be run on DETPIC32.
* All options, except `-l`, only work on Bash on Windows.
* If needed, `pcompile`, `ldpic32` and `pterm` can be run separately.
* To use these commands on Bash on Windows:
    - pcompile : The usage of pcompile on Bash on Windows is similar to the Linux's usage.
    - ldpic32  : `ldpic32 <path to hex file> -p /dev/ttyS[port number]`
    - pterm    : `pterm -p /dev/ttyS[port number]`
    - To determine the [port number], please follow the steps available at runpic32 -first-use.

## Exit Codes
| Exit Code | Description |
| :------------- |:-------------|
| `0` | Run successfully|
| `1` | Run successfully: Showed help or first usage help.|
| `2` | Run successfully: Clean option.|
| `10` | File Error        : At least one of the given files does not exist.|
| `11` | I/O Error         : The device was not found.|
| `12` | Compilation Error : The compilation was not successful.|
| `13` | Transfer Error    : The transfer to the device was not successful.|
| `14` | Terminal Emulator Configuration Error: `runpic32 -s` not successful.|