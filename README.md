basic smart lighting system designed and simulated in Tinkercad as part of a Robotics & Automation internship at CodeAlpha. The system uses a PIR motion sensor to automatically control a light based on human presence.
Components Used:
Arduino Uno
PIR Motion Sensor (HC-SR501)
LED
Capacitor (100µF electrolytic capacitor)
Working:
The PIR sensor detects motion and sends a digital signal to the Arduino Uno. When motion is detected, the Arduino turns the LED ON. After a short delay with no motion, the LED turns OFF automatically.



Here's the code.

#include <Wire.h>
#include <LiquidCrystal_I2C.h>
#include <Adafruit_NeoPixel.h>

// ---------------- CONFIG ----------------
#define PIR_PIN 2
#define LED_PIN 6
#define NUM_LEDS 24

// ⚠️ TRY 0x27 FIRST, if LCD blank change to 0x3F
LiquidCrystal_I2C lcd(0x27, 16, 2);

Adafruit_NeoPixel strip(NUM_LEDS, LED_PIN, NEO_GRB + NEO_KHZ800);

// ---------------- VARIABLES ----------------
unsigned long lastMotionTime = 0;
const unsigned long timeout = 8000;

// ---------------- SETUP ----------------
void setup() {

  pinMode(PIR_PIN, INPUT);

  // LCD INIT
  lcd.init();
  delay(100);
  lcd.backlight();

  lcd.setCursor(0, 0);
  lcd.print("Smart Home Sys");
  lcd.setCursor(0, 1);
  lcd.print("Starting...");

  // NEOPIXEL INIT
  strip.begin();
  strip.show();

  delay(2000);
  lcd.clear();
}

// ---------------- LOOP ----------------
void loop() {

  int motion = digitalRead(PIR_PIN);

  // ---------------- MOTION DETECTED ----------------
  if (motion == HIGH) {

    lastMotionTime = millis();

    lcd.setCursor(0, 0);
    lcd.print("Motion Detected ");

    lcd.setCursor(0, 1);
    lcd.print("Lights ON       ");

    lightEffect();
  }

  // ---------------- AUTO OFF ----------------
  if (millis() - lastMotionTime > timeout) {

    turnOffLights();

    lcd.setCursor(0, 0);
    lcd.print("No Motion       ");

    lcd.setCursor(0, 1);
    lcd.print("Lights OFF      ");
  }

  delay(200);
}

// ---------------- LIGHT EFFECT ----------------
void lightEffect() {

  for (int i = 0; i < NUM_LEDS; i++) {
    strip.setPixelColor(i, strip.Color(0, 150, 255)); // cool blue light
  }

  strip.show();
}

// ---------------- TURN OFF ----------------
void turnOffLights() {

  for (int i = 0; i < NUM_LEDS; i++) {
    strip.setPixelColor(i, 0);
  }

  strip.show();
}