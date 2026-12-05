# Food delivery: Sequence diagramma

Jarayon: **buyurtma → to'lov → kuryer tayinlash**

## Mermaid

```mermaid
sequenceDiagram
    autonumber
    actor M as Mijoz
    participant I as Ilova
    participant B as Buyurtma xizmati
    participant T as To'lov tizimi
    participant K as Kuryer xizmati
    actor C as Kuryer
    M->>I: Taom tanlab, buyurtma beradi
    I->>B: Buyurtma yaratish
    B->>T: To'lov so'rovi
    alt To'lov muvaffaqiyatli
    T-->>B: To'lov tasdiqlandi
    B->>K: Kuryer so'rash
    loop Kuryer qabul qilguncha
    K->>C: Buyurtma taklifi
    C-->>K: Javob: qabul / rad
    end
    K-->>B: Kuryer tayinlandi
    B-->>I: Buyurtma tasdiqlandi
    I-->>M: Kuryer ma'lumoti va yetkazish vaqti
    else To'lov rad etildi
    T-->>B: To'lov xatosi
    B-->>I: Buyurtma bekor qilindi
    I-->>M: Xatolik haqida xabar
    end
```

## PlantUML

```plantuml
@startuml
autonumber
title Food delivery: buyurtma - to'lov - kuryer tayinlash
actor "Mijoz" as M
participant "Ilova" as I
participant "Buyurtma xizmati" as B
participant "To'lov tizimi" as T
participant "Kuryer xizmati" as K
actor "Kuryer" as C
M -> I : Taom tanlab, buyurtma beradi
I -> B : Buyurtma yaratish
B -> T : To'lov so'rovi
alt To'lov muvaffaqiyatli
T --> B : To'lov tasdiqlandi
B -> K : Kuryer so'rash
loop Kuryer qabul qilguncha
K -> C : Buyurtma taklifi
C --> K : Javob: qabul / rad
end
K --> B : Kuryer tayinlandi
B --> I : Buyurtma tasdiqlandi
I --> M : Kuryer ma'lumoti va yetkazish vaqti
else To'lov rad etildi
T --> B : To'lov xatosi
B --> I : Buyurtma bekor qilindi
I --> M : Xatolik haqida xabar
end
@enduml
```

![PlantUML](export/food-delivery-plantuml.png)

## Sintaksis farqlari

| Element | Mermaid | PlantUML |
|---|---|---|
| Boshlanishi / tugashi | `sequenceDiagram` | `@startuml` ... `@enduml` |
| Ishtirokchi | `participant I as Ilova` | `participant "Ilova" as I` |
| Aktyor | `actor M as Mijoz` | `actor "Mijoz" as M` |
| So'rov | `M->>I: matn` | `M -> I : matn` |
| Javob (uzuq chiziq) | `I-->>M: matn` | `I --> M : matn` |
| Raqamlash | `autonumber` | `autonumber` |
| Shartli blok | `alt` / `else` / `end` | `alt` / `else` / `end` |
| Takrorlash | `loop` / `end` | `loop` / `end` |
| Sarlavha | front matter: `title:` | `title matn` |
| Izoh (note) | `Note over I,B: matn` | `note over I, B : matn` |
| Kod ichidagi komment | `%% matn` | `' matn` |
| GitHub'da ko'rinishi | `.md` ichida avtomatik chiziladi | chizilmaydi, PNG/SVG eksport kerak |
| Fayl kengaytmasi | `.mmd` | `.puml` |

## Fayllar

| Fayl | Vazifasi |
|---|---|
| `src/food-delivery.mmd` | Mermaid manbasi |
| `src/food-delivery.puml` | PlantUML manbasi |
| `src/food-delivery.drawio` | draw.io manbasi |
| `src/food-delivery.mdj` | StarUML modeli (ishtirokchilar va xabarlar) |
| `export/` | PNG va PDF eksportlar (Mermaid, PlantUML) |

## Vaqt va qiyinchiliklar

| Vosita | Sarflangan vaqt (daqiqa) | Qiyinchilik | Yechim |
|---|---|---|---|
| Mermaid | 30–35 | O‘rganib chiqishda biroz qiyinchilik bo‘ldi | Bilmagan joylarimni sun’iy intellektdan o‘rganib chiqdim |
| PlantUML | 25 | Kodlarni yozishda qiyinchiliklar bo‘ldi | Sun’iy intellekt yordamida xatolarimni o‘rganib chiqdim |
| draw.io | | | |
| StarUML | | | |
