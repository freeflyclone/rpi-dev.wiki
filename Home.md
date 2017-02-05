## RPI Development Setup
---
Setting up a Raspberry Pi 3 for embedded linux or RTOS development isn't so hard after all. This is a guide to getting set up, starting from scratch.  Topics covered are presented sequentially, in the suggested order of completion.

### Phase One: - U-Boot Install

* [[1: SD Card Setup|1: SD Card Setup]] - Use linux commands to prepare the rpi boot media.
* [[2: Retrieve Firmware & Copy To SD Card|2: Retrieve Firmware & Copy To SD Card]] - Put the correct files in place for the rpi boot ROM.
* [[3: Retrieve, Build and Install U-Boot|3: Retrieve, Build and Install U-Boot]] - Get U-Boot source, compile it and copy to the SD card.
* [[4: Verify & Test|4: Verify & Test]] - Check the SD *boot* partition, connect a TTL serial cable, and boot into U-Boot.