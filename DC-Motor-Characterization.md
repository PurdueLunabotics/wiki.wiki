- [Data from motor testing 9/23/23](https://drive.google.com/drive/folders/1zWhxLX-ImnIBnjKDAxaD_5nhkBtMFyfi)
- [Testing Rig Code](https://github.com/PurdueLunabotics/excavation_rig)

### Raw Data Format
- rosbag naming convention
  - `dutycycle-Xp`: X% duty cycle
  - `weight-Xlbs`: Xlbs weight of load (weight is assumed to be applied at a known distance from axle to compute load torque)

#### Useful Info
- `voltage` topic: converted voltage from ADS1115 ADC
- `raw` topic: raw data from ADS1115 ADC 
- current is from [ACS711EX](https://www.pololu.com/product/2452) with range of -15a to 15a, can calculate the amps/volt from that
- ADS1115 has a 5V reference voltage
- IMPORTANT NOTE: The topics from the `actuation` motor controller corresponds to the DC motor under test!

Each rosbag contains the following topics
- `/current/actuation/raw`: 
- `/current/actuation/voltage`: 
- `/current/excavation/raw`: 
- `/current/excavation/voltage`
- `/ctrl/actuation/raw`
- `/ctrl/excavation/voltage`
- `/angle/raw`
- `/angle/voltage`



[hint on getting started](https://www.perplexity.ai/search/how-to-read-owsufxV.T16BEn23o2Yktg?s=c)