Optical Wireless Power Transfer (OWPT) with Automatic Alignment

An Experimental Investigation of Wireless Power Transmission Using Optical Energy

-----------

1. Project Overview

Optical Wireless Power Transfer (OWPT) is a technology that explores the transmission of electrical energy from one location to another using light as the transmission medium, without requiring a physical electrical connection.
This project investigates the feasibility of transferring electrical power using optical sources such as Light Emitting Diodes (LEDs) and laser diodes.
The system uses a Photovoltaic (PV) cell as the receiving unit, which converts incident optical energy into electrical energy.
An Arduino Uno-based automatic alignment mechanism is incorporated to improve the positioning of the photovoltaic receiver relative to the incoming light source. Four Light Dependent Resistors (LDRs) detect variations in light intensity, while a servo motor adjusts the receiver's orientation.
The project demonstrates the fundamental principles of optical energy transmission, semiconductor-based energy conversion and automatic alignment.


2. Project Motivation

The motivation behind this project originated from a curiosity-driven engineering question:
If electromagnetic waves can transmit information wirelessly, can light also be used to transfer electrical power wirelessly?
Modern communication technologies such as Wi-Fi and telecommunications use electromagnetic waves to transfer information without physical connections.
Since visible light is also a form of electromagnetic radiation, this project explores whether optical radiation can be utilised as a medium for wireless energy transmission.
The experiment was developed to investigate the practical application of semiconductor physics, electromagnetic principles and photovoltaic energy conversion.


3. Project Objectives

- To investigate the fundamental concept of Optical Wireless Power Transfer.
- To study electrical-to-optical energy conversion using LED and laser sources.
- To understand optical-to-electrical energy conversion using photovoltaic technology.
- To develop an automatic alignment mechanism using four LDR sensors.
- To implement servo-based receiver positioning using Arduino Uno.
- To observe and analyse the electrical power obtained at the receiving end.
- To identify factors affecting optical transmission performance.
- To explore possible improvements in wireless energy transfer.


4. Fundamental Working Principle

The project operates through two major energy conversion processes.

4.1 Electrical-to-Optical Conversion

LEDs and laser diodes are semiconductor devices based on PN junction technology.
When appropriately forward biased, electrons and holes recombine within the semiconductor material, releasing energy in the form of photons.
- LEDs primarily generate light through spontaneous emission.
- Laser diodes generate coherent light through stimulated emission.

Thus, electrical energy supplied to the transmitter is converted into optical energy.

4.2 Optical-to-Electrical Conversion

The photovoltaic cell operates based on the photovoltaic effect.
When photons from the transmitted light are absorbed by the semiconductor material, they generate electron-hole pairs.
The internal electric field of the photovoltaic junction separates these charge carriers, producing an electrical potential difference.
When an external load is connected, current flows through the circuit, allowing electrical energy to be obtained from the received light.

4.3 Overall Energy Conversion

The fundamental process can be represented as:

Electrical Energy → Optical Energy → Electrical Energy

This conversion forms the foundation of the OWPT experimental setup.


5. System Overview

The experimental system consists of three major sections.

- Optical Transmitter

The transmitter uses LED and laser light sources to generate optical radiation. Both sources were investigated during the experimental development.

- Photovoltaic Receiver

A photovoltaic cell receives the transmitted light and converts the incident optical energy into electrical energy.

- Automatic Alignment Mechanism

An Arduino Uno, four LDR sensors and one servo motor form the automatic alignment subsystem.
The LDR sensors detect variations in light intensity. The Arduino processes these readings and controls the servo motor to adjust the orientation of the photovoltaic receiver.
The mechanism attempts to maintain an orientation that provides maximum light reception.


6. Experimental Investigation

The prototype was experimentally investigated using both LED and laser light sources.
The photovoltaic cell was exposed to the transmitted light, and its electrical output was observed.
An automatic alignment mechanism was incorporated to improve the positioning of the receiving unit.
During the experimental investigation, one recorded observation was approximately 0.8 W of received electrical power for a reported transmitted power of 2 W.
The observed output varied depending on the experimental conditions, including optical divergence and receiver alignment.
These observations demonstrate the basic possibility of transferring electrical energy through an optical transmission medium.

Note: The recorded power ratio is preliminary and should not be interpreted as verified end-to-end system efficiency without establishing the transmitter power measurement boundary.


7. Design Evolution

During the development process, an initial arrangement using two servo motors was investigated.
One servo provided overall rotational movement, while the other adjusted the photovoltaic receiver orientation.
Although the arrangement worked, it did not provide a meaningful performance improvement over the simpler configuration.
Therefore, the final prototype was implemented using a single servo motor, simplifying the mechanical arrangement while retaining the automatic alignment functionality.


8. Limitations

The experimental investigation highlighted several limitations:

- Optical divergence reduces the amount of light reaching the receiver.
- Misalignment affects the received optical energy.
- Energy conversion losses occur at both the transmitter and receiver.
- The received electrical power is lower than the reported transmitted power.
- The overall performance depends on optical source characteristics, receiver properties and experimental conditions.

The prototype is therefore considered an experimental proof of concept rather than a commercially optimised wireless power transmission system.


9. Future Scope

The project provides several opportunities for further investigation.

- Improved Optical Transmission: Explore methods to reduce optical divergence and improve light reception.
- Advanced Alignment: Investigate more accurate tracking algorithms and receiver positioning mechanisms.
- Alternative Electromagnetic Frequencies: Explore radio frequency and microwave-based wireless power transfer technologies.
- Improved Photovoltaic Receivers: Investigate photovoltaic technologies with better optical-to-electrical conversion characteristics.
- Efficiency Optimisation: Study the energy losses occurring at the transmitter, transmission channel and receiver.


10. Conclusion

The Optical Wireless Power Transfer project demonstrates the fundamental concept of transferring electrical energy wirelessly using light as the transmission medium.
By integrating semiconductor-based optical transmitters, photovoltaic energy conversion and an Arduino-controlled automatic alignment mechanism, the project investigates the practical application of optical energy transmission.
Although the prototype has limitations associated with optical divergence, alignment and energy conversion losses, it provides a foundation for further exploration of wireless energy transmission technologies.
The project originated from a curiosity-driven engineering question and demonstrates the application of semiconductor physics, embedded systems and electromagnetic principles in an experimental engineering system.

-------------
