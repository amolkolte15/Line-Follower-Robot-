// IR Sensors
const int leftSensor = 12;
const int rightSensor = 13;

// Motor Driver Pins
const int ENA = 3;
const int IN1 = 5;
const int IN2 = 6;
const int IN3 = 9;
const int IN4 = 10;
const int ENB = 11;

// Speeds
const int forwardSpeed = 90;
const int turnSpeed = 220;

void setup()
{
  pinMode(leftSensor, INPUT);
  pinMode(rightSensor, INPUT);

  pinMode(ENA, OUTPUT);
  pinMode(IN1, OUTPUT);
  pinMode(IN2, OUTPUT);

  pinMode(ENB, OUTPUT);
  pinMode(IN3, OUTPUT);
  pinMode(IN4, OUTPUT);

  // Wait 5 seconds before starting
  delay(5000);
}

void loop()
{
  int left = digitalRead(leftSensor);
  int right = digitalRead(rightSensor);

  // Sensor values:
  // White  = 0 0
  // Left black  = 0 1
  // Right black = 1 0

  if (left == 0 && right == 0)
  {
    forward();
  }
  else if (left == 0 && right == 1)
  {
    turnLeft();
  }
  else if (left == 1 && right == 0)
  {
    turnRight();
  }
  else
  {
    stopMotors();
  }

  delay(1);
}

// Forward
void forward()
{
  analogWrite(ENA, forwardSpeed);
  analogWrite(ENB, forwardSpeed);

  digitalWrite(IN1, HIGH);
  digitalWrite(IN2, LOW);

  digitalWrite(IN3, HIGH);
  digitalWrite(IN4, LOW);
}

// Pivot Left
void turnLeft()
{
  analogWrite(ENA, turnSpeed);
  analogWrite(ENB, turnSpeed);

  digitalWrite(IN1, LOW);
  digitalWrite(IN2, HIGH);   // Left motor reverse

  digitalWrite(IN3, HIGH);
  digitalWrite(IN4, LOW);    // Right motor forward
}

// Pivot Right
void turnRight()
{
  analogWrite(ENA, turnSpeed);
  analogWrite(ENB, turnSpeed);

  digitalWrite(IN1, HIGH);
  digitalWrite(IN2, LOW);    // Left motor forward

  digitalWrite(IN3, LOW);
  digitalWrite(IN4, HIGH);   // Right motor reverse
}

// Stop
void stopMotors()
{
  analogWrite(ENA, 0);
  analogWrite(ENB, 0);

  digitalWrite(IN1, LOW);
  digitalWrite(IN2, LOW);

  digitalWrite(IN3, LOW);
  digitalWrite(IN4, LOW);
}
