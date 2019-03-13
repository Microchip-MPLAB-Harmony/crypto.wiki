# Introduction
Demonstration of the encrypt/decrypt functionality of the crypto module.
# Description
This demonstration exercises several cryptographic functions, including MD5, TDES, DES, AES, RSA, ECC, and Random
Number Generation, to verify that the software or hardware is performing correctly.

#Building the Application
To build this project, the project corresponding to the functionality desired must be opened in MPLAB X IDE or the IAR IDE. The following tables list and describe the project and supported configurations. The parent folder for these files is crypto/apps/large_hash/firmware.

## MPLAB X IDE Projects
This table lists the name and location of the MPLAB X IDE project folder for the demonstration.

| Project Name | BSP Used | Description |
| --- | --- | ---|
| sam_e70_xplained_ultra.X | sam_e70_xplained_ultra | Encrypt/Decrypt project using the SAME70 and hardware accelerated cryptography|
| sam_e70_xplained_ultra_rtos.X | sam_e70_xplained_ultra | Encrypt/Decrypt project using the SAME70 and hardware accelerated cryptography. The software has been enabled to use freeRTOS.|
| sam_e70_xplained_ultra_sw.X | sam_e70_xplained_ultra | Encrypt/Decrypt project using the SAME70 and software cryptography|
| sam_e54_xplained_pro_sw.X | sam_e54_xplained_pro | Encrypt/Decrypt project using the SAME54 and software cryptography|

The application is built by using the standard MPLAB X IDE buttons.

## IAR IDE Projects
| Project Name | BSP Used | Description |
| --- | --- | ---|
| sam_a5d2_xplained_ultra_sw.IAR | | Encrypt/Decrypt project using the SAMA5D2 and software cryptography |


