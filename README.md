# Fully Autonomous RC Car

I built an autonomous RC car that uses an ultrasonic sensor to detect obstacles and decide where to go. The sensor is mounted on a servo motor, so the car can check the distance in different directions.

I designed the PCB, programmed the AVR microcontroller in C, and assembled the car.

## How It Works

1. The car moves forward while the path is clear.
2. When it detects an obstacle, it stops.
3. The servo turns the ultrasonic sensor right and left to measure the distance on each side.
4. The car turns toward the side with more space.
5. If both sides are blocked, the buzzer sounds and the car turns around.
6. The process repeats.

## Hardware

- AVR microcontroller: [model]
- Custom-designed PCB
- Ultrasonic sensor: [model]
- Servo motor: [model]
- Motor driver: [model]
- RC car chassis and DC motors
- Buzzer
- LCD
- Battery: [type and voltage]

## Software

The firmware is written in AVR C. I used separate drivers for GPIO, timers, interrupts, PWM, and the LCD.

The ultrasonic sensor uses timer and external interrupt callbacks to measure the echo pulse. The servo is controlled with PWM, and the motor direction is controlled through four output pins.

## Connections

The pin assignments are defined in `Autonomous_Car_Config.h`. The servo PWM output is configured on PD7 in the code.

- Ultrasonic trigger: [pin]
- Ultrasonic echo: [pin]
- Servo PWM: PD7
- Motor driver inputs: [pins]
- Buzzer: [pin]
- LCD: [pins]
- Microcontroller clock: [frequency]

## Demo Video

[Add the demo video link or repository path here.]

## Final Report

[Add the final report PDF link or repository path here.]

## Author

Abd El Rahman Sidky
