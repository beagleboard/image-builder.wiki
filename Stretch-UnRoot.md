# Cloud9

* analog.js [needs "working" udev rule]
```
Error: EACCES: permission denied, open '/sys/devices/platform/ocp/48302000.epwmss/48302200.pwm/pwm/pwmchip2/pwm0/enable'
  at Error (native)
  at Object.fs.openSync (fs.js:641:18)
  at Object.fs.writeFileSync (fs.js:1347:33)
  at Object.fs.appendFileSync (fs.js:1406:6)
  at Object.exports.setPinMode (/usr/local/lib/node_modules/bonescript/src/hw_mainline.js:112:12)
  at Object.f.pinMode (/usr/local/lib/node_modules/bonescript/src/index.js:179:15)
  at Object.<anonymous> (/var/lib/cloud9/examples/analog.js:7:3)
  at Module._compile (module.js:570:32)
  at Object.Module._extensions..js (module.js:579:10)
  at Module.load (module.js:487:32)
  at tryModuleLoad (module.js:446:12)
  at Function.Module._load (module.js:438:3)
  at Timeout.Module.runMain [as _onTimeout] (module.js:604:10)
  at ontimeout (timers.js:380:14)
  at tryOnTimeout (timers.js:244:5)
  at Timer.listOnTimeout (timers.js:214:5)
```
* analog2.js [OKAY]
* analog3.js [OKAY]
* Blink.ino [ ]
* blink.py [OKAY]
* blinkled.js [OKAY]
* blinky.rb [ broken? 3.8.x only? ]
* fade.js [needs "working" udev rule]
```
Error: EACCES: permission denied, open '/sys/devices/platform/ocp/48302000.epwmss/48302200.pwm/pwm/pwmchip2/pwm0/enable'
  at Error (native)
  at Object.fs.openSync (fs.js:641:18)
  at Object.fs.writeFileSync (fs.js:1347:33)
  at Object.fs.appendFileSync (fs.js:1406:6)
  at Object.exports.setPinMode (/usr/local/lib/node_modules/bonescript/src/hw_mainline.js:112:12)
  at Object.f.pinMode (/usr/local/lib/node_modules/bonescript/src/index.js:179:15)
  at Object.<anonymous> (/var/lib/cloud9/examples/fade.js:10:3)
  at Module._compile (module.js:570:32)
  at Object.Module._extensions..js (module.js:579:10)
  at Module.load (module.js:487:32)
  at tryModuleLoad (module.js:446:12)
  at Function.Module._load (module.js:438:3)
  at Timeout.Module.runMain [as _onTimeout] (module.js:604:10)
  at ontimeout (timers.js:380:14)
  at tryOnTimeout (timers.js:244:5)
  at Timer.listOnTimeout (timers.js:214:5)
```
* input.js [rob needs to find a resistor]
```
Please connect P8_19 to P9_14 with a 1kohm resistor
```
* input2.js [rob needs to find a resistor]
* pwmTest.sh [needs "working" udev rule]
* shiftout.js [rob needs to find more hardware]
* test.js [OKAY]