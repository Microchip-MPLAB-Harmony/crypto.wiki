# Introduction
This application demonstrates a simple web server using wolfSSL as a TLS library.

# Description
This configuration demonstrates creating an Internet server that uses the MPLAB Harmony TCP API to create a TCP/IP connection to a Web server. The connection can either be clear text, or it can use SSL to encrypt the connection with wolfSSL. 

# Building the Application
To build this project, the project corresponding to the functionality desired must be opened in MPLAB X IDE. The following table list and describes the project and supported configurations. The parent folder for these files is crypto/apps/wolfssl_tcp_server/firmware.

## MPLAB X IDE Projects
This table lists the name and location of the MPLAB X IDE project folder for the demonstration.

| Project Name | BSP Used | Description |
| --- | --- | ---|
| sam_e70_xplained_ultra.X | sam_e70_xplained_ultra | wolfSSL TCP Server project using the SAME70 and hardware accelerated cryptography|
| sam_e70_xplained_ultra_sw.X | sam_e70_xplained_ultra | wolfSSL TCP Server project using the SAME70 and software cryptography|
| sam_e70_xplained_ultra_sw.X | sam_e70_xplained_ultra | wolfSSL TCP Server project using the SAME70 and software cryptography|
| sam_e54_xpro_sw.X | sam_e54_xplained_pro | wolfSSL TCP Server project using the SAME54 and software cryptography||
| pic32mz_ef_sk_sw.X | pic32mz_ef_sk | wolfSSL TCP Server project using the PIC32MZ-EF and software cryptography|
| pic32mz_ef_sk.X | pic32mz_ef_sk | wolfSSL TCP Server project using the PIC32MZ-EF and hardware cryptography|
| pic32mz_ef_sk_rtos.X | pic32mz_ef_sk | EwolfSSL TCP Server project using the PIC32MZ-EF and hardware cryptography. The software has been enabled to use freeRTOS.|

The application is built by using the standard MPLAB X IDE buttons.

## IAR IDE Projects
| Project Name | BSP Used | Description |
| --- | --- | ---|
| sam_a5d2_xplained_ultra_sw.IAR | SAM A5D2 Xplained Ultra | wolfSSL TCP Server project using the SAMA5D2 and software cryptography |
| sam_a5d2_xplained_ultra.IAR | SAM A5D2 Xplained Ultra | wolfSSL TCP Server project using the SAMA5D2 and hardware cryptography |
| sam_a5d2_xplained_ultra_rtos.IAR | SAM A5D2 Xplained Ultra | wolfSSL TCP Server project using the SAMA5D2 and software cryptography. The software has been enabled to use freeRTOS. |

1. Once the project is loaded, click on Project in the Main Toolbar.
2. Click on Make under the Project menu to build the demo. 


# Configuring the Hardware
Refer to the following page to configure the hardware:
* [SAM E70 Xplained Ultra](https://github.com/Microchip-MPLAB-Harmony/crypto/wiki/Configuring-the-SAM-E70-Xplained-Ultra-Board)
* [SAM E54 Xplained Project](https://github.com/Microchip-MPLAB-Harmony/crypto/wiki/Configuring-the-SAM-E54-Xplained-Pro-Board)
* [SAM A5D2 Xplained Ultra](https://github.com/Microchip-MPLAB-Harmony/crypto/wiki/Configuring-the-SAM-A5D2-Xplained-Ultra-Board)
* [PIC32MZ EF Starter Kit](https://github.com/Microchip-MPLAB-Harmony/crypto/wiki/Configuring-the-PIC32MZ-EF-Starter-Kit)

# Running the Demostration
1. First connect the board to the PC as described in the 'Configuring the Hardware' section.
2. Configure a terminal application (ex. Tera Term) to access the newly attached serial port. The parameters to use:
	* 115,200 bps
	* 8 data bits
	* no parity
	* 1 stop bit
	* no flow control
3. Compile the demostration
	* For MPLAB X
		1. Use the standard MPLAB X IDE Buttons
4. Wait for the board to acquire a DHCP IP Address
5. In a web browser on a PC connected to the same network as the board enter the following URL:
	`http://<IP Address of Board>/`
	* Note: * http is used here instead of https
6. Verify that the web browser connected to the board and a page saying 'Nothing Here' was displayed.  This verifies that the MPLAB Harmony Net stack is working correctly.
7. In a web browser on a PC connected to the same network as the board enter the following URL:
	`http2://<IP Address of Board>/`
	* Note: * http2 is used here instead of http
8. Accept the browser exception to accept the self-signed certificate
9. Verify that the web browser connected to the board and a page saying 'Nothing Here' was displayed.  This verifies that the wolfSSL library is working.

