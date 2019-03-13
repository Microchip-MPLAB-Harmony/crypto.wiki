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

The application is built by using the standard MPLAB X IDE buttons.


# Configuring the Hardware
Refer to the following page to configure the hardware:
* [SAM E70 Xplained Ultra](https://github.com/Microchip-MPLAB-Harmony/crypto/wiki/Configuring-the-SAM-E70-Xplained-Ultra-Board)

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

