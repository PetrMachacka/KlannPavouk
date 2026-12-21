# Pavouk – Klannův kráčející robot (ESP32)

3D tištěný kráčející pavouk využívající **Klannův mechanismus**, poháněný dvěma kontinuálními (360°) mikroservy SG90 v tankovém uspořádání (*skid-steer*) a ovládaný přes webové rozhraní na **ESP32**.

---

## Stav projektu

- [x] Oživení elektroniky na stole (ESP32 + 2× SG90 360° na laboratorním zdroji)
- [x] Webový ovladač přes Wi-Fi (tlačítka, klávesnice, regulace rychlosti)
- [x] Založení struktury projektu a Git repozitáře
- [ ] Packaging komponent a 2D Master Sketch kinematiky v SolidCraftu
- [ ] 3D tisk a mechanický test prototypu 1 nohy na testovací stolici
- [ ] Návrh finálního šasi, rozfázování a zrcadlení nohou
- [ ] Bateriové napájení (pouzdro 4× AA + Step-Up měnič MT3608) a finální montáž

---

## Hardware a zapojení

### Použité komponenty
* **Řídicí deska:** ESP32 DevKit V1 (USB-C)
* **Pohon:** 2× mikroservo TowerPro SG90 (360° kontinuální)
* **Napájení (testování na stole):** laboratorní zdroj `5,0 V` / proudový limit `1,0–1,5 A` + USB-C pro ESP32
* **Napájení (finální bateriové):**
  * pouzdro pro **4× AA** (testování se 3× AA + tištěný *dummy* článek ve 4. slotu, snadný přechod na 4× AA bez úpravy šasi)
  * **Step-Up měnič MT3608** nastavený na `5 V` pro stabilní napájení ESP32 (pin `VIN`)
  * elektrolytický kondenzátor **470–1000 µF** na napájecí větvi serv proti proudovým špičkám

### Pinout (ESP32)

| Komponenta | Signál / funkce | Pin ESP32 | Poznámka |
| :--- | :--- | :--- | :--- |
| **Levé servo (SG90)** | PWM (oranžový) | `GPIO 18` | Napájení červený `+5 V`, hnědý `GND` |
| **Pravé servo (SG90)** | PWM (oranžový) | `GPIO 19` | Napájení červený `+5 V`, hnědý `GND` |
| **Napájecí zdroj** | Společná zem | `GND` | Nutné propojit `GND` zdroje, serv i ESP32 |

> **Pozor při testování s PC:** Pokud je ESP32 připojené přes USB-C, nezapojuj kladný pól `+5 V` z laboratorního zdroje do pinu `VIN/5V` desky. Propojená musí zůstat pouze společná `GND`.

---

## Struktura repozitáře

```text
Pavouk_Klann/
├── 01_CAD/
│   ├── 00_Reference_STEP/     # Stažené modely kupovaných dílů (SG90, ESP32, 4xAA, měnič)
│   ├── 01_Skelet/             # Řídicí Master skica kinematiky (00_Skelet_Klann)
│   ├── 02_Dily_Noha/          # Ramena nohy odvozená ze skeletu
│   ├── 03_Dily_Telo/          # Šasi, držáky serv, lože pro baterie a elektroniku
│   ├── 04_Test_Stolice/       # Zkušební držák pro test 1 serva + 1 nohy
│   └── 05_Sestavy/            # Podsestava nohy a hlavní sestava robota
├── 02_Tisk_3D/
│   ├── 01_Prototypy/          # Exporty pro testy vůlí a první nohy
│   ├── 02_Final/              # Finální exporty dílů pro tisk
│   └── 03_Slicer/             # Projekty ze sliceru (.3mf)
├── 03_Firmware/
│   ├── Pavouk_Web/            # Hlavní firmware s webovým ovladačem
│   └── Kalibrace_Serv/        # Testovací / sweep sketch pro hledání STOP bodu
├── 04_Elektronika/            # Poznámky k zapojení, naměřené hodnoty STOP (us), BOM
└── 99_Archiv/                 # Starší revize a odložené varianty
```

---

## CAD a 3D tisk

* **Software:** SolidCraft (nativně na Linuxu)
* **Metodika:** Parametrický návrh **Top-Down (Master Sketch)** – délky ramen a rozteče čepů se řídí z jednoho skeletu (`00_Skelet_Klann`), ze kterého se odvozují jednotlivé díly nohy.
* **Postup ověření:** Nejprve tisk jediné nohy + testovací stolice pro kontrolu vůlí a tření, teprve poté tisk celého šasi, rozfázování klik a zrcadlení protilehlé strany.

---

## Firmware a ovládání

### Závislosti (Arduino IDE)
* Podpora desek **ESP32**
* Knihovna **`ESP32Servo`** (přes *Library Manager*)

### Spuštění
1. Otevři `03_Firmware/Pavouk_Web/Pavouk_Web.ino`.
2. Nastav přihlašovací údaje k 2,4 GHz Wi-Fi síti (`ssid`, `password`) a případně uprav statickou IP adresu.
3. Nahraj kód na ESP32 a otevři ovládací rozhraní v prohlížeči (výchozí adresa `http://10.0.0.150`).
4. Ovládání funguje dotykem / myší i klávesnicí (`WASD` nebo šipky, `Mezerník` = STOP).

### Kalibrace serv
* Pokud se servo v režimu `STOP` pomalu plíží, spusť sketch v `03_Firmware/Kalibrace_Serv/` a zapiš přesné klidové hodnoty v mikrosekundách do `STOP_LEVE` a `STOP_PRAVE` (typicky v rozmezí `1450–1550 µs`).
* Obrácený směr otáčení při jízdě dopředu lze otočit přepnutím `SMER_LEVE` / `SMER_PRAVE` mezi `1` a `-1`.

---

## Budoucí vylepšení
* Přepnutí ESP32 do režimu vlastního Wi-Fi hotspotu (`SoftAP`), aby pavouk fungoval kdekoliv bez vazby na domácí router.
* Zvážení kompaktnější varianty s **ESP-01** a Step-Down měničem na `3,3 V` po finálním odladění mechaniky.
