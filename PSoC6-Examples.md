The PAS CO2 Sensor PSoC6 examples have been split into two repositories. All the examples are wrapped as independent functions and included in the ```main.c```. Find the details in the corresponding repositories:

### [mtb-example-psoc6-pas-co2-sensor-serial]() 

Includes the following Serial API functions examples:

Serial Examples  |         |
---              |---      |
pas_co2_serial_alarm()      | Readout of the sensor CO2 concentration value based on threshold crossing and synched via hardware interrupt |
pas_co2_serial_calibrate()  | Sensor automatic baseline offset and reference pressure compensation |
pas_co2_serial_deviceID()   | Readout of the sensor devices product and revision identifiers |
pas_co2_serial_diagnosis()  | Readout of the sensor diagnosis data |
pas_co2_serial_oneshot()    | Readout of the sensor CO2 concentration value using single shot measurement mode |
pas_co2_serial_periodic()   | Readout of the sensor CO2 concentration value using periodic measurement mode |
pas_co2_serial_reset()      | Software reset of the sensor|
pas_co2_serial_api_test()   | Sequential execution of the complete [Serial API](PAS-CO2-Serial-API) functions (Functionality coverage testing) |


### [mtb-example-psoc6-pas-co2-sensor-pulse]() 

Includes the following Pulse API functions examples:

Pulse Examples      |         |
---                 |---      |
pas_co2_pulse_interrupt()   | Readout of the sensor CO2 concentration value synched by hardware interrupt |
pas_co2_pulse_polling()     | Readout of the sensor CO2 concentration value by polling the pulse output |
pas_co2_pulse_reset()       | Hardware reset of the sensor |
pas_co2_pulse_api_test()    | Sequential execution of the complete [Pulse API](PAS-CO2-Pulse-API) functions (Functionality coverage testing) |