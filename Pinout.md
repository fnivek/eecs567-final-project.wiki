# Pinout
## USB OTG FS:
| Pin | Function | Connection |
| :---: | :---: | :---: |
| PA9 | OTG_FS_VBUS (note this is selected by peripheral not by alternate function of GPIO (see [page 46](http://www.st.com/content/ccc/resource/technical/document/datasheet/ef/92/76/6d/bb/c2/4f/f7/DM00037051.pdf/files/DM00037051.pdf/jcr:content/translations/en.DM00037051.pdf))) | USB OTG |
| PA11 | OTG_FS_DM | USB OTG |
| PA12 | OTG_FS_DP | USB OTG |

Usb uses the timer 3 peripheral for usb polling callbacks.

## Servos
| Pin | Function | Connection |
| :---: | :---: | :---: |
| PA1 | TIM2_CH2 | Base servo pwm |
| PA2 | TIM2_CH3 | Shoulder servo pwm |
| PA3 | TIM2_CH4 | Elbow servo pwm |
| PA5 | TIM2_CH1 | Wrist servo pwm |

Servos use the timer 2 peripheral.

## I2C Devices
| Pin | Function | Connection |
| :---: | :---: | :---: |
| PB7 | I2C1_SDA | Wii Mote SDA and LED Matrix SDA |
| PB8 | I2C1_SCL | Wii Mote SCL and LED Matrix SCL |