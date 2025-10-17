int sensorPin = A0;      // Moisture sensor pin
int pumpPin = 7;         // Relay/pump control pin
int threshold = 400;     // Set moisture threshold

void setup() {
  pinMode(pumpPin, OUTPUT);
  digitalWrite(pumpPin, LOW);
  Serial.begin(9600);
}

void loop() {
  int moisture = analogRead(sensorPin);
  Serial.print("Moisture Level: ");
  Serial.println(moisture);

  if (moisture < threshold) {
    digitalWrite(pumpPin, HIGH);  // Turn pump ON
    Serial.println("Pump ON");
  } else {
    digitalWrite(pumpPin, LOW);   // Turn pump OFF
    Serial.println("Pump OFF");
  }

  delay(2000);  // Wait 2 seconds
}
