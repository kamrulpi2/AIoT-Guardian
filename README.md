# HomeSphere AIoT Guardian
<img width="1448" height="1086" alt="Projecr_model_Ai_photo" src="https://github.com/user-attachments/assets/7a61b5c3-2e8a-4708-a940-0283b05f39dc" />
<img width="784" height="613" alt="WhatsApp Image 2026-12-25 at 12 43 38 AM" src="https://github.com/user-attachments/assets/815d1556-06ee-4c57-97aa-087dbcefef73" />
<img width="1915" height="910" alt="Fire_Alart_time" src="https://github.com/user-attachments/assets/63dcbd80-c90c-4c61-8c33-964816ba8428" />



<p align="center">
  <img src="docs/collage.png" alt="HomeSphere AIoT Guardian Overview Collage" width="100%" />
  <img width="864" height="1152" alt="Gemini_Generated_Image_229c9105b43208a0" src="https://github.com/user-attachments/assets/e36a799b-5b42-4827-ba0a-1d3bda066d1b" />
<img width="1152" height="864" alt="Gemini_Generated_Image_5ea46be95917d075" src="https://github.com/user-attachments/assets/7a6fa56c-6900-4e99-96a1-7ac60e5d0f30" />
<img width="1152" height="864" alt="Gemini_Generated_Image_5bd242d7cd3ab345" src="https://github.com/user-attachments/assets/6d797dd1-ec55-455d-ad61-5c3af8eb28f9" />

</p>

<img width="2400" height="1792" alt="Fritzing_circuit_Diagram" src="https://github.com/user-attachments/assets/c9a2616a-eb25-4a09-a8b9-ecfe4c876047" />
<img width="840" height="1600" alt="WhatsApp Image 2026-12-25 at 1 00 31 AM" src="https://github.com/user-attachments/assets/c2b51cbc-d999-4ae0-8c07-c5ca3b7c3ad6" />
<img width="850" height="1601" alt="WhatsApp Image 2026-12-25 at 1 00 31 AM (2)" src="https://github.com/user-attachments/assets/c8c16fe2-b3f6-4916-b77e-ab7ab942951a" />
<img width="824" height="1599" alt="WhatsApp Image 2026-12-25 at 1 00 31 AM (1)" src="https://github.com/user-attachments/assets/6eee16ba-1d58-4cd6-ab0b-b69a5e6aab82" />

<img width="1915" height="910" alt="Fire_Alart_time" src="https://github.com/user-attachments/assets/fb2ed707-ec4c-4022-9928-a262a9825c54" />
<img width="2400" height="1792" alt="Display_data2" src="https://github.com/user-attachments/assets/b30b67f4-e4ad-49de-8020-f66572cb0e4a" />




Smart Home Safety, Automated Pet & Fish Care, and Smart Agriculture System powered by **ESP32 DevKit V1** and **Dual-Core FreeRTOS**.

## Key Features
- **Smart Agriculture (Pump 1 + Soil Moisture):** Automatic hysteresis-based irrigation (`soilMinPct` to `soilMaxPct`) with manual override.
- **Pet Care (Servo 1 + Pump 2):** Day-of-week scheduling, dry food servo dispensing (`75° -> 20° -> 75°`), and timed water pumping.
- **Fish Feeder (Servo 2):** Scheduled and instant fish feeding for the mini aquarium.
- **Environmental & Fire Safety:** DHT22 temperature/humidity monitoring and active-LOW IR flame detection with buzzer & web whistle alarm.
- **Local 16x4 I2C LCD UI:** Flicker-free 3-page rotating status display (auto-detects `0x27` / `0x3F`).
- **Web Dashboard:** Responsive HTML5/CSS3/JS control panel hosted directly by the ESP32 (`http://<device-ip>/`).
- **Persistent Storage:** All schedules and thresholds are stored in ESP32 NVS Flash via `Preferences.h`.

## Repository Structure
```text
HomeSphere-AIoT-Guardian/
├── firmware/
│   ├── platformio.ini
│   └── src/
│       └── main.ino
├── hardware/
│   ├── pin_mapping.md
│   └── bom_roboticsbd.csv
├── docs/
│   └── architecture.md
├── .gitignore
├── LICENSE
└── README.md
```

## Pin Mapping
| GPIO | Function | Notes |
| --- | --- | --- |
| 4 | DHT22 Data | Temperature & humidity |
| 17 | Flame Sensor DO | Active LOW (`INPUT_PULLUP`) |
| 18 | Servo 1 (Pet Feeder) | `75°` home / `20°` feed |
| 19 | Servo 2 (Fish Feeder) | `75°` home / `20°` feed |
| 21 | I2C SDA | RTC (DS3231/DS1307) & 16x4 LCD |
| 22 | I2C SCL | RTC (DS3231/DS1307) & 16x4 LCD |
| 25 | Buzzer | Active 5V fire alarm |
| 32 | Relay IN1 (Pump 1) | Active LOW plant irrigation |
| 33 | Relay IN2 (Pump 2) | Active LOW pet water pump |
| 34 | Soil Moisture AO | 12-bit ADC input |

## License
MIT License. See [LICENSE](LICENSE).
