---
title: "Power Quality Considerations"
icon: ""
description: "How poor power quality causes unstable and potentially insecure operation, and what supply your board needs."
aliases:
    - /technical_reference/power-quality/
date: ""
lastmod: "2026-12-16"
draft: false
images: []
weight: 80
toc: true
---

### Applicable Products
The information included in this post applies to all Zymbit security modules.

## Power & Security
Poor power quality can result in unstable and potentially insecure operation of your single board computer (SBC), depending upon it's design, operating conditions and related system and power components. In this post we will outline the important factors of power quality management and explain how Zymkey manages the security of your device when power quality is poor.

----------
## Power Quality Management

Unlike software which is digital, deterministic and repeatable, power is analog and subject to the laws of physics and electrical engineering. Fortunately, with good design and a basic understanding, power quality can also be deterministic and repeatable. We'll use the Raspberry Pi to explain the basic concepts.

![power-graphic](power-graphic.png)

### Safe operating zone

The Raspberry Pi is designed to operate of a 5V (nominal) power supply, delivering 2A or more. (more on current rating later). This voltage is widely used in USB and mobile devices, making it easy to buy a power supply (and more on that later).  In reality, power supplies have a tolerance on the output voltage, typically ±5%, which means the output voltage can range from a low of 4.75V to a high of 5.25V.  The Raspberry Pi is designed to operate reliably in this **Safe Operating Zone.**


### Brown out zone - symptoms
If the supply voltage dips below the safe operating zone then this can put the SBC into a less determinstic state - commonly known as "brown out" zone. Symptoms of brown outs range from irritating to catostrophic, depending upon where in the brown zone your SBC is operating:

_Apparently Benign BUT Significant_
* RED PWR LED on RPI 3 is off or flickering
* Power Warning - thunderbolt on console GUI
> **IMPORTANT:  The low voltage warning system is designed to protect your application. Use it !**
It will save you time and money in debugging erratic system behavior and potentially expensive field failures and recalls.

_Erratic Behavior_
* GPIO digital and serial bus signals behave inconsistently
* USB peripherals behave inconsistently


_Catastrophic Failures_
* **Irregular cycling through reset and reboot**, at which time vulnerabilities in the boot sequence or memory write cycles might be exposed (more in a later post).

* **Regular cycling through reset and reboot** - this can happen when your application program calls up more resources that consume more power at regular times. For example turning on additional cores for intense image processing, or turning on a USB peripheral or LCD display.

* SD card failures, corrupted SD card contents

----------


## Why Good Power Design Matters
A well-designed SBC will include elements of power management that monitor what is happening to the input power supply using a layer of hardware protection and supervision.  In the case of the Raspberry Pi, there is a voltage monitor circuit that triggers a 'Low Voltage Warning' event when the supply voltage dips below 4.63V ±0.07V. This Low Voltage event is used to warn your software application of a potential loss of power  and **perhaps** initiate an orderly shutdown sequence **before a hard reset** of the CPU occurs. If a hard reset does occur it will  literally force the hardware to reset giving no time to store data or program cached in memory. In the case of the Pi, a hardware reset occurs at ~3.2V.

----------

## Secure power zone: Zymbit power quality monitor

Zymbit security modules include a similar power monitor, but with a different purpose: it prevents access to cryptographic keys while power is unstable, whether the instability comes from a deliberate attack or an ordinary system fault.

### Power glitch attacks

A power glitch attack is a deliberate disturbance of a device's supply voltage, such as a brief dip, a brown-out, or rapid power cycling, timed to make the processor misbehave at a chosen moment. Below its rated voltage, a CPU can skip an instruction or get a comparison wrong. If that happens during a security check, such as verifying a boot image or releasing a disk encryption key, the check can be bypassed even though the software has no bug. Power glitches can also accompany attempts to manipulate the CPU clock.

The equipment needed is inexpensive, and an unattended device gives an attacker both physical access and time. A module cannot tell a glitch attack from an ordinary power line problem, so it treats every short glitch on the 5V rail as a possible attack.

### How each module responds

The modules use different detectors and respond differently when one trips.

* **ZYMKEY4** reboots.
* **ZYMKEY5** has a faster detector than ZYMKEY4 and enters sleep mode instead of rebooting. Because it reacts to shorter glitches, a power supply that worked with ZYMKEY4 can trigger it.
* **HSM60** and the **SEN** family use a slower detector set at a higher voltage, and a supercapacitor holds the module up through short interruptions.

