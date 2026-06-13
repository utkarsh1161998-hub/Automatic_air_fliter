// Pin Definitions
const int airSensorPin = A0;  // Analog pin connected to the gas/dust sensor
const int relayPin = 3;       // Digital pin connected to the Relay Module
const int greenLed = 5;       // LED indicating clean air
const int redLed = 6;         // LED indicating fan is running / dirty air

// Threshold Calibration
// Adjust this value based on your room's baseline clean air reading.
const int airQualityThreshold = 350; 

void setup() {
  // Initialize Serial Monitor for debugging and calibration
  Serial.begin(9600);

  // Set pin modes
  pinMode(relayPin, OUTPUT);
  pinMode(greenLed, OUTPUT);
  pinMode(redLed, OUTPUT);

  // Start with the fan OFF (Most relays are active LOW, so HIGH = OFF)
  digitalWrite(relayPin, HIGH); 
  
  // Visual check that LEDs work
  digitalWrite(greenLed, HIGH);
  digitalWrite(redLed, HIGH);
  delay(1000);
  digitalWrite(greenLed, LOW);
  digitalWrite(redLed, LOW);
}

void loop() {
  // Read the analog value from the air quality sensor
  int airQualityValue = analogRead(airSensorPin);

  // Print the value to the Serial Monitor
  Serial.print("Air Quality Metric: ");
  Serial.println(airQualityValue);

  // Check if air quality is worse than the threshold
  if (airQualityValue > airQualityThreshold) {
    // Air is dirty -> Turn ON the filter fan
    digitalWrite(relayPin, LOW);   // Activates the relay (turns fan ON)
    digitalWrite(redLed, HIGH);    // Red LED ON
    digitalWrite(greenLed, LOW);   // Green LED OFF
    Serial.println("ALERT: Poor Air Quality! Filter Fan is ON.");
  } 
  else {
    // Air is clean -> Turn OFF the filter fan
    digitalWrite(relayPin, HIGH);  // Deactivates the relay (turns fan OFF)
    digitalWrite(greenLed, HIGH);  // Green LED ON
    digitalWrite(redLed, LOW);     // Red LED OFF
    Serial.println("SAFE: Air Quality is good. Filter Fan is OFF.");
  }

  // Wait 2 seconds before checking the air quality again
  delay(2000);
}
