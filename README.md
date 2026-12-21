# KlannPavouk

Pavouk_Klann/
├── 01_CAD/
│   ├── 00_Reference_STEP/     # Stažené modely kupovaných dílů (SG90, ESP32, 4xAA, měnič)
│   ├── 01_Skelet/             # Řídicí Master skica kinematiky (Skelet_Klann)
│   ├── 02_Dily_Noha/          # Klika, horní/dolní vahadlo, trojúhelník, rameno nohy, čepy
│   ├── 03_Dily_Telo/          # Šasi, uchycení serv, lože pro baterie a ESP32, víko
│   ├── 04_Test_Stolice/       # Jednoduchý zkušební držák pro 1 servo + 1 nohu
│   └── 05_Sestavy/            # Podsestava Noha_Klann + hlavní Robot_Sestava
├── 02_Tisk_3D/
│   ├── 01_Prototypy/          # Exporty (STEP/STL/3MF) pro testy vůlí a 1 zkušební nohu
│   ├── 02_Final/              # Finální exporty pro tisk celého robota
│   └── 03_Slicer/             # Projektové soubory ze sliceru (např. Orca / PrusaSlicer .3mf)
├── 03_Firmware/
│   ├── Pavouk_Web/            # Hlavní kód: uvnitř musí být soubor Pavouk_Web.ino
│   └── Kalibrace_Serv/        # Testovací/sweep kód: uvnitř Kalibrace_Serv.ino
├── 04_Elektronika/            # Schéma zapojení, pinout, naměřené hodnoty STOP (us), kusovník
└── 99_Archiv/                 # Opuštěné revize a slepé uličky (radši přesunout než smazat)
