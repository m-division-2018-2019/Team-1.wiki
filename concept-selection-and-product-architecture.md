# Assign weightage for the stated objectives:
|objectives|weightage|
|----------|---------|
|safety|8|
|ease of use| 9   |
|portability|   8 |
|use of standard parts|8  |
|cost|  7   |
# PUGH Chart:
|Objectives|Weightage|Design 1|Design 2|Design 3|Design 4|
|----------|---------|--------|--------|--------|--------|
|Safety|     8       |  +        |  Datum     |  +       | +   |
|Ease of use| 9    |   +  |  Datum   |  +     |+|
|Portability| 8 | - |Datum     | -   |-|
|Use of standard parts| 8  |  +  |Datum    | +    |-|
|Cost| 7  |   +  |Datum      |   -  |-|
|+Score|    |  5   |0    |  4  | 2|
|-Score|     | 0    |0     | 2     | 3|
|Total|     | 24    |  0   |  10   |-6|
## Justification of PUGH Chart:
|Design No|Objective|Score given|Justification|
|---------|---------|-----------|-------------|
|     |Safety|  |                |
|     |Ease of use|   |         |
|  1   |Portability|    |         |
|     |Use of standard part|    |     |
|     |Cost|          |     |
|   2  |Safety|  0  |Datum     |
|     | Ease of use| 0  | Datum  |
|     |Portability|  0  |  Datum  |
|     |Use of standard part| 0   | Datum  |
|     |Cost|   0  | Datum      |
|3  | Safety|    |       |
|   |Ease of use|    |    |
|    |Portability|     |     |
|     |Use of standard parts|    |     |
|  |Cost|       |        |
| 4  |Safety|   |    |
|   |Ease of use|     |     |
|    |Portability|    |     |
|     |Use of standard parts|    |    |
|     |Cost|    |     |
## Selected design:Design 1
## Identified list of subsystems:
|SI.no|sub system name|
|-----|---------------|
|1|Accepting the input from user|
|2|Validating the input||
|3|Generating the Braille script|
|4|Indication of Braille Script|
## system interaction details table(for all the subsystem):
## sub system 1
|     |sub system 2|sub system 3|sub system 4|
|-----|------------|------------|------------|
|data interaction|1|1|1|
|material interaction|1|0|0|
|spatial interaction|1|1|1|
## explanation: As there must be data transfer throughout the system for functioning hence , all the subsystem are inter-linked.

## subsystem 2
|       |sub system 1|sub system 3|sub system 4|
|-------|------------|------------|------------|
|data interaction|1|1|0|
|material interaction|1|0|0|
|spatial interaction|1|0|0|
## explanation: Since the working body must be connected to processing unit, spatial interaction is achieved.
## sub system 3
|      |sub system 1|sub system 2|sub system 4|
|------|------------|------------|------------|
|data interaction|1|1|1|1|
|material interaction|1|0|1|
|spatial interaction|1|0|1|
## explanation:r45

![component hierarchy](https://user-images.githubusercontent.com/47137892/53534278-20ffb080-3b24-11e9-99b4-c6d352d2ac3d.png)

