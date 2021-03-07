The PSoC6 API simply inherits the core Serial and Pulse APIs, and additionally provides custom constructors for PSoC6 usage convenience:

## PAS CO2 Serial API

* PASCO2SerialPSoC6()
* ~PASCO2SerialPSoC6()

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

* PASCO2PulsePSoC6()
* ~PASCO2PulsePSoC6()

Inherited from core [Pulse API](PAS-CO2-Pulse-API):
* enable()
* disable()
* startMeasure()
* stopMeasure()
* getCO2()
* reset()

Find the complete documentation for each of the PSoC6 HAL API functions and and rest of the library code structures in the [PSoC6 API]() Doxygen docs section.