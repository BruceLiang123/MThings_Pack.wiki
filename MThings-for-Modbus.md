# Basic concepts

## Device in MThings
Devices are communication nodes, and MThings include two types: master devices and slave devices.
* Master devices: When MThings is used as a master to connect multiple slave devices, users need to create a corresponding simulation master for each slave device in the software, and different simulation master devices are distinguished by device addresses. 
* Slave devices: When using MThings as slave simulation data, users need to create different devices in the software based on different slave addresses. 

## Data in Modbus
There are four types of data blocks defined in the MODBUS standard:

![image](https://github.com/BruceLiang123/MThings_Pack/assets/49439470/d8fc6504-d5c8-49da-87cc-30f8fb6265dd)

Based on the size of data blocks, four types of data blocks can be divided into two types: BIT data and register (REG) data. Combined with read and write attributes, the relationship between data blocks is shown in the following figure: 

![image](https://github.com/BruceLiang123/MThings_Pack/assets/49439470/9c59d3da-e3ad-47e9-8fe6-dcaee865c4aa)

Data is a specific definition within a data block, and data definitions within different data blocks are independent of each other. A data definition can contain multiple consecutive BIT/REG data addresses.
The attributes of a piece of data include: membership data block, data name, data address, data amount, data type (protocol type), data coefficient (involved when floating point data is reshaped for transmission), byte order (involved when register data amount is 1, 2, or 4), and word order (involved when register data amount is 2, or 4). 

## Transmission type and UI type
MThings provides a user-friendly data visualization method that supports displaying message data in actual business formats. 
The transmission type is the type defined in the MODBUS data protocol, usually dominated by integers, but often not the actual format of the data. Users need to recalculate in order to confirm the correctness of the data. Inadequate intuitive debugging data undoubtedly seriously affects debugging efficiency and accuracy.
MThings supports users to specify the transmission type and UI type of each data item. During debugging, the software automatically converts according to the configuration, and the data presented on the interface will be the true content of the data. 
For example, when the slave reports voltage data of 10.5V, the data during register transfer is 0X0069. After MThings receives the data, it multiplies the integer data by a coefficient of 0.1, and the interface presents the restored data of 10.5V. 

![image](https://github.com/BruceLiang123/MThings_Pack/assets/49439470/569a458c-e7e1-475e-8ed8-ae2ebf436fdf)

When inputting data configuration, MThings provides parameters including four items: transmission type, UI type, coefficient, and unit. Their introductions are: 

![image](https://github.com/BruceLiang123/MThings_Pack/assets/49439470/9f9ab36d-dcfe-4147-aecd-71bf32a061c4)

MThings supports conversion of multiple transmission and UI types, with the corresponding relationship as follows:

![image](https://github.com/BruceLiang123/MThings_Pack/assets/49439470/1a1dd320-39d9-40a7-a954-ab9cc3411f15)


## Word order/Byte order
**Byte order** is a common concept in communication debugging, such as local byte order and network byte order. The concept of **word order** also exists in the MODBUS protocol. 

Byte order and word order both represent the storage mechanisms of data in the message, which are divided into two types: Big Endian and Little Endian.
In MODBUS data frames, key fields (such as register addresses) are defined as Big Endian, but the definition of the data part may vary among different manufacturers, and even the byte order definition for different data may not be unified in a certain model of device from the same manufacturer. 

Based on MODBUS message byte order, Big Endian refers to the data with high byte first, low byte last, and Little Endian is opposite. For example:
01 03 04 12 34 56 78 81 07 (Read Hold Register Response Message) 

Among them, the length of the reply data is 4 Bytes. For example, the original data is 0X12345678. From the message, its byte order is Big Endian, and the word order is Big Endian.

However, when transmitting 4-byte floating-point data in MODBUS register data, some device manufacturers also provide word order requirements and explicitly declare that the word order is Little Endian. When the original data is 0X12345678, the byte stream of the transmitted message should be as follows: 
01 03 04 56 78 12 34 66 D5 

In order to support the definition of data protocols from different manufacturers, MThings handles byte order and word order as follows: 
a)	Each data can be independently configured with its byte order and word order.
b)	When the quantity of registers is 1, 2, and 4, it supports byte order configurable, covering 2, 4, and 8 bytes of data. 
c)	When the quantity of registers is 2 or 4, it supports word order configurable, covering 4 or 8 bytes of data. 
d)	The other quantity of registers, word order and byte order are Big Endian by default. 

# Usage Flow

![image](https://github.com/BruceLiang123/MThings_Pack/assets/49439470/f2d30bd1-d19d-440a-a79f-5a432884d963)


# UI Partition

![image](https://github.com/BruceLiang123/MThings_Pack/assets/49439470/b6596457-b466-44a0-bdd8-ba8961c2e1e4)

1.	Main Menu: used to switch to Function Page. 
2.	Device List: assist for "Main Menu", where users can switch to the current active device by clicking on the device name and specify the device to which the new "Function Page" belongs. 
3.	Auxiliary Menu: serves as the entry point for configuration file operation, channel management, system parameters, user management, license management, and other functions.
4.	View Switching: used to control the display or hiding of the "Device List" and "Message Monitor" windows. 
5.	Message Monitor: View and manage communication messages for each link. 
6.	Function Page: corresponding to the "Main Menu", providing a main function operation interface. 


