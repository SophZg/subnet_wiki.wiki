---
tags: 📝️/🌱️
aliases: 
  - 
cssclass: 
---

#### [[What is a subnet mask]]

---

<++>

---
Tags: 

Reference:

Related:
- 

#  What is a subnet mask
- Ip address: An IPv4 address is a **32-bit** numeric address 
	- Written as 4 numbers separated by periods.
		- Each group of numbers that are separated by periods is called an **octet**
			- The number range for each octet is from **0-255**
			- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211003163355.png]]
	- Each IPv4 is written as **two parts**: 192.168.1.0
		- Network address: 192.168.1.0
			- number that's assigned to a network, every network will have an unique address
		- Host address / host ID : 
			- 192.168.1.1 (router or default gateway), 
			- 192.168.1.2 (pc1), 192.168.1.4(tablet), switch has no IP
			- assigned to hosts within that network, every host will have an unique host address 
		- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211003163538.png]]
- THE WAY TO TELL which portion of the IP is the network vs the host is through the subnet mask
#### A **subnet mask** is a number that resembles an IP address and **reveals how many bits in the IP address are used for the network by masking network portion of the IP address**
- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211003164433.png]]
- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211003175027.png]]

#### IPv4 binary conversion
- A computer does not understand decimals, only binary 0 and 1
	- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211003164652.png]]
	- to convert decimals to binary: use the 8 bit octet chart
	- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211003164807.png]]
	- by manipulating the 0 and 1 in the octet you can come up with a decimal number range from 0 - 255.
	- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211003165014.png]]
		- for example if the first octet in the IP address is 192,  using the 8 bit octet chart

| 128 | 64  | 32  | 16  | 8   | 4   | 2   | 1   |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1   | 1   | 0   | 0   | 0   | 0   | 0   | 0    |

- 192 - 182-64 = 0 (means 128+64=192)
	- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211003172656.png]]
			-  the binary bits version of 192 is 11000000
	-  Repeat the same for the next 3 octets: 168, 1, 0
		-  for 168:  168-128-322-8 = 0
			-  means binary bits version of 168 is 10101000
			-  ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211003173027.png]]
	-  192.168.1.1 in binary is 11000000. 10101000. 00000001. 00000000
		-  ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211003173241.png]]

#### Subnet mask binary conversion
- Happens in the same way
- subnet mask 255.255.255. 0

| 128 | 64  | 32  | 16  | 8   | 4   | 2   | 1   |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1   | 1   | 1   | 1   | 1   | 1  | 1  | 1   |

- 128+64+32+16+8+4+2+1 = **255**
	- the binary version of 255.255.255.0 is then 11111111. 11111111. 11111111. 00000000

#### Using binary form of subnet mask and IPv4 to find network Vs host portion of IP
|             | Decimal form  | Binary form                            |     |
| ----------- | ------------- | -------------------------------------- | --- |
| IP address  | 192.168.1.0   | 11000000. 10101000. 00000001. 00000000 |     |
| Subnet mask | 255.255.255.0 | 11111111. 11111111. 11111111. 00000000 |     |

- To find the network part of the IP:
	- When the subnet mask binary digit is 1 --> it will indicate the position of the IP address for the network
	- cross out all the digit in IP that correspond to 1 in subnet mask to find network part:
		-  IP address network part: 11000000 . 10101000. 00000001
		-  in decimal form: 192.168.1.
-  The rest would be the host part
	-  IP address host part: 00000000
	-  in decimal form: 0
-  ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211003174451.png]]

- Another example
- 
|             | Decimal form | Binary form                            |     |
| ----------- | ------------ | -------------------------------------- | --- |
| IP address  | 10.0.1.0     | 00001010. 00000000. 00000001. 00000000 |     |
| Subnet mask | 255.0.0.0    | 11111111. 00000000. 00000000. 00000000 |     |
	
- Network part of IP:  00001010
	- in decimal form: 10.
- Host part of IP : 00000000. 00000001. 00000000
	- in decimal : 0.1.0
- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211003174530.png]]

#### When subnet mask is not 255
- example subnet mask: 255.255.224.0
	- 224 -128-64-32 = 0
	- 255.255.223.0 in binary form is 11111111. 11111111. 11100000. 00000000
	- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211003175215.png]]
	- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211003175257.png]]
- if IP address is 172.16.1.0 with subnet mask of 255.255.223.0

