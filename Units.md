# Units

## Blue CoLab Units (unconverted)

| Param | Unit  |
| ----- | ----- |
| Cond  | µS/cm |
| DOpct | %     |
| Sal   | ppt   |
| Temp  | C     |
| Turb  | NTU   |
| pH    | N/A   |

## Hudson Units (unconverted)

| Param | Unit  |
| ----- | ----- |
| Cond  | µS/cm |
| DOpct | %     |
| DO    | mg/L  | 
| Sal   | PSU   |
| Temp  | C     |
| Turb  | FNU   |
| pH    | N/A   |

The full list can be found here: https://github.com/bluecolab/BlueColab_MobileDataViz/blob/main/aquawatch_mobile_app/utils/jsons/units.json


## Blue CoLab Units (converted)

| Param | Unit  | Method | Final Unit | 
| ----- | ----- | ----- | ----- |
| Cond  | µS/cm | x0.00055* | ppt | 
| DOpct | %     | x1 | % |
| Sal   | ppt   | x1 | ppt | 
| Temp  | C     | x1.8 + 32 | F | 
| Turb  | NTU   | x1 | NTU
| pH    | N/A   | x1 | N/A | 

*Methodology behind the 0.00055 number is as follows, from Justin Brandon "To convert from micro siemens/centimeter to ppm you  multiply by .55
Then ppm/1000 to get parts per thousand(ppt)."

## Hudson Units (converted)

| Param | Unit  | Method | Final Unit | 
| ----- | ----- | ----- | ----- |
| Cond  | µS/cm |  x0.00055* | ppt | 
| DOpct | %     | x 1 | % | 
| DO    | mg/L  | TBD | TBD |
| Sal   | PSU   | x1 | PPT | 
| Temp  | C     |  x1.8 + 32 | F | 
| Turb  | FNU | x1 | NTU | 
| pH    | N/A   | x1 | N/A |

*Methodology behind the 0.00055 number is as follows, from Justin Brandon "To convert from micro siemens/centimeter to ppm you  multiply by .55
Then ppm/1000 to get parts per thousand(ppt)."

## The 'Good', 'Warning', 'Bad' Labels

<img alt="image" src="https://github.com/user-attachments/assets/70699ecb-86cb-42b4-8178-55676e27c7c1" />

Credit to Health Dashboard team
