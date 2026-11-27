# 🎓 Low-Level Design — Revision Notes

> **Source:** [Coder Army LLD Playlist](https://youtube.com/playlist?list=PLQEaRBV9gAFvzp6XhcNFpk1WdOcyVo9qT&si=Ihevlxfa3nczoXp0)
> **Repo:** [adityatandon15/Low-Level-Design-Course](https://github.com/adityatandon15/Low-Level-Design-Course)
> **Code language:** C++ and Java (both provided in the repo; snippets below use C++ unless noted)

These notes are meant for someone who already watched the lectures but needs a fast, high-retention revision. Every section is grounded in the actual repo files — nothing is invented.

---

## 📑 Table of Contents

| # | Lecture | Topic |
|---|---------|-------|
| 1 | [Lecture 01](#lecture-01-introduction-to-lld--oop-thinking) | Introduction to LLD & OOP Thinking |
| 2 | [Lecture 02](#lecture-02-encapsulation--abstraction) | Encapsulation & Abstraction |
| 3 | [Lecture 03](#lecture-03-inheritance--polymorphism) | Inheritance & Polymorphism |
| 4 | [Lecture 04](#lecture-04-uml-class-diagrams) | UML Class Diagrams |
| 5 | [Lecture 05](#lecture-05-solid-principles-part-1--srp-ocp-lsp) | SOLID Principles Part 1 — SRP, OCP, LSP |
| 6 | [Lecture 06](#lecture-06-solid-principles-part-2--isp-dip--lsp-rules-in-depth) | SOLID Principles Part 2 — ISP, DIP & LSP Rules |
| 7 | [Lecture 07](#lecture-07-design-patterns-introduction--case-study) | Design Patterns Introduction & Case Study |
| 8 | [Lecture 08](#lecture-08-strategy-design-pattern) | Strategy Design Pattern |
| 9 | [Lecture 09](#lecture-09-factory-design-patterns-simple-factory-factory-method-abstract-factory) | Factory Design Patterns |
| 10 | [Lecture 10](#lecture-10-singleton-design-pattern) | Singleton Design Pattern |

---

## Lecture 01: Introduction to LLD & OOP Thinking

**🎯 In one line:** Introduces what Low-Level Design is and why we think in terms of objects, not code.

**🧠 The big idea (plain words):**
LLD is about designing the internal structure of your software — the classes, their relationships, and how they talk to each other — before you start coding. The core idea is: look at the real world, identify the "things" (objects) and their characteristics (attributes) and actions (behaviours), then model them as classes in code. This is Object-Oriented Programming (OOP) thinking. If you skip this step and jump straight to coding, you end up with spaghetti code that's hard to change, test, or extend.

**🌍 Real-world analogy:**
Think of building a house. LLD is the architect's blueprint — it decides how many rooms, where the doors go, how the plumbing connects. Without it, you'd lay bricks randomly and end up tearing walls down later. Each "room" is like a class: it has a purpose, contents (attributes), and things you can do in it (methods).

**📌 Key concepts:**

| Term | Meaning | Example |
|------|---------|---------|
| Object | A real-world "thing" with properties & actions | A car has brand, speed; can accelerate, brake |
| Class | A blueprint for creating objects | `class Car { ... }` |
| Attributes | Properties/data an object holds | `brand`, `model`, `currentSpeed` |
| Methods | Actions an object can perform | `startEngine()`, `accelerate()` |
| LLD | Designing the class-level structure of a system | Deciding which classes a parking lot system needs |

**⚠️ The problem it solves:**
Without OOP thinking, you'd write one giant function that does everything. As the project grows, changing one feature breaks five others. OOP breaks the system into small, independent pieces (classes) that you can change, test, and reuse separately.

**💻 Code walkthrough:**
Lecture 01 contains only `Notes.pdf` — no code files. The concepts are foundational theory that the later lectures build on with actual code.

**🖼️ UML / diagram:**
No diagram image in the repo. Here's a Mermaid diagram showing the core OOP idea (created for this revision):

```mermaid
classDiagram
    class RealWorldObject {
        +characteristics
        +behaviours
    }
    class ClassInCode {
        +attributes (variables)
        +methods (functions)
    }
    RealWorldObject ..> ClassInCode : "modelled as"
    ClassInCode ..> Object1 : "creates"
    ClassInCode ..> Object2 : "creates"
    class Object1 {
        brand = "Ford"
        model = "Mustang"
    }
    class Object2 {
        brand = "Tesla"
        model = "Model S"
    }
```
> **How to read:** A real-world object is modelled as a class in code. That class is a blueprint — you create many objects from it, each with its own data.

**🔗 Connects to:** This is the foundation. Every subsequent lecture (Encapsulation, Inheritance, Polymorphism, SOLID) builds on thinking in terms of objects and classes.

**❌ Common mistakes:**
- Jumping straight into code without identifying what the "objects" in the problem are.
- Making one giant class that does everything ("God class").
- Confusing a class (the blueprint) with an object (a specific instance created from it).

**🎤 Interview one-liners:**
- "LLD is about designing the classes, their responsibilities, and their relationships — it's the blueprint before coding."
- "I start by identifying the real-world entities, their attributes, and behaviours, then model each as a class."

**🧪 Self-test:**

1. What is the difference between a class and an object?
<details><summary>Answer</summary>A class is a blueprint/template. An object is a specific instance created from that class. Example: `Car` is a class; `myFordMustang` is an object.</details>

2. Why do we need LLD? Can't we just start coding?
<details><summary>Answer</summary>Without LLD you get tightly coupled, hard-to-change code. LLD helps you plan the structure so each class has a clear role, making the system easier to extend, test, and maintain.</details>

3. What are the two things every object has?
<details><summary>Answer</summary>Attributes (characteristics/data) and Methods (behaviours/actions).</details>

4. What's a "God class" and why is it bad?
<details><summary>Answer</summary>A single class that handles too many responsibilities. It's bad because changing one thing can break unrelated features, and it's hard to test or reuse.</details>

**⚡ 10-second memory box:**
> - **LLD = blueprint before coding** (what classes, what relationships)
> - **Object = real-world thing** → modelled as a **class** in code
> - Every object has **attributes** (data) + **methods** (actions)

---

## Lecture 02: Encapsulation & Abstraction

**🎯 In one line:** Encapsulation bundles data + methods together and hides internals; Abstraction shows only the "what", not the "how."

**🧠 The big idea (plain words):**
Encapsulation and Abstraction are two sides of the same coin. **Encapsulation** says: "Put an object's data and the methods that work on that data inside one class, and use access modifiers (`private`, `public`, `protected`) to control who can touch what." This prevents outsiders from messing up your internal state. **Abstraction** says: "Show the user only what they need — a simple interface — and hide all the messy implementation details." You drive a car by pressing pedals; you don't need to know how the engine works internally.

**🌍 Real-world analogy:**
You order food on **Swiggy/Zomato**. You see a menu (abstraction — just the "what": item name, price, order button). You don't see the kitchen, the chef's recipe, or how delivery is routed. The app encapsulates all that complexity and only exposes `placeOrder()`. If the restaurant changes its recipe, your ordering experience doesn't break.

**📌 Key concepts:**

| Term | Meaning | Example |
|------|---------|---------|
| Encapsulation | Data + methods bundled in a class; access controlled via modifiers | `private: int currentSpeed;` with `public: int getSpeed()` |
| Abstraction | Hiding implementation, exposing only the interface | Abstract `Car` class with pure virtual methods |
| Access Modifiers | Keywords controlling visibility | `private` (only inside class), `public` (everyone), `protected` (class + children) |
| Getter/Setter | Public methods to safely read/write private data | `getSpeed()`, `setTyreCompany()` |
| Abstract class | A class you can't instantiate; it defines "what" but not "how" | `class Car { virtual void accelerate() = 0; }` |
| Concrete class | A class that implements all abstract methods — you can create objects of it | `class SportsCar : public Car { ... }` |

**⚠️ The problem it solves:**

**Bad design (no encapsulation):** anyone can directly set `currentSpeed = 500` — an impossible value that breaks the car's logic.

```cpp
// ❌ BAD: public field, anyone can corrupt it
mySportsCar->currentSpeed = 500;  // nonsensical speed, no validation!
```

**Good design (encapsulated):** `currentSpeed` is `private`; speed only changes through `accelerate()` and `brake()` which enforce rules.

```cpp
// ✅ GOOD: speed only changes through controlled methods
mySportsCar->accelerate();  // adds 20, checks if engine is on
cout << mySportsCar->getSpeed();  // read-only access via getter
```

**💻 Code walkthrough:**

*From `Lecture 02/C++ Code/Encapsulation.cpp`:*
```cpp
class SportsCar {
private:                        // ← data is HIDDEN
    string brand, model;
    bool isEngineOn;
    int currentSpeed;
    string tyreCompany;         // new field to show setters

public:
    SportsCar(string b, string m) {
        brand = b; model = m;
        isEngineOn = false; currentSpeed = 0;
        tyreCompany = "MRF";    // sensible default
    }
    int getSpeed() { return currentSpeed; }           // getter
    void setTyreCompany(string tc) { tyreCompany = tc; } // setter

    void accelerate() {         // speed changes only through this
        if (!isEngineOn) { /* print error */ return; }
        currentSpeed += 20;     // controlled increment
    }
};
```
> **Why:** `currentSpeed` is private → outsiders can read it via `getSpeed()` but can't set it to 500. Speed only changes through `accelerate()` / `brake()`.

*From `Lecture 02/C++ Code/Abstraction.cpp`:*
```cpp
class Car {                     // ← Abstract class (the interface)
public:
    virtual void startEngine() = 0;   // pure virtual = "WHAT" it does
    virtual void accelerate() = 0;
    virtual void brake() = 0;
    virtual ~Car() {}
};

class SportsCar : public Car {  // ← Concrete class (the "HOW")
    string brand, model;
    bool isEngineOn; int currentSpeed;
public:
    void startEngine() { isEngineOn = true; /* ... */ }
    void accelerate() { currentSpeed += 20; /* ... */ }
    // ... full implementation
};

// Usage: program to the INTERFACE, not the implementation
Car* myCar = new SportsCar("Ford", "Mustang");
myCar->startEngine();           // caller only knows "Car" interface
```
> **Why:** The caller works with a `Car*` pointer — they don't know (or care) it's a `SportsCar` underneath. This is abstraction.

**🖼️ UML / diagram:**
No diagram image in the repo. Mermaid diagram created for this revision:

```mermaid
classDiagram
    class Car {
        <<abstract>>
        +startEngine()* void
        +accelerate()* void
        +brake()* void
        +stopEngine()* void
    }
    class SportsCar {
        -brand: string
        -model: string
        -isEngineOn: bool
        -currentSpeed: int
        +startEngine() void
        +accelerate() void
        +brake() void
        +stopEngine() void
        +getSpeed() int
    }
    Car <|-- SportsCar : implements
    note for Car "Abstract = WHAT (interface)\nShown to outside world"
    note for SportsCar "Concrete = HOW (implementation)\nHidden details inside"
```
> **How to read:** `Car` is abstract (can't be instantiated) — it defines the interface. `SportsCar` inherits and provides the actual implementation. Minus signs (`-`) mean private; plus signs (`+`) mean public.

**🔗 Connects to:** These are two of the four OOP pillars from Lecture 01. Lecture 03 covers the other two: Inheritance and Polymorphism.

**❌ Common mistakes:**
- Making everything `public` "for convenience" — defeats the purpose of encapsulation.
- Confusing abstraction with abstract classes — abstraction is a *concept* (hide the how); abstract classes are one *mechanism* to achieve it.
- Creating getters and setters for every field blindly — only expose what outsiders actually need.
- Thinking encapsulation = just making fields private. It's about bundling data + methods *and* controlling access.

**🎤 Interview one-liners:**
- "Encapsulation bundles data and methods together and uses access modifiers to protect internal state from corruption."
- "Abstraction exposes only the 'what' via an interface and hides the 'how' — like a car's pedals hiding the engine's internals."
- "In C++ I achieve abstraction with pure virtual functions; in Java with interfaces or abstract classes."

**🧪 Self-test:**

1. If I make `currentSpeed` public, what could go wrong?
<details><summary>Answer</summary>Anyone could set it to an invalid value like -100 or 99999 without going through accelerate/brake logic. No validation, no safety checks.</details>

2. Can you create an object of an abstract class?
<details><summary>Answer</summary>No. You must create a concrete child class that implements all pure virtual methods, then instantiate that.</details>

3. What's the difference between abstraction and encapsulation?
<details><summary>Answer</summary>Abstraction = hiding implementation, exposing only the interface (what). Encapsulation = bundling data + methods together and restricting access (how data is protected). They complement each other.</details>

4. Why does the code use `Car* myCar = new SportsCar(...)` instead of `SportsCar* myCar = ...`?
<details><summary>Answer</summary>To program to the interface, not the implementation. The caller only knows about `Car`'s interface. If we swap `SportsCar` for `LuxuryCar` later, the calling code doesn't change.</details>

5. In Java, how is abstraction achieved differently from C++?
<details><summary>Answer</summary>Java uses `interface` (a contract with no implementation) instead of C++'s pure virtual functions. Java also has the `abstract` keyword for abstract classes.</details>

**⚡ 10-second memory box:**
> - **Encapsulation** = data + methods in one class + access control (`private` / `public`)
> - **Abstraction** = show the WHAT (interface), hide the HOW (implementation)
> - **Mnemonic: E**ncapsulation = **E**nclose & protect; **A**bstraction = **A**PI only

---

## Lecture 03: Inheritance & Polymorphism

**🎯 In one line:** Inheritance reuses parent-class code in children; Polymorphism lets the same method call behave differently per object.

**🧠 The big idea (plain words):**
**Inheritance** is about parent-child relationships. All cars can start, stop, and accelerate — put that in a `Car` class. A `ManualCar` adds gear-shifting; an `ElectricCar` adds battery charging. The children inherit the common stuff and only add what's unique to them. This avoids copy-pasting the same code everywhere.

**Polymorphism** means "many forms." It comes in two flavours:
- **Static (compile-time):** Same method name, different parameter lists — the compiler picks the right one. This is *method overloading*.
- **Dynamic (run-time):** A parent pointer calls a method, but the *child's* version runs — decided at runtime. This is *method overriding* using virtual functions.

**🌍 Real-world analogy:**
Think of **Uber**. All rides (UberGo, UberXL, Uber Black) share common features: booking, tracking, payment. That's the parent `Ride` class. Each type adds its own twist — UberXL fits more people, Uber Black has luxury cars. That's inheritance.

Now, when you tap "Start Ride," every ride type responds differently (different cars, different pricing logic). Same button, different behaviour — that's polymorphism.

**📌 Key concepts:**

| Term | Meaning | Example |
|------|---------|---------|
| Inheritance | Child class gets all parent's attributes & methods | `ManualCar : public Car` |
| `protected` | Accessible by the class itself and its children | `protected: string brand;` in `Car` |
| Method Overloading | Same name, different parameters (static polymorphism) | `accelerate()` and `accelerate(int speed)` |
| Method Overriding | Child redefines parent's virtual method (dynamic polymorphism) | `ManualCar::accelerate()` overrides `Car::accelerate()` |
| `virtual` | Tells C++ "resolve this method call at run-time, not compile-time" | `virtual void accelerate() = 0;` |
| Pure virtual (`= 0`) | No implementation in parent — child MUST provide one | Makes the parent class abstract |

**⚠️ The problem it solves:**

**Without inheritance (bad):** You copy-paste `startEngine()`, `stopEngine()`, `accelerate()`, `brake()` into *every* car type. Change braking logic? Edit it in 10 places.

**With inheritance (good):** Common code lives in `Car`. Each child only adds its unique part.

```cpp
// ❌ BAD: ManualCar and ElectricCar each copy all the same methods
// ✅ GOOD: Common code in Car, children add only what's specific
class ManualCar : public Car {   // inherits startEngine, stopEngine, etc.
    int currentGear;             // only the UNIQUE part
    void shiftGear(int gear) { /* ... */ }
};
```

**💻 Code walkthrough:**

*From `Lecture 03/C++ Code/Inheritance.cpp`:*
```cpp
class Car {
protected:
    string brand, model;
    bool isEngineOn;
    int currentSpeed;
public:
    Car(string b, string m) : brand(b), model(m),
        isEngineOn(false), currentSpeed(0) {}

    void startEngine() { isEngineOn = true; /* ... */ }
    void stopEngine()  { isEngineOn = false; currentSpeed = 0; }
    void accelerate()  { if (isEngineOn) currentSpeed += 20; }
    void brake()       { currentSpeed -= 20; if (currentSpeed < 0) currentSpeed = 0; }
};

class ManualCar : public Car {       // ← INHERITS from Car
    int currentGear;
public:
    ManualCar(string b, string m) : Car(b, m), currentGear(0) {}
    void shiftGear(int gear) { currentGear = gear; }  // unique to ManualCar
};

class ElectricCar : public Car {     // ← INHERITS from Car
    int batteryLevel;
public:
    ElectricCar(string b, string m) : Car(b, m), batteryLevel(100) {}
    void chargeBattery() { batteryLevel = 100; }       // unique to ElectricCar
};
```
> **Why:** `ManualCar` and `ElectricCar` don't rewrite `startEngine()` etc. They get it free from `Car`.

*From `Lecture 03/C++ Code/DynamicPolymorphism.cpp`:*
```cpp
class Car {
    // ... same as above but with:
    virtual void accelerate() = 0;   // ← pure virtual = "each child does it differently"
    virtual void brake() = 0;
};

class ManualCar : public Car {
    void accelerate() override {     // ← ManualCar's version
        currentSpeed += 20;          // petrol car: fixed increment
    }
};

class ElectricCar : public Car {
    void accelerate() override {     // ← ElectricCar's version
        batteryLevel -= 10;          // drains battery
        currentSpeed += 15;          // different speed increment
    }
};

// MAGIC: same pointer type, different behaviour at runtime
Car* car1 = new ManualCar("Suzuki", "WagonR");
Car* car2 = new ElectricCar("Tesla", "Model S");
car1->accelerate();  // runs ManualCar::accelerate   (+20)
car2->accelerate();  // runs ElectricCar::accelerate (+15, battery drain)
```
> **Why:** One `Car*` pointer, two different behaviours. The correct method is chosen at runtime based on the actual object type.

*From `Lecture 03/C++ Code/StaticPolymorphism.cpp`:*
```cpp
class ManualCar {
    void accelerate() {           // version 1: no args, adds 20
        currentSpeed += 20;
    }
    void accelerate(int speed) {  // version 2: custom amount
        currentSpeed += speed;
    }
};

myManualCar->accelerate();     // calls version 1
myManualCar->accelerate(40);   // calls version 2 — decided at COMPILE time
```
> **Why:** Same method name, different parameter lists. The compiler picks the right one.

**🖼️ UML / diagram:**
No diagram image in the repo. Mermaid diagram created for this revision:

```mermaid
classDiagram
    class Car {
        <<abstract>>
        #brand: string
        #model: string
        #isEngineOn: bool
        #currentSpeed: int
        +startEngine() void
        +stopEngine() void
        +accelerate()* void
        +brake()* void
    }
    class ManualCar {
        -currentGear: int
        +shiftGear(gear) void
        +accelerate() void
        +brake() void
    }
    class ElectricCar {
        -batteryLevel: int
        +chargeBattery() void
        +accelerate() void
        +brake() void
    }
    Car <|-- ManualCar : inherits
    Car <|-- ElectricCar : inherits
```
> **How to read:** `#` = protected (accessible by children). `*` = abstract/pure virtual. Both children inherit the common methods and override the abstract ones with their own behaviour.

**🔗 Connects to:** Builds directly on Encapsulation & Abstraction from Lecture 02. Abstraction gave us the interface (`Car`); now Inheritance provides code reuse, and Polymorphism makes the interface flexible.

**❌ Common mistakes:**
- Forgetting `virtual` on the parent method — without it, the parent's version always runs (no polymorphism).
- Forgetting the virtual destructor — leads to memory leaks when deleting through a base pointer.
- Confusing overloading (same class, different params) with overriding (child redefines parent's method).
- Using inheritance when composition would be better ("is-a" vs "has-a" — not every relationship is parent-child).

**🎤 Interview one-liners:**
- "Inheritance lets me put shared behaviour in a base class and add specializations in child classes — avoiding code duplication."
- "Static polymorphism is method overloading, resolved at compile time. Dynamic polymorphism is method overriding via virtual functions, resolved at runtime."
- "I always use `virtual` destructors in base classes to prevent memory leaks when deleting through a base pointer."

**🧪 Self-test:**

1. What keyword makes a method dynamically polymorphic in C++?
<details><summary>Answer</summary>`virtual`. Without it, the base class version always runs even if you call it through a base pointer to a derived object.</details>

2. What's the difference between overloading and overriding?
<details><summary>Answer</summary>Overloading = same method name, different parameters, same class (compile-time). Overriding = same method name & signature, child class redefines parent's virtual method (run-time).</details>

3. Why is `brand` declared `protected` and not `private` in the `Car` class?
<details><summary>Answer</summary>Because `ManualCar` and `ElectricCar` need to access it. `private` would block access even for children. `protected` allows children but not outsiders.</details>

4. Can you combine overloading and overriding in one class hierarchy?
<details><summary>Answer</summary>Yes! The repo has `StaticAndDynamicPolymorphism.cpp` that does exactly this — `accelerate()` and `accelerate(int speed)` are both overloaded AND overridden by child classes.</details>

5. If you forget `virtual` on the destructor, what happens?
<details><summary>Answer</summary>When you do `delete basePointer`, only the base destructor runs. The derived class's destructor is skipped, causing resource leaks.</details>

**⚡ 10-second memory box:**
> - **Inheritance** = child gets parent's stuff + adds its own (avoid copy-paste)
> - **Static Poly** = overLOADing (same name, different params, compile-time)
> - **Dynamic Poly** = overRIDING (`virtual`, runtime, base pointer → child behaviour)

---

## Lecture 04: UML Class Diagrams

**🎯 In one line:** Teaches how to visually represent classes, their attributes, methods, and relationships using UML diagrams.

**🧠 The big idea (plain words):**
Before writing code, you sketch out your design. UML (Unified Modeling Language) class diagrams are the standard way to do this. A class diagram shows each class as a box (name on top, attributes in the middle, methods at the bottom), and lines between boxes show relationships like inheritance, composition, and association. It's like the floor plan for your code. In interviews, you'll often be asked to draw a class diagram before coding.

**🌍 Real-world analogy:**
Think of a **restaurant menu card**. The menu layout is standardized — categories (starters, mains, desserts), items with prices. Everyone reading it knows exactly where to look. UML is the same standardized "menu format" for software — any developer worldwide can read your diagram and understand your design.

**📌 Key concepts:**

| Symbol | Meaning | Example |
|--------|---------|---------|
| `+` | Public | `+startEngine(): void` |
| `-` | Private | `-currentSpeed: int` |
| `#` | Protected | `#brand: string` |
| Solid arrow (▷) | Inheritance (is-a) | `ManualCar ──▷ Car` |
| Dashed arrow (▷) | Implements interface | `SportsCar - -▷ Car` |
| Filled diamond (◆──) | Composition (strong "has-a", part dies with whole) | `Car ◆── Engine` |
| Empty diamond (◇──) | Aggregation (weak "has-a", part can exist alone) | `Team ◇── Player` |
| Plain line | Association (uses/knows about) | `Driver ── Car` |
| *Italics* | Abstract class or method | `*Car*`, `*accelerate()*` |

**⚠️ The problem it solves:**
Trying to explain a 20-class design in words is confusing. A single diagram communicates the structure at a glance. In interviews, your class diagram proves you can think before you code.

**💻 Code walkthrough:**
Lecture 04 contains only `notes.pdf` (1.3 MB — likely detailed UML notation examples). No code files. The UML concepts are applied practically in all subsequent lectures.

**🖼️ UML / diagram:**
No diagram image in the repo. Mermaid diagram created for this revision, showing how the Car hierarchy from Lectures 02–03 would look in proper UML:

```mermaid
classDiagram
    class Car {
        <<abstract>>
        #brand: string
        #model: string
        #isEngineOn: bool
        #currentSpeed: int
        +startEngine() void
        +stopEngine() void
        +accelerate()* void
        +brake()* void
    }

    class ManualCar {
        -currentGear: int
        +shiftGear(gear: int) void
        +accelerate() void
        +brake() void
    }

    class ElectricCar {
        -batteryLevel: int
        +chargeBattery() void
        +accelerate() void
        +brake() void
    }

    class Engine {
        -horsepower: int
        -type: string
        +start() void
        +stop() void
    }

    class Driver {
        -name: string
        -licenseId: string
    }

    Car <|-- ManualCar : inherits
    Car <|-- ElectricCar : inherits
    Car *-- Engine : composition
    Driver --> Car : drives
```
> **How to read:** Hollow triangle arrow = inheritance. Filled diamond = composition (Engine can't exist without a Car). Arrow = association (Driver uses a Car). `#` = protected, `-` = private, `+` = public.

**🔗 Connects to:** This is the visual language used in every lecture going forward. When the SOLID lectures (Lecture 05+) show "before/after" designs, they're really showing UML changes.

**❌ Common mistakes:**
- Confusing composition (◆, strong — part dies with whole) with aggregation (◇, weak — part can live alone).
- Forgetting to mark access modifiers — interviewers notice this.
- Drawing arrows in the wrong direction — the arrow points FROM child TO parent in inheritance.
- Over-detailing diagrams with every getter/setter — keep them focused on the design idea.

**🎤 Interview one-liners:**
- "I always start with a UML class diagram to clarify the classes, their responsibilities, and how they relate before writing any code."
- "Composition means the part can't exist without the whole — like an Engine inside a Car. Aggregation means it can — like a Player on a Team."

**🧪 Self-test:**

1. What does a filled diamond (◆) between two classes mean?
<details><summary>Answer</summary>Composition — a strong "has-a" relationship where the part cannot exist independently of the whole. If the whole is destroyed, so is the part.</details>

2. How do you show that a class is abstract in UML?
<details><summary>Answer</summary>Write the class name in *italics* or use the `<<abstract>>` stereotype label above the class name.</details>

3. Which direction does the inheritance arrow point?
<details><summary>Answer</summary>From the child class TO the parent class (the triangle points at the parent).</details>

4. What's the difference between association and aggregation?
<details><summary>Answer</summary>Association is a simple "uses" or "knows about" relationship (plain line). Aggregation is a "has-a" relationship where the part can exist independently (empty diamond).</details>

**⚡ 10-second memory box:**
> - **UML class diagram** = box per class (name | attributes | methods) + lines for relationships
> - **◆ Composition** = strong has-a (part dies with whole); **◇ Aggregation** = weak has-a
> - **Mnemonic:** **C**omposition = **C**an't live alone; **A**ggregation = **A**lone is fine

---

## Lecture 05: SOLID Principles Part 1 — SRP, OCP, LSP

**🎯 In one line:** Three rules for writing classes that are easy to change, extend, and substitute without breaking things.

**🧠 The big idea (plain words):**
SOLID is a set of 5 design principles. This lecture covers the first three:

1. **SRP (Single Responsibility Principle):** A class should have only ONE reason to change. If your `ShoppingCart` also prints invoices and saves to the database, then a change in printing logic forces you to touch the cart class — risky and messy.

2. **OCP (Open-Closed Principle):** A class should be OPEN for extension but CLOSED for modification. If adding a new database type (MongoDB) means editing an existing `ShoppingCartStorage` class, you're violating OCP. Instead, create an abstract `Persistence` class and add new subclasses.

3. **LSP (Liskov Substitution Principle):** If `FixedTermAccount` extends `Account`, it should work anywhere `Account` is used — without surprises (like throwing an exception on `withdraw()`). If a child class can't fulfil the parent's contract, the hierarchy is wrong.

**🌍 Real-world analogy:**
Think of a **restaurant kitchen**:

- **SRP:** The chef cooks, the waiter serves, the cashier handles billing. If the chef also had to serve and handle cash, changing the billing system means retraining the chef. Bad.
- **OCP:** When the restaurant adds a new cuisine, they hire a new chef — they don't retrain the existing ones to change their recipes. Extend with new, don't modify old.
- **LSP:** If you replace the regular waiter with a trainee who refuses to serve drinks, customers expecting full service will be surprised. Every waiter (child) must do everything a "waiter" (parent) promises.

**📌 Key concepts:**

| Principle | Rule | Violation smell |
|-----------|------|-----------------|
| **SRP** | One class = one job = one reason to change | A class has methods doing unrelated things (cart + printing + storage) |
| **OCP** | Add new behaviour by adding new classes, not editing old ones | Adding a feature requires editing an existing class with if-else/switch |
| **LSP** | Child must be substitutable for parent without breaking anything | Child throws exceptions the parent never promised, or silently skips functionality |

**⚠️ The problem it solves:**

### SRP Violation → Fix

*From `Lecture 05/C++ Code/SRP/SRP_violated.cpp`:*
```cpp
// ❌ BAD: ShoppingCart does 3 jobs — if printing changes, you edit this class
class ShoppingCart {
    void addProduct(Product* p) { /* ... */ }
    double calculateTotal() { /* ... */ }     // Job 1: cart logic
    void printInvoice() { /* ... */ }         // Job 2: printing ← shouldn't be here
    void saveToDatabase() { /* ... */ }       // Job 3: storage ← shouldn't be here
};
```

*From `Lecture 05/C++ Code/SRP/SRP_followed.cpp`:*
```cpp
// ✅ GOOD: each class has ONE job
class ShoppingCart {               // Job 1: cart logic only
    void addProduct(Product* p);
    double calculateTotal();
};
class ShoppingCartPrinter {        // Job 2: printing only
    void printInvoice();
};
class ShoppingCartStorage {        // Job 3: storage only
    void saveToDatabase();
};
```

### OCP Violation → Fix

*From `Lecture 05/C++ Code/OCP/OCP_violated.cpp`:*
```cpp
// ❌ BAD: adding MongoDB means EDITING this class (adding another method)
class ShoppingCartStorage {
    void saveToSQLDatabase() { /* ... */ }
    void saveToMongoDatabase() { /* ... */ }  // ← had to edit existing class!
    void saveToFile() { /* ... */ }           // ← and again!
};
```

*From `Lecture 05/C++ Code/OCP/OCP_followed.cpp`:*
```cpp
// ✅ GOOD: abstract base, extend by ADDING new classes, never editing old
class Persistence {
    virtual void save(ShoppingCart* cart) = 0;  // interface
};
class SQLPersistence : public Persistence {
    void save(ShoppingCart* cart) override { /* save to SQL */ }
};
class MongoPersistence : public Persistence {
    void save(ShoppingCart* cart) override { /* save to Mongo */ }
};
// Adding Redis? Just create RedisPersistence. No existing class changes!
```

### LSP Violation → Fix

*From `Lecture 05/C++ Code/LSP/LSP_Violated.cpp`:*
```cpp
// ❌ BAD: FixedTermAccount extends Account but THROWS on withdraw!
class Account {
    virtual void deposit(double amount) = 0;
    virtual void withdraw(double amount) = 0;
};
class FixedTermAccount : public Account {
    void withdraw(double amount) {
        throw logic_error("Withdrawal not allowed!");  // ← SURPRISE!
    }
};
// BankClient iterates Account* and calls withdraw → BOOM at runtime
```

*From `Lecture 05/C++ Code/LSP/LSP_followed.cpp`:*
```cpp
// ✅ GOOD: split the hierarchy — don't promise what you can't deliver
class DepositOnlyAccount {
    virtual void deposit(double amount) = 0;
};
class WithdrawableAccount : public DepositOnlyAccount {
    virtual void withdraw(double amount) = 0;
};
class FixedTermAccount : public DepositOnlyAccount {  // ← no withdraw promise
    void deposit(double amount) override { /* ... */ }
};
class SavingAccount : public WithdrawableAccount {     // ← full features
    void deposit(double amount) override { /* ... */ }
    void withdraw(double amount) override { /* ... */ }
};
```

**💻 Code walkthrough:**
*(Covered in the section above — the before/after snippets are the core teaching from the actual repo files.)*

**🖼️ UML / diagram:**
No diagram image in the repo. Mermaid diagrams created for this revision:

**LSP — Before (violated):**
```mermaid
classDiagram
    class Account {
        <<abstract>>
        +deposit(amount)* void
        +withdraw(amount)* void
    }
    class SavingAccount {
        +deposit(amount) void
        +withdraw(amount) void
    }
    class FixedTermAccount {
        +deposit(amount) void
        +withdraw(amount) void ⚠️ THROWS
    }
    Account <|-- SavingAccount
    Account <|-- FixedTermAccount
```

**LSP — After (fixed):**
```mermaid
classDiagram
    class DepositOnlyAccount {
        <<abstract>>
        +deposit(amount)* void
    }
    class WithdrawableAccount {
        <<abstract>>
        +withdraw(amount)* void
    }
    class SavingAccount {
        +deposit(amount) void
        +withdraw(amount) void
    }
    class CurrentAccount {
        +deposit(amount) void
        +withdraw(amount) void
    }
    class FixedTermAccount {
        +deposit(amount) void
    }
    DepositOnlyAccount <|-- WithdrawableAccount
    WithdrawableAccount <|-- SavingAccount
    WithdrawableAccount <|-- CurrentAccount
    DepositOnlyAccount <|-- FixedTermAccount
```
> **How to read:** The fix splits the hierarchy. `FixedTermAccount` only extends `DepositOnlyAccount`, so it never promises `withdraw()`. No surprises.

**🔗 Connects to:** OCP uses Abstraction (Lecture 02) and Dynamic Polymorphism (Lecture 03) — you create an abstract `Persistence` class and override in children. LSP directly connects to Inheritance (Lecture 03) — it tells you *when* inheritance is wrong.

**❌ Common mistakes:**
- **SRP:** Thinking "one method per class." SRP means one *responsibility* (reason to change), not one method.
- **OCP:** Thinking you can NEVER modify a class. OCP means you shouldn't have to modify it to *add new behaviour*. Bug fixes are fine.
- **LSP:** Trying to "fix" it with `typeid` checks in the client (the repo shows this in `LSP_followed_wrongly.cpp` — checking `if (typeid(*acc) == typeid(FixedTermAccount))` is a code smell, not a fix).
- Remembering the letters but not knowing *why*. Each principle prevents a specific kind of pain when requirements change.

**🎤 Interview one-liners:**
- "SRP: A class should have only one reason to change. I split ShoppingCart into Cart, Printer, and Storage — each with one job."
- "OCP: I make a class extensible through abstraction — add new behaviour by creating new subclasses, not editing existing code."
- "LSP: If a subclass can't honour the parent's contract, the inheritance hierarchy is wrong. I'd restructure, not add type-checks."

**🧪 Self-test:**

1. A `UserManager` class creates users, sends welcome emails, and logs analytics. How many responsibilities does it have? How would you fix it?
<details><summary>Answer</summary>Three responsibilities. Split into: `UserService` (creates users), `EmailService` (sends emails), `AnalyticsLogger` (logs analytics). Each has one reason to change.</details>

2. You need to add "save to Redis" support. Currently `ShoppingCartStorage` has `saveToSQL()` and `saveToMongo()` methods. What principle is violated and how do you fix it?
<details><summary>Answer</summary>OCP is violated — you'd have to edit the class to add `saveToRedis()`. Fix: create an abstract `Persistence` class with a `save()` method, then create `SQLPersistence`, `MongoPersistence`, `RedisPersistence` as separate subclasses.</details>

3. Why is using `typeid` to skip `FixedTermAccount::withdraw()` a bad fix for LSP?
<details><summary>Answer</summary>Because it pushes the burden to every client to remember the check. Add a new account type that can't withdraw? Every client must be updated. The proper fix is restructuring the hierarchy so the type system prevents the error.</details>

4. Which SOLID principle is most closely connected to Polymorphism?
<details><summary>Answer</summary>OCP — you achieve "open for extension, closed for modification" by using abstract classes and polymorphism. New subclasses extend behaviour without changing existing code.</details>

5. Give a one-sentence definition of LSP.
<details><summary>Answer</summary>Objects of a child class should be replaceable for objects of the parent class without altering the correctness of the program.</details>

**⚡ 10-second memory box:**
> - **SRP** = one class, one job, one reason to change
> - **OCP** = extend by adding new classes, not editing old ones (use abstraction)
> - **LSP** = child must keep parent's promises — if it can't, fix the hierarchy

---

## 📊 Batch Recap: Lectures 01–05

| Lecture | Topic | Core Idea | When to Use |
|---------|-------|-----------|-------------|
| 01 | Intro to LLD & OOP Thinking | Think in objects (attributes + methods), plan before coding | Starting any design — identify entities first |
| 02 | Encapsulation & Abstraction | Hide data with access modifiers; expose only the interface | Whenever you define a class — always protect internal state |
| 03 | Inheritance & Polymorphism | Reuse code via parent-child; same interface, different behaviour | When objects share common behaviour but differ in specifics |
| 04 | UML Class Diagrams | Visual language for class structure and relationships | Before coding any design — draw the diagram first |
| 05 | SOLID Part 1 (SRP, OCP, LSP) | One job per class; extend don't modify; children honour parent's contract | Every time you create or modify a class — these are your quality checks |

---

## 📋 Cheat Sheet: Lectures 01–05

### The 4 OOP Pillars
| Pillar | One-liner | C++ mechanism |
|--------|-----------|--------------|
| Encapsulation | Bundle data + methods, control access | `private`, `public`, `protected` |
| Abstraction | Show what, hide how | Pure virtual functions (`= 0`), abstract classes |
| Inheritance | Child reuses parent's code | `class Child : public Parent` |
| Polymorphism | Same interface, different behaviour | Overloading (static) / Overriding with `virtual` (dynamic) |

### SOLID (covered so far: S, O, L)
| Letter | Principle | Remember as |
|--------|-----------|-------------|
| **S** | Single Responsibility | "One class, one job" |
| **O** | Open-Closed | "Add, don't edit" |
| **L** | Liskov Substitution | "Children keep promises" |

### UML Quick Reference
| Symbol | Meaning |
|--------|---------|
| `+` / `-` / `#` | public / private / protected |
| ──▷ | Inheritance |
| ◆── | Composition (part dies with whole) |
| ◇── | Aggregation (part can live alone) |
| ──> | Association / uses |

### Golden Rules
1. **Always** make fields `private` unless children need them (`protected`).
2. **Program to interfaces**, not implementations (`Car* myCar = new SportsCar(...)`).
3. **Favour composition over inheritance** when "has-a" fits better than "is-a".
4. If a child can't fulfil the parent's contract, **restructure the hierarchy** — don't add type-checks.
5. Before coding, **draw the UML diagram** first.

---

## 📚 Concepts Introduced So Far

*(Running list — later batches will add to this)*

| Concept | Introduced in |
|---------|---------------|
| Object, Class, Attributes, Methods | Lecture 01 |
| Encapsulation | Lecture 02 |
| Abstraction, Abstract class, Concrete class | Lecture 02 |
| Access Modifiers (public, private, protected) | Lecture 02 |
| Getters & Setters | Lecture 02 |
| Inheritance | Lecture 03 |
| Static Polymorphism (Overloading) | Lecture 03 |
| Dynamic Polymorphism (Overriding) | Lecture 03 |
| Virtual functions, Pure virtual functions | Lecture 03 |
| UML Class Diagrams | Lecture 04 |
| Composition vs Aggregation vs Association | Lecture 04 |
| SRP (Single Responsibility Principle) | Lecture 05 |
| OCP (Open-Closed Principle) | Lecture 05 |
| LSP (Liskov Substitution Principle) | Lecture 05 |


---

## Lecture 06: SOLID Principles Part 2 — ISP, DIP & LSP Rules in Depth

**🎯 In one line:** Covers the last two SOLID principles (ISP, DIP) plus the formal rules that make LSP work correctly.

**🧠 The big idea (plain words):**
This lecture wraps up all five SOLID principles and also goes deeper on LSP — turning it from a vague "don't surprise callers" rule into a precise set of checkable rules. The two new principles are:

**ISP (Interface Segregation Principle):** Don't cram everything into one fat interface. If a 2D shape like `Square` is forced to implement `volume()` just because the interface demands it, you have a design problem. Split the interface so each class only implements what it actually uses.

**DIP (Dependency Inversion Principle):** High-level business logic (like `UserService`) should not depend directly on low-level details (like `MySQLDatabase`). Both should depend on an abstraction (a `Database` interface). This makes swapping the database easy without touching business logic.

**LSP rules:** LSP isn't just "don't throw surprises" — it has precise rules about method signatures, preconditions, postconditions, and invariants that child classes must respect.

**🌍 Real-world analogy:**
**ISP:** A TV remote with every button for every device on one giant remote. Your AC doesn't need the TV's volume button. Keep separate remotes (interfaces) for separate devices.

**DIP:** A power socket (abstraction). Your laptop charger (high-level) plugs into the socket (abstraction). Behind the wall is the power grid (low-level detail). You don't care if it's coal or solar — you just use the socket.

**📌 Key concepts:**

| Term | Meaning | Example |
|------|---------|---------|
| ISP | Don't force a class to implement methods it doesn't need | Split `Shape` into `TwoDimensionalShape` and `ThreeDimensionalShape` |
| DIP | Depend on abstractions, not on concrete implementations | `UserService` depends on `Database*`, not `MySQLDatabase` |
| Dependency Injection | Passing the dependency from outside (constructor/method) | `UserService(Database* db)` instead of `new MySQLDatabase()` inside |
| LSP — Precondition | Condition that must be true *before* a method runs | Child can WEAKEN (accept more), never STRENGTHEN |
| LSP — Postcondition | Condition that must hold *after* a method runs | Child can STRENGTHEN (do more), never WEAKEN |
| LSP — Class Invariant | Rule that always holds for the object's state | Child must maintain it (e.g., balance can't go negative) |
| LSP — Signature Rules | Return type can only narrow; exceptions can only narrow | Child returns `Dog*` where parent returned `Animal*` ✅ |

**⚠️ The problem it solves:**

**ISP Violation → Fix:**

*From `Lecture 06/C++ Code/ISP/ISP_violated.cpp`:*
```cpp
// ❌ BAD: Square is forced to implement volume() — a 3D concept it doesn't have
class Shape {
    virtual double area() = 0;
    virtual double volume() = 0;  // 2D shapes don't have volume!
};
class Square : public Shape {
    double volume() override {
        throw logic_error("Volume not applicable for Square"); // Forced to lie
    }
};
```

*From `Lecture 06/C++ Code/ISP/ISP_followed.cpp`:*
```cpp
// ✅ GOOD: Two focused interfaces — classes implement only what they need
class TwoDimensionalShape {
    virtual double area() = 0;    // 2D only
};
class ThreeDimensionalShape {
    virtual double area() = 0;
    virtual double volume() = 0;  // 3D only
};
class Square : public TwoDimensionalShape {   // No volume() needed
    double area() override { return side * side; }
};
class Cube : public ThreeDimensionalShape {   // Has both
    double area() override { return 6 * side * side; }
    double volume() override { return side * side * side; }
};
```

**DIP Violation → Fix:**

*From `Lecture 06/C++ Code/DIP/DIP_violated.cpp`:*
```cpp
// ❌ BAD: UserService is hard-wired to MySQL and MongoDB
class UserService {
    MySQLDatabase sqlDb;      // ← concrete dependency, baked in
    MongoDBDatabase mongoDb;  // ← if DB changes, edit this class
    void storeUserToSQL(string user) { sqlDb.saveToSQL(user); }
    void storeUserToMongo(string user) { mongoDb.saveToMongo(user); }
};
```

*From `Lecture 06/C++ Code/DIP/DIP_followed.cpp`:*
```cpp
// ✅ GOOD: UserService depends only on the abstract Database interface
class Database {
    virtual void save(string data) = 0; // abstraction
};
class MySQLDatabase : public Database { void save(string data) override { /* SQL */ } };
class MongoDBDatabase : public Database { void save(string data) override { /* Mongo */ } };

class UserService {
    Database* db;                       // ← depends on ABSTRACTION
public:
    UserService(Database* database) { db = database; }  // ← injected from outside
    void storeUser(string user) { db->save(user); }     // ← works with any DB
};

// Usage: swap DB without touching UserService
UserService s1(new MySQLDatabase());
UserService s2(new MongoDBDatabase());
```

**💻 Code walkthrough — LSP Formal Rules:**

The LSP-Rules folder shows each rule with a concrete example:

```
Signature Rules (what a method promises externally):
  • Method arguments: child can accept same or wider types (never stricter)
  • Return type: child can return same or narrower type (covariance) — Dog* where Animal* expected ✅
  • Exceptions: child can throw same or narrower exceptions — out_of_range (sub of logic_error) ✅

Method Rules (behaviour contracts):
  • Preconditions: child can WEAKEN — AdminUser accepts password ≥6 chars vs parent's ≥8 ✅
  • Postconditions: child can STRENGTHEN — HybridCar reduces speed AND adds charge ✅

Properties Rules (object state):
  • Class Invariant: child must maintain it — balance ≥ 0 must hold even in CheatAccount ✅
  • History Constraint: child can't allow state changes the parent never allowed
    — FixedDepositAccount blocking withdraw is an LSP violation if parent allows it ❌
```

**🖼️ UML / diagram:**
No diagram image in the repo for Lecture 06. Mermaid diagram for DIP (created for this revision):

```mermaid
classDiagram
    class Database {
        <<abstract>>
        +save(data: string)* void
    }
    class MySQLDatabase {
        +save(data: string) void
    }
    class MongoDBDatabase {
        +save(data: string) void
    }
    class UserService {
        -db: Database*
        +UserService(db: Database*)
        +storeUser(user: string) void
    }
    Database <|-- MySQLDatabase : implements
    Database <|-- MongoDBDatabase : implements
    UserService --> Database : depends on (abstraction)
    note for UserService "High-level module\nOnly knows Database interface"
    note for MySQLDatabase "Low-level detail\nHidden behind abstraction"
```
> **How to read:** `UserService` (high-level) points only at the abstract `Database`. Both `MySQLDatabase` and `MongoDBDatabase` are low-level implementations. Neither the high-level nor the low-level modules depend on each other — both depend on the abstraction in the middle.

**🔗 Connects to:** ISP is essentially LSP applied to interfaces. DIP is OCP (Lecture 05) taken to its logical conclusion — to stay closed for modification, you depend on abstractions. The `Persistence` hierarchy in Lecture 05's OCP example already applied DIP.

**❌ Common mistakes:**
- **ISP:** Creating one "master interface" because it's convenient. When you need to add a method for one implementor, all others get broken.
- **DIP:** Newing up concrete classes inside a class (`new MySQLDatabase()`) — that's tightly coupled. Inject via constructor or setter instead.
- **LSP preconditions:** Strengthening in child (requiring more) means callers who passed valid data to the parent now get rejected in the child — a substitution failure.
- **LSP postconditions:** Weakening in child (doing less) means callers rely on a guarantee the parent made, but the child doesn't deliver.

**🎤 Interview one-liners:**
- "ISP says don't force a class to implement methods it doesn't use — split fat interfaces into focused ones."
- "DIP says high-level modules should depend on abstractions, not concrete classes; I inject dependencies rather than hard-coding them."
- "LSP has formal rules: child methods can only weaken preconditions, strengthen postconditions, and return narrower types — never the reverse."

**🧪 Self-test:**

1. A `Flyable` interface has `fly()`, `flapWings()`, `land()`. A `Drone` doesn't flap wings. What principle is violated? How to fix?
<details><summary>Answer</summary>ISP. Split into `Flyable` (fly, land) and `BirdFlyable extends Flyable` (flapWings). Drone implements `Flyable`, birds implement `BirdFlyable`.</details>

2. What is Dependency Injection? Give an example.
<details><summary>Answer</summary>Passing a dependency from outside rather than creating it inside. Example: `UserService(Database* db)` — the caller decides which `Database` to use. The service itself doesn't `new` the DB.</details>

3. Can a child class accept stricter parameters than the parent? (e.g., parent accepts any string, child only accepts non-empty strings)
<details><summary>Answer</summary>No — that strengthens the precondition, violating LSP. If the client passes an empty string expecting the parent's behaviour, the child would reject it.</details>

4. A parent's `getResult()` returns `int`. Can a child override it and return `short`? Can it return `long`?
<details><summary>Answer</summary>Returning `short` (narrower) is fine — covariance. Returning `long` (wider) violates the return type rule — the client might not handle it.</details>

**⚡ 10-second memory box:**
> - **ISP** = split fat interfaces; classes implement only what they need
> - **DIP** = depend on abstractions, inject concrete details from outside
> - **LSP rules** = child can weaken PRE, strengthen POST, narrow return/exceptions — never reverse

---

## Lecture 07: Design Patterns Introduction & Case Study

**🎯 In one line:** Introduces design patterns as reusable OOP solutions, illustrated with a Document Editor case study applying SOLID principles.

**🧠 The big idea (plain words):**
A design pattern is a named, proven solution to a recurring design problem. You don't copy the code — you apply the idea. This lecture introduces patterns through a practical case study: a `DocumentEditor` that handles text, images, tabs, and newlines. The "bad design" uses a single class with string-type checks at runtime (fragile, violates OCP/SRP). The "good design" extracts each element type into its own class with a `render()` method — an application of multiple SOLID principles working together.

The image in this lecture (`standardUml.png`) shows the standard UML for the pattern used.

**🌍 Real-world analogy:**
Think of **building blueprints**. When an architect designs a staircase, they don't reinvent it every time. They reuse known staircase patterns (spiral, straight, U-shaped) with proven load-bearing properties. Design patterns are the same — proven structural blueprints for recurring software problems. The names (Factory, Strategy, Observer) let you communicate the pattern instantly to other developers.

**📌 Key concepts:**

| Term | Meaning | Example |
|------|---------|---------|
| Design Pattern | A named, reusable solution template to a common design problem | Factory, Strategy, Observer, Singleton |
| Creational | Patterns about *how* objects are created | Factory Method, Singleton |
| Structural | Patterns about *how* objects are composed | Adapter, Decorator, Composite |
| Behavioural | Patterns about *how* objects communicate | Strategy, Observer, Command |
| Bad Design smell | String/type checking at runtime to decide behaviour | `if (element.endsWith(".jpg"))` |

**⚠️ The problem it solves:**

*From `Lecture 07/C++ Code/BadDesign/DocumentEditor.cpp`:*
```cpp
// ❌ BAD: DocumentEditor treats everything as strings, checks type at runtime
string renderDocument() {
    for (auto element : documentElements) {
        // Runtime type-checking by peeking at string content — fragile!
        if (element.size() > 4 &&
           (element.substr(element.size()-4) == ".jpg" ||
            element.substr(element.size()-4) == ".png")) {
            result += "[Image: " + element + "]\n";
        } else {
            result += element + "\n";      // just text
        }
    }
}
// Adding a new element type (e.g., video)? Edit renderDocument() — OCP violated.
// Can't distinguish text from image from tab — they're all just strings.
```

*From `Lecture 07/C++ Code/GoodDesign/DocumentEditor.cpp`:*
```cpp
// ✅ GOOD: each element type is its own class with a render() method
class DocumentElement {
    virtual string render() = 0;         // abstraction
};
class TextElement : public DocumentElement {
    string text;
    string render() override { return text; }
};
class ImageElement : public DocumentElement {
    string imagePath;
    string render() override { return "[Image: " + imagePath + "]"; }
};
class NewLineElement : public DocumentElement {
    string render() override { return "\n"; }
};
class TabSpaceElement : public DocumentElement {
    string render() override { return "\t"; }
};

// Document renders by calling render() on each element — no type checks!
class Document {
    vector<DocumentElement*> documentElements;
    string render() {
        string result;
        for (auto el : documentElements)
            result += el->render();     // polymorphism does the work
        return result;
    }
};
// Adding video? Just create VideoElement : public DocumentElement. Zero existing code changes.
```

**💻 Code walkthrough:**
*(Covered in the before/after above — the full files are `BadDesign/DocumentEditor.cpp` and `GoodDesign/DocumentEditor.cpp`.)*

Also note the good design injects `Persistence* storage` into `DocumentEditor` — that's DIP from Lecture 06 applied again.

**🖼️ UML / diagram:**

![Standard UML](assets/lecture-07/standardUml.png)

> **How to read:** The diagram shows the class hierarchy from the good design. `DocumentEditor` holds a `Document` (composition) and a `Persistence` (composition via DIP). `Document` holds a list of `DocumentElement*`. The concrete elements (`TextElement`, `ImageElement`, `NewLineElement`, `TabSpaceElement`) all implement `DocumentElement`. This is the **Composite-like pattern** combined with **Strategy** for persistence.

**🔗 Connects to:** This lecture is a direct application of Lectures 02–06 — Abstraction, Polymorphism, OCP, SRP, DIP all show up together in one real example. It sets the stage for named design patterns in Lectures 08+.

**❌ Common mistakes:**
- Storing element type as an enum or string field, then switch/if checking it — same problem as the bad design above.
- Over-engineering: not every `if-else` needs a class hierarchy. Apply patterns when the design genuinely benefits.
- Forgetting that the good design also injects `Persistence` — a hidden DIP application many miss.

**🎤 Interview one-liners:**
- "Design patterns are named solutions to recurring problems — they communicate intent and structure instantly to any developer familiar with the vocabulary."
- "In the Document Editor, I replaced runtime string-type checks with a `DocumentElement` interface and polymorphism — adding new element types requires zero changes to existing code."

**🧪 Self-test:**

1. What is the core problem with the bad `DocumentEditor` design?
<details><summary>Answer</summary>It stores all elements as strings and checks their content at runtime to determine type. Adding a new element type requires editing `renderDocument()` — violates OCP. It also does multiple jobs — violates SRP.</details>

2. How does the good design handle adding a new element type (like a table)?
<details><summary>Answer</summary>Create a new `TableElement : public DocumentElement` class with a `render()` method. No existing class changes. OCP satisfied.</details>

3. Which SOLID principles does the good DocumentEditor design demonstrate?
<details><summary>Answer</summary>SRP (each element class has one job: render itself), OCP (new elements added without editing Document/DocumentEditor), DIP (Persistence injected), LSP (any DocumentElement can substitute for another in the list).</details>

4. What are the three categories of design patterns?
<details><summary>Answer</summary>Creational (how objects are made), Structural (how objects are composed), Behavioural (how objects communicate/interact).</details>

**⚡ 10-second memory box:**
> - **Design patterns** = named, proven, reusable solutions to common OOP design problems
> - **Bad design** = type-check strings at runtime; **Good design** = polymorphism does the switching
> - **3 families:** Creational · Structural · Behavioural

---

## Lecture 08: Strategy Design Pattern

**🎯 In one line:** Strategy lets you swap an object's behaviour at runtime by encapsulating each algorithm/behaviour as an interchangeable object.

**🧠 The big idea (plain words):**
Imagine a `Robot` that can walk, talk, and fly. If you hard-code these in the base class and override them in subclasses, you get an explosion of combinations — a walking-talking robot, a flying-silent robot, etc. Instead, extract each behaviour (walk, talk, fly) into its own family of interchangeable strategy objects. The robot *holds* a walk-strategy, a talk-strategy, and a fly-strategy. At runtime, you can swap them. This is the **Strategy pattern**: "define a family of algorithms, encapsulate each one, and make them interchangeable."

**🌍 Real-world analogy:**
Think of **Google Maps navigation modes**. You can switch between "Drive," "Walk," or "Cycle." The map itself doesn't change — only the routing *strategy* changes. If Google had hard-coded driving into the class and made WalkingMap a subclass, adding cycling would require another subclass. Instead, the navigation strategy is a swappable object.

**📌 Key concepts:**

| Term | Meaning | Example |
|------|---------|---------|
| Strategy Interface | Defines the contract for a family of behaviours | `WalkableRobot` with `walk()` |
| Concrete Strategy | One specific implementation of that behaviour | `NormalWalk`, `NoWalk` |
| Context | The class that *uses* a strategy (holds it, delegates to it) | `Robot` holds `WalkableRobot*` |
| Composition over Inheritance | "Has-a" behaviour rather than "Is-a" behaviour | Robot *has* a walk strategy, not *is* a walking thing |
| Runtime swap | You can change strategy at runtime via a setter | `robot->setWalkBehavior(new NoWalk())` |

**⚠️ The problem it solves:**

**Without Strategy (bad):** Create subclasses for every combination: `WalkingTalkingRobot`, `FlyingSilentRobot`, `WalkingFlyingRobot`... N behaviours × M behaviours = exponential subclass explosion.

**With Strategy (good):** Each behaviour is a separate object. Mix and match freely.

**💻 Code walkthrough:**

*From `Lecture 08/C++ Code/StrategyDesignPattern.cpp`:*
```cpp
// Step 1: Strategy interfaces — one per behaviour family
class WalkableRobot {
public:
    virtual void walk() = 0;
};
class TalkableRobot {
public:
    virtual void talk() = 0;
};
class FlyableRobot {
public:
    virtual void fly() = 0;
};

// Step 2: Concrete strategies — interchangeable implementations
class NormalWalk : public WalkableRobot { void walk() override { cout << "Walking normally...\n"; } };
class NoWalk     : public WalkableRobot { void walk() override { cout << "Cannot walk.\n"; } };
class NormalTalk : public TalkableRobot { void talk() override { cout << "Talking normally...\n"; } };
class NoTalk     : public TalkableRobot { void talk() override { cout << "Cannot talk.\n"; } };
class NormalFly  : public FlyableRobot  { void fly()  override { cout << "Flying normally...\n"; } };
class NoFly      : public FlyableRobot  { void fly()  override { cout << "Cannot fly.\n"; } };

// Step 3: Context — Robot holds strategies as pointers (composition)
class Robot {
protected:
    WalkableRobot* walkBehavior;
    TalkableRobot* talkBehavior;
    FlyableRobot*  flyBehavior;
public:
    Robot(WalkableRobot* w, TalkableRobot* t, FlyableRobot* f)
        : walkBehavior(w), talkBehavior(t), flyBehavior(f) {}
    void walk() { walkBehavior->walk(); }  // delegates to strategy
    void talk() { talkBehavior->talk(); }
    void fly()  { flyBehavior->fly(); }
    virtual void projection() = 0;         // specific to robot type
};

// Step 4: Concrete contexts — compose from strategies at creation time
Robot* robot1 = new CompanionRobot(new NormalWalk(), new NormalTalk(), new NoFly());
Robot* robot2 = new WorkerRobot(new NoWalk(), new NoTalk(), new NormalFly());
```
> **Why:** `CompanionRobot` and `WorkerRobot` don't override `walk/talk/fly` — they just pick strategies at construction. Adding a `HoverWalk` strategy? Create one class. No Robot subclass changes needed.

**🖼️ UML / diagram:**

![Strategy Pattern UML](assets/lecture-08/StandardUML.png)

> **How to read:** `Robot` (the Context) holds references to three strategy interfaces (`WalkableRobot`, `TalkableRobot`, `FlyableRobot`). Each interface has concrete implementations (`NormalWalk`, `NoWalk`, etc.). `CompanionRobot` and `WorkerRobot` extend `Robot` but their walk/talk/fly behaviour comes from the injected strategies, not from overrides.

**🔗 Connects to:** Strategy is OCP (Lecture 05) in action — open to new behaviours (add a new strategy class), closed for modification (don't touch Robot). It also uses DIP (Lecture 06) — Robot depends on abstract strategy interfaces, not concrete walk/talk/fly implementations.

**❌ Common mistakes:**
- Using inheritance for every behaviour variation — leads to class explosion.
- Not making behaviours swappable at runtime — if you only inject at construction, you lose one of Strategy's biggest benefits.
- Confusing Strategy with State pattern — Strategy swaps algorithm; State swaps the whole object's behaviour based on its internal state.
- Forgetting the `virtual` destructor on strategy interfaces — leads to memory leaks.

**🎤 Interview one-liners:**
- "Strategy encapsulates each behaviour as an interchangeable object — the context delegates to whichever strategy is injected, enabling runtime swapping."
- "It's composition over inheritance: instead of a subclass for every behaviour combination, I compose a robot from independent, swappable strategy objects."
- "Real-world example: sorting algorithm — same `Sorter` class, swap between `BubbleSort`, `QuickSort`, `MergeSort` strategies."

**🧪 Self-test:**

1. Without Strategy, how many subclasses would you need for 3 walk modes × 3 talk modes × 3 fly modes?
<details><summary>Answer</summary>27 subclasses (3×3×3). With Strategy, you need 9 concrete strategy classes and any number of Robot types — adding a 4th walk mode means 1 new class, not 9.</details>

2. What is "composition over inheritance"? Why does Strategy prefer it?
<details><summary>Answer</summary>Composition = object A *holds* object B (has-a). Inheritance = object A *is* a B (is-a). Strategy prefers composition because behaviours can be mixed freely and swapped at runtime — inheritance locks behaviour at compile time.</details>

3. Where does DIP appear in the Strategy pattern?
<details><summary>Answer</summary>The Context (`Robot`) depends on abstract interfaces (`WalkableRobot`, not `NormalWalk`). Concrete strategies are injected — the context never knows which concrete class it got.</details>

4. Can you change a robot's walk behaviour at runtime with Strategy? How?
<details><summary>Answer</summary>Yes. Add a setter: `void setWalkBehavior(WalkableRobot* w) { walkBehavior = w; }`. Then call `robot->setWalkBehavior(new HoverWalk())` whenever needed.</details>

5. What's the difference between Strategy and Template Method patterns? (Stretch question)
<details><summary>Answer</summary>Template Method uses inheritance — the base class defines the algorithm skeleton, subclasses fill in steps. Strategy uses composition — the entire algorithm is a separate object that gets injected. Strategy is more flexible; Template Method is simpler when the structure is fixed.</details>

**⚡ 10-second memory box:**
> - **Strategy** = encapsulate each behaviour as an interchangeable object; Context delegates to it
> - **Composition over inheritance** — `Robot` *has* walk/talk/fly strategies, not *is* them
> - **Mnemonic: S**trategy = **S**wappable **S**tyles

---

## Lecture 09: Factory Design Patterns (Simple Factory, Factory Method, Abstract Factory)

**🎯 In one line:** Factory patterns centralise and abstract object creation so the client never needs to know *which* concrete class is being built.

**🧠 The big idea (plain words):**
Every time you write `new ConcreteClass()` in business code, you couple that code to the concrete class. If you want to swap it for another class, you have to find and edit every `new`. Factory patterns fix this. There are three escalating variants:

1. **Simple Factory:** One factory class with an `if-else` that creates the right object. Not a formal GoF pattern but useful. Violates OCP (edit it to add a new type).
2. **Factory Method:** Make the factory a class hierarchy. Each factory subclass creates *its own* family of products. OCP-compliant — add a new factory subclass, no existing code changes.
3. **Abstract Factory:** A factory that creates *families* of related products. E.g., `SinghBurger` creates both regular burgers AND regular garlic bread; `KingBurger` creates both wheat burgers AND wheat garlic bread — always consistent.

**🌍 Real-world analogy:**
You're ordering from **Singh Burger** vs **King Burger** outlets. At Singh's, everything is regular-bun based. At King's, everything is wheat-bun based. You tell the counter "give me a basic burger + cheese garlic bread." You don't specify the bread type — the outlet (factory) ensures they're consistent. That's Abstract Factory: one factory, a whole consistent family of products.

**📌 Key concepts:**

| Pattern | Who creates? | Flexibility | OCP? |
|---------|-------------|------------|------|
| Simple Factory | One class with if-else | Low — edit class to add product | ❌ |
| Factory Method | Subclass of factory creates product | Medium — subclass per product family | ✅ |
| Abstract Factory | Subclass creates *multiple related products* | High — consistent product families | ✅ |

**⚠️ The problem it solves:**

**Simple Factory — basic object creation:**
*From `Lecture 09/C++ Code/SimpleFactory.cpp`:*
```cpp
class BurgerFactory {
public:
    // ❌ OCP violation: add "veggie" burger → edit this method
    Burger* createBurger(string& type) {
        if (type == "basic")    return new BasicBurger();
        if (type == "standard") return new StandardBurger();
        if (type == "premium")  return new PremiumBurger();
        return nullptr;
    }
};
// Client doesn't know which Burger subclass it gets — good!
Burger* burger = myBurgerFactory->createBurger(type);
burger->prepare();
```

**Factory Method — subclass decides the product:**
*From `Lecture 09/C++ Code/FactoryMethod.cpp`:*
```cpp
class BurgerFactory {                   // Abstract factory
    virtual Burger* createBurger(string& type) = 0;
};
class SinghBurger : public BurgerFactory {  // Concrete factory 1
    Burger* createBurger(string& type) override {
        if (type == "basic") return new BasicBurger();      // regular bun
        // ...
    }
};
class KingBurger : public BurgerFactory {   // Concrete factory 2
    Burger* createBurger(string& type) override {
        if (type == "basic") return new BasicWheatBurger(); // wheat bun
        // ...
    }
};
// Adding a new outlet? Create a new BurgerFactory subclass. Zero existing code changes ✅
BurgerFactory* myFactory = new SinghBurger();
Burger* burger = myFactory->createBurger(type);
```

**Abstract Factory — consistent family of products:**
*From `Lecture 09/C++ Code/AbstractFactory.cpp`:*
```cpp
class MealFactory {
    virtual Burger* createBurger(string& type) = 0;      // Product 1
    virtual GarlicBread* createGarlicBread(string& type) = 0; // Product 2
};
class SinghBurger : public MealFactory {
    Burger* createBurger(...)      { return new BasicBurger(); }      // regular
    GarlicBread* createGarlicBread(...) { return new BasicGarlicBread(); } // regular
};
class KingBurger : public MealFactory {
    Burger* createBurger(...)      { return new BasicWheatBurger(); }  // wheat
    GarlicBread* createGarlicBread(...) { return new BasicWheatGarlicBread(); } // wheat
};
// Client:
MealFactory* mealFactory = new KingBurger();
Burger* burger       = mealFactory->createBurger(burgerType);
GarlicBread* bread   = mealFactory->createGarlicBread(garlicBreadType);
// Guaranteed: both are wheat-based — the factory ensures consistency ✅
```

**💻 Code walkthrough:**
*(Covered fully in the before/after snippets above — files are `SimpleFactory.cpp`, `FactoryMethod.cpp`, `AbstractFactory.cpp`.)*

**🖼️ UML / diagram:**
No diagram image in the repo for Lecture 09. Mermaid diagram for Abstract Factory (created for this revision):

```mermaid
classDiagram
    class MealFactory {
        <<abstract>>
        +createBurger(type)* Burger
        +createGarlicBread(type)* GarlicBread
    }
    class SinghBurger {
        +createBurger(type) Burger
        +createGarlicBread(type) GarlicBread
    }
    class KingBurger {
        +createBurger(type) Burger
        +createGarlicBread(type) GarlicBread
    }
    class Burger {
        <<abstract>>
        +prepare()* void
    }
    class GarlicBread {
        <<abstract>>
        +prepare()* void
    }
    class BasicBurger
    class BasicWheatBurger
    class BasicGarlicBread
    class BasicWheatGarlicBread

    MealFactory <|-- SinghBurger
    MealFactory <|-- KingBurger
    Burger <|-- BasicBurger
    Burger <|-- BasicWheatBurger
    GarlicBread <|-- BasicGarlicBread
    GarlicBread <|-- BasicWheatGarlicBread
    SinghBurger ..> BasicBurger : creates
    SinghBurger ..> BasicGarlicBread : creates
    KingBurger ..> BasicWheatBurger : creates
    KingBurger ..> BasicWheatGarlicBread : creates
```
> **How to read:** `MealFactory` is abstract. Each concrete factory (`SinghBurger`, `KingBurger`) creates its own consistent family. Products (`Burger`, `GarlicBread`) are abstract — concrete products are created only inside the factories.

**🔗 Connects to:** Factory Method and Abstract Factory are prime examples of OCP (Lecture 05) — extend by adding subclasses. They also use DIP — the client depends on abstract factories and abstract products, never on concrete implementations. Strategy (Lecture 08) is behavioural; Factory is creational — they're complementary.

**❌ Common mistakes:**
- Using Simple Factory everywhere — it's fine for small projects but violates OCP. Know when to upgrade.
- Confusing Factory Method (one product type, subclass decides) with Abstract Factory (multiple related product types).
- Having the client know about concrete product classes — that defeats the whole purpose of the factory.
- Forgetting that Abstract Factory guarantees consistency across a product family — this is its key advantage over Factory Method.

**🎤 Interview one-liners:**
- "Simple Factory is a single class with an if-else; it centralises creation but violates OCP when you add new types."
- "Factory Method moves the `if-else` into subclasses — each concrete factory decides the product, so adding a new product family means adding a new factory subclass."
- "Abstract Factory creates *families* of related objects — it guarantees all products from one factory are consistent, like all items from one themed restaurant being wheat-based."

**🧪 Self-test:**

1. What's the key difference between Simple Factory and Factory Method?
<details><summary>Answer</summary>Simple Factory is a single class with if-else (OCP violating). Factory Method makes the factory itself abstract and each subclass creates its own product — adding a new product type means adding a new factory subclass, not editing existing code.</details>

2. Why use Abstract Factory over just multiple Factory Methods?
<details><summary>Answer</summary>Abstract Factory ensures related products are consistent. If you have UI components (Button, Checkbox), `WindowsFactory` creates Windows-style Button AND Windows-style Checkbox. You can't accidentally mix Windows Button with Mac Checkbox.</details>

3. Where does the client's coupling go in a Factory pattern?
<details><summary>Answer</summary>It moves from "coupled to concrete product class" to "coupled to abstract factory and abstract product." Adding new concrete products/factories requires zero changes to the client.</details>

4. If you're building a cross-platform UI (Windows/Mac/Linux), which Factory pattern fits best and why?
<details><summary>Answer</summary>Abstract Factory — because you need a consistent family (all Windows widgets together, all Mac widgets together). Factory Method would only handle one product at a time.</details>

**⚡ 10-second memory box:**
> - **Simple Factory** = one if-else class, not OCP-safe
> - **Factory Method** = factory is abstract; subclass picks the product
> - **Abstract Factory** = factory creates a *consistent family* of related products

---

## Lecture 10: Singleton Design Pattern

**🎯 In one line:** Singleton ensures only one instance of a class ever exists and provides a global access point to it.

**🧠 The big idea (plain words):**
Some objects should only exist once — a database connection pool, a logger, a configuration manager. If you create multiple instances, you get inconsistent state, wasted resources, or conflicting writes. Singleton solves this by making the constructor private (so no one can call `new`) and providing a static `getInstance()` method that creates the object the first time and returns the same one every time after.

The tricky part: in a multi-threaded environment, two threads might both see `instance == nullptr` simultaneously and both create an instance — breaking the guarantee. The lecture covers four implementations with increasing thread safety.

**🌍 Real-world analogy:**
Think of the **President of a country**. There is exactly one president at any point in time. When people want to interact with the president, they go through the official channel (`getInstance()`). There's no way to elect a second president simultaneously. The Singleton pattern models this "only one, globally accessible" constraint.

**📌 Key concepts:**

| Concept | Meaning |
|---------|---------|
| Private constructor | Prevents `new Singleton()` from outside the class |
| Static instance | The single shared object stored at class level |
| `getInstance()` | The only way to get (and create) the instance |
| Lazy initialisation | Instance created only when first requested (saves resources) |
| Eager initialisation | Instance created at program startup (simple, thread-safe) |
| Mutex / lock | Mechanism to ensure only one thread creates the instance |
| Double-checked locking | Optimisation: check without lock first, then with lock |

**⚠️ The problem it solves:**

*From `Lecture 10/C++ Code/NoSingleton.cpp`:*
```cpp
// ❌ BAD: Every new creates a separate object — no uniqueness guarantee
NoSingleton* s1 = new NoSingleton();
NoSingleton* s2 = new NoSingleton();
cout << (s1 == s2);  // prints 0 (false) — different objects!
```

**Four implementations, escalating thread safety:**

*`SimpleSingleton.cpp` — Lazy, NOT thread-safe:*
```cpp
class Singleton {
    static Singleton* instance;        // shared at class level
    Singleton() { /* private! */ }     // no one can call new
public:
    static Singleton* getInstance() {
        if (instance == nullptr)       // ⚠️ race condition here in multi-thread
            instance = new Singleton();
        return instance;
    }
};
Singleton* Singleton::instance = nullptr;
// s1 == s2? YES (true) — same pointer ✅ (but not safe with threads)
```

*`ThreadSafeLockingSingleton.cpp` — Thread-safe, but slow (locks every call):*
```cpp
static Singleton* getInstance() {
    lock_guard<mutex> lock(mtx);  // lock on EVERY call — expensive
    if (instance == nullptr)
        instance = new Singleton();
    return instance;
}
```

*`ThreadSafeDoubleLockingSingleton.cpp` — Thread-safe, optimised (recommended):*
```cpp
static Singleton* getInstance() {
    if (instance == nullptr) {           // Check 1: no lock (fast path)
        lock_guard<mutex> lock(mtx);     // Lock only if might need to create
        if (instance == nullptr) {       // Check 2: re-check after acquiring lock
            instance = new Singleton();
        }
    }
    return instance;
}
// Most calls skip the lock entirely — only the very first few need it
```

*`ThreadSafeEagerSingleton.cpp` — Created at startup, simplest thread-safe:*
```cpp
// Initialize at static time — C++ guarantees this is thread-safe
Singleton* Singleton::instance = new Singleton();

static Singleton* getInstance() {
    return instance;  // just return it — no checks needed
}
// Downside: created even if never used (wastes resources if heavy)
```

**💻 Code walkthrough:**
*(All four implementations shown above — from `NoSingleton.cpp`, `SimpleSingleton.cpp`, `ThreadSafeLockingSingleton.cpp`, `ThreadSafeDoubleLockingSingleton.cpp`, `ThreadSafeEagerSingleton.cpp`.)*

**🖼️ UML / diagram:**
No diagram image in the repo for Lecture 10. Mermaid diagram created for this revision:

```mermaid
classDiagram
    class Singleton {
        -instance: Singleton*
        -mtx: mutex
        -Singleton()
        +getInstance()$ Singleton*
        +someBusinessMethod() void
    }
    note for Singleton "Constructor is PRIVATE\nOnly getInstance() can create it\n$ means static"
```
> **How to read:** The minus on `instance` means private. The minus on `Singleton()` means private constructor. `$` marks static members. There's only ever one node — the diagram itself mirrors the concept: one class, one instance.

**🔗 Connects to:** Singleton is a Creational pattern (like Factory from Lecture 09). It uses static members and a private constructor — basic C++ concepts. DIP (Lecture 06) is relevant here: if you inject the Singleton via an interface, you can mock it in tests (a common pitfall if you use `getInstance()` everywhere).

**❌ Common mistakes:**
- Using Simple Singleton in multi-threaded code — race condition, two instances get created.
- Locking on every `getInstance()` call — use double-checked locking instead.
- Making everything a Singleton "because it's convenient" — it's a global state, which makes testing hard and hides dependencies.
- Not handling destruction: if the singleton allocates resources, you need a proper destructor.
- Using Singleton when Dependency Injection would be cleaner — prefer DI so components can be tested with mock objects.

**🎤 Interview one-liners:**
- "Singleton ensures exactly one instance by making the constructor private and exposing a static `getInstance()` that returns the same object every time."
- "In multi-threaded code I use double-checked locking — first check without a lock (fast), then lock and check again before creating — to avoid both a race condition and the overhead of locking every call."
- "The main downside is hidden global state — Singletons are hard to mock in tests. I prefer injecting them through an interface when testing is important."

**🧪 Self-test:**

1. Why must the Singleton constructor be private?
<details><summary>Answer</summary>To prevent anyone from calling `new Singleton()` directly. If the constructor is public, callers can create as many instances as they want, defeating the pattern.</details>

2. Why is the Simple (lazy) Singleton unsafe in a multi-threaded environment?
<details><summary>Answer</summary>Two threads can both reach `if (instance == nullptr)` simultaneously, both see null, and both create a new instance. You end up with two singletons — the guarantee is broken.</details>

3. What is double-checked locking and why is it preferred over always locking?
<details><summary>Answer</summary>It checks `instance == nullptr` without a lock first (fast). Only if null does it acquire the lock and check again. After the first creation, the fast path is always taken — no locking overhead on the hot path.</details>

4. When would you choose Eager (startup) initialisation over Lazy initialisation?
<details><summary>Answer</summary>When the singleton is lightweight and always needed, or when you want thread safety without the complexity of locking. Lazy is better when creation is expensive and the singleton might not be needed at all.</details>

5. What's a major testability problem with Singleton and how do you mitigate it?
<details><summary>Answer</summary>Calling `getInstance()` creates a hidden global dependency — you can't swap in a mock for testing. Mitigation: depend on an interface/abstract class and inject the Singleton (or a mock) via constructor injection.</details>

**⚡ 10-second memory box:**
> - **Singleton** = private constructor + static `getInstance()` = one instance, global access
> - Thread safety: **Eager** (start-up) = simple; **Double-checked locking** = fast + safe
> - **Mnemonic: S**ingleton = **S**olitary **S**tatic **S**elf-maker

---

## 📊 Batch Recap: Lectures 06–10

| Lecture | Topic | Core Idea | When to Use |
|---------|-------|-----------|-------------|
| 06 | SOLID Part 2 (ISP, DIP) + LSP Rules | Split fat interfaces; depend on abstractions; LSP has formal rules | Designing interfaces & dependencies — always |
| 07 | Design Patterns Intro + Case Study | Named reusable solutions; Document Editor as a full SOLID application | Before implementing — recognise the pattern, apply it |
| 08 | Strategy Pattern | Encapsulate behaviours as swappable objects; composition over inheritance | When an object needs to vary behaviour at runtime, or many behaviour combinations exist |
| 09 | Factory Patterns (Simple/Method/Abstract) | Centralise & abstract object creation; client never `new`s concrete classes | Whenever you have multiple product variants or families to create |
| 10 | Singleton Pattern | Exactly one instance, globally accessible, with thread-safe creation | Logger, config, DB connection pool — shared stateful resources |

---

## 📋 Cheat Sheet: Lectures 06–10

### SOLID — Complete Table
| Letter | Principle | One-liner | Fix |
|--------|-----------|-----------|-----|
| S | Single Responsibility | One class, one job | Split into focused classes |
| O | Open-Closed | Add don't modify | Abstraction + subclasses |
| L | Liskov Substitution | Child keeps parent's promises | Restructure hierarchy |
| I | Interface Segregation | Don't force unused methods | Split fat interfaces |
| D | Dependency Inversion | Depend on abstractions, inject concretes | Abstract interface + constructor injection |

### Design Patterns Covered

| Pattern | Category | Key Structure | Use When |
|---------|----------|--------------|----------|
| Strategy | Behavioural | Context holds Strategy interface; swappable at runtime | Multiple behaviour variants, avoid subclass explosion |
| Simple Factory | Creational | One class, if-else creates product | Simple; acceptable OCP violation for small projects |
| Factory Method | Creational | Abstract factory, subclass creates product | Multiple product families, OCP needed |
| Abstract Factory | Creational | Abstract factory creates *family* of products | Multiple related products that must stay consistent |
| Singleton | Creational | Private constructor + static getInstance() | One shared instance (logger, config, pool) |

### LSP Formal Rules Summary
| Rule category | Rule | Remember as |
|---------------|------|-------------|
| Signature | Method args: same or wider in child | Child accepts more ✅ |
| Signature | Return type: same or narrower in child | Child returns less ✅ (covariance) |
| Signature | Exceptions: same or narrower in child | Child throws less ✅ |
| Method | Preconditions: child can weaken | Less strict = OK ✅ |
| Method | Postconditions: child can strengthen | Does more = OK ✅ |
| Properties | Invariants: child must maintain | Never break class rules |
| Properties | History: child can't allow new state changes | Don't add forbidden transitions |

### Dependency Injection Quick Reference
```cpp
// ❌ Tight coupling — hard to swap
class Service {
    MySQLDatabase db;  // baked in
};

// ✅ Dependency injection — easy to swap or mock
class Service {
    Database* db;                      // abstraction
public:
    Service(Database* db) : db(db) {}  // injected from outside
};
```

---

## 📚 Concepts Introduced So Far (Updated)

| Concept | Introduced in |
|---------|---------------|
| Object, Class, Attributes, Methods | Lecture 01 |
| Encapsulation | Lecture 02 |
| Abstraction, Abstract class, Concrete class | Lecture 02 |
| Access Modifiers (public, private, protected) | Lecture 02 |
| Getters & Setters | Lecture 02 |
| Inheritance | Lecture 03 |
| Static Polymorphism (Overloading) | Lecture 03 |
| Dynamic Polymorphism (Overriding) | Lecture 03 |
| Virtual functions, Pure virtual functions | Lecture 03 |
| UML Class Diagrams | Lecture 04 |
| Composition vs Aggregation vs Association | Lecture 04 |
| SRP (Single Responsibility Principle) | Lecture 05 |
| OCP (Open-Closed Principle) | Lecture 05 |
| LSP (Liskov Substitution Principle) | Lecture 05 |
| ISP (Interface Segregation Principle) | Lecture 06 |
| DIP (Dependency Inversion Principle) | Lecture 06 |
| Dependency Injection | Lecture 06 |
| LSP Formal Rules (Pre/Post conditions, Invariants, Signature Rules) | Lecture 06 |
| Design Patterns (concept + 3 categories) | Lecture 07 |
| Strategy Pattern | Lecture 08 |
| Composition over Inheritance | Lecture 08 |
| Simple Factory | Lecture 09 |
| Factory Method Pattern | Lecture 09 |
| Abstract Factory Pattern | Lecture 09 |
| Singleton Pattern | Lecture 10 |
| Thread Safety (Mutex, Double-Checked Locking, Eager Init) | Lecture 10 |
