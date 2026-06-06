### EMS Connection
- USB
- UART
- Bluetooth

### EMS Protocol
$RBEMS,1234,56,78,90,12,34,56,78,79*hh

Where:
- 1234 = RPM
- 56 = Manifold Pressure
- 78 = Oil Temperature
- 90 = Oil Pressure
- 12 = Coolant Temperature
- 34 = Out Temperature
- 56 = Fuel Pressure
- 78 = Fuel level left
- 79 = Fuel level right
- *hh = Checksum

$RBCYL,123,135,100,120,700,750,735,800*hh

Where:
- 123 = Cylinder 1 Temperature
- 135 = Cylinder 2 Temperature
- 100 = Cylinder 3 Temperature
- 120 = Cylinder 4 Temperature
- 700 = EGT 1 Temperature
- 750 = EGT 2 Temperature
- 735 = EGT 3 Temperature
- 800 = EGT 4 Temperature
- *hh = Checksum