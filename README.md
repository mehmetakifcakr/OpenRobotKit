# OpenRobotKit

A small Python model for trying out motor commands before writing a hardware driver.

## Implemented

[Motor](src/motor.py) stores a single value in memory. `Motor()` starts at zero, `set_speed(value)` replaces the value, and `stop()` resets it to zero. The class does not assign units or enforce a range.

Run this from the repository root with Python 3. No packages or connected hardware are required.

```sh
python3 - <<'PY'
from src.motor import Motor

motor = Motor()
motor.set_speed(60)
print(motor.speed)  # 60
motor.stop()
print(motor.speed)  # 0
PY
```

The values show the requested state only. The class sends no PWM or serial commands and reads no physical speed feedback.

## Planned

- Define speed units, permitted ranges and behavior for invalid inputs.
- Test command sequences against a simulated driver.
- Explore Arduino and ESP32 adapters once the interface is defined.

Sensor calibration, PID control and computer vision are outside the current implementation.

[MIT license](LICENSE)
