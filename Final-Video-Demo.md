## Overview

All work was for this project linked in the repositories and project overview was completed by myself. The goal of the project was to perform real-time audio synthesis on a Raspberry Pi 4B using a Buildroot/Cross-compile workflow. 

A summary of my contributions are:
* Setting up Buildroot for target platform and with necessary packages/configuration
* Managing dependencies in cross-compilation tool chain
* Programming interface with audio device, audio callback routine, and incorporating audio DSP library
* Setting up GPIO inputs

The project overview can be found here: https://github.com/cu-ecen-aeld/final-project-sgreene30/wiki/Project-Overview

## The video demonstrates:
* https://youtu.be/ULMcoDW1_J8
* Device Boot
* Synthesis Demo


## Challenges

My most difficult challenge when implementing this project were:

* Setting up cross compilation for my source and dependencies was by far the biggest challenge. Every dependency that I used had issues with linking or with the assembler not supporting certain operations on the target platform. The linking issues stemmed from some inherent 

* Researching and understanding audio on Linux
 

## Lessons Learned

The most important topics I learned from this project were:

* How the linking process works. Static vs dynamic linking and how to incorporate external libraries.
* A more thorough understanding of the ins and outs of buildroot
* Agile methodology can really help to organize and progress work
    ...
