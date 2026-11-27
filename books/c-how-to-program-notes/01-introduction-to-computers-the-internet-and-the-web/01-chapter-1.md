# Chapter 1

## Introduction
- software
- actions
- decisions
- hardware

## Data Hierarchy
- bits
- characters
- character set
- unicode (1, 2, 4 bytes or 8, 16, 32 bits)
- ASCII character set - subset of Unicode
- fields
- records
- files
- database

## Big Data
1 kilobyte (KB)
1024 bytes
103 (1024 bytes exactly)
1 megabyte (MB)
1024 kilobytes
106 (1,000,000 bytes)
1 gigabyte (GB)
1024 megabytes
109 (1,000,000,000 bytes)
1 terabyte (TB)
1024 gigabytes
1012 (1,000,000,000,000 bytes)
1 petabyte (PB)
1024 terabytes
1015 (1,000,000,000,000,000 bytes)
1 exabyte (EB)
1024 petabytes
1018 (1,000,000,000,000,000,000 bytes)
1 zettabyte (ZB)
1024 exabytes
1021 (1,000,000,000,000,000,000,000 bytes)

## Machine Languages
- machine language or machine code - machine dependent
- assembly languages
- assemblers - converts assembly language program to machine code
- high level languages
- compilers - converts high level language to machine code
- interpreters - executes high level languages directly to avoid delay of compilation (run slower than compiled programs)

## C Programming Language
- ANSI X3.159-1989 (Standard C) - standard approved through ANSI in 1989 then worldwide through ISO
- Standard C is updated in 1999 and INCITS/ISO/IEC 9899-1999 (C99) is the standards document
- C11 Standard - latest standard approved in 2011

## C Standard Library
- existing functions
- learn C
- learn how to use the functions in the C standard library

## C++ and Other C-Based Languages
- objects - reusable components

## Object Technology
- classes
- attributes
- behaviors
- modular

## Methods and Classes
- method - performs a task

## Instantiation
- instantiation - create an object
- object - instance of its class

## Messages and Method Calls
- method call - send message to object to perform a task

## Attributes and Instance Variables
- attributes are specified by the class's instance variables

## Encapsulation and Information Hiding
- classes and their objects encapsulate or encase their attributes and methods
- objects can communicate with one another but they're normally not allowed to know how other objects are implemented (implementation details are hidden and information hiding is crucial)

## Inheritance
- a new class of objects can be created by inheritance where the new class (subclass) got characteristics from an existing class (superclass) then customizing them

## Typical C Program Development Environment
1. editor - use editor
2. preprocessor processes the code
3. compiler - object code will be created and stores it in disk
4. linker - links the object code with the libraries then creates and executable file and stores it on disk
5. loader - loader puts program in memory
6. cpu - takes each instruction and executes it (possibly storing new data while executing)

## Phase 1 Create a Program
- use code editors or IDEs
- use `.c` file extension for C program files

## Phase 2 and 3 Preprocessing and Compiling a C Program
- compiler converts a C program into machine code (object code)
- preprocessor executes first automatically before the compiler's translation
- C preprocessor obeys preprocessor directives (manipulations before compilation happens)
- manipulations usually consist of including other files in the file to be compiled and text replacements
- phase 3 is compiler translation
- syntax error (compile error or compile-time error) occurs when the compiler can't recognize a statement

## Phase 4 Linking
- C programs typically contains references to functions defined elsewhere (standard libraries or private libraries)
- the linker links the object code with the code for the missing functions to produce an executable image
- `gcc` - command to compile and link in Linux (GNU C compiler)
- `gcc program1.c` is an example to compile and link to get `a.out` executable image

## Phase 5 Loading
- 