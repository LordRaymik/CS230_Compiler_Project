# CS 230 Simple Compiler Project
Purpose of project - A compiler translates a program written in a high-level language into machine code or assembly language. An assembler translates assembly language into machine code.
The program will be able to assemble code from a java statement and output the corresponding assembly code and the hexadecimal machine code.

A java utility that parses assembly instructions from file, converts them into hexadecimal object code, and writes the compiled output to `./outputs/compilerOutput_Object.txt`.
\
## How it works
Reads raw assembly lines from inputFilePath via AssemblyCompiler.parseInstructionListFromFile(inputFilePath)
** Compile  Translates each instruction into hexadecimal object code through compileInstruction(instruction)
** Final Output  ./outputs/  exists and writes the compiled sequence to `./outputs/compilerOutput_Object.txt


## Instructions on parsing 

-- Assembly ----   ---Hex----    ----Meaning ----
LDBA 0x0048, i    D0 00 48        Load character H
STBA 0xFC16, d    F1 FC 16        Print
LDBA 0x0069, i	 D0 00 69         Load the character I
STBA 0xFC16, d	 F1 FC 16	     Print it to the screen
STOP	          00	         End program


## Project Structure
- ├── src/
  │   └── main/
  │       └── java/
  │           ├── AssemblyCompiler.java
  │           ├── ObjectCompiler.java
  │           └── SimpleCompiler.java
  ├── build.gradle.kts
  ├── compilerInput.txt
  ├── gradlew
  ├── gradlew.bat
  ├── README.md
  └── settings.gradle.kts


## Requirements 
-Java v25.2

## How to build and run 
./gradlew build

## Example
**Input** (`compilerInput.txt`):
```
println("Hi")
```
**Part 1 – Assembly output** (`outputs/compilerOutput_Assembly.txt`):
```
LDBA 0x0048, i
STBA 0xFC16, d
...
```
**Stage 2 – Object code output** (`outputs/compilerOutput_Object.txt`):
```
D0 00 48 F1 FC 16 D0 00 69 F1 FC 16 00
```
When run in the Pep/9 simulator, prints Hi.




## Authors and Contributions
- Silas Johnson
- Laura Romero
