Here will come the installation tutorial of the device, what make a professional device differ from a toys is how you manage it.


# important
1. Do not attempt to do things if you are not aware on what are going to do.
2. Aircraft profile shall be entered in the setup before any usage
3. Download the INSTALL MANUAL and FILL it

# setup

## references
- https://www.youtube.com/watch?v=8FwM3qiaDVQ
- https://youtu.be/E1J9K4vuqnA
- https://youtu.be/GbYNz0SvVLU

## aircraft setup
### noises
#### parameters
| PAR | Description | Example value | Best value with low noises |
| --- | --- | --- | --- |
| OUT FILTER | LPF from Q-Output | 1 is enough, if the pitch or the rolls are jumping up and down needed try 2 or 3 | 1 |
| ACC FILTER | LPF of Accelerator sensor | 3 is enough, if it is unstable try 6 | 1 |
| GYR FILTER | LPF of Gyroscope sensor | 3 is enough, if it is unstable try 6 | 1 |
| Compensation | Acc vs Gyro Compensation | 230 is fast, if it is unstable try 100 | 230 |
| Sensor Hz | Velocity of Q | 20Hz, if you notice the Yaw Degree is not aligned try to increase the Hz | 20Hz|
| Att+GPS | GPS Compensate Attitude | Shall be enabled, on long term turn it is mandatory to automatically align "precession", also limit the pitch up-down during takeoff | Enabled|
| GYRO DPS | Max of Gyroscope | 64 Degree per second is of for Attitude | 64 DPS |
| ACC G- | Max of Accelerometer | 4G is enough for attitude, during the G-Meter this will be automatically increased by settings | 4G |
| GYRO ODR | Output data rate | Lower this value if you experience wrong behavior | 500 |
| ACC ODR | Output data rate |Lower this value if you experience wrong behavior | 250 |

### barometer
1. Go in a known altitude "HAS" and calculate at 1013 hPa the altitude (do not use GPS or similar because at 1013 is different)
2. Move the slider to reflect at 1013 the real height above sea
3. As per every barometer this action shall be in the maintenance manual every 6 months

### gps
1. Select the baud rate

### speed arcs
- Values are in degree