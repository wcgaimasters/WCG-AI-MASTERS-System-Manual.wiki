[Previous Page - Section 2 Develop My Algorithm (1/7)](Online-System-Develop-My-Algorithm-P1)
***
## Section 2 - DEVELOP MY ALGORITHM

The IP address information provided is used to access your development instance. With the IP address, your private key and your account information any remote control software can be used to access it via SSH. The following sections include details on how to connect to your instance from Linux and Windows. 

### 1. Connect to my instance using Linux and SSH

To access your instance you can use the private key received by email also located in the “Notice” part of your “Develop my algorithm” page. Use the editor of your choice and save the private key in your personal computer with the pem extension. For example: “mykey.pem”. To be able to use the key with SSH you should change the permission of your key with the following command:

```console
user@ip:~$ chmod 400 mykey.pem
```

Then you can access your instance using the key and the instance IP (change 0.0.0.0 for your instance IP address) and connecting for the user “ubuntu”.

```console
user@ip:~$ ssh –i mykey.pem ubuntu@0.0.0.0
```

The next Figure illustrates the process.

<p align="center"><img src="https://github.com/wcgaimasters/WCG-AI-MASTERS-System-Manual/blob/master/images/connect-linux.png" width="600"></img></p>

If you are using your CPU instance, you can access your **WCG AI Masters** image with the following command:

```console
ubuntu@ip:~$ docker exec –it player_cpu_container bash
```
If you are using your GPU instance, you can access your **WCG AI Masters** image with the following command:

```console
ubuntu@ip:~$ docker exec –it player_gpu_container bash
```

### 2. Connect to my instance using Windows and Putty

If you are using Windows you can download a software like Putty to access your instance. To access your instance you can use the private key received by email also located in the “Notice” part of your “Develop my algorithm” page. Use the editor of your choice and save the private key in your personal computer with the _pem_ extension. For example: _“mykey.pem”_. Because Putty does not accept _pem_ extensions, it is necessary to convert the private key received to the _ppk_ extension using PuttyGen.

After you convert your key, you can access your instance using the process illustrated in the following Figures.

<p align="center"><img src="https://github.com/wcgaimasters/WCG-AI-MASTERS-System-Manual/blob/master/images/connect-windows-1.png" width="600"></img></p>

<p align="center"><img src="https://github.com/wcgaimasters/WCG-AI-MASTERS-System-Manual/blob/master/images/connect-windows-2.png" width="600"></img></p>

If you are using your CPU instance, you can access your **WCG AI Masters** image with the following command:

```console
ubuntu@ip:~$ docker exec –it player_cpu_container bash
```
If you are using your GPU instance, you can access your **WCG AI Masters** image with the following command:

```console
ubuntu@ip:~$ docker exec –it player_gpu_container bash
```

***
[Next Page - Section 2 Develop My Algorithm (3/7)](Online-System-Develop-My-Algorithm-P3)