### Overview
This project attempts to perform real-time audio synthesis. The overall system shown below will play percussion sounds that are synthesized in response to inputs from pushbuttons. The synthesis must happen with reasonably low latency and must guarantee a reliable stream of audio data to avoid buffer underruns or "glitches".

![image](https://github.com/cu-ecen-aeld/final-project-sgreene30/assets/48361377/fa25457f-3844-4d1e-9189-ee0a36233507)

### Target Build System

Buildroot will be used as the build system. The buildroot-assignments-base repo will be used as a template and adapted to support my target hardware.

### Hardware Platform

A Raspberry Pi Model 4 B will be used as the target hardware platform. Key components within the Pi are the audio jack output and GPIO that handle the momentary push button inputs. The course supports the Raspberry Pi Model 3 with the buildroot-assignments-base repository. To support a new model the defconfig was updated in the shared.sh file and the custom mods in the base_external/configs/aesd_rpi_defconfig was updated to point to RPi4 hardware.

The GPIO inputs are on header pins 11 and 13 and which are configured with pullup resistors. When 

![image](https://github.com/cu-ecen-aeld/final-project-sgreene30/assets/48361377/5407bcca-ebab-49c1-93ae-c1535aa82c54)

### Open Source Projects Used
* https://www.portaudio.com/ - A cross platform Audio I/O library
* https://alsa-project.org/wiki/Main_Page - Lower Level dependency of portaudio and configured in Buildroot
* https://github.com/electro-smith/DaisySP - Audio DSP Library

### Helpful Resources
* https://www.mythtv.org/wiki/Using_ALSA's_speaker-test_utility#Selecting_the_proper_output_device
* https://www.youtube.com/watch?v=jpsJCji71Ec

### Previously Discussed Content

The course content used for the course will largely be adapting the buildroot-assignments-base repository and all of the lessons covering its use to support my hardware platform. 

https://github.com/cu-ecen-aeld/buildroot-assignments-base

### New Content

There is a real-time element to the project. Audio samples have to be provided to the hardware in a timely manner and no lapse in samples is allowed. The callback and buffering mechanisms, and efficient dsp algorithms. These are mostly addressed by adding a latency to the audio driver. Normal latencies are in the millisecond to tens of milliseconds range. This project assigns a 50ms latency for the target. If code is compiled on the host in a virtual machine performance may be worse.

### Shared Material

No team-mates or previous projects are leveraged

### Source Code Organization

Application is hosted here:https://github.com/sgreene30/final-project-assignment-sgreene30 
Buildroot Source is hosted here: https://github.com/cu-ecen-aeld/final-project-sgreene30

### Schedule Page
https://github.com/users/sgreene30/projects/1/views/1?groupedBy%5BcolumnId%5D=62514784