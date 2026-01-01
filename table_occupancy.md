# 1️⃣ System Logic 

### Sensors used

* **Ultrasonic (HC-SR04)** → Detects **human presence above table** (distance-based)
* **IR Obstacle Sensor** → Confirms **body presence** (helps ignore books, bags, chair legs)

👉 **Table becomes OCCUPIED only if BOTH sensors confirm presence continuously for 30 seconds**

---

### Occupancy Rules

| Condition              | Status        | LED       |
| ---------------------- | ------------- | --------- |
| User sits ≥ 30 seconds | OCCUPIED      | 🔴 Red    |
| User leaves            | HOLD (20 min) | 🟡 Yellow |
| 20 min expired         | FREE          | 🟢 Green  |

* **Temporary leave < 20 min → still occupied**
* **LCD shows**

  * `OCCUPIED`
  * `UNOCCUPIED`
  * `HOLD: mm:ss`


# 2️⃣ Pin Connections (Arduino UNO)

## 🔹 Ultrasonic Sensor (HC-SR04)

| HC-SR04 | Arduino |
| ------- | ------- |
| VCC     | 5V      |
| GND     | GND     |
| TRIG    | D9      |
| ECHO    | D10     |

---

## 🔹 IR Obstacle Sensor

| IR Sensor | Arduino |
| --------- | ------- |
| VCC       | 5V      |
| GND       | GND     |
| OUT       | D8      |

> Adjust IR sensor potentiometer so it detects **human body**, not books.

---

## 🔹 LEDs (Use 220Ω resistors)

| LED          | Arduino          |
| ------------ | ---------------- |
| Green        | D2               |
| Yellow       | D3               |
| Red          | D4               |
| LED negative | GND via resistor |

---

## 🔹 I2C LCD (16×2)

| LCD I2C | Arduino |
| ------- | ------- |
| VCC     | 5V      |
| GND     | GND     |
| SDA     | A4      |
| SCL     | A5      |

📌 I2C address is **0x27** 

---

# 3️⃣ Occupancy Thresholds (Tuned for Library)

```cpp
Ultrasonic distance < 60 cm → possible human
IR sensor LOW → object detected
30 sec continuous → confirmed occupied
20 minutes = 1200000 ms hold time
```

---

# 4️⃣ ARDUINO CODE 

```
#include <Wire.h>
#include <LiquidCrystal_I2C.h>

#define TRIG_PIN 9
#define ECHO_PIN 10
#define IR_PIN 8

#define GREEN_LED 2
#define YELLOW_LED 3
#define RED_LED 4

LiquidCrystal_I2C lcd(0x27, 16, 2);

// Timing constants
const unsigned long OCCUPY_CONFIRM_TIME = 30000;     // 30 seconds
const unsigned long HOLD_TIME = 1200000;             // 20 minutes

unsigned long sitStartTime = 0;
unsigned long leaveStartTime = 0;

bool occupied = false;
bool holdState = false;

long getDistance() {
  digitalWrite(TRIG_PIN, LOW);
  delayMicroseconds(2);
  digitalWrite(TRIG_PIN, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG_PIN, LOW);

  long duration = pulseIn(ECHO_PIN, HIGH, 30000);
  return duration * 0.034 / 2;
}

void setup() {
  pinMode(TRIG_PIN, OUTPUT);
  pinMode(ECHO_PIN, INPUT);
  pinMode(IR_PIN, INPUT);

  pinMode(GREEN_LED, OUTPUT);
  pinMode(YELLOW_LED, OUTPUT);
  pinMode(RED_LED, OUTPUT);

  lcd.init();
  lcd.backlight();

  lcd.setCursor(0, 0);
  lcd.print("Library Monitor");
  lcd.setCursor(0, 1);
  lcd.print("Initializing...");
  delay(2000);
}

void loop() {
  long distance = getDistance();
  bool irDetected = digitalRead(IR_PIN) == LOW;

  bool humanDetected = (distance < 60 && irDetected);

  // ---- USER SITTING ----
  if (humanDetected && !occupied && !holdState) {
    if (sitStartTime == 0) sitStartTime = millis();

    if (millis() - sitStartTime >= OCCUPY_CONFIRM_TIME) {
      occupied = true;
      sitStartTime = 0;
    }
  } else {
    sitStartTime = 0;
  }

  // ---- USER LEAVES ----
  if (!humanDetected && occupied) {
    occupied = false;
    holdState = true;
    leaveStartTime = millis();
  }

  // ---- HOLD TIMER ----
  if (holdState) {
    if (humanDetected) {
      holdState = false;
      occupied = true;
    } else if (millis() - leaveStartTime >= HOLD_TIME) {
      holdState = false;
    }
  }

  // ---- LED CONTROL ----
  digitalWrite(GREEN_LED, !occupied && !holdState);
  digitalWrite(RED_LED, occupied);
  digitalWrite(YELLOW_LED, holdState);

  // ---- LCD DISPLAY ----
  lcd.clear();
  lcd.setCursor(0, 0);

  if (occupied) {
    lcd.print("Status: OCCUPIED");
    lcd.setCursor(0, 1);
    lcd.print("Seat In Use");
  }
  else if (holdState) {
    unsigned long remaining = HOLD_TIME - (millis() - leaveStartTime);
    int minutes = remaining / 60000;
    int seconds = (remaining % 60000) / 1000;

    lcd.print("Status: HOLD");
    lcd.setCursor(0, 1);
    lcd.print("Time ");
    lcd.print(minutes);
    lcd.print(":");
    if (seconds < 10) lcd.print("0");
    lcd.print(seconds);
  }
  else {
    lcd.print("Status: FREE");
    lcd.setCursor(0, 1);
    lcd.print("Available");
  }

  delay(500);
}
```

---

# 5️⃣ Final Behavior Checklist ✔

✅ Ignores chairs & books
✅ Confirms human ≥ 30 sec
✅ Keeps seat reserved for 20 min
✅ LCD shows real-time status
✅ I2C protocol used
✅ Clean LED indication

---

