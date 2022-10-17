The **BOM** (Bill-of-Materials) is your shopping list for building your own TinyLlama.

The parts listed under "suggested source" are tested and verified to work with the TinyLlama PCB. If you want or need to substitute any parts, be _very careful_ in checking specs and dimensions. Alternatively, make the necessary changes to the KiCad board layout before ordering the PCB.

### Boards and modules
| Description            | Suggested source |
| ---------------------- | ---------------- |
| TinyLlama PCB          | [Build your own](https://github.com/eivindbohler/tinyllama/wiki/assembly) |
| SOM-128-EX             | [DMP](https://shop.dmp.com.tw/INT/products/25) |
| Vortex86VGA            | [DMP](https://shop.dmp.com.tw/INT/products/87) |
| Raspberry Pi Zero 2 W  | [Raspberry Pi Foundation](https://www.raspberrypi.com/products/raspberry-pi-zero-2-w/), [rpilocator](https://rpilocator.com), [eBay](https://www.ebay.com) |
| 0.91 inch OLED display | [AliExpress](https://www.aliexpress.com/item/32850288143.html) |

### TinyLlama PCB components
| Reference | Description | Value | Footprint notes | Quantity | Suggested source |
| --------- | ----------- | ----- | --------------- | -------- | ---------------- |
| BT1 | Battery holder | CR1220 |   | 1 | [LCSC:C964818](https://www.lcsc.com/product-detail/Battery-Connectors_MYOUNG-MY-1220-03_C964818.html) |
| C1,C2 | Capacitor | 22pF | 0603 | 2 | [LCSC:C1653](https://www.lcsc.com/product-detail/Multilayer-Ceramic-Capacitors-MLCC-SMD-SMT_Samsung-Electro-Mechanics-CL10C220JB8NNNC_C1653.html) |
| C3-C6 | Capacitor | 1nF | 0603 | 4 | [LCSC:C163508](https://www.lcsc.com/product-detail/Multilayer-Ceramic-Capacitors-MLCC-SMD-SMT_Samsung-Electro-Mechanics-CL10C102JB8NNNC_C163508.html) |
| C7 | Capacitor | 2.7nF | 0603 | 1 | [LCSC:C1609](https://www.lcsc.com/product-detail/Multilayer-Ceramic-Capacitors-MLCC-SMD-SMT_FH-Guangdong-Fenghua-Advanced-Tech-0603B272K500NT_C1609.html) |
| C8 | Capacitor | 10nF | 0603 | 1 | [LCSC:C57112](https://www.lcsc.com/product-detail/Multilayer-Ceramic-Capacitors-MLCC-SMD-SMT_FH-Guangdong-Fenghua-Advanced-Tech-0603B103K500NT_C57112.html) |
| C9-C28 | Capacitor | 0.1uF | 0603 | 20 | [LCSC:C14663 ](https://www.lcsc.com/product-detail/Multilayer-Ceramic-Capacitors-MLCC-SMD-SMT_YAGEO-CC0603KRX7R9BB104_C14663.html) |
| C29 | Capacitor | 1uF | 0805 | 1 | [LCSC:C28323](https://www.lcsc.com/product-detail/Multilayer-Ceramic-Capacitors-MLCC-SMD-SMT_Samsung-Electro-Mechanics-CL21B105KBFNNNE_C28323.html) |
| C30-C35 | Capacitor | 10uF | 0805 | 6 | [LCSC:C440198](https://www.lcsc.com/product-detail/Multilayer-Ceramic-Capacitors-MLCC-SMD-SMT_Murata-Electronics-GRM21BR61H106KE43L_C440198.html) |
| C36,C37 | Capacitor | 47uF | 1206 | 2 | [LCSC:C96123](https://www.lcsc.com/product-detail/Multilayer-Ceramic-Capacitors-MLCC-SMD-SMT_Samsung-Electro-Mechanics-CL31A476MPHNNNE_C96123.html) |
| D1 | LED | RED | 0603 | 1 | [JLCPCB:C2286](https://jlcpcb.com/partdetail/Hubei_KentoElec-KT0603R/C2286), [LCSC:C965798](https://www.lcsc.com/product-detail/Light-Emitting-Diodes-LED_XINGLIGHT-XL-1608SURC-04_C965798.html) |
| D2,D3 | LED | YELLOW | 0805 | 2 | [JLCPCB:C2296](https://jlcpcb.com/partdetail/Hubei_KentoElec-17_21SUYCTR8/C2296), [LCSC:C965814](https://www.lcsc.com/product-detail/Light-Emitting-Diodes-LED_XINGLIGHT-XL-2012UYC_C965814.html) |
| D4 | Diode | 1N4148 | SOD-323 | 1 | [LCSC:C2128](https://www.lcsc.com/product-detail/Switching-Diode_Jiangsu-Changjing-Electronics-Technology-Co-Ltd-1N4148WS_C2128.html) |
| L1,L2 | Common mode filter | 90Ω@100MHz |   | 2 | [LCSC:C315725](https://www.lcsc.com/product-detail/Common-Mode-Filters_INPAQ-MCM2012B900GBE_C315725.html) |
| R1 | Resistor | 0Ω | 0603 | 1 | [LCSC:C21189](https://www.lcsc.com/product-detail/Chip-Resistor-Surface-Mount_UNI-ROYAL-Uniroyal-Elec-0603WAF0000T5E_C21189.html) |
| R2-R7 | Resistor | 33Ω | 0603 | 6 | [LCSC:C23140](https://www.lcsc.com/product-detail/Chip-Resistor-Surface-Mount_UNI-ROYAL-Uniroyal-Elec-0603WAF330JT5E_C23140.html) |
| R8 | Resistor | 200Ω | 0603 | 1 | [LCSC:C8218](https://www.lcsc.com/product-detail/Chip-Resistor-Surface-Mount_UNI-ROYAL-Uniroyal-Elec-0603WAF2000T5E_C8218.html) |
| R9 | Resistor | 470Ω | 0603 | 1 | [LCSC:C23179](https://www.lcsc.com/product-detail/Chip-Resistor-Surface-Mount_UNI-ROYAL-Uniroyal-Elec-0603WAF4700T5E_C23179.html) |
| R10-R12 | Resistor | 620Ω | 0603 | 3 | [LCSC:C23220](https://www.lcsc.com/product-detail/Chip-Resistor-Surface-Mount_UNI-ROYAL-Uniroyal-Elec-0603WAF6200T5E_C23220.html) |
| R13 | Resistor | 1kΩ | 0603 | 1 | [LCSC:C21190](https://www.lcsc.com/product-detail/Chip-Resistor-Surface-Mount_UNI-ROYAL-Uniroyal-Elec-0603WAF1001T5E_C21190.html) |
| R14-R17 | Resistor | 4.7kΩ | 0603 | 4 | [LCSC:C23162](https://www.lcsc.com/product-detail/Chip-Resistor-Surface-Mount_UNI-ROYAL-Uniroyal-Elec-0603WAF4701T5E_C23162.html) |
| R18-R21 | Resistor | 6.8kΩ | 0603 | 4 | [LCSC:C23212](https://www.lcsc.com/product-detail/Chip-Resistor-Surface-Mount_UNI-ROYAL-Uniroyal-Elec-0603WAF6801T5E_C23212.html) |
| R22,R23 | Resistor | 10kΩ | 0603 | 2 | [LCSC:C25804](https://www.lcsc.com/product-detail/Chip-Resistor-Surface-Mount_UNI-ROYAL-Uniroyal-Elec-0603WAF1002T5E_C25804.html) |
| R24 | Resistor | 20kΩ | 0603 | 1 | [LCSC:C4184](https://www.lcsc.com/product-detail/Chip-Resistor-Surface-Mount_UNI-ROYAL-Uniroyal-Elec-0603WAF2002T5E_C4184.html) |
| R25-R31 | Resistor | 47kΩ | 0603 | 7 | [LCSC:C25819](https://www.lcsc.com/product-detail/Chip-Resistor-Surface-Mount_UNI-ROYAL-Uniroyal-Elec-0603WAF4702T5E_C25819.html) |
| F1 | Fuse |   | 1206 | 1 | [LCSC:C151163](https://www.lcsc.com/product-detail/Resettable-Fuses_Littelfuse-1206L200PR_C151163.html) |
| F2,F3 | Fuse |   | 0603 | 2 | [LCSC:C207017](https://www.lcsc.com/product-detail/Resettable-Fuses_Littelfuse-0603L100SLYR_C207017.html) |
| FB1,FB2 | Filter bead |   | 0805 | 2 | [LCSC:C1017](https://www.lcsc.com/product-detail/Ferrite-Beads_Sunlord-GZ2012D601TF_C1017.html) |
| J1 | Micro-B USB connector |   |   | 1 | [LCSC:C132563](https://www.lcsc.com/product-detail/USB-Connectors_Amphenol-ICC-10118194-0001LF_C132563.html) |
| J2 | Mini-PCIe connector |   |   | 1 | [LCSC:C186111](https://www.lcsc.com/product-detail/Card-Edge-Connectors_TE-Connectivity-2041119-2_C186111.html) |
| J3 | MicroSD connector |   |   | 1 | [LCSC:C91145](https://www.lcsc.com/product-detail/SD-Card-Connectors_Korean-Hroparts-Elec-TF-01A_C91145.html) |
| J4 | 2xType A USB connector |   |   | 1 | [LCSC:C12049](https://www.lcsc.com/product-detail/USB-Connectors_Jing-Extension-of-the-Electronic-Co-907-111A1022D10200_C12049.html) |
| J5 | 2x20pin 2.54mm receptacle |   |   | 1 | [LCSC:C169819](https://www.lcsc.com/product-detail/Female-Headers_Ckmtw-Shenzhen-Cankemeng-B-2200S40P-B120_C169819.html) |
| J6 | 3.5mm audio jack |   |   | 1 | [LCSC:C95463](https://www.lcsc.com/product-detail/Audio-Connectors_Korean-Hroparts-Elec-PJ-313D-6A_C95463.html) |
| JP1,P3,P5 | 1x3pin header |   |   | 3 | [LCSC:C124376](https://www.lcsc.com/product-detail/Pin-Headers_Ckmtw-Shenzhen-Cankemeng-B-2100S03P-A110_C124376.html) |
| P1 | 2x32pin header (x2) |   |   | 1 | [DMP](https://shop.dmp.com.tw/INT/products/89) |
| P2 | DE9M connector |   |   | 1 | [LCSC:C75750](https://www.lcsc.com/product-detail/D-Sub-DVI-HDMI-Connectors_CONNFLY-Elec-DS1037-09MNAKT74-0CC_C75750.html) |
| P4 | 1x4pin header |   |   | 1 | [LCSC:C124378](https://www.lcsc.com/product-detail/Pin-Headers_Ckmtw-Shenzhen-Cankemeng-B-2100S04P-A110_C124378.html) |
| Q1 | NPN BJT transistor |   | SOT-23-3 | 1 | [LCSC:C2146](https://www.lcsc.com/product-detail/Bipolar-Transistors-BJT_Jiangsu-Changjing-Electronics-Technology-Co-Ltd-S8050-J3Y_C2146.html) |
| SP1 | Magnetic transducer (pc speaker) |   | 12mm, 6.5mm lead spacing | 1 | [AliExpress](https://www.aliexpress.com/item/32348929891.html) |
| SW1 | Latching push-button |   |   | 1 | [LCSC:C231742](https://www.lcsc.com/product-detail/Push-Switches_ALPSALPINE-SPPH420100_C231742.html), [Mouser:688-SPPH420100](https://mou.sr/3TnECnm) |
| SW2-SW4 | Momentary push-button |   |   | 3 | [LCSC:C202363](https://www.lcsc.com/product-detail/Push-Switches_ALPSALPINE-SPPH410200_C202363.html) |
| U1 | 3.3V LDO |   | SOT-223-3 | 1 | [LCSC:C6186](https://www.lcsc.com/product-detail/Linear-Voltage-Regulators-LDO_Advanced-Monolithic-Systems-AMS1117-3-3_C6186.html) |
| U2 | CS4237B-KQ audio IC |   | TQFP-100 | 1 | [eBay](https://www.ebay.com/itm/322174185567), [Utsource](https://www.utsource.net/itm/p/11664457.html) |
| U3 | 24LC08 8K I²C EEPROM |   | SOIC-8 | 1 | [LCSC:C5455](https://www.lcsc.com/product-detail/EEPROM_Microchip-Tech-24LC08BT-I-SN_C5455.html) |
| U4 | GY-PCM5102 DAC module |   |   | 1 | [AliExpress](https://www.aliexpress.com/item/1005002898278583.html) |
| U5 | 74LVC1G04 inverter |   | SOT-23-5 | 1 | [LCSC:C7827](https://www.lcsc.com/product-detail/Inverters_Texas-Instruments-SN74LVC1G04DBVR_C7827.html) |
| U6 | MAX3243 RS232 transciever |   | SOT-23-5 | 1 | [LCSC:C6853](https://www.lcsc.com/product-detail/RS232-ICs_MaxLinear-SP3243EEA-L-TR_C6853.html) |
| X1 | Crystal | 16.9344 MHz | HC-49-SMD | 1 | [Mouser:815-ABLSG-16.93-D2YT](https://mou.sr/3SWw2MI), [Digi-Key:535-10228-1-ND](https://www.digikey.no/en/products/detail/abracon-llc/ABLS-16-9344MHZ-B4-T/2184171) |