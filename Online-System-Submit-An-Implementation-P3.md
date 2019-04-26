[Previous Page - Section 3 Submit An Implementation (2/3)](Online-System-Submit-An-Implementation-P2)
***
## Section 3 - SUBMIT AN IMPLEMENTATION

### 1. How to transfer my implementation from my local PC to my instance

If you developed your algorithm or trained your model in a local environment it is possible to transfer files to your container via FTP. You can use the same key received and your instance IP to connect using any FTP client.

After you transfer your files, you can connect to your instance and use the command presented next to transfer the file to your container.

If you are using your CPU instance:

```console
ubuntu@ip:~$ docker cp file.py player_cpu_container:/home/wcg/my_strategy
```
If you are using your GPU instance:

```console
ubuntu@ip:~$ docker cp file.py player_gpu_container:/home/wcg/my_strategy
```

After you copy the files to your container, you can access as it is showed next.

If you are using your CPU instance, you can access your **WCG AI Masters** image with the following command:

```console
ubuntu@ip:~$ docker exec –it player_cpu_container bash
```
If you are using your GPU instance, you can access your **WCG AI Masters** image with the following command:

```console
ubuntu@ip:~$ docker exec –it player_gpu_container bash
```

***
[Next Page - Section 4 Frequently Asked Questions (FAQ)](Online-System-FAQ)