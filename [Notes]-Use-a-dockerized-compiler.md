[WORK IN PROGRESS]

## 0. Prerequisites
- Debian or similar.
- source code and submodules cloned.

## 1. Install docker
https://docs.docker.com/install/linux/docker-ce/debian/

## 2. Create a Dockerfile
Use the following Dockerfile:

```
FROM debian:stretch-slim

RUN apt-get update && apt-get install -y \
  make \
  python \
  wget \
  tar \
&& rm -rf /var/lib/apt/lists/*

WORKDIR /opt

#RUN wget "https://developer.arm.com/-/media/Files/downloads/gnu-rm/8-2018q4/gcc-arm-none-eabi-8-2018-q4-major-linux.tar.bz2?revision=d830f9dd-cd4f-406d-8672-cca9210dd220?product=GNU%20Arm%20Embedded%20Toolchain,64-bit,,Linux,8-2018-q4-major" -O temp.tar.bz2 \
RUN wget "https://developer.arm.com/-/media/Files/downloads/gnu-rm/7-2018q2/gcc-arm-none-eabi-7-2018-q2-update-linux.tar.bz2?revision=bc2c96c0-14b5-4bb4-9f18-bceb4050fee7?product=GNU%20Arm%20Embedded%20Toolchain,64-bit,,Linux,7-2018-q2-update" -O temp.tar.bz2 \
#RUN wget "https://developer.arm.com/-/media/Files/downloads/gnu-rm/7-2017q4/gcc-arm-none-eabi-7-2017-q4-major-linux.tar.bz2?revision=375265d4-e9b5-41c8-bf23-56cbe927e156?product=GNU%20Arm%20Embedded%20Toolchain,64-bit,,Linux,7-2017-q4-major" -O temp.tar.bz2 \
&& tar -xvjf temp.tar.bz2 \
&& rm -rf temp.tar.bz2

#ENV PATH="/opt/gcc-arm-none-eabi-8-2018-q4-major/bin:${PATH}"
ENV PATH="/opt/gcc-arm-none-eabi-7-2018-q2-update/bin:${PATH}"
#ENV PATH="/opt/gcc-arm-none-eabi-7-2017-q4-major/bin:${PATH}"

RUN mkdir /home/src

WORKDIR /home/src

ENTRYPOINT ["make", "-C"]

CMD ["./", "all"]
```

## 3. Create image
In the command line:
```
$ ls Dokerfile
Dockerfile
$ sudo docker build --tag="buga_builder" .

$ sudo docker images | grep buga
buga_builder        latest              d7892ea0b1fc        About a minute ago   523MB
```

## 4. Compile robot's firmware
build
```
AllMyCircuits$ sudo docker run -v $(pwd):/home/src/ buga_builder src/mightybug_a/ all
```
clean
```
AllMyCircuits$ sudo docker run -v $(pwd):/home/src/ buga_builder src/mightybug_a/ clean
```
## 5. Compile an example

```
AllMyCircuits$ sudo docker run -it --rm -v $(pwd):/home/src/ --entrypoint=""  buga_builder /bin/bash
root@9756393f7b5b:/home/src# cd examples/bluepill_test/
root@9756393f7b5b:/home/src/examples/bluepill_test# make bin
$PILL is []
arm-none-eabi-gcc -Wall -Wextra -g3 -O0 -MD -mcpu=cortex-m3 -mthumb -DSTM32F1 -std=c99 -DINTERNAL_LED=GPIO13 -DINTERNAL_LED_PORT=GPIOC -DRCC_INTERNAL_LED=RCC_GPIOC -I../../libopencm3//include   -c -o bluepill_test.o bluepill_test.c
arm-none-eabi-gcc -mcpu=cortex-m3 -mthumb -nostartfiles -L../../libopencm3//lib -Wl,-T,../..///bluepill.ld -o bluepill_test.elf bluepill_test.o -lopencm3_stm32f1 -lc -lnosys
arm-none-eabi-objcopy -O binary bluepill_test.elf bluepill_test.bin
root@9756393f7b5b:/home/src/examples/bluepill_test# ls
Makefile  Readme.md  bluepill_test.bin	bluepill_test.c  bluepill_test.d  bluepill_test.elf  bluepill_test.o
root@9756393f7b5b:/home/src/examples/bluepill_test# 
```