|             | Decimal form  | Binary form                            |     |
| ----------- | ------------- | -------------------------------------- | --- |
| IP address  | 172.16.1.0    | 10101100. 00010000. 00000001. 00000000 |     |
| Subnet mask | 255.255.224.0 | 11111111. 11111111. 11100000. 00000000 |     |

- Network part of IP: 10101100. 00010000. 000
	- in decimal
- Host part of IP : 00001. 00000000
- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211003175706.png]]


### What is subnetting & example
- A network is broken into smaller networks using routers: subnetting
	- avoids signal to be broadcasted to every devices on the network---lots of traffic and slow 
	- in this example, the large network is broken down into 6 subnetworks or subnets
	- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211003180104.png]]

- **Subnetting** is done by changing the default subnet mask by borrowing some of the bits from the host portion
	- means changing the binary form of subnet mask: changing the 0 into 1
	- for example:
##### Step 1:


|             | decimal form  | binary form                            |
| ----------- | ------------- | -------------------------------------- |
| subnet mask | 255.255.255.0 | 11111111. 11111111. 11111111. 00000000 |
|             |               |                                        |

- We have 1 network with 254 usable hosts ( we would have 256 hosts but we have to substract 2 hosts becuase the values that are all 1s and all 0s are reserved for the broadcast and network adress respectively)
	- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211003180748.png]]
#####  Step 2: to subnet, we need to borrow 1 bit from the host portion
- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211003180904.png]]
- now the fourth octet is changed to 10000000 or 128 (the first bit in an octet equals 128)
	
|             | decimal form  | binary form                            |
| ----------- | ------------- | -------------------------------------- |
| subnet mask | 255.255.255.128 | 11111111. 11111111. 11111111. 10000000 |
|             |               |                                        |

- now we have 2 networks with 126 usable hosts (128 in total - 2) in each subnet
	- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211022092311.png]]
- Comparing 1 network (as in no bit borrowed) VS 2 networks (borrowing 1 bit)
	- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211003181232.png]]
- 
##### Step 3: borrow 2 bits from the host portion:
- borrow 2 bits from the host portion:
- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211003181323.png]]
- we now have the fourth octet changed to 11000000 or 192 (128+64 = 192)


|             | decimal form  | binary form                            |
| ----------- | ------------- | -------------------------------------- |
| subnet mask | 255.255.255.192 | 11111111. 11111111. 11111111. 11000000 |
|             |               |                                        |

- this gives us 4 networks with 62 usable hosts (64 in total - 2 = 62)in each subnet
	- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211022092750.png]]
- Comparing to 1 and 2 networks:
	- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211003181604.png]]


#####  step 4: borrow 3 bits
- borrow 3 bits
- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211003181742.png]]
- gives us: 8 networks with 30 hosts
#####  step 5: keep going
- borrow 4 bits gives : 16 networks with 14 hosts
	- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211003181925.png]]
- 5 bits: 32 netowrks with 6 hosts (255.255.255.248)
	- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211003181958.png]]
- 6 bits: 64 networks with 2 hosts (subnet mask 255.255.255.252)
	- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211003182049.png]]
	- THIS IS THE LIMIT!!!!
	- If we borrow 7 bits, this will give us 128 networks with 0 hosts (255.255.255.254)
	- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211003182210.png]]

##### Summary subnet mask, network, hosts Table
![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211003182306.png]]
- each time you borrow from the host portion, the amount of network that can be created doubles with each bit MEANWHILE the amount of host gets CUT OFF BY half with each bit
- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211003182816.png]]
- to break this network down into 3 smaller networks (or 3 subnets)
	- we need to borrow 2 bits from the host portion : will give us at least 4 subnets to work with
	- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211003182905.png]]
	- our new custum subnet mask for the new subnets would be: 
		- 255.255.255. 192 or 11111111. 11111111. 11111111. 11000000
		- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211003183028.png]]
		- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211003183100.png]]


### Subnet mask can be expressed in CIDR (classless INter-Domain Routing--slash notation)
- shorter way to write subnet mask
- with a slash / and counting the number of 1s in a subnet mask
- 192.167.1.0/24:
	- means the subnet mask is 24 bits in length, meaning it has 24 1s
	- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211003184037.png]]

|                | subnet mask     | subnet mask in binary                  |
| -------------- | --------------- | -------------------------------------- |
| 192.168.1.0/24 | 255.255.255.0   | 11111111. 11111111. 11111111. 00000000 |
| 192.168.1.0/25 | 255.255.255.127 | 11111111. 11111111. 11111111. 10000000 |
| /26            | 255.255.255.192 | 11111111. 11111111. 11111111. 11000000 |
| /8             | 255.0.0.0       | 11111111. 00000000. 00000000. 00000000 |
               |                 |                                        |
