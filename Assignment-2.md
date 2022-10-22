## We will start by using the example provided in the link provided:
```
https://github.com/venki666/CpE476_demos/tree/master/2022/robot-firmwares/colins_test
```
## Colins test
This test uses different components to the ones provided by the professor. In order to make it work some changes are required.

### Changes made:
#### First I started by deleting all the files related to motor.h since we are not using the same motors or motors drivers
This files are inside the include and src folders.

#### Colin.h file
This file contains contains values and pin numbers used.
##### Changes made are:
We need to know the numbers of ticks from our encoder and change the values to the correct ones also the wheel circumference and distance of the wheels. The code looks as follow:
```

#ifndef Colin_h
#define Colin_h

#define RH_PWM 15 // PWM pin for right hand motor
#define RH_DIR1 16 // direction control for right hand motor BIN1 pin on motor controller
#define RH_DIR2 17 // direction control for right hand motor BIN2 pin on motor controller

#define LH_PWM 14 // PWM pin for left hand motor
#define LH_DIR1 20 // direction control for right hand motor AIN1 pin on motor controller
#define LH_DIR2 21 // direction control for left hand motor AIN2 pin on motor controller

// gain values for PID motor control
const double kP = 0.028, kI = 0.001, kD = 0.0006;

// delta T for speed calculation and PID adjustment
const long deltaT = 50000;

const int ticksPerRev = 22641, wheelCirc = 204, wheelDist = 146;

// pins for the encoder inputs
#define RH_ENCODER_A 7 
#define RH_ENCODER_B 8
#define LH_ENCODER_A 5
#define LH_ENCODER_B 6

#endif
```

