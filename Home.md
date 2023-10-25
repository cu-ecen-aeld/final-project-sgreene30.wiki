### [Overview](https://github.com/cu-ecen-aeld/final-project-assignment-dwalkes/wiki/Project-Overview#overview)

This project attempts to perform real-time audio synthesis. The overall system shown below will play percussion sounds that are synthesized in response to inputs from pushbuttons. The synthesis must happen with reasonably low latency and must guarantee a reliable stream of audio data to avoid "glitches".

### [Target Build System](https://github.com/cu-ecen-aeld/final-project-assignment-dwalkes/wiki/Project-Overview#target-build-system)

TBD: Buildroot will be used as the buildsystem. 

### [Hardware Platform](https://github.com/cu-ecen-aeld/final-project-assignment-dwalkes/wiki/Project-Overview#hardware-platform)

A Raspberry Pi Model 4 B will be used as the target hardware platform. Key components within the Pi are the audio jack output and GPIO that handle the momentary push button inputs. The course supports the Raspberry Pi Model 3 with the buildroot-assignments-base repository. To support a new model the defconfig was updated in the shared.sh file and the custom mods in the base_external/configs/aesd_rpi_defconfig was updated to point to RPi4 hardware.

### [Open Source Projects Used](https://github.com/cu-ecen-aeld/final-project-assignment-dwalkes/wiki/Project-Overview#open-source-projects-used)
https://www.portaudio.com/ - A cross platform Audio I/O library
https://alsa-project.org/wiki/Main_Page - Lower Level dependency of portaudio and configured in Buildroot
https://github.com/electro-smith/DaisySP - Audio DSP Library

### [Previously Discussed Content](https://github.com/cu-ecen-aeld/final-project-assignment-dwalkes/wiki/Project-Overview#previously-discussed-content)

The course content used for the course will largely be adapting the buildroot-assignments-base repository and all of the lessons covering its use to support my hardware platform. 
### [New Content](https://github.com/cu-ecen-aeld/final-project-assignment-dwalkes/wiki/Project-Overview#new-content)

There is a real-time element to the project. Audio samples have to be provided to the hardware in a timely manner and no lapse in samples is allowed. The callback and buffering mechanisms, efficient dsp algorithms, and potentially concepts from the Real Time Embedded course such as real-time POSIX extensions will be employed to meet timing requirements reliably. 

### [Shared Material](https://github.com/cu-ecen-aeld/final-project-assignment-dwalkes/wiki/Project-Overview#shared-material)

No team-mates or previous projects are leveraged

### [Source Code Organization](https://github.com/cu-ecen-aeld/final-project-assignment-dwalkes/wiki/Project-Overview#source-code-organization)

Application and Buildroot Source is hosted here: https://github.com/cu-ecen-aeld/final-project-sgreene30

### [Schedule Page](https://github.com/cu-ecen-aeld/final-project-assignment-dwalkes/wiki/Project-Overview#schedule-page)
TBD: Include link to shared schedule wiki page below.