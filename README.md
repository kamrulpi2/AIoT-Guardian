# HomeSphere AIoT Guardian
Smart Home Safety, Automated Pet & Fish Care, and Smart Agriculture System

<p align="center">
  <img src="docs/collage.png" alt="HomeSphere AIoT Guardian Collage" width="100%" />
</p>

## Gallery & System Views

<table>
  <tr>
    <td width="50%" align="center">
      <a href="https://github.com/user-attachments/assets/7a61b5c3-2e8a-4708-a940-0283b05f39dc">
        <img src="https://github.com/user-attachments/assets/7a61b5c3-2e8a-4708-a940-0283b05f39dc" alt="Project Model AI Photo" />
      </a>
      <br /><sub><b>01 // Front View (Model)</b></sub>
    </td>
    <td width="50%" align="center">
      <a href="https://github.com/user-attachments/assets/815d1556-06ee-4c57-97aa-087dbcefef73">
        <img src="https://github.com/user-attachments/assets/815d1556-06ee-4c57-97aa-087dbcefef73" alt="Hardware Setup" />
      </a>
      <br /><sub><b>02 // Rear Electronics &amp; Storage</b></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <a href="https://github.com/user-attachments/assets/63dcbd80-c90c-4c61-8c33-964816ba8428">
        <img src="https://github.com/user-attachments/assets/63dcbd80-c90c-4c61-8c33-964816ba8428" alt="Fire Alert Time" />
      </a>
      <br /><sub><b>03 // Fire Alert Dashboard</b></sub>
    </td>
    <td width="50%" align="center">
      <a href="https://github.com/user-attachments/assets/c9a2616a-eb25-4a09-a8b9-ecfe4c876047">
        <img src="https://github.com/user-attachments/assets/c9a2616a-eb25-4a09-a8b9-ecfe4c876047" alt="Fritzing Circuit Diagram" />
      </a>
      <br /><sub><b>04 // Fritzing Circuit Diagram</b></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <a href="https://github.com/user-attachments/assets/e36a799b-5b42-4827-ba0a-1d3bda066d1b">
        <img src="https://github.com/user-attachments/assets/e36a799b-5b42-4827-ba0a-1d3bda066d1b" alt="Generated View 1" />
      </a>
      <br /><sub><b>05 // System View A</b></sub>
    </td>
    <td width="50%" align="center">
      <a href="https://github.com/user-attachments/assets/7a6fa56c-6900-4e99-96a1-7ac60e5d0f30">
        <img src="https://github.com/user-attachments/assets/7a6fa56c-6900-4e99-96a1-7ac60e5d0f30" alt="Generated View 2" />
      </a>
      <br /><sub><b>06 // System View B</b></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <a href="https://github.com/user-attachments/assets/6d797dd1-ec55-455d-ad61-5c3af8eb28f9">
        <img src="https://github.com/user-attachments/assets/6d797dd1-ec55-455d-ad61-5c3af8eb28f9" alt="Generated View 3" />
      </a>
      <br /><sub><b>07 // System View C</b></sub>
    </td>
    <td width="50%" align="center">
      <a href="https://github.com/user-attachments/assets/b30b67f4-e4ad-49de-8020-f66572cb0e4a">
        <img src="https://github.com/user-attachments/assets/b30b67f4-e4ad-49de-8020-f66572cb0e4a" alt="Display Data" />
      </a>
      <br /><sub><b>08 // Display Telemetry</b></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <a href="https://github.com/user-attachments/assets/fb2ed707-ec4c-4022-9928-a262a9825c54">
        <img src="https://github.com/user-attachments/assets/fb2ed707-ec4c-4022-9928-a262a9825c54" alt="Fire Alert Screen" />
      </a>
      <br /><sub><b>09 // Fire Alert Status</b></sub>
    </td>
    <td width="50%" align="center">
      <a href="https://github.com/user-attachments/assets/c2b51cbc-d999-4ae0-8c07-c5ca3b7c3ad6">
        <img src="https://github.com/user-attachments/assets/c2b51cbc-d999-4ae0-8c07-c5ca3b7c3ad6" alt="Mobile Dashboard 1" />
      </a>
      <br /><sub><b>10 // Mobile Dashboard 1</b></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <a href="https://github.com/user-attachments/assets/c8c16fe2-b3f6-4916-b77e-ab7ab942951a">
        <img src="https://github.com/user-attachments/assets/c8c16fe2-b3f6-4916-b77e-ab7ab942951a" alt="Mobile Dashboard 2" />
      </a>
      <br /><sub><b>11 // Mobile Dashboard 2</b></sub>
    </td>
    <td width="50%" align="center">
      <a href="https://github.com/user-attachments/assets/6eee16ba-1d58-4cd6-ab0b-b69a5e6aab82">
        <img src="https://github.com/user-attachments/assets/6eee16ba-1d58-4cd6-ab0b-b69a5e6aab82" alt="Mobile Dashboard 3" />
      </a>
      <br /><sub><b>12 // Mobile Dashboard 3</b></sub>
    </td>
  </tr>
</table>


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
