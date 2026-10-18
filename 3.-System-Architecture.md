## 3. Функциональная схема

### 3.1. Сигнальные связи

```mermaid
flowchart LR
    SOIL["Seeed Grove 101020614<br/>Датчик влажности почвы"] -->|"ADC"| MCU["ESP32-C3-MINI-1-N4X<br/>Wi-Fi / BLE"]
    AIR["Sensirion SHT40<br/>Датчик влажности воздуха"] -->|"I²C"| MCU
    LEVEL["XKC-Y25-V<br/>Датчик уровня воды"] -->|"Цифровой вход GPIO"| MCU
    USER["Пользователь"] <-->|"Wi-Fi / BLE"| MCU

    MCU -->|"Цифровой выход GPIO"| QP["AO3400A<br/>N-MOSFET помпы"]
    QP -.->|"Управляет питанием"| PUMP["JIHPUMP WX1/ZL<br/>Помпа 5 В"]

    MCU -->|"Цифровой выход GPIO "| QL["AO3400A<br/>N-MOSFET лампы"]
    QL -.->|"Управляет питанием"| LAMP["Разъём внешней<br/>LED-лампы 5 В"]

    MCU -->|"UART"| MIST["BM52D5021-1<br/>Ультразвуковой увлажнитель"]

    classDef control fill:#e9f2ff,stroke:#3164a0,color:#173b63
```

### 3.2. Питание

```mermaid
flowchart TD
    USB["USB-C<br/>5 В"]
    PROT["Входная защита<br/>и фильтрация"]
    V5["Шина +5 В"]
    DC["AP63203WU-7<br/>DC-DC 5 → 3,3 В"]
    V33["Шина +3,3 В"]

    MCU["ESP32-C3-MINI-1-N4"]
    AIR["SHT40-AD1B-R2<br/>Влажность воздуха"]
    SOIL["Seeed 101020614<br/>Влажность почвы"]

    LEVEL["XKC-Y25-V<br/>Уровень воды"]
    MIST["BM52D5021-1<br/>Увлажнитель"]
    PUMP["JIHPUMP WX1/ZL<br/>Помпа"]
    LAMP["Разъём внешней лампы"]

    NMOS1["AO3400A<br/>N-MOSFET помпы"]
    NMOS2["AO3400A<br/>N-MOSFET лампы"]
    GND["GND"]

    USB --> PROT
    PROT --> V5
    V5 --> DC
    DC --> V33

    V33 --> MCU
    V33 --> AIR
    V33 --> SOIL
    V33 --> MIST

    V5 --> MIST
    V5 --> LEVEL
    V5 --> PUMP
    V5 --> LAMP

    PUMP --> NMOS1
    NMOS1 --> GND
    LAMP --> NMOS2
    NMOS2 --> GND

    USB --> GND
    PROT --> GND
    DC --> GND
    MCU --> GND
    AIR --> GND
    SOIL --> GND
    LEVEL --> GND
    MIST --> GND

    linkStyle 0,1,2,3,4,5,6,7,8,9,10,11 stroke:#e03131,stroke-width:2.5px
    linkStyle 12,13,14,15,16,17,18,19,20,21,22,23 stroke:#000000,stroke-width:2px

    classDef power fill:#ffebeb,stroke:#e03131,color:#8b1111
    classDef ground fill:#eeeeee,stroke:#000000,color:#000000
    class V5,V33 power
    class GND ground
```

**Условные обозначения:** красные линии — цепи положительного питания (+5 В и +3,3 В); чёрные линии — цепи возврата тока к GND. Транзисторы AO3400A включены в разрыв отрицательных цепей помпы и внешней лампы (Low-Side Switching).

### 3.3. Принцип работы
Пользователь настраивает сценарии через Web-интерфейс. Устройство подхватывает настройки и может работать автономно, без доступа в интернет. При низкой влажности грунта контроллер включает помпу на рассчитанное время, при снижении влажности воздуха контроллер включает ультразвуковой распылитель. Сигнал уровня воды используется как аварийная блокировка полива и увлажнения. Контроллер может включает фитолампу по таймеру.