### IP address class and subnet mask
- table of Class A-C with first octet address and default subnet mask
	- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211003183349.png]]
- if an organization needs a large amount of hosts, they need a class A IP address
	- class A IP: can produce up to 16 million hosts!!!
		- IP host part is very large: 1 octet used for network and 3 octets are used for host
		- this would be your ISP (internet service provider)
		- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211003183403.png]]
	- class B: can produce up to 65K (65 000) hosts, given to medium to large organizations
		- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211003183739.png]]
	- class C: produce up to 254 hosts, given to small organizations and homes that don't have lot of hosts
		- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211003183653.png]]


### Subnet mask can be expressed in CIDR (classless INter-Domain Routing--slash notation)
- shorter way to write subnet mask
- with a slash / and counting the number of 1s in a subnet mask
- 192.167.1.0/24:
	- means the subnet mask is 24 bits in length, meaning it has 24 1s
	- ![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211003184037.png]]

|                | subnet mask     | subnet mask in binary                  |
| -------------- | --------------- | -------------------------------------- |
| 192.168.1.0/24 | 255.255.255.0   | 11111111. 11111111. 11111111. 00000000 |
| 192.168.1.0/25 | 255.255.255.127 | 11111111. 11111111. 11111111. 10000000 |
| /26            | 255.255.255.192 | 11111111. 11111111. 11111111. 11000000 |
| /8             | 255.0.0.0       | 11111111. 00000000. 00000000. 00000000 |


# Subnetting made simple
![[020 School/Fall 2021/F21 serveur windows/--uploads/Pasted image 20211003160840.png]]

### Subnet Mask based on CLASS type

| Class | Subnet Mask | Ip Range |
| ----- | ----------- | -------- |
| A     | /8          | 1-127    |
| B     | /16         | 128-191  |
| C     | /24         | 192-273  |
|       |             |          |

###  Subnetting Table

| subnet      | 1   | 2   | 4   | 8   | 16  | 32  | 64  | 128 | 256 |
| ----------- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Host        | 256 | 128 | 64  | 32  | 16  | 8   | 4   | 2   | 1   |
| Subnet Mask | /24 | /25 | /26 | /27 | /28 | /29 | /30 | /31 | 32    |


- You are given a network ID : 192.168.4.0/24
	- you are required to get 3 subnets
		- Look at the subnet (1st row of table): we choose 4 subnets:
			- from this column we get : 4 subnets, 64 hosts, /26 subnet mask
				- 64 means each subnet will have 64 total host IDs including: network ID and broadcast ID
	- Let's list all 4 subnets info:
		- for network ID
			- the first network id is always the original networkID
			- the first three numbers: remain the same across the table
			- only the last number change
				- add 64 to the previous network ID
		- for the subnet mask: remains the same
		- for the # of usage host ID:
			- you can find it from the table : 64, it is the number of total host ID for each subnet BUT...
				- ..the first host ID is reserved for network ID and last host ID is reserved for broadcast ID
				- thus, the nubmer of usable host ID is 64-2 = 62
		- for broadcast ID:
			- the last host ID is reserved for its broadcast: 
				- for the first subnet 192.168.4.0, the broadcast id is 192.168.4.63
					- we can tell WITH REFERENCE to the NEXT ID 192.158.4.64
					- alternatively, we can say that once you know the first broadcast ID, 63, you simply add 64 (host being the host) to get the second broadcast ID
			- the host ID Range
				- a subnet's Host ID range is any IDs between its network ID and broadcast ID
					- 1st subnet: 192.168.4.1-192.168.4.62
			
| network ID        | subnet mask | host id range               | # usable host | broadcast ID  |
| ----------------- | ----------- | --------------------------- | ------------- | ------------- |
| 192.168.4.**0**   | /26         | 192.168.4.1-192.168.4.62    | 62            | 192.168.4.63  |
| 192.168.4.**64**  | /26         | 192.168.4.65-192.168.4.126  | 62            | 192.168.4.127 |
| 192.168.4.**128** | /26         | 192.168.4.129-192.168.4.190 | 62            | 192.168.4.191 |
| 192.168.4.**192** | /26         | 192.168.4.193-192.168.4.254 | 62            | 192.168.4.255 |
|                   |             |                             |               |               |
|                   |             |                             |               |               |			- the host ID Range
				
				
### command
ip route + reseau + mask + ip adress of next jump : command