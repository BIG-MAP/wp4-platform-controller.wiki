| Subsystem | Purpose | Status | Communication | Source code | Notes |
| --------- | ------- | ------ | ------------- | ----------- | ----- |
| Dosing Unit |  | Driver + Server + Tested | Serial, HTTP | https://github.com/BIG-MAP/wp4-dosing-unit | https://www.metrohm.com/da_dk/products/8/8768/88768003.html, SDK https://www.metrohm.com/da_dk/service/software-center/autolab-sdk.html, https://github.com/BIG-MAP/Dosimat-876-Plus-API, https://github.com/Jonasivers/DosingUnit/blob/master/DosingUnit_API.py |
| Heater + Magnetic Stirrer + Scales |  | Driver + Server + Tested | Serial, HTTP | https://github.com/BIG-MAP/wp4-stirrer-heater | https://www.ika.com/en/Products-LabEq/Magnetic-Stirrers-pg188/RET-control-visc-white-5030000/, https://github.com/BIG-MAP/wp4-LLE/blob/master/Detection/Software/Drivers/WeightMixer/WeightMixerDriver.py |
| Robotic Arm (CU) |  | ? | Profinet, OPC-UA  |  |  |
| Vacuum + Rotary Evaporator |  | Server developed |  | https://github.com/buchi-labortechnik-ag/openinterface_rotavapor | https://github.com/melih-tas/BIG-MAP_ROTI |
| Draining System (LLE) | Separates two liquid phases into two separate containers | Deployed | Serial, HTTP | https://github.com/BIG-MAP/wp4-LLE/tree/master/Detection/Software/API/FastAPI/BeltDrainLLE |  |
| Cleaning Pump |  | Driver + Server developed | Serial, HTTP | https://github.com/BIG-MAP/wp4-LLE/blob/master/Detection/Software/software/API/FastAPI/DiaphragmPumpLLE/DiaphragmPumpLLE.py |  |
| Peristaltic Pump |  | ? |  |  | [pumpDocumentation.docx](https://github.com/BIG-MAP/wp4-platform-controller/files/12013555/pumpDocumentation.docx) |


