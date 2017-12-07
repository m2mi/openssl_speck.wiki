# Introduction
The advent of IoT and the pressing need for a complete IoT security suite has given engineers a wide spectrum of problems to solve. One of them being the secure data transport to and from the device. Obviously the TLS framework remains an applicable solution but lacks an implementation that can leverage the resource constraints that IoT device and sensors are now facing. There is the need for a light weight, but secure cipher secure IoT connections.
## Integrating the Speck Cipher into OpenSSL
It is a complex task to integrate a new cipher into OpenSSL. The first step into integration OpenSSL/SPECK was to minimize the framework and leave the absolute required libraries to run a TLS session using SPECK. The OpenSSL cipher list contains many symmetric and asymmetric ciphers with varying purpose and security. Typically the more secure cipher require more computational resources because they perform more complex mathematical calculations. The Speck symmetric block-cipher is an exception to this rule as it can provide as much security as other block-ciphers (e.g. AES) while necessitating minimal resources to execute.
### Optimizing OpenSSL Security
In the quest for integration we first removed from the ciphers list all symmetric ciphers with the exception of SPECK. We then proceeded to remove all hashing functions with the exception of the government approved SHA-256 defined in FIPS PUB 180-2. We also kept asymmetric ciphers ECDHE and RSA for key exchange and signature. This enabled us to build the adapted version of OpenSSL.
The device used for testing was a Raspberry Pi running Raspbian Linux. There were a number of technical issues in getting OpenSSL to compile natively on the Raspberry Pi. To get around this M2Mi built a cross-compilation environment for the Raspberry Pi platform (ARM CPU). Actually this is common for most small devices where a cross compiler is used to build software for a target device type. This allows a minimal OS installation.
The first step in building the cross compiler is to install the development tools on a LINUX system. The Raspberry Pi tools can be downloaded using the git command:

sudo apt-get install git cmake ia32-libs
git clone git://github.com/raspberrypi/tools.git
export CROSSCOMPILER_DIR=”installation directory of tools.git”

The first command installs the C and C++ compiler and build tools for the Pi’s ARM processor. The second clones the Raspberry Pi cross compiler and third defines the location of the Raspberry Pi cross compiler tools. To test if the cross compiler is working correctly enter the following line, which should report the version of the G++ compiler installed, plus a lot of other information:

arm-linux-gnueabihf-g++ -v

Also make a note of the ARM architecture designation, arm-linux-gnueabihf-, because it is used as a prefix to distinguish the ARM tools from the host system tools. Make sure to add the dash at the end of the string. The following sequence is an example of building openssl where the distribution is located in /home/m2mi/openssl:

Configure linux-generic32 shared --openssldir=/home/m2mi/openssl-1.1 --cross-compile-prefix=$CROSSCOMP_DIR/arm-linux-gnueabihf-
make depend
make
make install

We then copied and installed the device client on the Raspberry Pi. The OpenSSL code then compiled and was copied to the Raspberry Pi where it ran successfully. The distribution was then tested by connecting to an Apache Web server configured with OpenSSL/SPECK (which later in the demonstration becomes the Apache reverse proxy). This connection was established between the Raspberry Pi and a test server using the OpenSSL openssl s_client command:

openssl s_client -connect node2.m2mi.net:9443

SSL-Session:
    Protocol  : TLSv1.2
    Cipher    : ECDHE-RSA-SPECK256-SHA256
    Session-ID: 2B2D8583A6833C39AD1B439691A12B6F7A10A85BF7B8CA446D5882DFD569FE45
    Session-ID-ctx:
    Master-Key: 8E0C28442A049538319DD6D39BF0563CE3BC7E6715FE5CF3DD6D3B58BBF1D982F2830AA8A998459F0…
    PSK identity: None
    PSK identity hint: None
    SRP username: None
    TLS session ticket lifetime hint: 300 (seconds)
    TLS session ticket:
    0000 - 82 7c 4b 15 3e 8a 03 ef-0d 2e ad 42 ec bd 9e 31   .|K.>......B...1
    0010 - a9 5d e2 9f ac 30 4a 76-bc 23 1c 94 c9 51 46 65   .]...0Jv.#...QFe
    0020 - 25 d5 31 9c 23 1f e2 ea-02 50 9d ce 8f b5 83 6f   %.1.#....P.....o
    0030 - 2c 7a c5 28 ca c4 79 90-97 ae 7a 16 a4 a1 92 a5   ,z.(..y...z.....
    0040 - 6e 1d 2e f3 4b 6b 5a 74-c7 a8 8f 3a e7 ee 0c 38   n...KkZt...:...8
    0050 - 92 b7 c2 2b 92 4e 8d e2-b3 a7 aa 51 1f bb 06 2c   ...+.N.....Q...,
    0060 - 98 66 4c 85 89 da 25 14-43 6b 92 b9 a4 90 59 99   .fL...%.Ck....Y.
    0070 - 64 60 28 f6 4b 95 14 f5-e6 19 bf 2e fe b3 5f d2   d`(.K........._.
    0080 - b2 7f 1b 35 8c eb fd ea-de 81 d4 55 9f ca d1 d0   ...5.......U....
    0090 - d3 19 b4 cf 61 13 34 18-c7 62 e7 c6 b5 6e 76 40   ....a.4..b...nv@
    00a0 - 56 35 67 fc 81 95 aa 7b-dc dc 6b 24 20 b8 21 c6   V5g....{..k$ .!.

    Start Time: 1483333529
    Timeout   : 7200 (sec)
    Extended master secret: yes
---
closed

