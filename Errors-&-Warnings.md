# hanual Errors & Warnings
hanual (As with many other languages) has it's own set of errors and warning (And in the VM's case) error codes. Please see the below for these errors and what they mean...

**⚠️ At this current time only the VM error codes & warnings are documented here, this will change soon. ⚠️**

## VM Error Codes
Below are the error codes and their meaning, to find the error code you have received, press control + f (Or command + f) to bring up the find/search menu in your browser. Then type in the error code you have received to get its meaning.

* 0 -> Generic error code for an error has occurred. Please check the error digest for further information.
* 1 -> Error code meaning that the main.chnl file is empty. Please re-compile/compile your hanual program.
* 2 -> Error code meaning that the main.chnl file does not exist or cannot be read from. Please compile your hanual program/code and check for any permissions errors or incorrect permissions regarding to executables reading other files on your system.
* 3 -> Error code meaning corrupted or malformed byte code. Please re-compile your hanual program/code.
* 4 -> Error code meaning invalid file, please feed the VM a valid .chnl file.
* 5 -> Error code meaning invalid VM configuration in the vm.conifg file. Please either correct the configuration using the error digest or reset it to the default found [here](https://github.com/Goof-Labs/hanual/blob/main/src/vm/vm.config).

## VM Warning Codes
* InvalidBytecode (6) -> Warning meaning that some of the byte code in the file is invalid or malformed and therefore has been skipped.

## Compiling Errors
Soon™️ 

## Parsing Errors
Soon™️ 

## Lexing Errors
Soon™️ 