#### SpeedControl files
For the next couple of files there is a header file in the include folder and a .cpp file in the scr.
##### Changes made are:
We need to include our motor driver header file with:
```
#include "Grove_Motor_Driver_TB6612FNG.h"
```
We also need to remove:
```
#include "Motor.h"
```
The changes to SpeedControl.cpp are to change the parameter of some of the function to MotorDrive and add parameters to know which motor channel we want to change the outputs. This cahnges need to be made also to the header file. The code is as follow:
```

#include"Arduino.h"
#include"SpeedControl.h"
#include "Grove_Motor_Driver_TB6612FNG.h"
#include<Encoder.h>

#define DEFAULT_MIN_SPEED 60
const double defaultGain = 1.0;

// accepts a pointer to a Motor and a pointer to an Encoder as parameters
// sets gains to 1.0 and minimum speed to 60 by default
SpeedControl::SpeedControl(MotorDriver *motor, Encoder *encoder)
{	
	_encoder = encoder;
	_motor = motor;
	_iTerm = 0;
	_pwm = 0;
	_lastSpeed = 0;

	_kP = defaultGain;
	_kI = defaultGain;
	_kD = defaultGain;

	_setPoint = 0; // in degrees/second
	_minSpeed = DEFAULT_MIN_SPEED;
}

// accepts three doubles as parameters
//   kP - the proportional gain
//   kI - the integral gain
//   kD - the derivative gain
// sets the PID gains to the given values
void SpeedControl::setGains(double kP, double kI, double kD)
{
	_kP = kP;
	_kI = kI;
	_kD = kD;
}

// accepts an int as a parameter
// sets the min speed to the given value
void SpeedControl::setMinSpeed(int minSpeed)
{
	_minSpeed = minSpeed;
}

// accepts an int, speed in degrees/second, as a parameter
// changes the set point to the abs(speed) if abs(speed) is
// above the min speed
// changes the set point to the min speed if abs(speed) is
// between min speed and 0
// sets motor direction to backward if speed is negative
// sets motor direction to freewheel if speed is 0
void SpeedControl::setSpeed(int speed, motor_channel_type_t CH)
{
	if (speed < 0)
	{
		_motor->dcMotorBrake(CH);
		speed *= -1;
	}
	else if (speed > 0)
	{
		_motor->dcMotorRun(CH, speed);
	}
	if (speed == 0)
	{
		_motor->dcMotorStop(CH);
	}
	if (speed < _minSpeed && speed > 0)
		speed = _minSpeed;
	_setPoint = speed;
}

// returns the distance rotated by the motor's output shaft in degrees
// since the last call to getDistance()
int SpeedControl::getDistance()
{
	return _encoder->getDistance();
}

// adjusts motor's PWM level to correct for any error between the
// set point and the actual speed of the motor's output shaft
// MUST be called regularly on the same deltaT used to calculate
// motor speed in the Encoder object
void SpeedControl::adjustPWM(motor_channel_type_t CH)
{
	int speed = _encoder->getSpeed(); // motor control returns vector speed
	if (speed < 0) speed *= -1;  // convert speed to scalar
	int error = _setPoint - speed;
	_iTerm += (_kI * (double)error);
	double dInput = speed - _lastSpeed;
	int adjustment = (_kP * (double)error) + _iTerm - (_kD * dInput);
	_pwm += adjustment;
	constrainPWM();
	_motor->dcMotorRun(CH,_pwm);
	_lastSpeed = speed;
}

void SpeedControl::constrainPWM()
{
	if (_pwm > 255) _pwm = 255;
	else if (_pwm < 0) _pwm = 0;
}
```
#### Position Control Files
Most of the changes to this files are similar to those made on the previous file. Here is the code:
```
#include"Arduino.h"
#include<PositionControl.h>
#include<SpeedControl.h>

const double defaultKP = 2.0;

PositionControl::PositionControl(SpeedControl *speedControl)
{
	_speedControl = speedControl;
	_distance = 0;
	_kP = defaultKP;
	_positioning = false;
	_error = 0;
	_speed = 0;
}

void PositionControl::setKP(double kP) 
{
	_kP = kP;
}

void PositionControl::setSpeed(int speed, motor_channel_type_t CH)
{
	_speedControl->setSpeed(speed,CH);
	_speed = speed;
}

// rotates motor by the specified number of degrees at the 
// specified speed
void PositionControl::rotate(int degrees, int speed)
{
	if (!_positioning)
	{
		if (degrees < 0 && speed > 0) 
		{
			speed *= -1;
		}
		else if (speed < 0 && degrees > 0)
		{
			degrees *= -1;
		}
		else if (speed < 0 && degrees < 0)
		{
			degrees *= -1;
			speed *= -1;
		}
		_distance += _speedControl->getDistance();
		_error = degrees;
		_speed = speed;
		_positioning = true;
	}
}

void PositionControl::adjustPWM(motor_channel_type_t CH)
{
	int thisDistance = _speedControl->getDistance();
	_distance += thisDistance;
	if (_positioning)
	{
		_error -= thisDistance;

		int newSpeed = (double)_error * _kP;
		constrainSpeed(newSpeed);
		if (_error < 2 && _error > -2)
		{
			_positioning = false;
			_speed = 0;
			newSpeed = 0;
			_error = 0;
		}
		_speedControl->setSpeed(newSpeed, CH);
	}
	_speedControl->adjustPWM(CH);
}

// doesn't return correct distance
int PositionControl::getDistance()
{
	int tempDistance = _distance;
	_distance = 0;
	return tempDistance;
}

void PositionControl::constrainSpeed(int &newSpeed)
{
	if (abs(_speed) < abs(newSpeed)) newSpeed = _speed;
}
```
#### Differential Drive
On this files we also need to change some of the parameters of fucntions since we need to add which channel we want to apply the values to. Here is the code:
```

#include"Arduino.h"
#include<PositionControl.h>
#include<DifferentialDrive.h>
#include<math.h>

const double pi = 3.141592;

DifferentialDrive::DifferentialDrive(PositionControl *lhWheel, 
								 PositionControl *rhWheel,
				 				 int wheelCirc, int wheelDistance)
{
	_leftWheel = lhWheel;
	_rightWheel = rhWheel;
	_wheelCirc = wheelCirc;
	_wheelDistance = wheelDistance;
	_xPosition = 0.0;
	_yPosition = 0.0;
	_theta = 0.0;	
	_degreesPerMillimeter = 360.0 / (double)wheelCirc;
}

void DifferentialDrive::drive(int translational, double angular)
{
	int leftSpeed, rightSpeed;
	findSpeeds(translational, angular, leftSpeed, rightSpeed);

	_leftWheel->setSpeed(leftSpeed, MOTOR_CHA);
	_rightWheel->setSpeed(rightSpeed, MOTOR_CHB);
}

void DifferentialDrive::drive(int translational, double angular, int distance)
{
	int leftSpeed, rightSpeed;
	findSpeeds(translational, angular, leftSpeed, rightSpeed);

	double radius = (double)translational / angular;
	double phi = (double)distance / (double)radius;
	int distanceDiff = phi * ((doubl// DifferentialDrive
// by Andrew Kramer

// This class is completely untested!!!

#include"Arduino.h"
#include<PositionControl.h>
#include<DifferentialDrive.h>
#include<math.h>

const double pi = 3.141592;

DifferentialDrive::DifferentialDrive(PositionControl *lhWheel, 
								 PositionControl *rhWheel,
				 				 int wheelCirc, int wheelDistance)
{
	_leftWheel = lhWheel;
	_rightWheel = rhWheel;
	_wheelCirc = wheelCirc;
	_wheelDistance = wheelDistance;
	_xPosition = 0.0;
	_yPosition = 0.0;
	_theta = 0.0;	
	_degreesPerMillimeter = 360.0 / (double)wheelCirc;
}

void DifferentialDrive::drive(int translational, double angular)
{
	int leftSpeed, rightSpeed;
	findSpeeds(translational, angular, leftSpeed, rightSpeed);

	_leftWheel->setSpeed(leftSpeed, MOTOR_CHA);
	_rightWheel->setSpeed(rightSpeed, MOTOR_CHB);
}

void DifferentialDrive::drive(int translational, double angular, int distance)
{
	int leftSpeed, rightSpeed;
	findSpeeds(translational, angular, leftSpeed, rightSpeed);

	double radius = (double)translational / angular;
	double phi = (double)distance / (double)radius;
	int distanceDiff = phi * ((double)_wheelDistance / 2.0);
	int leftDistance = distance - distanceDiff;
	int rightDistance = distance + distanceDiff;

	int leftDegrees = leftDistance * _degreesPerMillimeter;
	int rightDegrees = rightDistance * _degreesPerMillimeter;

	_leftWheel->rotate(leftDegrees, leftSpeed);
	_rightWheel->rotate(rightDegrees, rightSpeed);
}

// finds wheel speed required to give the bot a specified angular and
// translational velocity
// positive angular will make the bot turn left
// negative angular will make the bot turn right
void DifferentialDrive::findSpeeds(int translational, double angular, 
									int &leftSpeed, int &rightSpeed)
{
	// calculate speed differential
	int speedDifferential = angular * ((double)_wheelDistance / 2.0);

	// calculate tangential speeds for left and right wheels;
	int leftTangential = translational - speedDifferential;
	int rightTangential = translational + speedDifferential;

	// calculate angular speeds for left and right wheels
	leftSpeed = (double)leftTangential * _degreesPerMillimeter;
	rightSpeed = (double)rightTangential * _degreesPerMillimeter;
}

void DifferentialDrive::getPosition(double &x, double &y, double &theta)
{
	x = _xPosition;
	y = _yPosition;
	theta = _theta;
}

void DifferentialDrive::update()
{
	sei();
	_leftWheel->adjustPWM(MOTOR_CHA);
	_rightWheel->adjustPWM(MOTOR_CHB);
	updatePosition();
}

// seems to be working but not thoroughly tested
void DifferentialDrive::updatePosition()
{
	double leftDegrees = _leftWheel->getDistance();
	double rightDegrees = _rightWheel->getDistance();
	double dLeft = leftDegrees / _degreesPerMillimeter;
	double dRight = rightDegrees / _degreesPerMillimeter;
	double dCenter = (dLeft + dRight) / 2.0;
	double phi = (dRight - dLeft) / (double)_wheelDistance;
	_theta += phi;
	if (_theta > 2.0 * pi) _theta -= 2.0 * pi;
	if (_theta < 0.0) _theta += 2.0 * pi;
	_xPosition += dCenter * cos(_theta);
	_yPosition += dCenter * sin(_theta);
}

void DifferentialDrive::resetPosition()
{
	_xPosition = 0;
	_yPosition = 0;
	_theta = 0.0;
}

e)_wheelDistance / 2.0);
	int leftDistance = distance - distanceDiff;
	int rightDistance = distance + distanceDiff;

	int leftDegrees = leftDistance * _degreesPerMillimeter;
	int rightDegrees = rightDistance * _degreesPerMillimeter;

	_leftWheel->rotate(leftDegrees, leftSpeed);
	_rightWheel->rotate(rightDegrees, rightSpeed);
}

// finds wheel speed required to give the bot a specified angular and
// translational velocity
// positive angular will make the bot turn left
// negative angular will make the bot turn right
void DifferentialDrive::findSpeeds(int translational, double angular, 
									int &leftSpeed, int &rightSpeed)
{
	// calculate speed differential
	int speedDifferential = angular * ((double)_wheelDistance / 2.0);

	// calculate tangential speeds for left and right wheels;
	int leftTangential = translational - speedDifferential;
	int rightTangential = translational + speedDifferential;

	// calculate angular speeds for left and right wheels
	leftSpeed = (double)leftTangential * _degreesPerMillimeter;
	rightSpeed = (double)rightTangential * _degreesPerMillimeter;
}

void DifferentialDrive::getPosition(double &x, double &y, double &theta)
{
	x = _xPosition;
	y = _yPosition;
	theta = _theta;
}

void DifferentialDrive::update()
{
	sei();
	_leftWheel->adjustPWM(MOTOR_CHA);
	_rightWheel->adjustPWM(MOTOR_CHB);
	updatePosition();
}

// seems to be working but not thoroughly tested
void DifferentialDrive::updatePosition()
{
	double leftDegrees = _leftWheel->getDistance();
	double rightDegrees = _rightWheel->getDistance();
	double dLeft = leftDegrees / _degreesPerMillimeter;
	double dRight = rightDegrees / _degreesPerMillimeter;
	double dCenter = (dLeft + dRight) / 2.0;
	double phi = (dRight - dLeft) / (double)_wheelDistance;
	_theta += phi;
	if (_theta > 2.0 * pi) _theta -= 2.0 * pi;
	if (_theta < 0.0) _theta += 2.0 * pi;
	_xPosition += dCenter * cos(_theta);
	_yPosition += dCenter * sin(_theta);
}

void DifferentialDrive::resetPosition()
{
	_xPosition = 0;
	_yPosition = 0;
	_theta = 0.0;
}
```
#### Main file
The changes to this file are things like changing motor type to MotorDriver type. Here is the code:
```
#include <DifferentialDrive.h>
#include <Colin.h>
#include <TimerOne.h>
#include <Wire.h>

#define SONAR_ADDRESS        0x4 // address of the sonar controller on the I2C bus
#define OWN_ADDRESS          0x6 // this controller's own I2C address
#define NUM_SONAR              8
#define SONAR_PER_CONTROLLER   8
#define NUM_CONTROLLERS        1
#define LED_PIN                13

int sonarDistances[NUM_SONAR]; // array of ping times from sonar sensors
const uint8_t trig = 1; // meaningless value to trigger update
const uint8_t sonarArrayRadius = 175; // in microseconds
const double speedOfSound = 0.0343; // in cm/microsecond

MotorDriver motor;
Encoder rhEncoder(RH_ENCODER_A, RH_ENCODER_B, deltaT, ticksPerRev);
SpeedControl rhSpeedControl(&motor, &rhEncoder);
PositionControl rhPosition(&rhSpeedControl);

Encoder lhEncoder(LH_ENCODER_A, LH_ENCODER_B, deltaT, ticksPerRev);
SpeedControl lhSpeedControl(&motor, &lhEncoder);
PositionControl lhPosition(&lhSpeedControl);

DifferentialDrive colin(&lhPosition, &rhPosition, 
                        wheelCirc, wheelDist);

double x, y; 
double theta;
unsigned long lastCommandTime, currentTime;

int translational; // current translational speed in cm/s
double angular; // current angular velocity in rad/s 




// updates the left hand encoder when a left hand encoder event is triggered
void readLHEncoder()
{
  lhEncoder.updateCount();
}

// updates the right hand encoder when a right hand encoder event is triggered
void readRHEncoder()
{
  rhEncoder.updateCount();
}

// updates colin's position and motor speeds
// should be run every 50ms using a timer interrupt
void adjust()
{
  colin.update();
}

void setup() {
  Serial.begin(9600); // start serial with Raspberry Pi
  Serial.setTimeout(100); 
  
  // blink LED to signal startup
  pinMode(LED_PIN, OUTPUT);
  for (int i = 0; i < 5; i++)
  {
    digitalWrite(LED_PIN, HIGH);
    delay(200);
    digitalWrite(LED_PIN, LOW);
    delay(200);
  }
  
  // start timer and hardware interrupts
  Timer1.initialize(deltaT);
  Timer1.attachInterrupt(adjust);
  attachInterrupt(0, readLHEncoder, CHANGE);
  attachInterrupt(1, readRHEncoder, CHANGE);

  // set PID gains for each motor
  rhSpeedControl.setGains(kP, kI, kD);
  lhSpeedControl.setGains(kP, kI, kD);

  lastCommandTime = millis();
  currentTime = millis();
  translational = 0;
  angular = 0.0;
}


void loop() 
{ 
  currentTime = millis();
  
  // stop colin if a command packet has not been received for 1 second
  if (currentTime - lastCommandTime > 1000)
  {
    lastCommandTime = millis();
    colin.drive(2, 0.0);
  }
}
```




