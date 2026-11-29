# 🎓 Low-Level Design — Revision Notes (Part 2)

> **Continues from:** [LLD_Revision_Notes.md](LLD_Revision_Notes.md) (Lectures 01–10)
> **Source:** [Coder Army LLD Playlist](https://youtube.com/playlist?list=PLQEaRBV9gAFvzp6XhcNFpk1WdOcyVo9qT)
> **Repo:** [adityatandon15/Low-Level-Design-Course](https://github.com/adityatandon15/Low-Level-Design-Course)
> **Code language:** C++ (Java equivalents also in repo; snippets here use C++)

**Quick recap of Part 1 (Lectures 01–10):**
OOP pillars → SOLID principles → Design Patterns intro → Strategy → Factory (3 variants) → Singleton.

---

## 📑 Table of Contents

| # | Lecture | Topic |
|---|---------|-------|
| 11 | [Lecture 11](#lecture-11-case-study--tomato-food-ordering-app) | Case Study: Tomato Food Ordering App |
| 12 | [Lecture 12](#lecture-12-observer-design-pattern) | Observer Design Pattern |
| 13 | [Lecture 13](#lecture-13-decorator-design-pattern) | Decorator Design Pattern |
| 14 | [Lecture 14](#lecture-14-combining-patterns--notification-system) | Combining Patterns: Notification System |
| 15 | [Lecture 15](#lecture-15-command-design-pattern) | Command Design Pattern |
| 16 | [Lecture 16](#lecture-16-adapter-design-pattern) | Adapter Design Pattern |
| 17 | [Lecture 17](#lecture-17-facade-design-pattern) | Facade Design Pattern |
| 18 | [Lecture 18](#lecture-18-case-study--music-player-system) | Case Study: Music Player System |
| 19 | [Lecture 19](#lecture-19-composite-design-pattern) | Composite Design Pattern |
| 20 | [Lecture 20](#lecture-20-template-method-design-pattern) | Template Method Design Pattern |

---

## Lecture 11: Case Study — Tomato Food Ordering App

**🎯 In one line:** Applies Strategy, Factory, and Singleton patterns together to build a real-world food ordering system from scratch.

**🧠 The big idea (plain words):**
This lecture is a full case study — the equivalent of a live interview design question. The app is called "Tomato" (a Swiggy/Zomato clone). Instead of coding it as a giant monolith, the design uses multiple patterns working together: a **Facade** (`TomatoApp`) hides complexity from the client, **Singletons** manage restaurants and orders (`RestaurantManager`, `OrderManager`), **Strategy** handles payments (`UpiPaymentStrategy`, `CreditCardPaymentStrategy`), and a **Factory** creates different order types (`NowOrderFactory`, `ScheduledOrderFactory`). The folder structure itself teaches project organisation.

**🌍 Real-world analogy:**
You order on **Swiggy**. You see one clean app screen (the Facade). Behind it, Swiggy has separate teams managing restaurants (RestaurantManager singleton), orders (OrderManager singleton), payments (Strategy), and order scheduling (Factory). The app wires them all together — that's exactly what `TomatoApp.h` does.

**📌 Key concepts:**

| Pattern used | Where it appears | Why |
|---|---|---|
| Facade | `TomatoApp` class | Single entry point hiding all complexity |
| Singleton | `RestaurantManager`, `OrderManager` | Only one list of restaurants/orders should exist |
| Strategy | `PaymentStrategy`, `UpiPaymentStrategy`, `CreditCardPaymentStrategy` | Swappable payment methods |
| Factory Method | `OrderFactory`, `NowOrderFactory`, `ScheduledOrderFactory` | Different order types created differently |
| Model classes | `User`, `Restaurant`, `Cart`, `Order`, `MenuItem` | Data holders representing real entities |

**⚠️ The problem it solves:**
Without this layered design, `main.cpp` would directly create restaurants, process payments, and manage orders itself — a God class. Instead each concern is in its own class/layer:

```
// ❌ BAD: main() does everything
// main() creates restaurants, manages carts, picks payment type, tracks orders...

// ✅ GOOD: TomatoApp is the only thing main() knows
TomatoApp* tomato = new TomatoApp();
Order* order = tomato->checkoutNow(user, "Delivery", new UpiPaymentStrategy("1234567890"));
tomato->payForOrder(user, order);
```

**💻 Code walkthrough:**

*Folder structure from `Lecture 11/C++ Code/Tomato/folderStructure.txt`:*
```
OnlineFoodOrderingSystem/
├── main.cpp                 ← Composition root (wires everything)
├── TomatoApp.h              ← FACADE (what user interacts with)
├── models/                  ← Data: User, Restaurant, Cart, Order, MenuItem
├── managers/                ← Singletons: RestaurantManager, OrderManager
├── strategies/              ← Payment: PaymentStrategy, Upi, CreditCard
├── factories/               ← Order creation: NowOrderFactory, ScheduledOrderFactory
├── services/                ← NotificationService
└── utils/                   ← TimeUtils
```

*From `TomatoApp.h` — the Facade:*
```cpp
class TomatoApp {
public:
    // Hides Singleton access — client never calls RestaurantManager::getInstance()
    vector<Restaurant*> searchRestaurants(const string& location) {
        return RestaurantManager::getInstance()->searchByLocation(location);
    }

    Order* checkoutNow(User* user, const string& orderType,
                       PaymentStrategy* paymentStrategy) {
        // Chooses the right factory internally — client just says "now"
        return checkout(user, orderType, paymentStrategy, new NowOrderFactory());
    }

    void payForOrder(User* user, Order* order) {
        bool isPaymentSuccess = order->processPayment(); // Strategy called here
        if (isPaymentSuccess) {
            new NotificationService()->notify(order);   // notify on success
            user->getCart()->clear();                   // clean up cart
        }
    }
};
```

*From `RestaurantManager.h` — Singleton managing all restaurants:*
```cpp
class RestaurantManager {
    static RestaurantManager* instance;
    RestaurantManager() {}              // private constructor
public:
    static RestaurantManager* getInstance() {
        if (!instance) instance = new RestaurantManager();
        return instance;
    }
    vector<Restaurant*> searchByLocation(string loc) { /* case-insensitive search */ }
};
```

*From `Order.h` — abstract base for all order types:*
```cpp
class Order {
protected:
    PaymentStrategy* paymentStrategy; // strategy injected at creation
public:
    bool processPayment() {
        if (paymentStrategy) { paymentStrategy->pay(total); return true; }
        return false;
    }
    virtual string getType() const = 0; // "Delivery" or "Pickup"
};
```

**🖼️ UML / diagram:**

![Tomato App UML](assets/lecture-11/UML.png)

> **How to read:** The UML shows `TomatoApp` at the top as the Facade touching all subsystems. `RestaurantManager` and `OrderManager` are Singletons (single box, no duplicates). `Order` is abstract with `DeliveryOrder` and `PickupOrder` as children. `OrderFactory` hierarchy creates the right `Order` type. `PaymentStrategy` hierarchy is injected into `Order`.

**🔗 Connects to:** This lecture is a direct application of Singleton (Lecture 10), Strategy (Lecture 08), and Factory Method (Lecture 09) — all used together for the first time in a real design. It also demonstrates SRP and OCP from Lecture 05 through the layered folder structure.

**❌ Common mistakes:**
- Putting all logic in `main.cpp` instead of a Facade class — interviewers want to see layers.
- Making `RestaurantManager` non-singleton: multiple instances would have inconsistent restaurant lists.
- Forgetting that the Factory and Strategy are independent: payment is chosen by the user, order type is a business rule — keep them separate.
- Skipping the model layer: data classes (`User`, `Cart`, `MenuItem`) must be separate from business logic.

**🎤 Interview one-liners:**
- "I'd use a Facade to give the client one clean entry point, Singletons for shared resource managers, Strategy for swappable behaviour like payment, and Factory for creating different types of orders."
- "The folder structure itself communicates design intent: models/ for data, managers/ for Singletons, strategies/ for behaviour, factories/ for creation."

**🧪 Self-test:**

1. Why is `RestaurantManager` a Singleton?
<details><summary>Answer</summary>There should be only one list of all restaurants in the system. Multiple instances would mean inconsistent or duplicated data when searching by location.</details>

2. Why use a Factory for creating orders instead of just `new DeliveryOrder()`?
<details><summary>Answer</summary>The client doesn't need to know whether it's a NowOrder or ScheduledOrder — the factory encapsulates that decision. Adding a new order type only requires a new factory, no changes to `TomatoApp`.</details>

3. Where does the Strategy pattern appear in Tomato?
<details><summary>Answer</summary>`PaymentStrategy` is injected into `Order` at checkout. `UpiPaymentStrategy` and `CreditCardPaymentStrategy` are concrete implementations. The order calls `paymentStrategy->pay(total)` without knowing which one it got.</details>

4. What is a Facade? Why does `TomatoApp` qualify as one?
<details><summary>Answer</summary>A Facade is a class that provides a simple interface to a complex subsystem. `TomatoApp` hides Singletons, Factories, and Strategies behind simple methods like `searchRestaurants()` and `checkoutNow()`. The client never touches the internals.</details>

5. If Tomato adds "group ordering" (multiple users, one cart), which layer would you modify?
<details><summary>Answer</summary>Add a new model (`GroupCart`), possibly a new factory (`GroupOrderFactory`), and update `TomatoApp` to expose a `checkoutGroup()` method. The payment and restaurant layers remain unchanged — that's the power of this design.</details>

**⚡ 10-second memory box:**
> - **Facade** = one clean class that hides the whole system (TomatoApp)
> - **Managers = Singletons**, Payments = **Strategy**, Orders = **Factory**
> - **Mnemonic:** Tomato = **F**acade + **S**ingleton + **S**trategy + **F**actory = **FSSF**

---

## Lecture 12: Observer Design Pattern

**🎯 In one line:** Observer lets one object (Subject) automatically notify many others (Observers) when its state changes — without being tightly coupled to them.

**🧠 The big idea (plain words):**
Imagine a YouTube channel. When it uploads a video, it doesn't personally call each subscriber — they've subscribed and get notified automatically. Observer implements exactly this: a Subject (the channel) maintains a list of Observers (subscribers). When something changes, it loops through the list and calls `update()` on each. The Subject doesn't know who subscribed or what they'll do with the notification — it just calls `update()`. Observers can subscribe and unsubscribe at any time.

**🌍 Real-world analogy:**
**YouTube notifications.** You subscribe (register as observer). When CoderArmy uploads a video, YouTube (the subject) calls your bell icon (your `update()`). You can hit "unsubscribe" anytime. YouTube doesn't store your phone number or email — it just calls a standard method on whoever is subscribed.

**📌 Key concepts:**

| Term | Meaning | Example |
|------|---------|---------|
| Subject / Observable | The object being watched; holds a list of observers | `Channel` — has the subscriber list |
| Observer / Subscriber | Reacts when the Subject changes | `Subscriber` — gets notified on new video |
| `subscribe()` | Adds an observer to the list | `channel->subscribe(subs1)` |
| `unsubscribe()` | Removes an observer | `channel->unsubscribe(subs1)` |
| `notifySubscribers()` | Calls `update()` on all observers | Called inside `uploadVideo()` |
| `update()` | The observer's reaction method | Prints "Hey Varun, check out this video!" |

**⚠️ The problem it solves:**

**Without Observer (bad):** The channel hard-codes every subscriber and manually calls each one:
```cpp
// ❌ BAD: Channel knows about every specific subscriber
void uploadVideo(string title) {
    varun->watchVideo(title);    // tightly coupled — what if Varun unsubscribes?
    tarun->receiveAlert(title);  // different method names — no contract
    // Adding a new subscriber means editing this method!
}
```

**With Observer (good):** Channel only knows the `ISubscriber` interface:
```cpp
// ✅ GOOD: Channel knows nothing about WHO subscribes
void uploadVideo(const string& title) {
    latestVideo = title;
    notifySubscribers(); // calls update() on each — works for 1 or 1 million subscribers
}
```

**💻 Code walkthrough:**

*From `Lecture 12/C++ Code/ObserverDesignPattern.cpp`:*
```cpp
// Step 1: Define the Observer interface
class ISubscriber {
public:
    virtual void update() = 0;      // contract: "I will react when notified"
};

// Step 2: Define the Subject interface
class IChannel {
public:
    virtual void subscribe(ISubscriber* s) = 0;
    virtual void unsubscribe(ISubscriber* s) = 0;
    virtual void notifySubscribers() = 0;
};

// Step 3: Concrete Subject
class Channel : public IChannel {
    vector<ISubscriber*> subscribers;
    string latestVideo;
public:
    void subscribe(ISubscriber* s) override {
        // avoids duplicates using find()
        if (find(subscribers.begin(), subscribers.end(), s) == subscribers.end())
            subscribers.push_back(s);
    }
    void unsubscribe(ISubscriber* s) override {
        auto it = find(subscribers.begin(), subscribers.end(), s);
        if (it != subscribers.end()) subscribers.erase(it);
    }
    void notifySubscribers() override {
        for (ISubscriber* sub : subscribers)
            sub->update();           // calls each observer — no coupling!
    }
    void uploadVideo(const string& title) {
        latestVideo = title;
        cout << "[" << name << " uploaded \"" << title << "\"]\n";
        notifySubscribers();         // trigger the notification cascade
    }
    string getVideoData() { return "Checkout our new Video: " + latestVideo; }
};

// Step 4: Concrete Observer
class Subscriber : public ISubscriber {
    string name;
    Channel* channel;
public:
    void update() override {
        cout << "Hey " << name << "," << channel->getVideoData() << "\n";
    }
};

// Usage
channel->subscribe(subs1);
channel->subscribe(subs2);
channel->uploadVideo("Observer Pattern Tutorial"); // both notified
channel->unsubscribe(subs1);
channel->uploadVideo("Decorator Pattern Tutorial"); // only subs2 notified
```

**🖼️ UML / diagram:**

![Observer Pattern UML](assets/lecture-12/StandardUML.jpg)

> **How to read:** `IChannel` (Subject interface) has `subscribe`, `unsubscribe`, `notifySubscribers`. `Channel` implements it and holds a list of `ISubscriber*`. `ISubscriber` (Observer interface) has one method: `update()`. `Subscriber` implements it. The arrow from `Subscriber` to `Channel` shows it queries the channel for the latest video title in `update()`.

**🔗 Connects to:** Observer is the foundation for event-driven systems. It directly builds on Abstraction (Lecture 02) — both Subject and Observer depend on interfaces, not concrete classes. Lecture 14 combines Observer with Decorator and Strategy in a Notification System.

**❌ Common mistakes:**
- Forgetting to handle duplicates in `subscribe()` — the repo uses `find()` to prevent double-registration.
- Not removing observers before they're deleted — if a deleted observer's pointer stays in the list, calling `update()` on it crashes.
- Letting observers call back into the subject during `notifySubscribers()` — can cause infinite loops.
- Tight coupling: Observer pulling data from Subject vs Subject pushing data. The repo uses a pull model (observer calls `channel->getVideoData()`).

**🎤 Interview one-liners:**
- "Observer defines a one-to-many dependency: when the Subject changes, all registered Observers are notified automatically via a standard `update()` interface."
- "It decouples the publisher from subscribers — the channel doesn't know who's watching, just that they implement `update()`."
- "Real-world uses: event listeners in UI frameworks, pub-sub message queues, stock price alerts."

**🧪 Self-test:**

1. What are the two roles in Observer, and what does each do?
<details><summary>Answer</summary>Subject (Observable): maintains a list of observers, notifies them when state changes. Observer: registers with the subject and reacts in `update()` when notified.</details>

2. How is Observer different from just calling methods directly?
<details><summary>Answer</summary>Direct calls create tight coupling — the subject must know every subscriber's class and method name. Observer uses a standard `update()` interface, so the subject is completely decoupled from who's listening.</details>

3. What happens if you forget to `unsubscribe()` before an observer object is deleted?
<details><summary>Answer</summary>The subject still holds a dangling pointer to the deleted observer. When `notifySubscribers()` runs next, calling `update()` on that pointer causes undefined behaviour (crash or garbage).</details>

4. In the YouTube example, what is the "push" vs "pull" model?
<details><summary>Answer</summary>Push: Subject sends the data along with the notification (`update(videoTitle)`). Pull: Subject just calls `update()` and the Observer fetches data itself (`channel->getVideoData()`). The repo uses pull — the subscriber calls `channel->getVideoData()` inside `update()`.</details>

**⚡ 10-second memory box:**
> - **Subject** holds a list of **Observers** and calls `update()` on all of them when state changes
> - Observers `subscribe()` / `unsubscribe()` at any time — no coupling to each other
> - **Mnemonic: O**bserver = **O**pt-in notification system

---

## Lecture 13: Decorator Design Pattern

**🎯 In one line:** Decorator adds new behaviour to an object dynamically by wrapping it in another object, without changing the original class.

**🧠 The big idea (plain words):**
In Mario, you start with basic Mario. Pick up a mushroom → taller Mario. Pick up a gun → shooting Mario. Pick up a star → invincible Mario for a while. Each power-up wraps around the previous version of Mario, stacking abilities. That's exactly the Decorator pattern: you have a base object (Mario) and each decorator wraps it, adding its feature by calling the wrapped object first and then adding something extra. The key insight is that **both the base object and every decorator implement the same interface** — so you can stack any number of decorators in any order.

**🌍 Real-world analogy:**
**Coffee at Starbucks.** You start with a plain espresso (the base). Add milk → new price, new description. Add caramel → another layer. Add cream → another layer. Each "add-on" wraps the previous order. `getPrice()` on the outermost layer adds its price and delegates to the wrapped object below. Any combination works without creating `EspressoWithMilkAndCaramelAndCream` as its own class.

**📌 Key concepts:**

| Term | Meaning | Example |
|------|---------|---------|
| Component interface | The common type everyone implements | `Character` with `getAbilities()` |
| Concrete component | The base object being decorated | `Mario` — basic character |
| Abstract decorator | "Is-a" Component + "has-a" Component | `CharacterDecorator` wraps a `Character*` |
| Concrete decorator | Adds one specific feature | `HeightUp`, `GunPowerUp`, `StarPowerUp` |
| Wrapping chain | Each decorator delegates to the wrapped object | `StarPowerUp → GunPowerUp → HeightUp → Mario` |

**⚠️ The problem it solves:**

**Without Decorator (bad):** Create a subclass for every combination:
```cpp
// ❌ BAD: class explosion with inheritance
class MarioWithHeightUp {};
class MarioWithGun {};
class MarioWithHeightUpAndGun {};      // 2 power-ups → more classes
class MarioWithHeightUpAndGunAndStar {}; // 3 power-ups → even more!
// N power-ups = 2^N subclasses. Unusable.
```

**With Decorator (good):** Stack any combination at runtime:
```cpp
// ✅ GOOD: same interface, unlimited stacking
Character* mario = new Mario();
mario = new HeightUp(mario);     // wrap with height
mario = new GunPowerUp(mario);   // wrap with gun
mario = new StarPowerUp(mario);  // wrap with star
mario->getAbilities();           // "Mario with HeightUp with Gun with Star Power"
```

**💻 Code walkthrough:**

*From `Lecture 13/C++ Code/DecoratorPattern.cpp`:*
```cpp
// Step 1: Component interface — everyone must implement this
class Character {
public:
    virtual string getAbilities() const = 0;
};

// Step 2: Concrete component — the base object
class Mario : public Character {
public:
    string getAbilities() const override { return "Mario"; }
};

// Step 3: Abstract decorator — IS-A Character AND HAS-A Character
class CharacterDecorator : public Character {
protected:
    Character* character;         // the wrapped object (can be Mario or another decorator)
public:
    CharacterDecorator(Character* c) : character(c) {}
};

// Step 4: Concrete decorators — each adds ONE feature
class HeightUp : public CharacterDecorator {
public:
    HeightUp(Character* c) : CharacterDecorator(c) {}
    string getAbilities() const override {
        return character->getAbilities() + " with HeightUp"; // delegate + add
    }
};
class GunPowerUp : public CharacterDecorator {
public:
    GunPowerUp(Character* c) : CharacterDecorator(c) {}
    string getAbilities() const override {
        return character->getAbilities() + " with Gun";
    }
};

// Usage: stack decorators in any order
Character* mario = new Mario();
mario = new HeightUp(mario);     // mario points to HeightUp wrapping Mario
mario = new GunPowerUp(mario);   // mario points to GunPowerUp wrapping HeightUp wrapping Mario
cout << mario->getAbilities();   // → "Mario with HeightUp with Gun"
```
> **Why:** `mario = new HeightUp(mario)` replaces the pointer — now `mario` refers to a `HeightUp` that wraps the old `Mario`. Calling `getAbilities()` chains through the whole stack.

**🖼️ UML / diagram:**

![Decorator Pattern UML](assets/lecture-13/StandardUML.jpeg)

> **How to read:** `Character` is the interface at top. `Mario` (left) is the concrete component. `CharacterDecorator` (middle) both inherits from `Character` (is-a) AND holds a `Character*` reference (has-a) — this dual relationship is the heart of Decorator. `HeightUp`, `GunPowerUp`, `StarPowerUp` are concrete decorators that inherit from `CharacterDecorator`.

**🔗 Connects to:** Decorator uses the same interface trick as Abstraction (Lecture 02). It's an alternative to inheritance for adding behaviour — compare it to Strategy (Lecture 08) which swaps behaviour, while Decorator *adds* behaviour on top. It's also used in Lecture 14's Notification System.

**❌ Common mistakes:**
- Using inheritance to add features instead of Decorator — leads to class explosion.
- Forgetting that the decorator must implement the **same interface** as the component — otherwise you can't chain them.
- Confusing Decorator with Inheritance: Decorator wraps at runtime; Inheritance is fixed at compile time.
- Memory management: each `new HeightUp(mario)` creates a new object wrapping the old one. Deleting the outermost will chain-delete if destructors are correct.

**🎤 Interview one-liners:**
- "Decorator adds behaviour dynamically by wrapping an object in another object that implements the same interface — without modifying the original class."
- "It solves the class-explosion problem: instead of one subclass per feature combination, I stack lightweight decorators at runtime."
- "The key structure: Decorator is both IS-A Component (same interface) and HAS-A Component (holds the wrapped object)."

**🧪 Self-test:**

1. What is the "dual relationship" that makes Decorator work?
<details><summary>Answer</summary>The decorator IS-A Component (inherits the interface, so clients treat it identically) AND HAS-A Component (holds the wrapped object it delegates to). This is what enables the chaining.</details>

2. How many subclasses would you need for 4 power-ups without Decorator?
<details><summary>Answer</summary>Up to 2^4 = 16 combinations (each subset of 4 power-ups). With Decorator, you need exactly 4 concrete decorator classes — stack them in any order at runtime.</details>

3. What's the output of `mario->getAbilities()` after wrapping Mario with HeightUp then GunPowerUp?
<details><summary>Answer</summary>"Mario with HeightUp with Gun" — `GunPowerUp.getAbilities()` calls `character->getAbilities()` (which runs `HeightUp`, which calls `Mario`) and appends " with Gun".</details>

4. How is Decorator different from Strategy?
<details><summary>Answer</summary>Strategy *replaces* a behaviour (swap one algorithm for another). Decorator *adds* new behaviour on top of existing behaviour, while keeping the original intact underneath.</details>

5. What happens when you `delete mario` after three levels of wrapping?
<details><summary>Answer</summary>If each decorator's destructor calls `delete character`, deletion chains: `StarPowerUp` deletes `GunPowerUp`, which deletes `HeightUp`, which deletes `Mario`. The repo's `~StarPowerUp()` explicitly shows this.</details>

**⚡ 10-second memory box:**
> - **Decorator** = wrap an object in another that implements the same interface + adds a feature
> - IS-A (same interface) + HAS-A (holds wrapped object) = unlimited stacking at runtime
> - **Mnemonic: D**ecorator = **D**ynamic **D**ressing (layering clothes on the same body)

---

## Lecture 14: Combining Patterns — Notification System

**🎯 In one line:** Shows Observer + Decorator + Strategy + Singleton working together in one real-world Notification System design.

**🧠 The big idea (plain words):**
This lecture is a mini case study that combines three patterns you've already learned. The problem: build a notification system where a notification can be decorated (add timestamp, signature) and sent via multiple channels (email, SMS, popup), and any number of system components can listen for new notifications. The solution:
- **Singleton** `NotificationService` — one global notification hub
- **Observer** `NotificationObservable` — notifies all listeners when a new notification arrives
- **Decorator** on `INotification` — stacks timestamp and signature onto the base message
- **Strategy** `INotificationStrategy` — each delivery channel (email, SMS, popup) is a swappable strategy used inside `NotificationEngine`

**🌍 Real-world analogy:**
Think of **Swiggy order notifications**. One notification event fires (`NotificationObservable`). A logger records it (Observer 1). A delivery engine (Observer 2) then sends it via email, SMS and popup (Strategies). The notification itself may carry a timestamp and signature (Decorators). One event → many reactions, one message → many delivery channels.

**📌 Key concepts:**

| Pattern | Class in code | Role |
|---------|--------------|------|
| Singleton | `NotificationService` | One global hub; prevents multiple notification pipelines |
| Observer | `NotificationObservable`, `IObserver`, `Logger`, `NotificationEngine` | Notify multiple listeners when notification fires |
| Decorator | `INotificationDecorator`, `TimestampDecorator`, `SignatureDecorator` | Wrap notification to add timestamp/signature |
| Strategy | `INotificationStrategy`, `EmailStrategy`, `SMSStrategy`, `PopUpStrategy` | Pluggable delivery channels |

**⚠️ The problem it solves:**

Without these patterns you'd have one class that:
- Hardcodes email + SMS + popup delivery
- Hardcodes timestamp/signature formatting in the message
- Has no way to add new observers (e.g., analytics logger) without editing the class

With the patterns combined:
```cpp
// Decorate the message
INotification* n = new SimpleNotification("Your order has been shipped!");
n = new TimestampDecorator(n);              // wraps: adds "[2025-04-13]"
n = new SignatureDecorator(n, "Customer Care"); // wraps: adds signature

// Send through the service — Observer fires automatically
notificationService->sendNotification(n);
// Logger::update() fires → logs it
// NotificationEngine::update() fires → sends via Email + SMS + Popup
```

**💻 Code walkthrough:**

*From `Lecture 14/C++ Code/NotificationSystem.cpp` — the full pipeline:*
```cpp
// 1. DECORATOR — wrapping the notification content
class INotification { virtual string getContent() const = 0; };
class SimpleNotification : public INotification { /* plain text */ };
class TimestampDecorator : public INotification {   // IS-A + HAS-A
    INotification* notification;
    string getContent() const override {
        return "[2025-04-13 14:22:00] " + notification->getContent(); // delegate + add
    }
};
class SignatureDecorator : public INotification {
    string getContent() const override {
        return notification->getContent() + "\n-- Customer Care\n";
    }
};

// 2. OBSERVER — fires when new notification arrives
class NotificationObservable : public IObservable {
    vector<IObserver*> observers;
    INotification* currentNotification;
    void setNotification(INotification* n) {
        currentNotification = n;
        notifyObservers();          // triggers all registered observers
    }
};

// 3. STRATEGY inside Observer — NotificationEngine uses multiple delivery strategies
class NotificationEngine : public IObserver {
    vector<INotificationStrategy*> notificationStrategies; // email, SMS, popup
    void update() override {
        string content = notificationObservable->getNotificationContent();
        for (auto strategy : notificationStrategies)
            strategy->sendNotification(content); // each strategy delivers differently
    }
};

// 4. SINGLETON — one entry point
class NotificationService {
    static NotificationService* instance;
    NotificationObservable* observable;
    NotificationService() { observable = new NotificationObservable(); }
public:
    static NotificationService* getInstance() { /* lazy singleton */ }
    void sendNotification(INotification* n) { observable->setNotification(n); }
};
```

*`NotificationSystemUpdated.cpp`* refactors so `Logger` and `NotificationEngine` self-register in their constructors using `NotificationService::getInstance()` — this simplifies setup by removing manual `addObserver()` calls from main.

**🖼️ UML / diagram:**

![Notification System UML](assets/lecture-14/UML.jpeg)

> **How to read:** `NotificationService` (Singleton) owns `NotificationObservable`. Two concrete observers (`Logger`, `NotificationEngine`) implement `IObserver`. `NotificationEngine` holds multiple `INotificationStrategy` objects. `INotification` has a decorator chain: `SimpleNotification` as the base, `TimestampDecorator` and `SignatureDecorator` wrapping it. When `sendNotification()` is called, the full chain fires automatically.

**🔗 Connects to:** This lecture is the "patterns working together" capstone for Lectures 08–13. Strategy from Lecture 08, Observer from Lecture 12, Decorator from Lecture 13, Singleton from Lecture 10 — all combined. This is exactly the kind of design you'd sketch in a system design interview.

**❌ Common mistakes:**
- Putting all notification logic in one class — misses the patterns and creates a God class.
- Forgetting that `NotificationEngine` is an Observer (it reacts to notifications) AND uses Strategy internally (it delivers via multiple channels) — these are different concerns at different levels.
- Not using Decorator for the message — if you hardcode timestamp/signature into `SimpleNotification`, you can't remove them or add new formatting without editing the class.
- Registering observers manually in `main()` instead of in constructors (the Updated version fixes this).

**🎤 Interview one-liners:**
- "I'd use Observer to notify multiple system components, Decorator to enrich the message, and Strategy to deliver via different channels — with a Singleton service as the entry point."
- "Each pattern has a distinct role: Singleton = one hub, Observer = fan-out to listeners, Decorator = message enrichment, Strategy = delivery method."

**🧪 Self-test:**

1. Why is `NotificationService` a Singleton?
<details><summary>Answer</summary>There should be one notification pipeline in the system. Multiple instances would mean some observers are registered on one pipeline and miss notifications sent through another.</details>

2. What is the role of `NotificationEngine`? Which two patterns does it combine?
<details><summary>Answer</summary>It's both an Observer (implements `IObserver`, reacts to `update()`) and a Strategy context (holds a list of `INotificationStrategy` and delegates delivery to each). It sits at the intersection of Observer and Strategy.</details>

3. How does the Decorator chain affect `getContent()`?
<details><summary>Answer</summary>`SignatureDecorator.getContent()` calls `TimestampDecorator.getContent()`, which calls `SimpleNotification.getContent()`. The result is: `"[timestamp] Your order has been shipped!\n-- Customer Care\n"`. The chain builds the string from inside out.</details>

4. What's the difference between `NotificationSystem.cpp` and `NotificationSystemUpdated.cpp`?
<details><summary>Answer</summary>In the original, `main()` manually calls `addObserver()` on the observable. In the Updated version, `Logger()` and `NotificationEngine()` constructors call `NotificationService::getInstance()->getObservable()->addObserver(this)` — self-registration, cleaner client code.</details>

**⚡ 10-second memory box:**
> - **Singleton** = one hub → **Observer** = fan-out → **Strategy** = delivery channels
> - **Decorator** wraps the notification message to add timestamp/signature
> - **Mnemonic:** Notification flow: **S**end → **O**bservers react → **D**ecorated message → **S**trategy delivers = **SODS**

---

## Lecture 15: Command Design Pattern

**🎯 In one line:** Command encapsulates a request as an object, letting you parameterise buttons, support undo, queue requests, and log operations.

**🧠 The big idea (plain words):**
You have a TV remote with buttons. Each button does something different — one turns on the light, another the fan. The remote (Invoker) shouldn't know the wiring of your house (the Receiver). Instead, each button holds a Command object. The Command knows the Receiver and what action to call. Pressing the button just calls `command->execute()`. The remote stays dumb about what's connected — you can reassign any button to any device. Bonus: `undo()` reverses the last action.

**🌍 Real-world analogy:**
A **TV remote control**. The remote (Invoker) has buttons. You program button 0 to control the living room light, button 1 to control the ceiling fan. The remote doesn't hardwire the light — you configure it. Pressing button 0 calls `execute()` (light on); pressing it again calls `undo()` (light off). Swapping button 0 to control the AC? Just set a new Command — no rewiring the remote.

**📌 Key concepts:**

| Term | Meaning | Example |
|------|---------|---------|
| Command interface | Declares `execute()` and `undo()` | Abstract `Command` class |
| Concrete Command | Wraps a Receiver; implements execute/undo | `LightCommand`, `FanCommand` |
| Receiver | The actual object doing the work | `Light`, `Fan` |
| Invoker | Holds Commands; triggers them without knowing what they do | `RemoteController` |
| Client | Creates Commands and programs the Invoker | `main()` — wires light to button 0 |
| Undo | Reverses the last command | Second press of same button calls `undo()` |

**⚠️ The problem it solves:**

**Without Command (bad):** Remote knows about every device directly:
```cpp
// ❌ BAD: Remote is tightly coupled to devices
class RemoteController {
    Light* light; Fan* fan;
    void pressButton0() { light->on(); }   // hardcoded
    void pressButton1() { fan->on(); }     // hardcoded — add AC? edit Remote
};
```

**With Command (good):** Remote only knows the `Command` interface:
```cpp
// ✅ GOOD: Remote holds Commands, knows nothing about Light/Fan
class RemoteController {
    Command* buttons[4];
    void pressButton(int idx) {
        if (!buttonPressed[idx]) buttons[idx]->execute();  // ON
        else                     buttons[idx]->undo();     // OFF (toggle)
        buttonPressed[idx] = !buttonPressed[idx];
    }
};
// Programming the remote:
remote->setCommand(0, new LightCommand(livingRoomLight));
remote->setCommand(1, new FanCommand(ceilingFan));
// Swap button 0 to control AC? Just setCommand(0, new ACCommand(ac));
```

**💻 Code walkthrough:**

*From `Lecture 15/C++ Code/CommandPattern.cpp`:*
```cpp
// Step 1: Command interface with execute and undo
class Command {
public:
    virtual void execute() = 0;
    virtual void undo() = 0;
};

// Step 2: Receivers — the actual work-doers
class Light { public: void on(); void off(); };
class Fan   { public: void on(); void off(); };

// Step 3: Concrete Commands — wrap receiver + map execute/undo to receiver methods
class LightCommand : public Command {
    Light* light;
public:
    LightCommand(Light* l) : light(l) {}
    void execute() override { light->on();  }   // "execute" = turn on
    void undo()    override { light->off(); }   // "undo" = turn off
};
class FanCommand : public Command {
    Fan* fan;
public:
    void execute() override { fan->on();  }
    void undo()    override { fan->off(); }
};

// Step 4: Invoker — holds and triggers Commands
class RemoteController {
    Command* buttons[4];
    bool buttonPressed[4];       // tracks toggle state
public:
    void setCommand(int idx, Command* cmd) { buttons[idx] = cmd; }
    void pressButton(int idx) {
        if (!buttonPressed[idx]) buttons[idx]->execute(); // first press: ON
        else                     buttons[idx]->undo();    // second press: OFF
        buttonPressed[idx] = !buttonPressed[idx];
    }
};

// Step 5: Client wires it all together
remote->setCommand(0, new LightCommand(livingRoomLight));
remote->setCommand(1, new FanCommand(ceilingFan));
remote->pressButton(0);  // Light ON
remote->pressButton(0);  // Light OFF (undo)
remote->pressButton(1);  // Fan ON
```

**🖼️ UML / diagram:**

**Standard UML:**
![Command Pattern Standard UML](assets/lecture-15/StandardUML.jpg)

**Example UML (Lecture-specific):**
![Command Pattern Example UML](assets/lecture-15/ExampleUML.jpg)

> **How to read (Standard UML):** `Command` interface (top) has `execute()` and `undo()`. `RemoteController` (Invoker, left) holds a list of `Command*`. Concrete Commands (`LightCommand`, `FanCommand`) implement `Command` and hold a reference to their Receiver (`Light`, `Fan`). Arrow from Invoker to Command = "uses". Arrow from ConcreteCommand to Receiver = "calls methods on".
>
> **How to read (Example UML):** Shows the specific Light/Fan wiring — `RemoteController` → `LightCommand` → `Light` and `RemoteController` → `FanCommand` → `Fan`.

**🔗 Connects to:** Command uses the same interface + polymorphism principle from Lectures 02–03. It's related to Strategy (Lecture 08) — Strategy swaps an algorithm, Command encapsulates a request. Both use composition. Command adds `undo()` and the ability to queue/log requests, which Strategy doesn't have.

**❌ Common mistakes:**
- Putting device logic inside the Invoker (Remote) — violates SRP; keep Receiver logic in Receivers.
- Not implementing `undo()` — Command without undo is just a roundabout method call. The undo is the main benefit.
- One Command per device method (LightOnCommand, LightOffCommand as separate classes) — the repo's toggle approach using one command and `buttonPressed` state is cleaner.
- Confusing Command with Strategy: Command is about *what to do* (request + undo + history), Strategy is about *how to do* (algorithm selection).

**🎤 Interview one-liners:**
- "Command encapsulates a request as an object, decoupling the Invoker from the Receiver — the remote doesn't know what it's controlling, just that it calls `execute()` and `undo()`."
- "It enables undo, macro commands (a list of commands), and request queuing — things that are impossible if you call methods directly."
- "Real uses: text editor Ctrl+Z, database transaction rollback, task queues in job schedulers."

**🧪 Self-test:**

1. What are the four roles in Command and what does each do?
<details><summary>Answer</summary>Command (interface: execute+undo), ConcreteCommand (wraps Receiver; maps execute/undo to Receiver methods), Receiver (does the actual work: Light.on/off), Invoker (holds Commands, calls execute/undo without knowing Receiver).</details>

2. How do you add an Air Conditioner to the remote without changing `RemoteController`?
<details><summary>Answer</summary>Create `AC` class (Receiver) and `ACCommand : public Command` (wraps AC). Then `remote->setCommand(2, new ACCommand(myAC))`. Zero changes to `RemoteController`.</details>

3. What enables undo in the repo's toggle implementation?
<details><summary>Answer</summary>The `buttonPressed[idx]` boolean. First press → `execute()` and set to true. Second press → `undo()` and set to false. The Command itself has both methods; the Invoker decides which to call based on state.</details>

4. How is Command different from Strategy?
<details><summary>Answer</summary>Strategy encapsulates *how* something is done (algorithm selection, swappable). Command encapsulates *what* is requested (a full request object with undo, queuing, logging capabilities). Command wraps a request; Strategy wraps an algorithm.</details>

5. What would a "macro command" look like? (Stretch question)
<details><summary>Answer</summary>A `MacroCommand : public Command` that holds a `vector<Command*>`. Its `execute()` calls `execute()` on each. Its `undo()` calls `undo()` in reverse order. E.g., "Home mode" → lights on + AC on + fan on with one button press.</details>

**⚡ 10-second memory box:**
> - **Command** = encapsulate a request as an object; Invoker calls `execute()`/`undo()` without knowing the Receiver
> - 4 roles: **C**ommand interface · **C**oncrete command · **R**eceiver · **I**nvoker
> - **Mnemonic: C**ommand = **C**lick, **R**eceiver **R**eacts, **I**nvoker stays **I**gnorant

---

## 📊 Batch Recap: Lectures 11–15

| Lecture | Topic | Core Idea | When to Use |
|---------|-------|-----------|-------------|
| 11 | Tomato Case Study | Apply Facade + Singleton + Strategy + Factory together in a real food-ordering system | Any multi-pattern system design interview question |
| 12 | Observer Pattern | Subject notifies many Observers via `update()` — loose coupling between publisher and subscribers | Event systems, notifications, pub-sub, UI listeners |
| 13 | Decorator Pattern | Wrap objects to add behaviour dynamically without subclassing; stack multiple decorators | Adding optional features, avoiding class explosion, coffee/Mario power-ups |
| 14 | Notification System | Observer + Decorator + Strategy + Singleton combined in one real design | Multi-channel notification systems, any "fan-out + enrich + deliver" pipeline |
| 15 | Command Pattern | Encapsulate a request as an object; decouple Invoker from Receiver; enable undo | Remote controls, undo/redo, task queues, transaction rollback |

---

## 📋 Cheat Sheet: Lectures 11–15

### Patterns Covered

| Pattern | Category | Key Structure | Solves |
|---------|----------|--------------|--------|
| Facade | Structural | One class hiding a complex subsystem | "Too many classes to talk to" |
| Observer | Behavioural | Subject → list of Observers → `update()` | "One event, many reactions" |
| Decorator | Structural | IS-A + HAS-A same interface; stack wrappers | "Add features without subclassing" |
| Command | Behavioural | Command wraps Receiver; Invoker calls execute/undo | "Decouple button from action; enable undo" |

### Pattern Relationships Quick Reference

```
Observer vs Command:
  Observer: Subject fires, Observers react (1 event → many)
  Command:  Invoker fires, one Receiver reacts (1 button → 1 action)

Decorator vs Strategy:
  Decorator: ADDS behaviour on top of existing (layering)
  Strategy:  REPLACES behaviour (swapping algorithm)

Facade vs Singleton:
  Facade: Hides complexity of a subsystem (structural)
  Singleton: Ensures one instance exists (creational)
```

### Combining Patterns (Notification System Template)
```
Client
  → NotificationService (Singleton)       — one hub
      → NotificationObservable (Observer) — fan-out to listeners
          → Logger (Observer)             — log the notification
          → NotificationEngine (Observer + Strategy) — deliver via channels
              → EmailStrategy
              → SMSStrategy
              → PopUpStrategy
  INotification decorated with:
      SimpleNotification → TimestampDecorator → SignatureDecorator
```

### When to Use Which Pattern (Decision Guide)

| Situation | Pattern |
|-----------|---------|
| Many objects need to react to one event | Observer |
| Need to add features without subclassing | Decorator |
| Need to decouple "who triggers" from "who acts" | Command |
| Need undo / redo | Command |
| Complex subsystem needs a simple interface | Facade |
| One entry point for a shared resource | Singleton |
| Swappable algorithms | Strategy |
| Object creation varies by type/family | Factory |

---

## 📚 Concepts Introduced in This File (Lectures 11–15)

| Concept | Introduced in |
|---------|---------------|
| Facade Pattern | Lecture 11 |
| Layered project structure (models/managers/strategies/factories) | Lecture 11 |
| Observer Pattern (Subject, Observer, subscribe, unsubscribe, notify) | Lecture 12 |
| Push vs Pull model in Observer | Lecture 12 |
| Decorator Pattern (IS-A + HAS-A same interface, stacking) | Lecture 13 |
| Combining multiple patterns in one design | Lecture 14 |
| Self-registering observers | Lecture 14 |
| Command Pattern (Invoker, Command, Receiver, Client) | Lecture 15 |
| Undo/Redo via Command | Lecture 15 |
| Macro commands | Lecture 15 |

> **Cross-reference with Part 1:** Strategy (L08), Factory (L09), Singleton (L10) are all used in Lecture 11. Observer (L12) and Decorator (L13) are combined in Lecture 14.

---

## Lecture 16: Adapter Design Pattern

**🎯 In one line:** Wrap an incompatible class so it looks like what your code already expects, without modifying either.

**🧠 The big idea (plain words):**
You have two things that don't fit together: your code expects one "shape" of interface, but you have a third-party class with a totally different interface. Instead of rewriting either, you create an **Adapter** — a wrapper class that sits between them, translating calls from one format to the other. It's like a plug adapter when you travel abroad: same electricity, different hole shape. The repo's example converts an XML-producing service into the JSON format the client needs.

**🌍 Real-world analogy:**
You're in Europe, but your phone charger has an Indian 3-pin plug. The wall socket is a 2-pin European one. You buy a **travel adapter** — it doesn't change your charger or the wall socket, it just bridges the gap. That's exactly what `XmlDataProviderAdapter` does: it bridges `XmlDataProvider` (the adaptee) and `IReports` (the target interface).

**📌 Key concepts:**

| Term | Meaning | Example |
|------|---------|---------|
| **Target Interface** | What your client code expects | `IReports` with `getJsonData()` |
| **Adaptee** | The class that does the work but has the "wrong" interface | `XmlDataProvider` with `getXmlData()` |
| **Adapter** | The wrapper that makes the adaptee look like the target | `XmlDataProviderAdapter` |
| **Client** | Your code that only knows about the target interface | `Client::getReport()` |

**⚠️ The problem it solves:**

*Bad design* — Modify the existing `XmlDataProvider` to return JSON, breaking everything else that uses XML:
```cpp
// BAD: changing the adaptee to suit one client breaks all other XML consumers
class XmlDataProvider {
    string getJsonData() { ... } // ← now XML is broken for everyone else
};
```

*Good design* — Add an adapter, touch nothing:
```cpp
// GOOD: XmlDataProvider stays unchanged; adapter translates
class XmlDataProviderAdapter : public IReports {
    XmlDataProvider* xmlProvider;
    string getJsonData(const string& data) override {
        string xml = xmlProvider->getXmlData(data); // speak XML to adaptee
        // ... parse XML, return JSON to client
        return "{\"name\":\"Alice\", \"id\":42}";
    }
};
```

**💻 Code walkthrough:**

From `AdpaterPattern.cpp`:

```cpp
// Target: what the client expects
class IReports {
public:
    virtual string getJsonData(const string& data) = 0;
};

// Adaptee: third-party XML provider — we can't/won't change this
class XmlDataProvider {
public:
    string getXmlData(const string& data) {
        // parses "Alice:42" → <user><name>Alice</name><id>42</id></user>
        // ... (XML building logic)
    }
};

// Adapter: wraps adaptee, implements target interface
class XmlDataProviderAdapter : public IReports {
private:
    XmlDataProvider* xmlProvider; // holds a reference to the adaptee
public:
    string getJsonData(const string& data) override {
        string xml = xmlProvider->getXmlData(data); // step 1: get XML
        // step 2: extract fields from XML string
        string name = xml.substr(xml.find("<name>") + 6, ...);
        string id   = xml.substr(xml.find("<id>") + 4, ...);
        return "{\"name\":\"" + name + "\", \"id\":" + id + "}"; // step 3: return JSON
    }
};

// Client only ever talks to IReports — never knows XML exists
int main() {
    XmlDataProvider* xmlProv = new XmlDataProvider();
    IReports* adapter = new XmlDataProviderAdapter(xmlProv); // wire them
    Client* client = new Client();
    client->getReport(adapter, "Alice:42");
    // → Processed JSON: {"name":"Alice", "id":42}
}
```
*Why it matters:* The client code never imports `XmlDataProvider`. Swap the data source anytime by writing a new adapter; zero client-code changes.

**🖼️ UML / diagram:**

Standard UML (from repo):

![Standard UML](assets/lecture-16/StandardUML.jpeg)

*How to read:* `Client` depends only on `IReports` (the target). `XmlDataProviderAdapter` implements `IReports` AND holds a reference to `XmlDataProvider` (the adaptee). The adaptee is unmodified. The dashed arrow from Adapter to Adaptee is the "wraps" relationship.

Example UML (from repo — a concrete scenario):

![Example UML](assets/lecture-16/ExampleUML.jpeg)

**🔗 Connects to:** Facade (Lecture 11/17) also wraps complexity, but Adapter is about *interface conversion* between two specific things; Facade is about *hiding* many subsystems behind a simpler API.

**❌ Common mistakes:**

- **Using inheritance to adapt** (class adapter) instead of composition — makes it fragile because you're tightly coupling to the adaptee's implementation.
- **Putting business logic in the adapter** — the adapter should only translate, not compute.
- **Confusing Adapter with Facade** — Adapter bridges two *specific incompatible* interfaces; Facade simplifies *many* subsystems.
- **Modifying the adaptee** — that defeats the whole point; the adaptee is usually third-party or legacy code.

**🎤 Interview one-liners:**

- "The Adapter pattern lets you use a class with an incompatible interface without changing either the client or the class — you write a thin wrapper that translates between them."
- "Think of it as a translator: same content, different language. The adaptee speaks XML; the client wants JSON; the adapter speaks both."
- "You'd use Adapter when integrating a legacy library or third-party SDK whose interface doesn't match your codebase."

**🧪 Self-test:**

1. What is the difference between the **Target**, the **Adaptee**, and the **Adapter**?
<details><summary>Answer</summary>
Target is the interface your client expects. Adaptee is the existing class with the wrong interface. Adapter is the new class that implements Target and internally delegates to Adaptee.
</details>

2. Why should the adapter use **composition** (holding a pointer to the adaptee) rather than **inheritance**?
<details><summary>Answer</summary>
Composition keeps the adapter loosely coupled — you can swap adaptees at runtime. Inheritance bakes in a dependency on the adaptee's implementation, making the adapter fragile.
</details>

3. If tomorrow the client also needs XML output (not just JSON), what do you do?
<details><summary>Answer</summary>
Write a second adapter `JsonToXmlAdapter` that implements the target interface but produces XML. The client and the adaptee both remain unchanged.
</details>

4. How is Adapter different from Decorator (Lecture 13)?
<details><summary>Answer</summary>
Decorator adds behaviour to an object while keeping the same interface. Adapter converts one interface to a different interface. Decorator wraps to extend; Adapter wraps to translate.
</details>

5. In the repo example, what would break if someone changed `getXmlData()` signature in `XmlDataProvider`?
<details><summary>Answer</summary>
Only `XmlDataProviderAdapter` would break — not the client. The client is fully shielded by the `IReports` interface.
</details>

**⚡ 10-second memory box:**

> - **Target** = what client wants. **Adaptee** = what you have. **Adapter** = translation wrapper.
> - Use composition, not inheritance. Never put business logic in the adapter.
> - Mnemonic: **TAA** — Think of a **T**ravel **A**dapter that **A**dapts your plug to the wall socket.

---

## Lecture 17: Facade Design Pattern

**🎯 In one line:** Give a complex system a single simple front door so clients don't have to know the messy internals.

**🧠 The big idea (plain words):**
A system often has many subsystems — each doing one thing — and callers need to interact with all of them in a specific sequence. The **Facade** pattern creates one class that knows the right sequence and exposes a simple method. The caller just calls `startComputer()` and doesn't care whether the power supply, cooling fans, BIOS, memory test, hard drive, and OS each have their own class. The Facade hides all that complexity behind one clean door.

**🌍 Real-world analogy:**
When you press the **Power button** on your laptop, you don't manually start the fan, run the BIOS, check RAM, spin up the hard drive, and load the OS. You press *one button*. The laptop's firmware is the Facade — it knows the correct order and calls each subsystem for you.

**📌 Key concepts:**

| Term | Meaning | Example |
|------|---------|---------|
| **Facade** | The simplified front-end class | `ComputerFacade` with `startComputer()` |
| **Subsystems** | The complex classes behind the scenes | `PowerSupply`, `CPU`, `Memory`, `BIOS`, `HardDrive`, `OS` |
| **Client** | Caller that only talks to the Facade | `main()` |
| **Information hiding** | Client doesn't know subsystems exist | Only imports `ComputerFacade` |

**⚠️ The problem it solves:**

*Bad design* — Client manually orchestrates every subsystem:
```cpp
// BAD: client must know the order and all 6 classes
int main() {
    PowerSupply ps; CoolingSystem cs; CPU cpu; Memory mem;
    HardDrive hd; BIOS bios; OperatingSystem os;
    ps.providePower();
    cs.startFans();
    bios.boot(cpu, mem);
    hd.spinUp();
    os.load(); // change the order → things break
}
```

*Good design* — One call, hidden complexity:
```cpp
// GOOD: client talks to one facade
int main() {
    ComputerFacade computer;
    computer.startComputer(); // ← all 6 subsystems called in correct order internally
}
```

**💻 Code walkthrough:**

From `FacadePattern.cpp`:

```cpp
// 6 subsystem classes — each does exactly one thing
class PowerSupply { public: void providePower() { ... } };
class CoolingSystem { public: void startFans()  { ... } };
class CPU          { public: void initialize()  { ... } };
class Memory       { public: void selfTest()    { ... } };
class HardDrive    { public: void spinUp()      { ... } };
class BIOS {
public:
    void boot(CPU& cpu, Memory& memory) {
        cpu.initialize(); memory.selfTest();  // BIOS coordinates two subsystems
    }
};
class OperatingSystem { public: void load() { ... } };

// Facade: owns all subsystems, exposes ONE method
class ComputerFacade {
private:
    PowerSupply ps; CoolingSystem cs; CPU cpu;
    Memory mem; HardDrive hd; BIOS bios; OperatingSystem os;
public:
    void startComputer() {         // ← the single entry point
        ps.providePower();         // step 1: power
        cs.startFans();            // step 2: cooling before CPU heats up
        bios.boot(cpu, mem);       // step 3: BIOS checks CPU + RAM
        hd.spinUp();               // step 4: storage
        os.load();                 // step 5: software
        cout << "Computer Booted Successfully!\n";
    }
};

// Client is blissfully ignorant of subsystem order
int main() {
    ComputerFacade computer;
    computer.startComputer();
}
```
*Why:* If you later add a `NetworkCard` subsystem, you update `ComputerFacade::startComputer()` only. The client and all 6 existing subsystem classes are untouched.

**🖼️ UML / diagram:**

Standard UML (from repo):

![Standard UML](assets/lecture-17/StandardUML.jpeg)

*How to read:* `Client` has a single arrow pointing to `ComputerFacade`. From the Facade, arrows fan out to each subsystem. The client never directly touches any subsystem box.

Example UML (from repo):

![Example UML](assets/lecture-17/ExampleUML.jpeg)

**🔗 Connects to:** Lecture 11's `TomatoApp` *is* a Facade — it wraps `RestaurantManager`, `OrderManager`, payment strategies, and factories. Lecture 18 (Music Player) uses a Facade + Adapter + Strategy all together.

**❌ Common mistakes:**

- **Making the Facade do the work** — it should delegate to subsystems, not contain business logic itself.
- **Forgetting subsystems are still accessible** — the Facade doesn't prevent clients from using subsystems directly if they need to; it just provides a convenient shortcut.
- **One mega-Facade for everything** — if the Facade itself grows huge, split it (e.g. `NetworkFacade`, `StorageFacade`).
- **Confusing with Adapter** — Facade wraps *many* subsystems for simplicity; Adapter converts *one* interface to another.

**🎤 Interview one-liners:**

- "The Facade pattern provides a simplified interface to a complex subsystem, reducing dependencies between clients and internals."
- "It's the 'one button to rule them all' pattern — pressing it triggers many steps, but the caller only sees one method."
- "I'd use Facade when onboarding new engineers: expose clean, simple public APIs; keep the messy orchestration hidden."

**🧪 Self-test:**

1. What does the Facade own internally?
<details><summary>Answer</summary>
It owns (or holds references to) all the subsystem objects and knows the correct order to call them.
</details>

2. Can a client still use subsystem classes directly, bypassing the Facade?
<details><summary>Answer</summary>
Yes — Facade doesn't block direct access. It just offers a convenient shortcut. If a client needs fine-grained control, it can still call subsystems directly.
</details>

3. How is a Facade different from an Adapter?
<details><summary>Answer</summary>
Adapter bridges two incompatible interfaces (interface translation). Facade provides a simpler interface to a group of related subsystems (complexity hiding). Different problem, different solution.
</details>

4. In the computer boot example, what would happen if you removed the Facade and added a 7th subsystem (e.g. GPU)?
<details><summary>Answer</summary>
Every client `main()` function that manually calls the boot sequence would need updating. With the Facade, only `startComputer()` needs updating; all clients stay the same.
</details>

5. Where does the Facade pattern appear in real production code?
<details><summary>Answer</summary>
SDK/library wrappers (e.g. a `PaymentGateway` class hiding Stripe + Razorpay internals), service layers in web apps, OS APIs that hide hardware details.
</details>

**⚡ 10-second memory box:**

> - **Facade = one simple door to a complex house.** The client only knocks once.
> - The Facade delegates to subsystems; it doesn't duplicate their logic.
> - Mnemonic: **F**açade = **F**ront desk at a hotel — you say "check in" and they coordinate everything behind the scenes.

---

## Lecture 18: Case Study — Music Player System

**🎯 In one line:** Combines Facade, Adapter, Singleton, Strategy, and Factory in one real-world app — the classic "design a music player" interview question.

**🧠 The big idea (plain words):**
This lecture is a full multi-pattern design case study: a music player app. Instead of one giant class, the system is split into focused layers. `MusicPlayerApplication` (Singleton) is the top-level entry point. It delegates to `MusicPlayerFacade` (Facade + Singleton) which coordinates `AudioEngine`, `DeviceManager`, `PlaylistManager`, and `StrategyManager`. Audio output devices (Bluetooth speakers, wired speakers, headphones) each have their own third-party API, so **Adapters** make them all look the same (`IAudioOutputDevice`). Play order is handled by the **Strategy** pattern (`Sequential`, `Random`, `CustomQueue`). `DeviceFactory` creates the right device object — that's the **Factory** pattern.

**🌍 Real-world analogy:**
Think of **Spotify** on your phone. You (client) just tap "play". Behind the scenes: Spotify picks the playlist (PlaylistManager), decides shuffle-or-sequential (Strategy), connects to Bluetooth or wired headphones (Adapter), and streams audio (AudioEngine). You see one clean app screen (Facade). Every subsystem is hidden.

**📌 Key concepts:**

| Pattern | File | Role |
|---------|------|------|
| Singleton | `MusicPlayerApplication`, `MusicPlayerFacade`, `DeviceManager`, `PlaylistManager`, `StrategyManager` | Only one instance of each manager exists |
| Facade | `MusicPlayerFacade` | Single entry point hiding AudioEngine + managers |
| Adapter | `BluetoothSpeakerAdapter`, `HeadphonesAdapter`, `WiredSpeakerAdapter` | Make 3 different device APIs conform to `IAudioOutputDevice` |
| Strategy | `SequentialPlayStrategy`, `RandomPlayStrategy`, `CustomQueueStrategy` | Swappable play-order algorithms |
| Factory | `DeviceFactory` | Creates the right adapter based on `DeviceType` enum |

**⚠️ The problem it solves:**

*Without patterns* — Adding a new audio device (e.g. AirPlay) means editing the core audio logic, the UI, the manager, everywhere:
```cpp
// BAD: device selection hardcoded into audio code
if (deviceType == "bluetooth") bluetooth.play(song);
else if (deviceType == "wired") wiredSpeaker.play(song);
// adding AirPlay means editing this if-chain in multiple places
```

*With Adapter + Factory*:
```cpp
// GOOD: all devices look the same to the engine
class IAudioOutputDevice { virtual void playAudio(Song*) = 0; };
class BluetoothSpeakerAdapter : public IAudioOutputDevice {
    BluetoothSpeakerAPI* api; // wraps the real API
    void playAudio(Song* song) { api->streamAudio(song->getFilePath()); }
};
// Adding AirPlay = write one new adapter, nothing else changes
```

**💻 Code walkthrough:**

From `MusicPlayerFacade.hpp` (the central coordinator):

```cpp
class MusicPlayerFacade {         // Singleton + Facade
    AudioEngine* audioEngine;
    Playlist*    loadedPlaylist;
    PlayStrategy* playStrategy;   // current play algorithm (swappable)

    void setPlayStrategy(PlayStrategyType type) {
        // StrategyManager returns the right strategy object
        playStrategy = StrategyManager::getInstance()->getStrategy(type);
    }

    void loadPlaylist(const string& name) {
        loadedPlaylist = PlaylistManager::getInstance()->getPlaylist(name);
        playStrategy->setPlaylist(loadedPlaylist); // strategy knows the songs
    }

    void playAllTracks() {
        while (playStrategy->hasNext()) {    // strategy decides the order
            Song* next = playStrategy->next();
            IAudioOutputDevice* device = DeviceManager::getInstance()->getOutputDevice();
            audioEngine->play(device, next); // adapter hides real device API
        }
    }
};
```

From `main.cpp` — how clean the client code is:
```cpp
auto app = MusicPlayerApplication::getInstance(); // singleton
app->createSongInLibrary("Kesariya", "Arijit Singh", "/music/kesariya.mp3");
app->createPlaylist("Bollywood Vibes");
app->addSongToPlaylist("Bollywood Vibes", "Kesariya");
app->connectAudioDevice(DeviceType::BLUETOOTH); // factory creates adapter internally
app->selectPlayStrategy(PlayStrategyType::RANDOM);
app->loadPlaylist("Bollywood Vibes");
app->playAllTracksInPlaylist();
// Switching to shuffle? One line: app->selectPlayStrategy(PlayStrategyType::CUSTOM_QUEUE);
```

**🖼️ UML / diagram:**

No image in the Lecture 18 folder (PDF only). Mermaid diagram (inferred from code):

```mermaid
classDiagram
    class MusicPlayerApplication {
        -instance: MusicPlayerApplication*
        -songLibrary: vector~Song*~
        +getInstance() MusicPlayerApplication*
        +createSongInLibrary()
        +createPlaylist()
        +addSongToPlaylist()
        +connectAudioDevice(DeviceType)
        +selectPlayStrategy(PlayStrategyType)
        +playAllTracksInPlaylist()
    }
    class MusicPlayerFacade {
        -instance: MusicPlayerFacade*
        -audioEngine: AudioEngine*
        -loadedPlaylist: Playlist*
        -playStrategy: PlayStrategy*
        +connectDevice(DeviceType)
        +setPlayStrategy(PlayStrategyType)
        +loadPlaylist(name)
        +playAllTracks()
    }
    class IAudioOutputDevice {
        <<interface>>
        +playAudio(Song*)
    }
    class BluetoothSpeakerAdapter
    class WiredSpeakerAdapter
    class HeadphonesAdapter
    class PlayStrategy {
        <<interface>>
        +next() Song*
        +hasNext() bool
        +previous() Song*
    }
    class SequentialPlayStrategy
    class RandomPlayStrategy
    class CustomQueueStrategy

    MusicPlayerApplication --> MusicPlayerFacade : delegates to
    MusicPlayerFacade --> IAudioOutputDevice : uses
    IAudioOutputDevice <|-- BluetoothSpeakerAdapter
    IAudioOutputDevice <|-- WiredSpeakerAdapter
    IAudioOutputDevice <|-- HeadphonesAdapter
    MusicPlayerFacade --> PlayStrategy : uses
    PlayStrategy <|-- SequentialPlayStrategy
    PlayStrategy <|-- RandomPlayStrategy
    PlayStrategy <|-- CustomQueueStrategy
```

*How to read:* `MusicPlayerApplication` is the outer shell the client touches. It routes into `MusicPlayerFacade`. The Facade only knows about the `IAudioOutputDevice` interface (not concrete devices) — that's the Adapter pattern at work. The Facade only knows about `PlayStrategy` (not concrete strategies) — that's the Strategy pattern.

**🔗 Connects to:** This is the ultimate pattern mashup: Singleton (Lecture 10), Facade (Lecture 17), Adapter (Lecture 16), Strategy (Lecture 8), Factory (Lecture 9) — all working together. Same as Tomato (Lecture 11) but adds Adapter.

**❌ Common mistakes:**

- **Putting all patterns in one giant class** — the whole point is separation of concerns; each pattern should live in its own class/file.
- **Making `MusicPlayerApplication` and `MusicPlayerFacade` the same class** — Application is the user-facing API; Facade is the internal coordinator. Keep them separate.
- **Strategy and Adapter doing each other's job** — Strategy is for *algorithm selection*; Adapter is for *interface translation*.
- **Forgetting to set a PlayStrategy before loading a playlist** — the Facade throws an exception if you do (`"Play strategy not set before loading."`).

**🎤 Interview one-liners:**

- "In a Music Player design, I'd use Strategy for play order, Adapter for audio output devices, Facade for the client entry point, Factory to create devices, and Singleton for manager classes."
- "Every pattern solves a specific problem: Strategy = swappable algorithms, Adapter = incompatible interfaces, Facade = complexity hiding, Factory = object creation, Singleton = single instance."
- "The key interview insight is that Adapter and Facade look similar but solve different things: Adapter bridges two interfaces; Facade simplifies many subsystems."

**🧪 Self-test:**

1. Why does `MusicPlayerFacade` store a `PlayStrategy*` rather than a concrete `SequentialPlayStrategy*`?
<details><summary>Answer</summary>
So the play algorithm can be swapped at runtime without changing the Facade. This is the Strategy pattern — program to an interface, not an implementation.
</details>

2. Why are `BluetoothSpeakerAdapter`, `WiredSpeakerAdapter`, and `HeadphonesAdapter` needed?
<details><summary>Answer</summary>
Each device has its own SDK/API with a different method signature. The adapters translate all of them to the common `IAudioOutputDevice::playAudio(Song*)` interface so the AudioEngine doesn't care which device is connected.
</details>

3. What is the role of `DeviceFactory`?
<details><summary>Answer</summary>
It creates the correct adapter object based on the `DeviceType` enum. The client passes `DeviceType::BLUETOOTH`; the factory returns a `BluetoothSpeakerAdapter` without the client knowing that class exists.
</details>

4. What is `MusicPlayerApplication` responsible for vs `MusicPlayerFacade`?
<details><summary>Answer</summary>
`MusicPlayerApplication` is the user-facing API — it manages the song library and translates user commands into Facade calls. `MusicPlayerFacade` is the internal coordinator — it orchestrates AudioEngine, DeviceManager, PlaylistManager, StrategyManager.
</details>

5. How would you add a new play strategy (e.g. "Repeat One")?
<details><summary>Answer</summary>
Create a new class `RepeatOneStrategy` implementing `PlayStrategy`. Add `REPEAT_ONE` to the `PlayStrategyType` enum. Add a case in `StrategyManager`. Zero changes to the Facade, Application, or existing strategies.
</details>

**⚡ 10-second memory box:**

> - **5 patterns, one app**: Singleton (managers), Facade (entry point), Adapter (devices), Strategy (play order), Factory (device creation).
> - Program to interfaces everywhere — that's what makes each pattern plug-and-play.
> - Mnemonic: **SF-ASF** = **S**ingleton + **F**acade + **A**dapter + **S**trategy + **F**actory.

---

## Lecture 19: Composite Design Pattern

**🎯 In one line:** Treat individual objects and groups of objects through the same interface so you can build tree structures without caring which is which.

**🧠 The big idea (plain words):**
You have things that can be single (a file) or composed of many (a folder containing files and other folders). The **Composite** pattern says: give both a *common interface*. Then code that works on a file also works on a folder — it doesn't need to check "is this a file or a folder?". The pattern creates a **tree structure** where leaves are single objects and composites are containers of other items (which can themselves be composites). The repo models a file system: `File` is the leaf, `Folder` is the composite.

**🌍 Real-world analogy:**
Think of **folders on your computer**. You can "right-click → Get Size" on a single file OR on a folder containing hundreds of nested files. The OS doesn't have two different "get size" buttons — it's one operation that works on both. A folder's size is just the sum of everything inside it. That's the Composite pattern: `getSize()` works uniformly on `File` and `Folder`.

**📌 Key concepts:**

| Term | Meaning | Example |
|------|---------|---------|
| **Component** | The common interface for both leaves and composites | `FileSystemItem` with `ls()`, `getSize()`, `cd()` |
| **Leaf** | A single object with no children | `File` |
| **Composite** | A container that holds other components | `Folder` |
| **Uniform interface** | Same method works on leaf or composite | `getSize()` on File returns its size; on Folder sums children |
| **Recursive structure** | Composites can contain other composites | Folder inside Folder |

**⚠️ The problem it solves:**

*Bad design* — Type-check everywhere:
```cpp
// BAD: caller must distinguish file vs folder manually
void printSize(FileSystemItem* item) {
    if (item->isFolder()) {
        Folder* f = (Folder*)item;
        for (auto child : f->children) printSize(child); // recursive but ugly
    } else {
        cout << ((File*)item)->size; // separate code path for leaf
    }
}
```

*Good design* — One method, works on both:
```cpp
// GOOD: FileSystemItem interface has getSize() — both File and Folder implement it
cout << root->getSize(); // works whether root is a File or a Folder
// Folder's getSize() automatically recurses; File's just returns its own size
```

**💻 Code walkthrough:**

From `CompositePattern.cpp`:

```cpp
// Component: common interface for files AND folders
class FileSystemItem {
public:
    virtual void ls(int indent = 0) = 0;      // list contents
    virtual int  getSize() = 0;               // get total size
    virtual FileSystemItem* cd(const string&) = 0; // navigate into child
    virtual bool isFolder() = 0;
};

// Leaf: single file — no children, just returns its own size
class File : public FileSystemItem {
    string name; int size;
    int getSize() override { return size; }   // base case
    FileSystemItem* cd(const string&) override { return nullptr; } // can't cd into a file
};

// Composite: folder can hold files OR other folders
class Folder : public FileSystemItem {
    string name;
    vector<FileSystemItem*> children; // mix of File and Folder
public:
    void add(FileSystemItem* item) { children.push_back(item); }

    int getSize() override {
        int total = 0;
        for (auto child : children)
            total += child->getSize(); // recursive — works for nested folders too
        return total;
    }

    void openAll(int indent = 0) override {
        cout << string(indent, ' ') << "+ " << name << "\n";
        for (auto child : children)
            child->openAll(indent + 4); // each child handles itself — polymorphism
    }
};

// Client: works uniformly — doesn't care if item is File or Folder
int main() {
    Folder* root = new Folder("root");
    root->add(new File("file1.txt", 1));
    Folder* docs = new Folder("docs");
    docs->add(new File("resume.pdf", 1));
    root->add(docs);             // folder inside folder — recursive!

    root->openAll();             // prints entire tree
    cout << root->getSize();     // sums all files recursively
    root->cd("docs")->ls();      // navigates into subfolder
}
```
*Why:* Adding a new type (e.g. `Symlink`) only requires implementing `FileSystemItem`. All existing client code still works unchanged.

**🖼️ UML / diagram:**

Standard UML (from repo):

![Standard UML](assets/lecture-19/StandardUML.jpeg)

*How to read:* `FileSystemItem` is the component interface at the top. `File` and `Folder` both implement it. `Folder` additionally has a "1 to many" relationship back to `FileSystemItem` (shown by the recursive arrow) — that's the tree structure.

Example UML (from repo):

![Example UML](assets/lecture-19/ExampleUML.jpeg)

**🔗 Connects to:** Decorator (Lecture 13) also wraps objects via a common interface, but its purpose is *adding behaviour*; Composite's purpose is *building trees* of uniform objects.

**❌ Common mistakes:**

- **Adding `add()`/`remove()` to the Component interface** — leaves (File) can't add children; forcing them to implement `add()` violates the interface. Keep `add()` on Composite only.
- **Not using recursion** — the whole power of Composite is that operations (like `getSize()`) automatically propagate down the tree via polymorphism.
- **Making all nodes Composites** — leaves should be leaves; don't give File a `children` vector.
- **Not handling the `cd()` case for leaves** — when you try to `cd` into a file, return `nullptr` or throw; don't crash.

**🎤 Interview one-liners:**

- "The Composite pattern lets you treat individual objects and collections uniformly through a shared interface — perfect for tree structures like file systems, org charts, or UI component hierarchies."
- "The key insight is recursion: a Folder's `getSize()` just calls `getSize()` on each child, and each child handles itself. No type-checking needed."
- "I'd use Composite when my domain has a 'part-whole' hierarchy — things that are themselves made of the same kind of things."

**🧪 Self-test:**

1. What is the "component" in the Composite pattern and why must both leaf and composite implement it?
<details><summary>Answer</summary>
The component is the shared interface (`FileSystemItem`). Both leaf and composite implement it so client code can call the same methods on either without knowing which it has.
</details>

2. How does `Folder::getSize()` know the total size of deeply nested sub-folders?
<details><summary>Answer</summary>
Recursion via polymorphism: `getSize()` calls `child->getSize()` on each child. If a child is a Folder, it in turn calls `getSize()` on its children, all the way down to leaf Files.
</details>

3. Why shouldn't `add()` be part of the `FileSystemItem` interface?
<details><summary>Answer</summary>
Because `File` (a leaf) has no children to add. If the interface declares `add()`, leaves must implement it (probably as a no-op or exception), which is confusing and violates interface segregation.
</details>

4. Name two real-world systems (other than a file system) that use the Composite pattern.
<details><summary>Answer</summary>
1. **UI component trees** (a Panel contains Buttons, Labels, and other Panels — all are "widgets"). 2. **Org charts** (a Department contains Employees and sub-Departments — all are "org units").
</details>

5. What does the `cd()` method return if you try to `cd` into a File?
<details><summary>Answer</summary>
`nullptr` — `File::cd()` returns `nullptr` because a file has no children to navigate into. The caller should check for null before using the result.
</details>

**⚡ 10-second memory box:**

> - **Leaf + Composite share one interface.** Client code never needs to type-check.
> - Composite holds children of the same interface type → natural recursion.
> - Mnemonic: **Tree of Leaves** — "File = leaf, Folder = tree node, both = same interface."

---

## Lecture 20: Template Method Design Pattern

**🎯 In one line:** Define the skeleton of an algorithm in a base class, then let subclasses fill in the specific steps without changing the overall flow.

**🧠 The big idea (plain words):**
Some algorithms always follow the same *sequence of steps*, but specific steps differ depending on the type. For example: "Load data → Preprocess → Train → Evaluate → Save" is always the same order for ML models, but how you *train* a Neural Network is different from how you *train* a Decision Tree. The **Template Method** pattern puts the fixed sequence in a base class method (the **template method**), defines some steps as `virtual` or pure virtual (subclasses override these), and locks other steps as non-virtual (subclasses can't change them). This prevents subclasses from accidentally breaking the sequence.

**🌍 Real-world analogy:**
Think of **making tea vs. making coffee**. Both follow: *boil water → brew → pour in cup → add condiments*. The sequence (template) is the same. But "brew" means steeping tea leaves or brewing coffee grounds — that step is different. The recipe card is the base class; "how to brew" is the virtual method each subclass fills in.

**📌 Key concepts:**

| Term | Meaning | Example |
|------|---------|---------|
| **Template method** | The fixed sequence method in the base class | `trainPipeline()` in `ModelTrainer` |
| **Hook / abstract step** | A step subclasses *must* override | `trainModel()`, `evaluateModel()` |
| **Default step** | A step with a default implementation subclasses *may* override | `preprocessData()`, `saveModel()` |
| **Concrete step** | A step subclasses *cannot* override (non-virtual) | `loadData()` — same for all |

**⚠️ The problem it solves:**

*Bad design* — Each ML model type reimplements the whole pipeline, duplicating load/preprocess/save logic:
```cpp
// BAD: NeuralNetworkTrainer copies load+preprocess+save code from DecisionTreeTrainer
class NeuralNetworkTrainer {
    void train() {
        loadData(); preprocessData();     // duplicated!
        // NN-specific training...
        saveModel();                       // duplicated!
    }
};
class DecisionTreeTrainer {
    void train() {
        loadData(); preprocessData();     // same duplication
        // DT-specific training...
        saveModel();                       // same duplication
    }
};
```

*Good design* — Base class owns the sequence, subclasses only fill in the unique steps:
```cpp
// GOOD: shared steps live once in ModelTrainer; subclasses only implement what differs
class ModelTrainer {
public:
    void trainPipeline(const string& path) { // template method — the fixed sequence
        loadData(path);       // same for all — non-virtual
        preprocessData();     // has a default; subclass may override
        trainModel();         // pure virtual — subclass must implement
        evaluateModel();      // pure virtual — subclass must implement
        saveModel();          // has a default; subclass may override
    }
protected:
    void loadData(const string& path) { /* always the same */ }
    virtual void preprocessData() { /* default: train/test split + normalise */ }
    virtual void trainModel()   = 0;  // must override
    virtual void evaluateModel()= 0;  // must override
    virtual void saveModel() { /* default: save as generic format */ }
};
```

**💻 Code walkthrough:**

From `TemplateMethodPattern.cpp`:

```cpp
// Base class: defines the algorithm skeleton
class ModelTrainer {
public:
    void trainPipeline(const string& dataPath) { // ← the template method
        loadData(dataPath);    // step 1: fixed
        preprocessData();      // step 2: has default, may be overridden
        trainModel();          // step 3: pure virtual — subclass defines this
        evaluateModel();       // step 4: pure virtual — subclass defines this
        saveModel();           // step 5: has default, may be overridden
    }
protected:
    void loadData(const string& path) {        // non-virtual: same for all trainers
        cout << "[Common] Loading dataset from " << path << "\n";
    }
    virtual void preprocessData() {            // default: can override if needed
        cout << "[Common] Splitting into train/test and normalising\n";
    }
    virtual void trainModel()    = 0;          // subclass MUST implement
    virtual void evaluateModel() = 0;          // subclass MUST implement
    virtual void saveModel() {                 // default: override optionally
        cout << "[Common] Saving model to disk as default format\n";
    }
};

// Subclass 1: fills in NN-specific steps
class NeuralNetworkTrainer : public ModelTrainer {
protected:
    void trainModel() override {
        cout << "[NeuralNet] Training Neural Network for 100 epochs\n";
    }
    void evaluateModel() override {
        cout << "[NeuralNet] Evaluating accuracy and loss\n";
    }
    void saveModel() override {               // overrides default: saves as .h5
        cout << "[NeuralNet] Serializing weights to .h5 file\n";
    }
};

// Subclass 2: fills in DT-specific steps, uses default save
class DecisionTreeTrainer : public ModelTrainer {
protected:
    void trainModel() override {
        cout << "[DecisionTree] Building tree with max_depth=5\n";
    }
    void evaluateModel() override {
        cout << "[DecisionTree] Computing classification report\n";
    }
    // saveModel() NOT overridden → uses base class default
};

int main() {
    ModelTrainer* nn = new NeuralNetworkTrainer();
    nn->trainPipeline("data/images/");   // NN-specific steps called in fixed order
    ModelTrainer* dt = new DecisionTreeTrainer();
    dt->trainPipeline("data/iris.csv");  // DT-specific steps in same fixed order
}
```
*Why:* `loadData()` is written once. If tomorrow you change the CSV parsing logic, you change it in one place and all trainer types automatically get the update.

**🖼️ UML / diagram:**

Standard UML (from repo):

![Standard UML](assets/lecture-20/StandardUML.jpeg)

*How to read:* `ModelTrainer` is at the top. `trainPipeline()` is shown as a solid/concrete method (the template). `trainModel()` and `evaluateModel()` are shown in italics (abstract/pure virtual). `NeuralNetworkTrainer` and `DecisionTreeTrainer` extend `ModelTrainer` and provide their own versions of the abstract steps.

**🔗 Connects to:** Strategy (Lecture 8) also lets you vary an algorithm — but Strategy uses *composition* (you inject a strategy object), while Template Method uses *inheritance* (the subclass overrides steps). Template Method is "you fill in the blanks of my template"; Strategy is "you replace the whole algorithm".

**❌ Common mistakes:**

- **Making the template method `virtual`** — if subclasses can override `trainPipeline()`, they can break the sequence. Make it non-virtual (or `final` in C++11).
- **Too many abstract steps** — if everything is abstract, there's no "template" left. Only make truly variable steps abstract.
- **Calling virtual methods in a constructor** — in C++, virtual dispatch doesn't work in constructors. The template method should be called on a fully constructed object.
- **Confusing Template Method with Strategy** — Template Method = inheritance + fixed skeleton; Strategy = composition + swappable algorithm.

**🎤 Interview one-liners:**

- "Template Method defines the skeleton of an algorithm in a base class and lets subclasses override specific steps — the overall sequence is fixed, only the details vary."
- "It's the Hollywood Principle: 'Don't call us, we'll call you' — the base class calls the subclass's overridden methods, not the other way around."
- "Use Template Method when multiple classes share the same algorithm structure but differ in a few steps — it eliminates duplication and enforces the correct sequence."

**🧪 Self-test:**

1. What is the "template method" and why should it not be `virtual`?
<details><summary>Answer</summary>
The template method is the method in the base class that defines the fixed sequence of steps (e.g. `trainPipeline()`). It should be non-virtual (or `final`) so subclasses cannot change the sequence — only the individual steps.
</details>

2. What is the difference between an abstract step and a default step (hook)?
<details><summary>Answer</summary>
An abstract step (pure virtual) forces subclasses to provide an implementation — there's no sensible default. A hook/default step has a base class implementation that subclasses may optionally override if they need something different.
</details>

3. How does Template Method differ from Strategy pattern?
<details><summary>Answer</summary>
Template Method uses inheritance — subclasses override steps. Strategy uses composition — a strategy object is injected. Template Method fixes the skeleton; Strategy replaces the whole algorithm. Template Method is a compile-time choice (determined by which subclass you instantiate); Strategy can be a runtime choice.
</details>

4. In the ML example, `DecisionTreeTrainer` doesn't override `saveModel()`. What happens?
<details><summary>Answer</summary>
The base class `ModelTrainer::saveModel()` is called, which prints "[Common] Saving model to disk as default format". The default is used unless a subclass provides a more specific override.
</details>

5. Name a real-world API that uses the Template Method pattern.
<details><summary>Answer</summary>
Android's `Activity` lifecycle (`onCreate()`, `onResume()`, `onPause()` are virtual steps called by the Android framework's template method). JUnit's test runner (setUp → test → tearDown). Java's `AbstractList` where you must implement `get()` and `size()`.
</details>

**⚡ 10-second memory box:**

> - **Base class owns the sequence.** Subclasses only fill in the blanks.
> - Template method = non-virtual. Abstract steps = pure virtual. Hooks = virtual with defaults.
> - Mnemonic: **Hollywood Principle** — "Don't call us, we'll call you." The base class calls your overridden methods.

---

## 📊 Batch Recap — Lectures 16–20

| Lecture | Topic | Core Idea | When to use it |
|---------|-------|-----------|----------------|
| 16 | Adapter | Wraps an incompatible class so it fits an expected interface | Integrating legacy/third-party code with a different API |
| 17 | Facade | Provides a single simple entry point to a complex subsystem | When a system has many interacting components and you want to hide the complexity |
| 18 | Case Study: Music Player | Applies Singleton + Facade + Adapter + Strategy + Factory together | Full system design; "design a music player" interview question |
| 19 | Composite | Uniform interface for both single objects and containers; builds trees | File systems, UI hierarchies, org charts — "part-whole" relationships |
| 20 | Template Method | Base class defines algorithm skeleton; subclasses fill in specific steps | When multiple classes share the same process flow but differ in a few steps |

---

## 📋 Cheat Sheet — Lectures 16–20

### Structural Patterns (How objects are assembled)

| Pattern | Intent | Key Relationship | Analogy |
|---------|--------|-----------------|---------|
| **Adapter** | Interface translation | Client → Target ← Adapter → Adaptee | Travel plug adapter |
| **Facade** | Complexity hiding | Client → Facade → (many subsystems) | Power button on laptop |
| **Composite** | Uniform leaf + container | Component ← Leaf, Composite (holds Component[]) | File system tree |

### Behavioural Pattern (How algorithms flow)

| Pattern | Intent | Key Mechanism | Analogy |
|---------|--------|---------------|---------|
| **Template Method** | Fixed skeleton, variable steps | Inheritance: base owns sequence, subclass overrides steps | Recipe card with blank "brew" step |

### Adapter vs. Facade vs. Decorator (the confusing trio)

| | Adapter | Facade | Decorator |
|-|---------|--------|-----------|
| **Wraps** | One class | Many classes | One object |
| **Purpose** | Interface conversion | Complexity hiding | Behaviour addition |
| **Interface** | Different in/out | Simpler than internals | Same as wrapped object |

### Template Method vs. Strategy

| | Template Method | Strategy |
|-|----------------|----------|
| **Mechanism** | Inheritance | Composition |
| **Varies** | Individual steps | The whole algorithm |
| **Switch at** | Compile time (subclass choice) | Runtime (inject a strategy) |
| **Skeleton** | Fixed in base class | Not fixed — entirely replaced |

### Golden rules from this batch

1. **Adapter:** Never modify the adaptee. Use composition, not inheritance. Adapters translate — they don't add logic.
2. **Facade:** Delegate, don't duplicate. The Facade knows the order; subsystems know the work.
3. **Composite:** Give leaf and composite the same interface. Use recursion for tree operations. Keep `add()` off the leaf interface.
4. **Template Method:** Lock the sequence (non-virtual template method). Only expose steps that genuinely vary.
5. **System design:** When asked "design X" in an interview — identify what varies (Strategy), what's complex (Facade), what's incompatible (Adapter), what's one-instance (Singleton), what's a tree (Composite).

---

## 🗂️ Concepts Introduced So Far (Running List — Updated for Lectures 16–20)

> *Cross-reference this in later batches.*

| # | Concept | Lecture introduced | Category |
|---|---------|-------------------|----------|
| 1 | OOP Pillars (Encapsulation, Abstraction, Inheritance, Polymorphism) | 01–03 | Fundamentals |
| 2 | UML Class Diagrams | 04 | Modelling |
| 3 | SOLID Principles (SRP, OCP, LSP, ISP, DIP) | 05–06 | Design Principles |
| 4 | Design Patterns intro (Creational, Structural, Behavioural) | 07 | Patterns |
| 5 | Strategy Pattern | 08 | Behavioural |
| 6 | Factory Pattern (Simple, Method, Abstract) | 09 | Creational |
| 7 | Singleton Pattern | 10 | Creational |
| 8 | Facade Pattern (applied) | 11, 17, 18 | Structural |
| 9 | Observer Pattern | 12 | Behavioural |
| 10 | Decorator Pattern | 13 | Structural |
| 11 | Combining patterns in a system | 11, 14, 18 | System Design |
| 12 | Command Pattern | 15 | Behavioural |
| 13 | **Adapter Pattern** | **16** | **Structural** |
| 14 | **Facade Pattern (formal)** | **17** | **Structural** |
| 15 | **Multi-pattern case study (Music Player)** | **18** | **System Design** |
| 16 | **Composite Pattern** | **19** | **Structural** |
| 17 | **Template Method Pattern** | **20** | **Behavioural** |
