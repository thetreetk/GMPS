# GMPS

Garage Modular Power System (GMPS)

An open-source, modular 24V power distribution and spatial lighting framework for garage doors.

The Engineering Problem

Commercial garage lighting kits treat a moving garage door like a surface to tape an extension cord to. 
Fixed wire harnesses bend when the door folds, subjecting them to work hardening, cyclic fatigue, and eventual mechanical failure—creating severe risks for shorts and arcing.
The Solution: Dual-Rail Pogo Pins & Spatial Telemetry

We replace fragile wires with a pressurized, spring-loaded pogo-pin architecture that acts as both a power bus and a spatial sensor matrix.
 * Continuous Power: Spring-loaded pins maintain constant physical contact panel-by-panel as the door folds. We use two parallel rails—one primary, one backup—to guarantee uninterrupted 24V delivery without single-point failure.
 * Spatial Lighting & Telemetry: Instead of external sensors, we pass a low-current test signal through an onboard resistor ladder on the pogo pins. As hinges fold, the resistance changes predictably. An onboard ADC reads this value to determine exact panel orientation in real time—powering only the active zones. You get bottom-up directional light when the door is open, and as it closes, dead panels shut off automatically.

Why This Competes

Commercial solutions bolt brittle wire harnesses onto dynamic hardware. GMPS replaces them with a self-healing, contactless physical bus. The CAD models, schematics, and bills of materials are released under the MIT License, establishing a higher engineering standard that the industry can adopt rather than hoarding.

Roadmap and Contributing
 * v0.1: Define pogo-pin contact matrix, fuse specs, and publish 3D-printable PETG mounts for garage surfaces.
 * Collaboration: Open to pull requests for CAD remixes, wiring improvements, and local automation integrations.

Released under the MIT License.
