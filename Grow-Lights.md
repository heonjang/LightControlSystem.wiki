# Circuit Design
To make an adjustable grow light, the design will have a number of grow light modules. These are arrays of three white LEDs, each array will be switched on and off accordingly. An npn transistor will act as the switch, the microcontroller output will bias the transistor to either saturation (LEDs on) or cut-off (LEDs off). 

## Schematic/Board

![image](https://user-images.githubusercontent.com/55333859/194786551-949cd2c0-7906-4e5c-a278-3d5999d0fdde.png)


## Components
The table below summarizes the cost of one grow light module.

| Component      | Vendor | Quantity | Cost (Unit) |
| ----------- | ----------- |  ----------- |  ----------- |
| [White LED](https://www.digikey.com/en/products/detail/ams-osram-usa-inc/GW-P9LR35-PM-M2M3-XX57-1-180-R18/9641611) | Digikey| 3     | $1.00 |
| [36Ω resistor](https://www.digikey.com/en/products/detail/te-connectivity-passive-product/352136RFT/4279934) |Digikey| 3|$0.59|
| [NPN transistors](https://www.digikey.com/en/products/detail/onsemi/MMBT2222AM3T5G/2050501) |Digikey|1 |    $0.23|
| [374Ω resistor](https://www.digikey.com/en/products/detail/panasonic-electronic-components/ERJ-6ENF3740V/111199)|Digikey| 1 |   $0.10 |  
| **Total**  | ----------- |  ----------- |$5.10        |

Each module is capable of producing 600 lumens of light. Ideally, the prototype will be able to provide sufficient light for as many types of plants possible: low, medium and high light plants. However, due to budget constraints, the prototype might be limited to only low light or medium light plants. The table below evaluates the price required to attain each objective.

|Objective | Lumens Required| Required Number of Modules      | Cost|  
| ----------- | ----------- |  ----------- |  ----------- | 
| Low-Light | 538-2690| 3 |  $15.30 | 
| Mid-Light |8,070| 14 |  $71.40 |
| High-Light | 10,760 | 18 |  $91.80 | 