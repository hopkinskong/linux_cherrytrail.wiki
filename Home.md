linux_cherrytrail

Kernel base: [Official v4.10 Linux kernel](https://github.com/torvalds/linux/releases/tag/v4.10)

Development device: Cube iWork1X

It may/may not work for your device, test at your own risk.

# Things that are Working/not working
| Item                            | Working?                  |
|:------------------------------- |:-------------------------:|
| Screen:                         | YES                       |
| Screen: Touch                   | YES (GSL1680-ACPI)        |
| Screen: Display                 | YES (Work out of the box) |
|                                 |                           |
| Power:                          | NO                        |
| Power: Charging Detection       | NO                        |
| Power: Battery Percentage       | NO                        |
|                                 |                           |
| Storage:                        | YES                       |
| Storage: SD Card                | YES (No card detection)   |
| Storage: Onboard eMMC           | YES (Work out of the box) |
|                                 |                           |
| HDMI:                           | ?                         |
| HDMI: Video                     | ?                         |
| HDMI: Audio                     | ?                         |
|                                 |                           |
| Audio:                          | NO                        |
| Audio: Speaker                  | NO                        |
| Audio: Headphone                | ?                         |
| Audio: Headphone Jack Detection | ?                         |
|                                 |                           |
| Hardware Button:                | NO                        |
| Hardware Button: PWR/Sleep BTN  | NO                        |
| Hardware Button: Volume+ BTN    | NO                        |
| Hardware Button: Volume- BTN    | NO                        |
|                                 |                           |
| Wireless:                       | Partially                 |
| Wireless: Wifi                  | YES (Not after suspend)   |
| Wireless: Bluetooth             | NO                        |
|                                 |                           |
| USB HOST:                       | YES                       |
| USB HOST: USB2.0                | YES (Work out of the box) |
| USB HOST: USB3.0                | YES (Work out of the box) |
|                                 |                           |
| USB OTG:                        | ?                         |
| USB OTG: USB2.0                 | ?                         |

Note: Touchscreen driver (gsl1680-acpi) requires device specific firmware.
Please refer to [this](https://github.com/onitake/gsl-firmware/blob/master/README.md) to obtain the firmware from existing Android/Windows driver