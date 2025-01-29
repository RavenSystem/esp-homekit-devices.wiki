# Sonoff Dual R3 v1.6

Main Chip: ESP32 Dual Core.

With built-in RC snubber for inductive loads: 1A max.

Power Energy Meter Chip: CSE7761:

Datasheets:
- [DS_CSE7761_V2.1.pdf](https://github.com/user-attachments/files/18591797/DS_CSE7761_V2.1.pdf)
- [DS_CSE7761_V2.1-EN.pdf](https://github.com/user-attachments/files/18591805/DS_CSE7761_V2.1-EN.pdf)

## Connections

- UART:
  - Speed: 38400
  - Parity: Even
  - Stopbits: 1
- TX Pin: GPIO 25.
- RX Pin: GPIO 26.
- Pulse2 Pin: GPIO 4.
- Relays:
  - Lout 1: GPIO 27
  - Lout 2: GPIO 14
- Inputs:
  - Built-in Button: GPIO 0
  - S1: GPIO 32
  - S2: GPIO 33
- Status LED: GPIO 13

## Flash

Only wired flash.

## MEPLHAA Scripts

### 2 Switches
- HomeKit switches at different rooms in Apple Home.
- Relay switching by Zero-Cross Detection at GPIO 4.
  - Switches at 0V before positive wave.
  - Calibrated with oscilloscope by @TriderG75.
- S1 and S2: physical switches.
- Built-in Button: Setup Mode holding it for 8 seconds.
- Power Metering not working yet.

```json
{"c":{"zd":3.8,"io":[[[27,14,13],2],[[32,33,0],6],[[4],1]],
"r":[{"n":10,"s":38400,"p":2,"g":[25,26]}],"l":13,"b":[[0,5]],
"0":{"u":[{"v":"a5ea96da","d":10},
{"v":"a5eae58b","d":10},
{"v":"a580ff04d7","d":10},
{"v":"a5811003c6","d":10},
{"v":"a5930fe5d3","d":10},
{"v":"a59d3290fb","d":10},
{"v":"a5eadc94"}]}},
"a":[
{"0":{"r":[[27,0,0,4,3]]},"1":{"r":[[27,1,0,4,3]]},"b":[[32],[32,0]]},
{"0":{"r":[[14,0,0,4,3]]},"1":{"r":[[14,1,0,4,3]]},"b":[[33],[33,0]]}
]}
```

### Window Covering
- Relay switching by Zero-Cross Detection at GPIO 4.
  - Switches at 0V before positive wave.
  - Calibrated with oscilloscope by @TriderG75.
- S1 and S2: physical switch.
- Built-in Button: Setup Mode holding it for 8 seconds.
- Times:
  - Open: 18.3s
  - Close: 14.8s
- Power Metering not working yet.

```json
{"c":{"zd":3.8,"io":[[[27,14,13],2],[[32,33,0],6],[[4],1]],
"r":[{"n":10,"s":38400,"p":2,"g":[25,26]}],"l":13,"b":[[0,5]],
"0":{"u":[{"v":"a5ea96da","d":10},
{"v":"a5eae58b","d":10},
{"v":"a580ff04d7","d":10},
{"v":"a5811003c6","d":10},
{"v":"a5930fe5d3","d":10},
{"v":"a59d3290fb","d":10},
{"v":"a5eadc94"}]}},
"a":[
{"t":45,"o":18.3,"c":14.8,"f":40,"0":{"r":[[14],[27,1,0,4,3]]},
"1":{"r":[[14,1,0,4,3],[27,0,0,4,3]]},
"2":{"r":[[14,0,0,4,3],[27,0,0,4,3]]},
"3":{"r":[[14,0,0,4,3],[27,0,0.2,4,3]]},
"4":{"r":[[14,0,0.2,4,3],[27,0,0,4,3]]},
"8":{"m":[[0,101]]},
"f0":[[32,0]],"f1":[[33,0]],"f2":[[32],[33]]}
]}
```