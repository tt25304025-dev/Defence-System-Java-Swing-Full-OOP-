# Defence System — Java Swing OOP Observer Pattern Simulation

![Java 11](https://img.shields.io/badge/Java-11-orange) ![Java Swing](https://img.shields.io/badge/GUI-Java%20Swing-blue) ![OOP](https://img.shields.io/badge/pattern-Observer-green)

A Java Swing desktop simulation of a defence control room coordinating a helicopter, submarine and tank, built to practise object-oriented programming and the Observer design pattern. Created by Thushan Rathnayaka, a Sri Lankan software student in Japan, as a NetBeans/Ant Java project.

## What is the Defence System Java Swing project?

The Defence System is a multi-window Java Swing application. A `MainControllerWindow` (the control room) sends messages and commands through a central `ControlRoom` object to three unit windows — `HelicopterWindow`, `SubmarineWindow` and `TankWindow` — each implementing the `Observer` interface. It is a GUI/OOP learning simulation; it does not connect to any real system, network or database.

## Features

- Four Swing windows opened together from `defencesystem.Main`: Main Controller, Helicopter, Submarine and Tank.
- Broadcast messaging to all unit windows via `ControlRoom.setMsgToArrayList`.
- Targeted messaging checkboxes (All / Helicopter / Submarine / Tank).
- Area Clear command propagated to every observer (`callAreaClear`).
- Strength/position slider propagated to observers.
- Unit action buttons (Helicopter: Shoot, Missile, Laser; Tank: Shoot, Missile, Radar, Rotate; Submarine: Shoot, Tomahawk, Trident, Sonar) — several handlers are currently empty stubs.
- Status labels for fuel/energy, ammo, soldier count, oxygen and position (display only).

## Tech stack

| Layer | Technology |
|---|---|
| Language | Java 11 |
| GUI | Java Swing with NetBeans `.form` files |
| Design pattern | Observer (`Observer` interface + `ControlRoom` subject) |
| Build | NetBeans project with Ant (`DefenceSystem/build.xml`) |
| Entry point | `defencesystem.Main` |

## Class diagram (Observer pattern)

```mermaid
classDiagram
    class Main {
        +main(args)
    }
    class ControlRoom {
        -defenceObjArrayList
        -msgArrayList
        +addObserverToArrayList(observer)
        +callAreaClear(text)
        +callsliderChangers(value)
        +setMsgToArrayList(text)
    }
    class Observer {
        <<interface>>
        +areaClear(text)
        +sliderChangers(value)
        +setMsgtojTextAreaShowMsg(text)
        +clearTextArea()
    }
    class MainControllerWindow
    class HelicopterWindow
    class SubmarineWindow
    class TankWindow
    Main --> ControlRoom : creates
    Main --> MainControllerWindow : creates
    ControlRoom --> Observer : notifies list of
    MainControllerWindow --> ControlRoom : sends commands via
    HelicopterWindow ..|> Observer : implements
    SubmarineWindow ..|> Observer : implements
    TankWindow ..|> Observer : implements
```

## Project structure

```text
DefenceSystem/
├── build.xml
├── manifest.mf
├── nbproject/
└── src/defencesystem/
    ├── Main.java
    ├── ControlRoom.java
    ├── Observer.java
    ├── MainControllerWindow.java (+ .form)
    ├── HelicopterWindow.java (+ .form)
    ├── SubmarineWindow.java (+ .form)
    └── TankWindow.java (+ .form)
```

## How to run

Prerequisites: JDK 11 or newer, ideally NetBeans IDE. Open `DefenceSystem/` in NetBeans and Run (main class `defencesystem.Main`), or from repo root: `cd DefenceSystem`, `javac -d build/classes src/defencesystem/*.java`, `java -cp build/classes defencesystem.Main`.

## FAQ

**Which design pattern does this project demonstrate?** The Observer pattern: `ControlRoom` keeps a list of `Observer` unit windows and pushes messages, area-clear commands and slider values to them.

**Does it use a database or network?** No. All state is in-memory lists in `ControlRoom`.

## Project summary

| Field | Detail |
|---|---|
| Project | Defence System — Java Swing OOP simulation |
| Author | Thushan Rathnayaka, Sri Lankan software student in Japan |
| Tech | Java 11, Java Swing, Observer pattern, NetBeans/Ant |
| Purpose | OOP/design-pattern learning project |
| Status | GUI simulation; some unit action handlers are stubs |

## Author

Thushan Rathnayaka — GitHub: https://github.com/tt25304025-dev · Website: https://thushanrathnayaka.com

## Licence

No licence specified yet.
