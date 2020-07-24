# MSP430FR2433
![](https://energia.nu/pinmaps/img/MSP-EXP430FR2433.jpg)
***

## PORTS

***

### PxOUT
- specifies which pins can give signals:

`P1OUT |= BIT0;`     P1.0 receives a HIGH signal (RED LED on MSP430FR2433)

 `P1OUT &= ~BIT0;`     P1.0 receives a LOW signal

### PxIN
- reads, if pin received a signal:

`if( P2IN & BIT3 )` 

### PxDIR
- specifies in which direction the pin works (in or out)

`P1DIR |= BIT0;`   set P1.0 out

`P2DIR &= ~BIT3` set P2.3 in (PUSH1 on MSP430FR2433)

### PxREN
- enables the pull-up or pull-down resistor

`P2REN |= BIT3;` pull-up/pull-down resistor is disabled

`P2REN &= ~BIT3;` pull-up/pull-down resistor is enabled

- on the same port the PxOUT set the kind of resistor should be used

`P2OUT &= ~BIT3` pull down resistor is enabled

`P2OUT |= BIT3` pull up resistor is enabled

### Pull-up/Pull-down resistor

- on pull-up resistor at the PxIN port the signal is HIGH, if no input reach this pin. E.g. if a switch is not pushed, the signal is logic 1. If the switch is pushed, the logic on this pin is 0.

- on pull-down resistor ???

## Example with Energia

- if PUSH1 is pressed the RED LED light, otherwise not
`     
    This is
    a three
    line code block
`