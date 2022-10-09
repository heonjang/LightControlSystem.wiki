# Circuit Design
To make an adjustable grow light, the design will have a number of grow light modules. These are arrays of two LEDs, UVA and white, that will be switched on and off accordingly. An npn transistor will act as the switch, the microcontroller output will bias the transistor to either saturation (LEDs on) or cut-off (LEDs off). 

## Schematic/Board

![image](https://user-images.githubusercontent.com/55333859/194727645-3c39cd9f-7327-431f-a281-b668c37e546c.png)

## Components
| Component      | Vendor | Quantity | Cost (Unit) |
| ----------- | ----------- |  ----------- |  ----------- |
| [UV](https://www.mouser.com/ProductDetail/Kingbright/AA3528VRVFS-A?qs=rY7msk5yxfb63mh907EyRA%3D%3D) (315-400 nm)| Digikey| 1     | $0.67      |  
| [White](https://www.digikey.com/en/products/detail/creeled-inc/CLV1A-FKB-CK1VW1DE1BB7C3C3/7907693) | Digikey| 1     | $0.42 |
|[100 ohm](https://www.digikey.com/en/products/detail/stackpole-electronics-inc/RMCF1210JT100R/1757185) | Digikey| 1|$0.11 |
| [34.8 ohms](https://www.digikey.com/en/products/detail/yageo/RC1206FR-0734R8L/728828) |Digikey| 2|$0.10|
| [NPN transistors](https://www.digikey.com/en/products/detail/onsemi/MMBT2222AM3T5G/2050501) |Digikey|1 |    $0.23|
| [2.37kΩ resistor](https://www.digikey.com/en/products/detail/stackpole-electronics-inc/RMCF1206FG2K37/1758792) |Digikey| 1 |   $0.10 |  
| **Total**  | ----------- |  ----------- |$1.63        |