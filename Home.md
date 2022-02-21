![](https://github.com/FPGAwars/iceGates/raw/master/wiki/Logo/iceGates-collection-github.png)

# Contents

* [Introduction](#introduction)
* [Installation in Icestudio](#installation-in-icestudio)  
  * [Quick Downloads](#quick-download) 
* [Using the collection](#using-the-collection)  
  * [AND gates](#and-gates)  
    * [Standard AND gates](#standard-and-gates)  
      * [Example 1: AND2 with buttons and LEDs](#example-1-and2-with-buttons-and-leds)  
      * [Implementation](#implementation)  
    * [Bus input AND](#bus-input-and)  
      * [Example 2: And-bus2 buttons and LEDs](#example-2-and-bus2-buttons-and-leds)  
      * [Implementation](#implementation-1)  
    * [Bus enable AND](#bus-enable-and)  
      * [Example 3: AND Busen4 with a button and LEDs](#example-3-and-busen4--with-a-button-and-leds)  
      * [Implementation](#implementation-2)  
    * [AND operator](#and-operator)  
      * [Example 4: AND between two 4-bit numbers](#example-4-and-between-two-4-bit-numbers)  
      * [Implementation](#implementation-3)  
  * [OR gates](#or-gates)  
    * [Standard OR](#standard-or)  
      * [Example 5: OR2 with buttons and LEDs](#example-5-or2-with-buttons-and-leds)  
      * [Implementation](#implementation-4)  
    * [Bus input OR](#bus-input-or)  
      * [Example 6: OR2-BUS buttons and LEDs](#example-6-or-bus2-buttons-and-leds)  
      * [Implementation](#implementation-5)  
    * [OR Operator](#or-operator)  
      * [Example 7: OR between two 4 bit numbers](#example-7-or-between-two-4-bit-numbers)  
      * [Implementation](#implementation-6)  
  * [NOT gates](#not-gates)  
    * [Standard NOT](#standard-not)  
      * [Example 8: NOT with button and a LED](#example-8-not-with-button-and-a-led)  
      * [Implementation](#implementation-7)  
    * [Not operator](#not-operator)  
      * [Example 9: Not of a 4-bit number](#example-9-not-of-a-4-bit-number)  
      * [Implementation](#implementation-8)  
  * [XOR gates](#xor-gates)  
    * [Standard XOR](#standard-xor)  
      * [Example 10: XOR with buttons and one LED](#example-10-xor-with-buttons-and-one-led)  
      * [Implementation](#implementation-9)  
    * [XOR operator](#xor-operator)  
      * [Example 11: XOR between two 4-bit numbers](#example-11-xor-between-two-4-bit-numbers)  
      * [Implementation](#implementation-10)  
  * [XNOR gates](https://github.com/FPGAwars/iceGates/wiki#xnor-gate)  
    * [Standard XNOR](#standard-xnor)  
      * [Example 12: XNOR with buttons and one LED](#example-12-xnor-with-buttons-and-one-led)  
      * [Implementation](#implementation-11)  
    * [XNOR operator](https://github.com/FPGAwars/iceGates/wiki#xnor-operator)  
      * [Example 13: XNOR between two 4 bit numbers](#example-13-xnor-between-two-4-bit-numbers)  
      * [Implementation](#implementation-12)  
    * [NAND gate](#nand-gate)  
      * [Example 14: NAND with buttons and one LED](#example-14-nand-with-buttons-and-one-led)  
      * [Implementation](#implementation-13)  
    * [NOR gate](#nor-gate)  
      * [Example 15: NOR with buttons and one LED](#example-15-nor-with-buttons-and-one-led)  
      * [Implementation](#implementation-14)  
* [Translations](#translations)  
* [Organization of the collection](#organization-of-the-collection)  
* [Contributing to the collection](#contributing-to-the-collection)  

# Introduction

In this collection you will find the **logic gates**. Use these blocks in your digital circuits for opensource FPGAs created with [icestudio](https://icestudio.io/). All the components of this collection are **combinational**

These are examples of **some blocks** in this collection:

![](https://github.com/FPGAwars/iceGates/raw/master/wiki/images/intro-01.png)

# Installation in Icestudio  

Find **information about collections** and **how to install** them on this link: [Installing the iceK collection in Icestudio](https://github.com/FPGAwars/iceK/wiki#installation-in-icestudio). It was written for the iceK collection as an example. Use the repo of the icegates collection instead

### Quick Download:
* Download the **ZIP file** from the [latest release](https://github.com/FPGAwars/iceGates/releases)
* ...or get the ZIP file with the **latest changes** from the main branch: [iceGates-main.zip](https://github.com/FPGAwars/iceGates/archive/refs/heads/master.zip)

# Using the collection

All the blocks are **logic gates** with different inputs

## AND gates

There are different types of And Gates: Standard, Bus, Bus enable and Operator

### Standard AND gates

The **standard AND gate** has **2 inputs**. But there are AND gates with more inputs. In this figure, **AND gates** with **2**,**3** and **4** **inputs** are shown:

![](https://github.com/FPGAwars/iceGates/raw/master/wiki/images/and-01.png)


#### Example 1: And2 with buttons and LEDs

This example is available on the `File/Examples/01-AND-gate/Alhmabra-II/01-AND-gate-buttons-LED menu`. It is an example of manually testing a **2-inputs AND gate** with two **buttons** and one **LED**, for the **Alhambra-II** ICE40 FPGA board. The LED is only ON when both buttons, SW1 and SW2 are pressed

![](https://github.com/FPGAwars/iceGates/raw/master/wiki/images/and-02.png)  

#### Implementation

As the logic gates are foundamental, all the blocks are implemented in **Verilog**. This is the implementation of the 2-inputs **AND** gate

```verilog
//-- AND gate
//-- Verilog implementation

assign c = a & b;
```

You can **double click** on the block for displaying its implementation:

![](https://github.com/FPGAwars/iceGates/raw/master/wiki/images/and-03.png)


### Bus input AND

The **AND gates** can also have the inputs as a **BUS**, instead of isolated wires. In this picture AND gates of **2**, **4** and **8 bits** input buses are shown:

![](https://github.com/FPGAwars/iceGates/raw/master/wiki/images/and-04.png)

#### Example 2: And-bus2 buttons and LEDs

In this example a **2-bit bus input AND** is shown. It is **equivalent to the example 1**: The LED is only turned on when the two buttons are pressed. But this time all the wires used are inside a 2-bit BUS, so the circuit is more compact and easy to read

![](https://github.com/FPGAwars/iceGates/raw/master/wiki/images/and-05.png)

#### Implementation

All the BUS inpt ANDs are implemented using **standard ANDs** and **split** blocks. For example, this is the implementation of the BUS-AND2 gate:

![](https://github.com/FPGAwars/iceGates/raw/master/wiki/images/and-06.png)

### Bus enable AND

This type of ANDs are used for enabling/disabling a BUS. When the `en` input is **1**, the BUS is enable and is shown as the output. When `en` is **0**, the output is **0** (Bus disabled)

In this picture, three Bus-enable ANDs are shown: for 2, 4 and 8 bits Buses:

![](https://github.com/FPGAwars/iceGates/raw/master/wiki/images/and-07.png)

#### Example 3: And-busen4  with a button and LEDs

In this example an **AND-Busen4 gate** is used for enabling a **4-bits bus**. The 4-bits number 0xF (1111 in binary) go throug the AND gate only if the enable input is 1. When the pushbutton SW1 is pressed, the AND is enabled and the 0xF value is shown on the LEDs. When the button is not pressed, all the LEDs are off

![](https://github.com/FPGAwars/iceGates/raw/master/wiki/images/and-08.png)

#### Implementation

Then AND Bus enable gates are implemented using **standard AND gates** and **split blocks**. The input bus is split into its individual wires. Each wire is ANDed with the enable input. In this figure it can be seen the implementation of the **AND-Busen4** gate:

![](https://github.com/FPGAwars/iceGates/raw/master/wiki/images/and-09.png)


### AND operator

The AND gate can be used as an operator between two numbers of equal size in bits. The AND operation is performed between each bit of the two input number. For example, given this 4-bits numbers: `0101` and `0011`, the result of the AND operation between them is the following 4-bits number: `0001`:

```
0101
0011
----
0001
```

In this figure the **AND-op4** gate is shown:

![](https://github.com/FPGAwars/iceGates/raw/master/wiki/images/and-10.png)


#### Example 4: AND between two 4-bit numbers

In this example the **AND-OP4** gate is used for doing and AND operation between two 4-bits number: a and b.  The b operator is `0000`. When the button SW1 is pressed, the operator b is `0011`. The operator a is alwais `1010`

![](https://github.com/FPGAwars/iceGates/raw/master/wiki/images/and-11.png)

#### Implementation

The **AND-opN** is implemented by spliting the two operators in their N wires, performing N AND operation between the bits and  
joining the results into an output bus

In this picture it is shown the implementation of the **AND-op4** gate. It is implemented by means of two AND-op2 gates
![](https://github.com/FPGAwars/iceGates/raw/master/wiki/images/and-12.png)

The **AND-op2** gate is implemented by means of two standard AND gates, as shown in this figure:

![](https://github.com/FPGAwars/iceGates/raw/master/wiki/images/and-13.png)

## OR gates

There are different types of Or Gates: Standard, Bus and Operator

### Standard OR

The **standard OR gate** has **2 inputs**. But there are OR gates with more inputs. In this figure, **OR gates** with **2**,**3** and **4** **inputs** are shown:

![](https://github.com/FPGAwars/iceGates/raw/master/wiki/images/or-01.png)

#### Example 5: Or2 with buttons and LEDs

This example is available on the `File/Examples/05-OR-gate/Alhmabra-II/05-OR-gate-buttons-LED menu`. It is an example of manually testing a **2-inputs OR gate** with two **buttons** and one **LED**, for the **Alhambra-II** ICE40 FPGA board. The LED is ON when any of the buttons (or both) are pressed

![](https://github.com/FPGAwars/iceGates/raw/master/wiki/images/or-02.png)

#### Implementation

As the logic gates are foundamental, all the blocks are implemented in **Verilog**. This is the implementation of the 2-inputs **OR** gate

```verilog
//-- OR Gate
//-- Verilog implementation

assign c = a | b;
```

You can **double click** on the block for displaying its implementation:

![](https://github.com/FPGAwars/iceGates/raw/master/wiki/images/or-03.png)


### Bus input OR

The **OR gates** can also have the inputs as a **BUS**, instead of isolated wires. In this picture OR gates of **2**, **4** and **8 bits** input buses are shown:

![](https://github.com/FPGAwars/iceGates/raw/master/wiki/images/or-04.png)

#### Example 6: Or-bus2 buttons and LEDs

In this example a **2-bit bus input OR** is shown. It is **equivalent to the example 5**: The LED is ON when any of the buttons (or both) are pressed. But this time all the wires used are inside a 2-bit BUS, so the circuit is more compact and easy to read

![](https://github.com/FPGAwars/iceGates/raw/master/wiki/images/or-05.png)

#### Implementation

All the BUS inpt ORs are implemented using **standard ORs** and **split** blocks. For example, this is the implementation of the BUS-OR2 gate:

![](https://github.com/FPGAwars/iceGates/raw/master/wiki/images/or-06.png)

### OR operator

The OR gate can be used as an operator between two numbers of equal size in bits. The OR operation is performed between each bit of the two input number. For example, given this 4-bits numbers: `0101` and `0011`, the result of the OR operation between them is the following 4-bits number: `0111`:

```
0101
0011
----
0111
```

In this figure the **OR-op4** gate is shown:

![](https://github.com/FPGAwars/iceGates/raw/master/wiki/images/or-07.png)


#### Example 7: OR between two 4-bit numbers

In this example the **OR-OP4** gate is used for doing and OR operation between two 4-bits number: a and b.  The b operator is `0000`. When the button SW1 is pressed, the operator b is `0011`. The operator a is always `1010`

![](https://github.com/FPGAwars/iceGates/raw/master/wiki/images/or-08.png)

#### Implementation

The **OR-opN** is implemented by spliting the two operators in their N wires, performing N OR operations between the bits and  
joining the results into an output bus

In this picture it is shown the implementation of the **OR-op4** gate. It is implemented by means of two OR-op2 gates
![](https://github.com/FPGAwars/iceGates/raw/master/wiki/images/or-09.png)

The **OR-op2** gate is implemented by means of two standard OR gates, as shown in this figure:

![](https://github.com/FPGAwars/iceGates/raw/master/wiki/images/or-10.png)

## NOT gates

There are two types of NOT Gates: Standard and Operator

### Standard NOT

The **standard NOT gate** has only **1 input**: 

![](https://github.com/FPGAwars/iceGates/raw/master/wiki/images/not-01.png)

#### Example 8: NOT with button and a LED

This example is available on the `File/Examples/08-NOT-gate/Alhmabra-II/08-NOT-button-LED menu`. It is an example of manually testing a **NOT** gate with one button and one **LED**, for the **Alhambra-II** ICE40 FPGA board. When the button is not pressed, LED is ON. When the button SW1 is pressed, the LED turns OFF

![](https://github.com/FPGAwars/iceGates/raw/master/wiki/images/not-02.png)

#### Implementation

As the NOT gate is foundamental, it is implemented in **Verilog**:

```verilog
//-- NOT Gate
assign q = ~a;
```

You can **double click** on the block for displaying its implementation:

![](https://github.com/FPGAwars/iceGates/raw/master/wiki/images/not-03.png)

### NOT Operator

The NOT gate can be used as an unary operator. What it does it to invert all the bits of the input number. For example, given this 4-bits number `0101`, the result of the NOT operation the following 4-bits number: `1010`

```
0101
---- NOT
1010
```

In this figure the **NOT-4** gate is shown:

![](https://github.com/FPGAwars/iceGates/raw/master/wiki/images/not-04.png)

#### Example 9: NOT of a 4-bit number

In this example the **NOT-4** gate is used for inverting the bits of a 4-bits number. If the buton is not pressed, the operand a is `0000`, so that all the **LEDs** are **ON**. When the button is pressed the operand is `0101`. The result is the number`1010` that is shown on the LEDS

![](https://github.com/FPGAwars/iceGates/raw/master/wiki/images/not-05.png)

#### Implementation

The **NOT-N** is implemented by spliting the input number into their **N wires**, and inverting each bit. Then, the N results are joined into an output bus

In this picture it is shown the implementation of the **NOT-4** gate. It is implemented by means of four standard NOT gates

![](https://github.com/FPGAwars/iceGates/raw/master/wiki/images/not-06.png)

## XOR gates

There are two types of Xor Gates: Standard  and Operator

### Standard XOR

The **standard XOR gate** has **2 inputs**:

![](https://github.com/FPGAwars/iceGates/raw/master/wiki/images/xor-01.png)

#### Example 10: XOR with buttons and one LED

This example is available on the `File/Examples/10-XOR-gate/Alhmabra-II/10-XOR-gate-buttons-LED menu`. It is an example of manually testing a **2-inputs XOR gate** with two **buttons** and one **LED**, for the **Alhambra-II** ICE40 FPGA board

![](https://github.com/FPGAwars/iceGates/raw/master/wiki/images/xor-02.png)

#### Implementation

The XOR gate can be constructed from previous gates (AND, OR, NOT). But it can also be implemented using **Verilog**:

```verilog
//-- XOR gate
//-- Verilog implementation

assign c = a ^ b;
```

You can **double click** on the block for displaying its implementation:

![](https://github.com/FPGAwars/iceGates/raw/master/wiki/images/xor-03.png)


### XOR Operator

The XOR gate can be used as an operator between two numbers of equal size in bits. The XOR operation is performed between each bit of the two input number. For example, given this 4-bits numbers: `0101` and `0011`, the result of the XOR operation between them is the following 4-bits number: `0110`:

```
0101
0011
----
0110
```

In this figure the **XOR-op4** gate is shown:


![](https://github.com/FPGAwars/iceGates/raw/master/wiki/images/xor-04.png)


#### Example 11: XOR between two 4-bit numbers

In this example the **XOR-OP4** gate is used for doing and XOR operation between two 4-bits number: a and b.  The b operator is `0000`. When the button SW1 is pressed, the operator b is `0011`. The operator a is always `1010`

![](https://github.com/FPGAwars/iceGates/raw/master/wiki/images/xor-05.png)

#### Implementation

The **XOR-opN** is implemented by spliting the two operators in their N wires, performing N XOR operations between the bits and  
joining the results into an output bus

In this picture it is shown the implementation of the **XOR-op4** gate. It is implemented by means of two XOR-op2 gates
![](https://github.com/FPGAwars/iceGates/raw/master/wiki/images/xor-06.png)

The **XOR-op2** gate is implemented by means of two standard XOR gates, as shown in this figure:

![](https://github.com/FPGAwars/iceGates/raw/master/wiki/images/xor-07.png)

## XNOR gate

There are two types of Xnor Gates: Standard  and Operator

### Standard XNOR

The **standard XNOR gate** has **2 inputs**:

![](https://github.com/FPGAwars/iceGates/raw/master/wiki/images/xnor-01.png)

#### Example 12: XNOR with buttons and one LED

This example is available on the `File/Examples/12-XNOR-gate/Alhmabra-II/12-XNOR-gate-buttons-LED menu`. It is an example of manually testing a **2-inputs XNOR gate** with two **buttons** and one **LED**, for the **Alhambra-II** ICE40 FPGA board

![](https://github.com/FPGAwars/iceGates/raw/master/wiki/images/xnor-02.png)

#### Implementation

The XNOR gate is implemented using other blocks: the XOR and NOT 

You can **double click** on the block for displaying its implementation:

![](https://github.com/FPGAwars/iceGates/raw/master/wiki/images/xnor-03.png)


### XNOR Operator

The XNOR gate can be used as an operator between two numbers of equal size in bits. The XNOR operation is performed between each bit of the two input number. For example, given this 4-bits numbers: `0101` and `0011`, the result of the XNOR operation between them is the following 4-bits number: `1001`. The meaning of the XNOR is **equal**. The corresponding bit is 1 if the two bits are equal. It is 0 if the bits are different

```
0101
0011
----
1001
```

In this figure the **XNOR-op4** gate is shown:

![](https://github.com/FPGAwars/iceGates/raw/master/wiki/images/xnor-04.png)

#### Example 13: XNOR between two 4-bit numbers

In this example the **XNOR-OP4** gate is used for doing and XNOR operation between two 4-bits number: a and b.  The b operator is `0000`. When the button SW1 is pressed, the operator b is `0011`. The operator a is always `1010`

![](https://github.com/FPGAwars/iceGates/raw/master/wiki/images/xnor-05.png)

#### Implementation

The **XNOR-opN** is implemented by spliting the two operators in their N wires, performing N XNOR operations between the bits and  
joining the results into an output bus

In this picture it is shown the implementation of the **XNOR-op4** gate. It is implemented by means of two XNOR-op2 gates

![](https://github.com/FPGAwars/iceGates/raw/master/wiki/images/xnor-06.png)

The **XNOR-op2** gate is implemented by means of two standard XNOR gates, as shown in this figure:

![](https://github.com/FPGAwars/iceGates/raw/master/wiki/images/xnor-07.png)

## NAND Gate

The **NAND Gate** is an **AND gate** connected to a **NOT gate**. This gate is important because all the other can be implemented by connecting only NANDs gates. This is a 2 inputs NAND gate:  

![](https://github.com/FPGAwars/iceGates/raw/master/wiki/images/nand-01.png)

### Example 14: NAND with buttons and one LED

This example is available on the `File/Examples/14-NAND-gate/Alhmabra-II/14-NAND-gate-buttons-LED menu`. It is an example of manually testing a **2-inputs NAND gate** with two **buttons** and one **LED**, for the **Alhambra-II** ICE40 FPGA board. The LED is only OFF when both buttons, SW1 and SW2 are pressed

![](https://github.com/FPGAwars/iceGates/raw/master/wiki/images/nand-02.png)  

### Implementation

The **NAND** gate is implemented by connecting the AND and NOT gates

![](https://github.com/FPGAwars/iceGates/raw/master/wiki/images/nand-03.png)

## NOR Gate

The **NOR Gate** is an **OR gate** connected to a **NOT gate**. This gate is important because all the other can be implemented by connecting only NOR gates. This is a 2 inputs NOR gate:  

![](https://github.com/FPGAwars/iceGates/raw/master/wiki/images/nor-01.png)

### Example 15: NOR with buttons and one LED

This example is available on the `File/Examples/15-NOR-gate/Alhmabra-II/15-NOR-gate-buttons-LED menu`. It is an example of manually testing a **2-inputs NOR gate** with two **buttons** and one **LED**, for the **Alhambra-II** ICE40 FPGA board. The LED is OFF when any button (or both) are pressed

![](https://github.com/FPGAwars/iceGates/raw/master/wiki/images/nor-02.png)  


### Implementation

The **NOR** gate is implemented by connecting the OR and NOT gates

![](https://github.com/FPGAwars/iceGates/raw/master/wiki/images/nor-03.png)

# Translations

The collection can be translated to any language. Any translation is very welcome!! 😀️ If you want to **translate** it to your **native languaje** please **follow these instructions**: [Translating the collection into your language](https://github.com/FPGAwars/iceK/wiki/Translating-the-collection-into-your-language). This instructions are for the **iceK** collection, but the translation procedure is the same for any other collection

![](https://github.com/FPGAwars/iceGates/raw/master/wiki/images/translations-01.png)

# Organization of the collection

The **Organization of this collections** is exactly the same than all the other collections. It consist of the following **folders**:

* `blocks`: This is were the **icestudio blocks** are located, with all the elements of the collection, organized by subfolders
* `examples`: Circuit examples ready to use in Icestudio. Inside this examples there are some **special elements**:
  * `00-Index.ice`:  Collection **indexe**. Here you will see some of the more important blocks that the collection contains
  * `TESTs`: This is used by the **collection developer** for testing the different blocks. Everytime a block is added, it should be tested somehow. That tests are in that folder. This is not likely for the standar user, so you can skip it
* `icons`: Here you will find the **SVG files** for the **icons** used in the collection blocks. You can edit them or create new icons from them  
  * `block+icon`: Some of the **blocks in SVG**, for using them in your **documentations**. These are some examples:
* `locale`: Folder with the English texts and their translation into other languages
* `wiki`: Images used in this wiki


This is the **Index** file:

* **00-Index.ice**:

![](https://github.com/FPGAwars/iceGates/raw/master/wiki/images/index-01.png)


# Contributing to the collection

Contributions are welcome! 😀️

You can contribute in different manners:

* **Adding new blocks**
* **Translating** the collection to your language
* **Migrating** the examples to more boards

These are the **steps to follow** for contributing:

1. Fork the icegates repo into your github account
2. Clone it to your computer
3. Install the collection as an external collection, so that you can access it from icestudio (See: [Other uses: External collection](#other-uses-external-collections))
4. Create your own block (See [Creating new blocks](#creating-new-blocks))  
5. Save it and click on **Tools/Collection/Reload** for using it and testing it
6. Commit and push to your repo
7. Emit a pull request

## Important!

* **The main language is English**: Create all your blocks and examples in English (the English text should be inside de .ice files). Then translate it to your local language (if you like), following the instructions mentioned here: [Translating the collection into your language](https://github.com/FPGAwars/iceK/wiki/Translating-the-collection-into-your-language)  

* The **icegate** collection is ONLY FOR LOGIC GATES. If you want to contribute with other type of blocks, do it in its corresponding collection (iceMux, iceRegs, iceFF....)

-------
[![](https://github.com/FPGAwars/icestudio-wiki/raw/main/Logos/fgpawars-banner.svg)](https://fpgawars.github.io/)
