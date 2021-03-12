The Arduino API simply inherits the core Serial and Pulse APIs, and additionally provides custom constructors for Arduino usage convenience:

## PAS CO2 Serial API

* PASCO2SerialIno()
* ~PASCO2SerialIno()

Inherited from core [Serial API](PAS-CO2-Serial-API):
* enable()
* disable()
* startMeasure()
* stopMeasure()
* getCO2()
* getDiagnosis()
* calibrate()
* reset()
* getDeviceID()

## PAS CO2 Pulse API

* PASCO2PulseIno()
* ~PASCO2PulseIno()

Inherited from core [Pulse API](PAS-CO2-Pulse-API):
* enable()
* disable()
* startMeasure()
* stopMeasure()
* getCO2()
* reset()

Find the complete documentation for each of the Arduino functions and and rest of the library code structures in the [Arduino API](https://curly-lamp-c15cd16d.pages.github.io/doxygen/html/d4/d10/group__co2ino.html) Doxygen docs section.