### ZYMKEY5 sleep mode

ZYMKEY5 enters sleep mode when:

* It is running on the backup battery because primary power is gone.
* The 5V power rail is unstable.
* It detects an attempt to eavesdrop on the I2C bus.

In sleep mode the security API and the module's communication channels shut down: the blue LED goes dark and the module does not respond on I2C.

ZYMKEY5 has no supercapacitor, though it has more bulk capacitance than ZYMKEY4. Its secure CPU has two voltage monitors:

* A **software monitor** detects glitches and puts the CPU into sleep mode, reacting before the dip can affect the CPU's operation. With a backup battery installed, the module normally recovers by itself once power is stable. This is not guaranteed, especially on a very glitchy 5V rail.
* A **hardware monitor** trips on more severe transients. Recovering from it takes a full power cycle: remove both the host's power and the backup battery, then restore them.

The detector is very fast. A dip short enough to trip it may not be visible when you monitor the power rail with an oscilloscope, so a clean-looking trace does not rule out a glitch. A dip deep enough to trip it is also severe enough to affect the Raspberry Pi itself.

### Reducing glitches on the 5V rail

Because the module cannot tell an attack from a supply problem, the fix is on the supply side: add capacitance to the 5V rail and the problem should go away.

How much capacitance you need depends on the whole power architecture. Other consumers of 5V power, hot-plugged devices, cellular modems, and displays all affect how often glitches occur and how long they last (see [static and dynamic power loads](#static--dynamic-power-loads) below). As a starting point:

* Place 100µF, 10µF, and 1nF capacitors in parallel on each USB 5V line going out to the connector. This is what Zymbit's own designs use.
* Consider another 100µF placed near the largest or most switched loads.

If glitches persist, [contact Zymbit](https://www.zymbit.com/contact-us/) with details of your power configuration: the host board (Raspberry Pi or compute module and carrier), the power supply, and what is powered from the 5V rail.

----------
## Other Considerations

### Static & Dynamic Power Loads
Most power supplies are simply specified in terms of  Voltage and Current Ratings. Better ones will specify the output voltage at different current outputs. The ratings are helpful, but not enough to determine if you have a suitable power supply that will operate reliably over the long term under different system load conditions.

**Real systems** include devices that turn on and off, sometimes quickly (eg LCD switched from black to white, or multiple I/O's turning on simultaneously, or USB powered HDD spinning up). In these situations, a device switching on will create a dynamic (quickly changing) load on the power supply which can cause a momentary dip in the voltage as it tries to deliver the required surge current.

Average power supplies often don't have good dynamic load response and can dip momentarily or intermittently below a recommended operating voltage (4.63V in the case of the RPi). Good quality power supplies have a better dynamic performance and can respond very quickly to changes in loads.

----------
## QUESTIONS?

### Is my power supply good enough ?

> **Don't be in denial**.  Developers unfamiliar with embedded hardware may not have the necessary test equipment or experience to determine the quality of their power supply. But denying there might be a problem does not make it go away! So here are a few tips when checking power quality:

* A standard multimeter will NOT give you a good indication of power quality: most take average readings that filter out (not see) any potentially harmful transients or AC components.

* Monitor the power rail with an oscilloscope, during static and dynamic loads that you would expect to see when your product is deployed.

* Thankfully the designers of Raspberry Pi have provided two very helpful diagnostic tools: A Red Power LED and a Low_Pwr warning symbol (thunderbolt icon) on the user display.


>If the Red Power LED is not illuminated this means the supply voltage is inadequate, falling below 4.63V. (The newer Pi(s) have a well engineered power circuit, and may continue to function even if the input voltage is below spec; the same may not be true of peripherals). The GUI had an rainbow indicator (replaced by a lightning bolt) which comes up in the top right if the voltage is inadequate. This has a 3 second timer, and may display even if the LED appears to be lit.
Check out the [Raspberry Pi Power Requirements](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html#typical-power-requirements) for a more complete description of the Pi power requirements.

----------
### Can I disable Zymkey power quality monitor?

No, not for standard products. This is an intentional design feature that protects the security of your critical keys and Pi to Zymkey communications. If your system requires a different behaviour then please [Contact Zymbit engineering services.](https://www.zymbit.com/contact-us/)

----------

## Useful References

* [Raspberry Pi Hardware reference, including schematics](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html)
