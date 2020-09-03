## Bill Of Materials

Using Kicad as the BoM generator using custom fields and a python script to generate the below table.
***

#### RESISTORS 

| Component Type | Component Name | Value | Number Used | Digikey # | Details |
| :---           | :---           | :---  | :---        | :---   | :---    |
| Resistor - Pull Up | [RC1206JR-0710KL]( https://www.digikey.com/product-detail/en/yageo/RC1206JR-0710KL/311-10KERCT-ND/732156 ) | 10K | 5x : R1, R2,R7, R9, R10 | 311-10KERCT-ND  | N/A |
| Resistor - Batt Prog | [RC1206JR-0710KL]( https://www.digikey.com/product-detail/en/yageo/RC1206JR-0710KL/311-10KERCT-ND/732156 ) | 10K | 1x : R6 | 311-10KERCT-ND  | Programs 100mA recharge current |
| Resistor - LED Bright | [ RC1206FR-07200RL ]( https://www.digikey.com/product-detail/en/yageo/RC1206FR-07200RL/311-200FRCT-ND/731622 ) | 200 | 3x : R4, R5, R6 | 311-200FRCT-ND | 20mA |
| Quantity | References | Value | Part Name | Details | 
|:---|:---|:---|:---|:---|
| 1 | C1 | 0.1 uF | [ part name example ]( some.part.url.com ) | part details |
| 2 | C2, C8 | 1uF | [  ](  ) |  |
| 1 | C3 | 100nF | [  ](  ) |  |
| 1 | C4 | 4.7uF | [  ](  ) |  |
| 3 | C5, C6, C7 | 10uF | [  ](  ) |  |
| 2 | C9, C10 | 1.0uF | [  ](  ) |  |
| 2 | C11, C12 | 4pF | [  ](  ) |  |
| 1 | C13 | 2.2uF | [  ](  ) |  |
| 1 | C14 | 100nF | [  ](  ) |  |
| 2 | D1, D2 | LED | [  ](  ) |  |
| 24 | D4, D5, D6, D7, D8<br>D9, D10, D11, D12, D13<br>D14, D15, D16, D17, D18<br>D19, D20, D21, D22, D23<br>D24, D25, D26, D27 | RING_LED | [  ](  ) |  |
| 1 | J1 | Conn_02x01 BATTERY | [  ](  ) |  |
| 3 | J2, J3, J5 | I2C_CONNECTOR_OUT | [  ](  ) |  |
| 1 | J4 | CONN_JOYSTICK | [  ](  ) |  |
| 6 | R1, R2, R3, R7, R9<br>R10 | 10k | [  ](  ) |  |
| 2 | R5, R6 | 200 | [  ](  ) |  |
| 24 | R8, R11, R12, R13, R14<br>R15, R16, R17, R18, R19<br>R20, R21, R22, R23, R24<br>R25, R26, R27, R28, R29<br>R30, R31, R32, R33 | R_LED_RING | [  ](  ) |  |
| 2 | R34, R35 | R_I2C_PULLUP | [  ](  ) |  |
| 1 | RV1 | R_POT | [  ](  ) |  |
| 1 | SW1 | RESET PUSH | [  ](  ) |  |
| 1 | SW2 | SW_DIP_x01 | [  ](  ) |  |
| 1 | U1 | STM32F070F6Px | [  ](  ) |  |
| 1 | U2 | STBC08 | [  ](  ) |  |
| 3 | U3, U4, U5 | 74HC595D | [  ](  ) |  |
| 1 | U6 | AP22811BW5 | [  ](  ) |  |
| 1 | U7 | TLV75528PDBV | [  ](  ) |  |
| 1 | U8 | TSX-3225 | [  ](  ) |  |
| 1 | U9 | MMC5603NJ | [  ](  ) |  |
| 1 | U10 | LSM6DS33TR | [  ](  ) |  |
