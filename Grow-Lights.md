# Circuit Design
To make an adjustable grow light, the design will have a number of grow light modules. These are arrays of three white LEDs, each array will be switched on and off accordingly. An npn transistor will act as the switch, the microcontroller output will bias the transistor to either saturation (LEDs on) or cut-off (LEDs off). 

## Schematic/Board

![image](https://user-images.githubusercontent.com/55333859/194923597-a505eb3e-f6ab-4bcd-ba64-3edb7fd6b0fd.png)

## Components
The table below summarizes the list of components for two modules.

| Component      | Vendor | Quantity | Cost (Unit) |
| ----------- | ----------- |  ----------- |  ----------- |
| [White LED](https://www.digikey.com/en/products/detail/ams-osram-usa-inc/GW-P9LR35-PM-M2M3-XX57-1-180-R18/9641611) | Digikey|  6    | $1.00 |
| [12Ω resistor](https://www.digikey.com/en/products/detail/te-connectivity-passive-product/354012RJT/9926985) |Digikey| 2|$0.96|
| [Dual NPN transistors](https://www.digikey.com/en/products/detail/onsemi/MBT2222ADW1T1G/1477281) (for two modules)|Digikey|1 |    $0.26|
| [374Ω resistor](https://www.digikey.com/en/products/detail/panasonic-electronic-components/ERJ-6ENF3740V/111199)|Digikey| 2 |   $0.10 |  
| **Total**  | ----------- |  ----------- |$8.38        |

Each module is capable of producing 600 lumens of light. Ideally, the prototype will be able to provide sufficient light for as many types of plants possible: low, medium and high light plants. However, due to budget constraints, the prototype might be limited to only low light or medium light plants. The table below evaluates the price required to attain each objective. Buying components in bulk reduces the total price.

|Objective | Lumens Required| Required Number of Modules      | Cost|  
| ----------- | ----------- |  ----------- |  ----------- | 
| Low-Light | 538-2690| 4 |  $12.28 | 
| Mid-Light |8,070| 14 |  $71.40 |
| High-Light | 10,760 | 18 |  $91.80 | 

## Flow of Design Decisions

Some key journal entries to refer to for more information are:
1. [Light Intensity](https://github.com/heonjang/LightControlSystem/blob/Christelle/October%202nd%20-%20Light%20Intensity.md): identifies preliminary light intensity objectives
2. [Light Intensity II](https://github.com/heonjang/LightControlSystem/blob/Christelle/October%208th%20-%20Light%20Intensity%20II.md): identifies light intensity units and previous design flaws
3. [Light Intensity III](https://github.com/heonjang/LightControlSystem/blob/Christelle/October%209th%20-%20Light%20Intensity%20III.md): consolidates the final design
4. [Transistors](https://github.com/heonjang/LightControlSystem/blob/Christelle/October%206th%20-%20Transistors.md): describes the switching mechanism
5. [Optimal Light for Plant Growth](https://github.com/heonjang/LightControlSystem/blob/SungJoo/Sep%2027th.md): identifies different wavelengths of light to aim for
6. [Design Analysis](https://github.com/heonjang/LightControlSystem/blob/Christelle/October%2010th%20-%20Design%20Analysis.md): final tweaks and the resulting design
