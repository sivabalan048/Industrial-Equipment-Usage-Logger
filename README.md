# Industrial-Equipment-Usage-Logger
An embedded system that monitors and records industrial machine operating hours using sensors and microcontrollers, enabling preventive maintenance scheduling and reducing downtime.
// Industrial Equipment Usage Logger
// Detects ON/OFF status via a digital pin or current sensor

#define MACHINE_PIN 2   // Input pin from machine status sensor
unsigned long runStartTime = 0;
unsigned long totalRunTime = 0;
bool machineRunning = false;

void setup() {
  pinMode(MACHINE_PIN, INPUT);  // HIGH when machine ON
  Serial.begin(9600);
  Serial.println("Industrial Equipment Usage Logger Started");
}

void loop() {
  int machineStatus = digitalRead(MACHINE_PIN);

  if (machineStatus == HIGH && !machineRunning) {
    // Machine just turned ON
    runStartTime = millis();
    machineRunning = true;
    Serial.println("Machine started...");
  }

  if (machineStatus == LOW && machineRunning) {
    // Machine just turned OFF
    unsigned long runDuration = millis() - runStartTime;
    totalRunTime += runDuration;
    machineRunning = false;
    Serial.print("Machine stopped. Run time this session: ");
    Serial.print(runDuration / 1000);
    Serial.println(" seconds");

    Serial.print("Total accumulated run time: ");
    Serial.print(totalRunTime / 1000);
    Serial.println(" seconds");
  }

  delay(500); // small delay
}
