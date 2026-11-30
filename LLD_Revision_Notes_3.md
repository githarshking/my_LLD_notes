# 🎓 Low-Level Design — Revision Notes (Part 3)

> **Continues from:** [LLD_Revision_Notes.md](LLD_Revision_Notes.md) (Lectures 01–10) and [LLD_Revision_Notes_2.md](LLD_Revision_Notes_2.md) (Lectures 11–20)
> **Source:** [Coder Army LLD Playlist](https://youtube.com/playlist?list=PLQEaRBV9gAFvzp6XhcNFpk1WdOcyVo9qT)
> **Repo:** [adityatandon15/Low-Level-Design-Course](https://github.com/adityatandon15/Low-Level-Design-Course)
> **Code language:** C++ (Java equivalents also in repo; snippets here use C++)

**Quick recap of Parts 1 & 2 (Lectures 01–20):**
OOP pillars → UML → SOLID → Design Patterns intro → Strategy → Factory (3 variants) → Singleton → Tomato App → Observer → Decorator → Notification System → Command → Adapter → Facade → Music Player → Composite → Template Method.

---

## 📑 Table of Contents

| # | Lecture | Topic |
|---|---------|-------|
| 21 | [Lecture 21](#lecture-21-proxy-design-pattern) | Proxy Design Pattern |
| 22 | [Lecture 22](#lecture-22-chain-of-responsibility-design-pattern) | Chain of Responsibility Design Pattern |
| 23 | [Lecture 23](#lecture-23-case-study--payment-gateway-system) | Case Study: Payment Gateway System |
| 24 | [Lecture 24](#lecture-24-case-study--discount-coupon-engine) | Case Study: Discount Coupon Engine |
| 25 | [Lecture 25](#lecture-25-bridge-design-pattern) | Bridge Design Pattern |
| 26 | [Lecture 26](#lecture-26-case-study--zepto-quick-commerce-clone) | Case Study: Zepto Quick-Commerce Clone |
| 27 | [Lecture 27](#lecture-27-case-study--tinder-dating-app-clone) | Case Study: Tinder Dating App Clone |
| 28 | [Lecture 28](#lecture-28-builder-design-pattern) | Builder Design Pattern |
| 29 | [Lecture 29](#lecture-29-iterator-design-pattern) | Iterator Design Pattern |
| 30 | [Lecture 30](#lecture-30-flyweight-design-pattern) | Flyweight Design Pattern |

---

## Lecture 21: Proxy Design Pattern

**🎯 In one line:** Put a stand-in object in front of a real object using the same interface to control access to it.

**🧠 The big idea (plain words):**
Sometimes you shouldn't let callers talk straight to the "real" object. Maybe the real object is super heavy to load from disk (so you only want to create it when actually needed), maybe only paying users are allowed to use it, or maybe it lives on a remote server over the network. A **Proxy** implements the exact same interface as the real object, sits in front of it, handles that gatekeeping/setup work, and forwards calls to the real object when appropriate. To the client, calling the proxy feels identical to calling the real object.

**🌍 Real-world analogy:**
Think of an **ATM / bank card** (or a **bouncer at a VIP club**). Your debit card isn't the bank vault itself — it's a local stand-in (proxy) for your bank account over the network (*Remote Proxy*). And a club bouncer stands at the same entrance door checking if your name is on the VIP list before letting you into the lounge (*Protection Proxy*). Or in a photo gallery app, a lightweight grey placeholder box sits on screen until you actually scroll to the photo and tap it to load the 20 MB image (*Virtual Proxy*).

**📌 Key concepts:**

| Term | Meaning | Repo example |
|------|---------|--------------|
| **Subject Interface** | Common contract shared by real object & proxy | `IImage`, `IDocumentReader`, `IDataService` |
| **RealSubject** | The actual heavy, protected, or remote object | `RealImage`, `RealDocumentReader`, `RealDataService` |
| **Proxy** | Surrogate implementing the same interface; controls access | `ImageProxy`, `DocumentProxy`, `DataServiceProxy` |
| **Virtual Proxy** | Delays creating an expensive object until first use (lazy loading) | `ImageProxy` loads `RealImage` only inside `display()` |
| **Protection Proxy** | Checks permissions/auth before forwarding the call | `DocumentProxy` checks `user->premiumMembership` |
| **Remote Proxy** | Local representative for an object on a remote server | `DataServiceProxy` handles remote connection before calling `RealDataService` |

**⚠️ The problem it solves:**
Without a proxy, either you load heavy objects eagerly upfront (wasting RAM/startup time), or you scatter `if (user->isPremium)` / network-connection checks across every caller in the codebase.

```cpp
// ❌ BAD: Heavy object loads immediately on startup, even if never displayed
RealImage* img = new RealImage("huge_photo.jpg"); // slow disk I/O happens right now!

// ❌ BAD: Client manually duplicates access checks everywhere
if (user->premiumMembership) { realReader->unlockPDF("doc.pdf", "123"); }

// ✅ GOOD: Client talks to the interface; Proxy handles lazy init or auth centrally
IImage* img = new ImageProxy("huge_photo.jpg");   // instant! no disk load yet
img->display();                                   // loads from disk only when needed

IDocumentReader* reader = new DocumentProxy(user);
reader->unlockPDF("doc.pdf", "secret123");        // Proxy checks membership first
```

**💻 Code walkthrough:**

*1. Virtual Proxy — from `Lecture 21/C++ Code/VirtualProxy.cpp` (lazy loading):*
```cpp
class IImage {
public:
    virtual void display() = 0;
    virtual ~IImage() = default;
};

class RealImage : public IImage {
    string filename;
public:
    RealImage(string file) : filename(file) {
        cout << "[RealImage] Loading image from disk: " << filename << "\n"; // heavy!
    }
    void display() override { cout << "[RealImage] Displaying " << filename << "\n"; }
};

class ImageProxy : public IImage {
    RealImage* realImage = nullptr;  // stays null until display() is actually called
    string filename;
public:
    ImageProxy(string file) : filename(file) {}
    void display() override {
        if (!realImage) {            // Lazy initialization on first call
            realImage = new RealImage(filename);
        }
        realImage->display();
    }
};
```
> **Why:** Creating `new ImageProxy("sample.jpg")` is cheap and instant. The heavy disk read in `RealImage` is postponed until `display()` is called (and skipped completely if the user never views the image).

*2. Protection Proxy — from `Lecture 21/C++ Code/ProtectionProxy.cpp` (access control):*
```cpp
class DocumentProxy : public IDocumentReader {
    RealDocumentReader* realReader;
    User* user;
public:
    DocumentProxy(User* user) {
        realReader = new RealDocumentReader();
        this->user = user;
    }

    void unlockPDF(string filePath, string password) override {
        if (!user->premiumMembership) {   // Gatekeeping check before forwarding
            cout << "[DocumentProxy] Access denied. Only premium members can unlock PDFs.\n";
            return;
        }
        realReader->unlockPDF(filePath, password); // Allowed → delegate to real object
    }

    ~DocumentProxy() { delete realReader; }
};
```
> **Why:** `RealDocumentReader` stays focused purely on unlocking PDFs (SRP). Permission checking lives in `DocumentProxy` — and the client just calls `IDocumentReader::unlockPDF(...)` either way.

*3. Remote Proxy — from `Lecture 21/C++ Code/RemoteProxy.cpp` (remote service wrapper):*
```cpp
class DataServiceProxy : public IDataService {
private:
    RealDataService* realService = nullptr;
public:
    DataServiceProxy() { realService = new RealDataService(); }

    string fetchData() override {
        cout << "[DataServiceProxy] Connecting to remote service...\n"; // network/marshalling work
        return realService->fetchData();
    }
};
```
> **Why:** Hides remote setup/connection boilerplate behind the same `IDataService` interface so client code stays clean.

**🖼️ UML / diagram:**
No standalone image file in Lecture 21 (the whiteboard notes and diagrams are inside `Lecture 21/Proxy Notes.pdf`). Mermaid diagram matching the Standard UML in `Proxy Notes.pdf`:

```mermaid
classDiagram
    class Client
    class ISubject {
        <<interface>>
        +request()
    }
    class RealSubject {
        +request()
    }
    class Proxy {
        -RealSubject* realSubject
        +request()
    }
    Client --> ISubject : uses
    ISubject <|.. RealSubject : implements
    ISubject <|.. Proxy : implements
    Proxy --> RealSubject : controls access / delegates
```
> **How to read:** Both `Proxy` and `RealSubject` implement `ISubject`, so `Client` cannot tell them apart. `Proxy` holds a pointer to `RealSubject` (composition) and decides *if*, *when*, and *how* to forward calls to it.

**🔗 Connects to:** Structurally almost identical to **Decorator** (Lecture 13) and **Adapter** (Lecture 16) — all wrap another object via composition. The difference is *intent*: **Adapter** changes the interface; **Decorator** layers extra behaviour; **Proxy** keeps the *exact same* interface to **control access** (lazy loading, protection, remote access).

**❌ Common mistakes:**
- **Confusing Proxy with Decorator** — Decorator stacks multiple wrappers dynamically chosen by the client (`new Sugar(new Milk(new Coffee()))`); a Proxy typically hides or manages the real object itself on the client's behalf.
- **Creating the heavy object eagerly inside a Virtual Proxy constructor** — defeats lazy loading! `RealImage` must start as `nullptr` and only be created inside `display()`.
- **Forgetting memory cleanup in proxies** — `DocumentProxy` includes `~DocumentProxy() { delete realReader; }`, whereas `ImageProxy` and `DataServiceProxy` in the repo omit destructors (which would leak in real C++ apps).

**🎤 Interview one-liners:**
- "Proxy provides a surrogate with the exact same interface as the real object to control access to it — commonly as Virtual (lazy loading), Protection (auth), or Remote (network) proxies."
- "Structurally Proxy looks like Decorator, but Decorator adds stacked behaviour while Proxy guards access or manages the real object's lifecycle."

**🧪 Self-test:**

1. Name the three types of Proxy covered in Lecture 21 and what each does.
<details><summary>Answer</summary>**Virtual Proxy** (lazy initialization of heavy objects), **Protection Proxy** (access control/permissions check), and **Remote Proxy** (local representative for a remote service).</details>

2. Why must `DocumentProxy` and `RealDocumentReader` implement the same `IDocumentReader` interface?
<details><summary>Answer</summary>So client code works identically whether it talks to the proxy or the real object — adhering to Liskov Substitution and Dependency Inversion.</details>

3. In `VirtualProxy.cpp`, when is `RealImage` actually constructed?
<details><summary>Answer</summary>Only on the first call to `image1->display()`, when `realImage == nullptr`. Constructing `new ImageProxy("sample.jpg")` does not load the image.</details>

4. How do you tell Proxy, Decorator, and Adapter apart when reading code?
<details><summary>Answer</summary>**Adapter** exposes a *different* interface than the wrapped object. **Decorator** and **Proxy** keep the *same* interface, but Decorator takes an already-created object to layer features on top, whereas Proxy controls access/lifecycle (often checking permissions or lazy-initializing `RealSubject` itself).</details>

**⚡ 10-second memory box:**
> - **Proxy = Same interface + Gatekeeper.** Controls *if*, *when*, or *where* the real object is called.
> - Three classic types (**V-P-R**): **V**irtual (lazy load), **P**rotection (auth check), **R**emote (network stand-in).
> - Mnemonic: **VPR** — **V**ery **P**rotected **R**emote gatekeeper.

---

## Lecture 22: Chain of Responsibility Design Pattern

**🎯 In one line:** Pass a request along a chain of handlers where each handler processes what it can and forwards the rest.

**🧠 The big idea (plain words):**
Imagine a request arriving that multiple objects might need to handle in sequence — like withdrawing ₹4000 from an ATM using ₹1000, ₹500, ₹200, and ₹100 notes. Instead of putting one giant `if-else` block in the ATM machine that knows about every currency note, you turn each note tray into an independent **Handler** object that holds a pointer to the `nextHandler`. Each handler dispenses as many notes of its own value as it has and passes only the leftover amount down the chain. Add or reorder a denomination later just by relinking the chain!

**🌍 Real-world analogy:**
Think of **customer support escalation** (or a **toll / approval chain**). You call Tier-1 support. If Tier-1 can fix your password reset, it stops there. If not, Tier-1 passes your ticket to Tier-2; if Tier-2 still can't resolve it, it passes it to Engineering. You (the client) only called one number — you don't care which desk in the chain ends up handling it.

**📌 Key concepts:**

| Term | Meaning | Repo example |
|------|---------|--------------|
| **Abstract Handler** | Defines the handle method and stores `nextHandler` pointer | `MoneyHandler` with `setNextHandler()` & `dispense(int)` |
| **Concrete Handler** | Handles its own slice of the request, forwards remainder | `ThousandHandler`, `FiveHundredHandler`, `TwoHundredHandler`, `HundredHandler` |
| **Chain linking** | Connecting handlers like a linked list | `thousandHandler->setNextHandler(fiveHundredHandler)` |
| **Early stop / Fallback** | Stop when `remainingAmount == 0`, or report failure at chain end | Prints insufficient fund message if `nextHandler == nullptr` |

**⚠️ The problem it solves:**
Without Chain of Responsibility, one monolithic ATM class hardcodes every note denomination with rigid `if-else` branches. Adding a ₹2000 or ₹50 tray means editing the core ATM class (violating OCP and SRP).

```cpp
// ❌ BAD: Monolithic ATM function coupled to every denomination
void withdraw(int amount) {
    int n1000 = min(amount / 1000, count1000); amount -= n1000 * 1000;
    int n500  = min(amount / 500,  count500);  amount -= n500 * 500;
    // Want to add ₹200 or ₹50 notes? Must rewrite this function!
}

// ✅ GOOD: Linked handlers — easily add, remove, or reorder steps
thousandHandler->setNextHandler(fiveHundredHandler);
fiveHundredHandler->setNextHandler(twoHundredHandler);
twoHundredHandler->setNextHandler(hundredHandler);
thousandHandler->dispense(4000); // Client only talks to the head of the chain
```

**💻 Code walkthrough:**

*From `Lecture 22/C++ Code/COR.cpp`:*
```cpp
// Abstract Handler: holds link to the next handler in the chain
class MoneyHandler {
protected:
    MoneyHandler *nextHandler;
public:
    MoneyHandler() { this->nextHandler = nullptr; }
    void setNextHandler(MoneyHandler *next) { nextHandler = next; }
    virtual void dispense(int amount) = 0;
};

// Concrete Handler for ₹1000 notes (FiveHundred/TwoHundred/Hundred follow same pattern)
class ThousandHandler : public MoneyHandler {
private:
    int numNotes;
public:
    ThousandHandler(int numNotes) : numNotes(numNotes) {}

    void dispense(int amount) override {
        int notesNeeded = amount / 1000;
        if (notesNeeded > numNotes) {    // Use only what we actually have in stock
            notesNeeded = numNotes;
            numNotes = 0;
        } else {
            numNotes -= notesNeeded;
        }
        if (notesNeeded > 0)
            cout << "Dispensing " << notesNeeded << " x ₹1000 notes.\n";

        int remainingAmount = amount - (notesNeeded * 1000);
        if (remainingAmount > 0) {       // Forward leftover to the next tray
            if (nextHandler != nullptr) nextHandler->dispense(remainingAmount);
            else cout << "Remaining amount of " << remainingAmount
                      << " cannot be fulfilled (Insufficinet fund in ATM)\n";
        }
    }
};
```
> **Why:** With ₹4000 requested and `ThousandHandler(3)` → `FiveHundredHandler(5)`, `ThousandHandler` gives all `3 x ₹1000` notes, deducts its inventory to `0`, and passes `remainingAmount = 1000` to `FiveHundredHandler`, which dispenses `2 x ₹500` notes and stops because `remainingAmount == 0`.

**🖼️ UML / diagram:**

Standard UML (from repo):

![Standard UML](assets/lecture-22/StandardUML.jpeg)

> **How to read:** `Client` only holds a reference to `IHandler` (or `MoneyHandler`). Notice the green self-association arrow labeled `'has a'` pointing from `IHandler` back to itself — every handler points to the next handler. `ConcreteHandler1` and `ConcreteHandler2` inherit from `IHandler` and implement `handleReq()`.

**🔗 Connects to:** Structurally works like a **linked list of polymorphic objects** — and feels similar to **Decorator** (Lecture 13), except Decorator always passes control down through every layer to add features, whereas Chain of Responsibility can **stop early** once the request is completely handled (like `remainingAmount == 0`). You will see Chain of Responsibility combined directly with Strategy in **Lecture 24** (`Coupon` chain).

**❌ Common mistakes:**
- **Creating a cycle in the chain** — linking `A -> B -> A` causes infinite recursion and a stack overflow.
- **Wrong ordering of handlers** — putting `HundredHandler` before `ThousandHandler` would drain all ₹100 notes first instead of largest-first greedy dispensing.
- **Forgetting to handle the end of the chain** — if `nextHandler == nullptr` and `remainingAmount > 0`, silently returning instead of reporting an error leaves the user short-changed!
- **Copy-pasting handler code instead of parameterizing** — notice in `COR.cpp`, all four classes duplicate the exact same `dispense` logic differing only by `1000/500/200/100`; in production code you'd extract a single `NoteHandler(int denomination, int numNotes)` class!

**🎤 Interview one-liners:**
- "Chain of Responsibility decouples the sender of a request from its receivers by passing the request down a linked list of handlers until it's fulfilled."
- "Each handler decides two things: how much of the request it can handle itself, and whether to forward the remainder to `nextHandler`."
- "It obeys Open-Closed Principle cleanly — to add middleware, auth filters, or ATM note trays, you insert a new handler node without editing existing ones."

**🧪 Self-test:**

1. In `COR.cpp`, if the ATM has `3` x ₹1000, `5` x ₹500, `10` x ₹200, `20` x ₹100 and you withdraw ₹4000, what exact notes are dispensed?
<details><summary>Answer</summary>3 x ₹1000 notes (= ₹3000), leaving ₹1000 → forwarded to `FiveHundredHandler`, which dispenses 2 x ₹500 notes (= ₹1000). Remaining = 0, so `TwoHundredHandler` and `HundredHandler` are never even called.</details>

2. What happens if someone asks for ₹4050 with this chain?
<details><summary>Answer</summary>₹4000 gets dispensed down the chain, leaving `remainingAmount = 50` at `HundredHandler`. Since `HundredHandler` has `notesNeeded = 50 / 100 = 0` and `nextHandler == nullptr`, it prints that the remaining ₹50 cannot be fulfilled.</details>

3. What is the difference between Decorator and Chain of Responsibility if both hold a pointer to the same base interface?
<details><summary>Answer</summary>Decorator *augments* every call through all wrappers (layers stack up). Chain of Responsibility *routes* a request through handlers that may independently stop, reject, partially fulfill, or forward it.</details>

4. Give two classic backend engineering examples where Chain of Responsibility is used.
<details><summary>Answer</summary>1) HTTP middleware pipelines (logging → rate limit → auth → controller). 2) Coupon/validation engines (see Lecture 24!) and GUI event bubbling.</details>

**⚡ 10-second memory box:**
> - **CoR = Linked list of handlers:** handle what you can → pass remainder to `nextHandler`.
> - **Client knows only the head** — add/reorder handlers without changing caller code (OCP).
> - Classic uses: ATM dispenser, HTTP middleware, support escalation, coupon chains.

---

## Lecture 23: Case Study — Payment Gateway System

**🎯 In one line:** Combines Template Method, Strategy, Proxy, Factory, and Singleton/Facade to build an extensible payment gateway.

**🧠 The big idea (plain words):**
This lecture is an interview-style system design case study combining five patterns we already learned. Every payment gateway (Paytm, Razorpay, future ones) must follow the same strict 3-step checkout flow (**Template Method**: validate → initiate → confirm), while delegating actual bank calls to swappable banking APIs (**Strategy**). Because network payment calls fail occasionally, a **Proxy** wraps the real gateway to retry automatically without cluttering the gateway classes. Finally, a **Factory** creates the right proxied gateway, and a **Facade** (`PaymentService` + `PaymentController`) gives the app one clean entry point.

**🌍 Real-world analogy:**
When you tap "Pay" on an e-commerce site, the checkout flow (**Template Method**) is always the same: *check your inputs → talk to bank → confirm order*. Under the hood, Paytm and Razorpay talk to different bank APIs (**Strategy**). If the first network packet drops, a payment middleware (**Proxy**) quietly retries 2–3 times before showing an error, while the store frontend only calls one `PaymentController` button (**Facade**).

**📌 Key concepts:**

| Pattern used | Class in repo | Role in the Payment Gateway |
|---|---|---|
| **Template Method** | `PaymentGateway` | Fixes the `validate → initiate → confirm` flow in `processPayment()` |
| **Strategy** | `BankingSystem` (`PaytmBankingSystem`, `RazorpayBankingSystem`) | Swappable bank-execution logic behind each gateway |
| **Proxy** | `PaymentGatewayProxy` | Wraps a `PaymentGateway` to add retry logic on failure |
| **Simple Factory + Singleton** | `GatewayFactory` | Creates and wraps `PaytmGateway` (3 retries) or `RazorpayGateway` (1 try) |
| **Facade + Singleton** | `PaymentService` & `PaymentController` | Hides factory + gateway wiring behind `handlePayment(type, req)` |

**⚠️ The problem it solves:**
Without separating concerns, `Paytm` and `Razorpay` would each duplicate the 3-step `validate/initiate/confirm` pipeline AND mix retry loops directly inside bank-API code.

```cpp
// ❌ BAD: Client manually handles bank APIs, validation steps, and retry loops
if (type == PAYTM) {
    for (int i = 0; i < 3; i++) { /* validate, call paytm bank, confirm... */ }
} else if (type == RAZORPAY) { /* duplicate everything! */ }

// ✅ GOOD: Client calls one controller method; patterns handle flow, retries & creation
bool ok = PaymentController::getInstance().handlePayment(GatewayType::PAYTM, req1);
```

**💻 Code walkthrough:**

*1. Template Method + Strategy — from `Lecture 23/C++ Code/PaymentGatewayApplication.cpp`:*
```cpp
class BankingSystem {                      // STRATEGY: actual bank transfer logic
public:
    virtual bool processPayment(double amount) = 0;
    virtual ~BankingSystem() {}
};

class PaymentGateway {                     // TEMPLATE METHOD base class
protected:
    BankingSystem* bankingSystem = nullptr;
public:
    virtual bool processPayment(PaymentRequest* request) { // standard 3-step skeleton
        if (!validatePayment(request)) { return false; }
        if (!initiatePayment(request)) { return false; }
        if (!confirmPayment(request))  { return false; }
        return true;
    }
    virtual bool validatePayment(PaymentRequest* request) = 0;
    virtual bool initiatePayment(PaymentRequest* request) = 0;
    virtual bool confirmPayment(PaymentRequest* request)  = 0;
};
```
> **Why:** Notice `processPayment` is `virtual` here (unusual for strict Template Method!) specifically so `PaymentGatewayProxy` can override it to wrap retries around the real gateway's `processPayment`. Also note `PaytmGateway` rejects non-`"INR"` currency in `validatePayment`, while `RazorpayGateway` accepts any currency (`"USD"` works for `req2`).

*2. Proxy adding Retries + Factory wiring — from `PaymentGatewayApplication.cpp`:*
```cpp
class PaymentGatewayProxy : public PaymentGateway { // PROXY: adds retry behaviour
    PaymentGateway* realGateway;
    int retries;
public:
    PaymentGatewayProxy(PaymentGateway* g, int maxRetries)
        : realGateway(g), retries(maxRetries) {}
    ~PaymentGatewayProxy() { delete realGateway; }

    bool processPayment(PaymentRequest* request) override {
        bool result = false;
        for (int attempt = 0; attempt < retries; ++attempt) {
            result = realGateway->processPayment(request);
            if (result) break;             // stop retrying as soon as it succeeds
        }
        return result;
    }
    // validatePayment / initiatePayment / confirmPayment delegate to realGateway
};

// GatewayFactory::getGateway(GatewayType type) creates gateway + wraps in Proxy:
// PAYTM    → new PaymentGatewayProxy(new PaytmGateway(), 3)
// RAZORPAY → new PaymentGatewayProxy(new RazorpayGateway(), 1)
```
> **Why:** Retries live in `PaymentGatewayProxy`, so `PaytmGateway` and `RazorpayGateway` stay clean. `PaymentController` ties `GatewayFactory` and `PaymentService` together cleanly.

**🖼️ UML / diagram:**

Requirements & Homework notes (from `Lecture 23/Notes/Requirements.jpeg`):

![Requirements](assets/lecture-23/Requirements.jpeg)

Full System UML (from `Lecture 23/Notes/UML.jpeg`):

![Payment Gateway UML](assets/lecture-23/UML.jpeg)

> **How to read:** Look at the four main parts in `UML.jpeg`:
> 1. **Left (`PaymentController` → `PaymentService`):** Two Singletons acting as entry point & Facade, passing `PaymentRequest` along.
> 2. **Middle (`PaymentGateway`):** Parent of `PaytmGateway`, `RazorpayGateway`, and `PaymentGatewayProxy` (which wraps another `PaymentGateway*` to add retries).
> 3. **Bottom-right (`BankingSystem`):** Abstract Strategy (`PaytmBankingSystem`, `RazorpayBankingSystem`) composed inside the concrete gateways.
> 4. **Top-right (`GatewayFactory` + `GatewayType`):** Singleton factory producing the proxied gateways.

**🔗 Connects to:** Combines **Strategy** (L08), **Simple Factory** (L09), **Singleton** (L10), **Facade** (L11/17), **Template Method** (L20), and **Proxy** (L21) — just like Tomato (L11) and Music Player (L18) did for earlier patterns.

**❌ Common mistakes:**
- **Retrying a validation failure forever** — notice in `PaymentGatewayProxy`, if `validatePayment` fails (e.g., `PaytmGateway` gets `"USD"`), the proxy still loops `retries` times! In real systems, distinguish non-retryable 4xx validation errors from retryable 5xx network errors.
- **Forgetting memory ownership between `PaymentService`, `Proxy`, and `BankingSystem`** — here `PaymentService::setGateway()` deletes the old gateway, `~PaymentGatewayProxy()` deletes `realGateway`, and `~PaymentGateway()` deletes `bankingSystem`. Mixing raw pointers carelessly causes double-free or leaks.
- **Hardcoding retry policy inside `GatewayFactory`** — look at `Requirements.jpeg` homework: making retry policy a Strategy (Linear Retry vs Exponential Back-off) lets you change *how* retries wait without editing the Proxy!

**🎤 Interview one-liners:**
- "We lock the payment pipeline (`validate → initiate → confirm`) with Template Method, swap bank APIs with Strategy, and wrap retries transparently via a Proxy."
- "Keeping retries inside `PaymentGatewayProxy` means adding a new gateway like Stripe only requires implementing its Template steps and BankingSystem — it gets retries for free."

**🧪 Self-test:**

1. Which 5 design patterns appear in `PaymentGatewayApplication.cpp`?
<details><summary>Answer</summary>Template Method (`PaymentGateway`), Strategy (`BankingSystem`), Proxy (`PaymentGatewayProxy`), Simple Factory (`GatewayFactory`), and Singleton/Facade (`GatewayFactory`, `PaymentService`, `PaymentController`).</details>

2. Why did `PaymentGateway` mark `processPayment` as `virtual` here, unlike standard Template Method?
<details><summary>Answer</summary>Because `PaymentGatewayProxy` inherits from `PaymentGateway` and must override `processPayment()` to wrap retry logic around `realGateway->processPayment()`.</details>

3. What happens in `main()` if `req2` (`500 USD`) were sent to `PAYTM` instead of `RAZORPAY`?
<details><summary>Answer</summary>`PaytmGateway::validatePayment` checks `currency != "INR"`, so it fails validation — and `PaymentGatewayProxy` currently retries all 3 times before returning `FAIL`.</details>

4. How would you implement the homework item *"Linear Retry vs Exponential Back-off"* cleanly?
<details><summary>Answer</summary>Introduce a `RetryStrategy` interface (Strategy pattern) injected into `PaymentGatewayProxy`, replacing the fixed `for` loop with a strategy that controls attempt count and sleep delay.</details>

**⚡ 10-second memory box:**
> - **Flow = Template Method** (`validate → initiate → confirm`).
> - **Banks = Strategy** (`BankingSystem`); **Retries = Proxy** (`PaymentGatewayProxy`).
> - **Wiring = Factory + Facade Singletons** (`GatewayFactory` → `PaymentService` → `PaymentController`).

---

## Lecture 24: Case Study — Discount Coupon Engine

**🎯 In one line:** Combines Chain of Responsibility, Strategy, Template Method, and thread-safe Singletons to apply stackable e-commerce coupons.

**🧠 The big idea (plain words):**
Checkout discounts in real apps (Swiggy, Amazon) are messy: some coupons apply to a product category (10% off Clothing), some to loyal members, some require a minimum spend, some belong to a specific bank with a discount cap, and some **cannot be combined** with other coupons! This system models each discount math formula as a **Strategy** (Flat, Percent, Percent-with-Cap), models each coupon rule as a node in a **Chain of Responsibility** (`Coupon* next`), uses a **Template Method** inside `Coupon::applyDiscount()` to check eligibility and stop early if non-combinable, and protects the whole chain with a **mutex-guarded Singleton** (`CouponManager`).

**🌍 Real-world analogy:**
Think of an **Amazon / Swiggy checkout page** with multiple promo rules in a stack: first a category deal takes 10% off jackets, then your Loyalty discount takes 5% off the remaining bill, then a bulk discount takes ₹100 off, and finally an ABC Bank card offer gives 15% off capped at ₹500. If one coupon is marked "cannot be combined with other offers", the chain stops right after applying it.

**📌 Key concepts:**

| Component / Pattern | Class in repo | Role |
|---|---|---|
| **Strategy** | `DiscountStrategy` (`FlatDiscountStrategy`, `PercentageDiscountStrategy`, `PercentageWithCapStrategy`) | Pure discount math formulas |
| **Singleton + Factory** | `DiscountStrategyManager` | Creates the right `DiscountStrategy` from `StrategyType` enum |
| **Models** | `Product`, `CartItem`, `Cart` | Tracks both `originalTotal` (for min-spend rules) and `currentTotal` (after prior discounts) |
| **Chain of Responsibility + Template Method** | `Coupon` base class | Linked via `Coupon* next`; `applyDiscount()` runs `isApplicable → getDiscount → stop if !isCombinable → next` |
| **Concrete Coupons** | `SeasonalOffer`, `LoyaltyDiscount`, `BulkPurchaseDiscount`, `BankingCoupon` | Specific eligibility checks + subtotal choice |
| **Thread-safe Singleton** | `CouponManager` | Mutex-locks (`lock_guard<mutex>`) registering, querying, and applying coupons |

**⚠️ The problem it solves:**
Without separating math formulas (Strategy) from eligibility rules and ordering (Chain of Responsibility), checkout becomes an unmaintainable nested `if-else` nightmare that breaks whenever marketing adds a new coupon or changes stacking rules.

```cpp
// ❌ BAD: Hardcoded checkout function mixing eligibility, math, and stacking flags
if (hasClothing && !nonCombinableApplied) { total -= clothingSum * 0.10; }
if (user->isLoyalty && total_orig >= 0 && !nonCombinableApplied) { ... } // huge mess!

// ✅ GOOD: Register modular coupons into a thread-safe chain at runtime
mgr->registerCoupon(new SeasonalOffer(10, "Clothing"));
mgr->registerCoupon(new LoyaltyDiscount(5));
mgr->registerCoupon(new BulkPurchaseDiscount(1000, 100));
mgr->registerCoupon(new BankingCoupon("ABC", 2000, 15, 500));
double finalTotal = mgr->applyAll(cart);
```

**💻 Code walkthrough:**

*1. Discount Strategy & Manager — from `Lecture 24/C++ Code/DiscountCoupon.cpp`:*
```cpp
class DiscountStrategy {
public:
    virtual ~DiscountStrategy() {}
    virtual double calculate(double baseAmount) = 0;
};

class PercentageWithCapStrategy : public DiscountStrategy {
    double percent, cap;
public:
    PercentageWithCapStrategy(double pct, double capVal) : percent(pct), cap(capVal) {}
    double calculate(double baseAmount) override {
        double disc = (percent / 100.0) * baseAmount;
        return (disc > cap) ? cap : disc;   // Never exceed max cap
    }
};
```
> **Why:** Discount math is 100% decoupled from carts, products, banks, or loyalty flags — any coupon can reuse Flat, Percent, or Capped Percent via `DiscountStrategyManager::getStrategy(...)`.

*2. Coupon Chain + Template Method — from `DiscountCoupon.cpp`:*
```cpp
class Coupon {
private:
    Coupon* next = nullptr;
public:
    virtual ~Coupon() { if (next) delete next; } // recursively deletes chain
    void setNext(Coupon* nxt) { next = nxt; }

    void applyDiscount(Cart* cart) {             // Template Method + Chain step
        if (isApplicable(cart)) {
            double discount = getDiscount(cart);
            cart->applyDiscount(discount);       // updates cart->currentTotal
            cout << name() << " applied: " << discount << endl;
            if (!isCombinable()) return;         // Exclusive coupon stops the chain!
        }
        if (next) next->applyDiscount(cart);     // Pass updated cart down the chain
    }
    virtual bool isApplicable(Cart* cart) = 0;
    virtual double getDiscount(Cart* cart) = 0;
    virtual bool isCombinable() { return true; } // Hook: combinable by default
    virtual string name() = 0;
};
```
> **Why:** Every coupon applies sequentially to `cart->getCurrentTotal()` (or item subtotal in `SeasonalOffer`), while threshold checks like `BulkPurchaseDiscount` and `BankingCoupon` check `cart->getOriginalTotal()`.

*3. Thread-safe `CouponManager` Singleton — from `DiscountCoupon.cpp`:*
```cpp
class CouponManager {
    static CouponManager* instance;
    Coupon* head = nullptr;
    mutable mutex mtx;                           // Protects chain access across threads
public:
    void registerCoupon(Coupon* coupon) {
        lock_guard<mutex> lock(mtx);
        // Append to tail of linked list (head → ... → coupon)
    }
    double applyAll(Cart* cart) {
        lock_guard<mutex> lock(mtx);
        if (head) head->applyDiscount(cart);
        return cart->getCurrentTotal();
    }
};
```
> **Why:** Locking with `lock_guard<mutex>` prevents race conditions if coupons are added/listed while carts are checking out concurrently.

**🖼️ UML / diagram:**

Functional Requirements (from `Lecture 24/Notes/Requirements.jpeg`):

![Discount Coupon Requirements](assets/lecture-24/Requirements.jpeg)

Full System UML (from `Lecture 24/Notes/UML.jpeg`):

![Discount Coupon UML](assets/lecture-24/UML.jpeg)

> **How to read:** Look at the four clusters in `UML.jpeg`:
> 1. **Top (`Product` ← `CartItem` ← `Cart`):** Cart aggregates items and tracks both initial total and running final total.
> 2. **Left/Bottom-left (`CouponManager` → `Coupon` → 4 concrete coupons):** A Singleton manager holds the head of the `Coupon` linked chain (`isApplicable`, `getDiscount`, `isCombinable`).
> 3. **Right (`DiscountStrategy` ← 3 concrete strategies ← `DiscountStrategyManager` & `StrategyType`):** Factory Singleton supplies pure calculation strategies to the concrete coupons *(note: handwritten UML shows `DeviceStrategy ds` as a slip for `DiscountStrategy`)*.

**🔗 Connects to:** Directly merges **Chain of Responsibility** (Lecture 22) + **Template Method** (Lecture 20) + **Strategy** (Lecture 08) + **Singleton/Simple Factory** (Lectures 09–10). Notice how `Coupon::applyDiscount` combines CoR and Template Method in one 12-line function!

**❌ Common mistakes:**
- **Checking minimum spend against `currentTotal` instead of `originalTotal`** — earlier coupons might drop a ₹2100 cart to ₹1890, unfairly disqualifying a "Spend ≥ ₹2000" bank offer. `Cart` keeps both totals specifically for this!
- **Letting non-combinable coupons continue the chain** — `if (!isCombinable()) return;` enforces exclusivity; forgetting it stacks discounts that shouldn't stack.
- **Not ordering coupons carefully in the chain** — applying a flat ₹100 off *before* a 10% loyalty coupon gives a different total than 10% *before* ₹100 off!
- **Watch the repo typo in `BankingCoupon` (line 346 of `DiscountCoupon.cpp`)** — constructor writes `this->offCap = percent;` instead of `this->offCap = offCap;` (line 347 still passes the parameter `offCap` to `getStrategy`, so discount calculation works, but `name()` prints the wrong cap!).

**🎤 Interview one-liners:**
- "We separate *how much* to discount (Strategy) from *when and in what order* coupons trigger (Chain of Responsibility) so new promo rules never touch math formulas."
- "`Cart` maintains both `originalTotal` (to verify minimum-spend thresholds) and `currentTotal` (so stacked discounts don't double-count)."
- "Making `isCombinable()` a Template Method hook inside the `Coupon` base class lets any coupon stop the chain early when exclusive."

**🧪 Self-test:**

1. Why does `Cart` store both `originalTotal` and `currentTotal`?
<details><summary>Answer</summary>`originalTotal` is used for eligibility checks like "Spend ≥ ₹2000" (`BulkPurchaseDiscount`, `BankingCoupon`), while `currentTotal` is updated after each coupon so subsequent cart-level discounts calculate on the already-reduced price.</details>

2. How does `SeasonalOffer` differ from `LoyaltyDiscount` when calculating discounts?
<details><summary>Answer</summary>`SeasonalOffer` is product/category-level — it sums only items matching `category` and discounts that subtotal. `LoyaltyDiscount` is cart-level — it passes `cart->getCurrentTotal()` to its strategy.</details>

3. What happens if a `Coupon` overrides `isCombinable()` to return `false`?
<details><summary>Answer</summary>In `Coupon::applyDiscount()`, once that coupon is applicable and applied, `if (!isCombinable()) return;` immediately exits without calling `next->applyDiscount(cart)`.</details>

4. Notice `CouponManager::registerCoupon` uses `lock_guard<mutex>`, what about `CouponManager::getInstance()`?
<details><summary>Answer</summary>In the repo code, `getInstance()` uses naive lazy init without a mutex/double-checked locking — in production, you'd also protect `getInstance()` (or use Meyer's singleton) to make creation thread-safe too.</details>

**⚡ 10-second memory box:**
> - **Coupon Engine = Strategy (math) + Chain of Responsibility (rules) + Template Method (`applyDiscount`).**
> - **`originalTotal`** checks eligibility; **`currentTotal`** tracks sequential deductions.
> - **`isCombinable() == false`** breaks the chain; `mutex` guards `CouponManager`.

---

## Lecture 25: Bridge Design Pattern

**🎯 In one line:** Split abstraction and implementation into two separate hierarchies connected by composition so they evolve independently.

**🧠 The big idea (plain words):**
Suppose you have 2 car body types (`Sedan`, `SUV`) and 3 engine types (`Petrol`, `Diesel`, `Electric`). If you use plain inheritance to combine them, you get $2 \times 3 = 6$ rigid subclasses (`PetrolSedan`, `DieselSedan`, ...). Add 2 more cars and 2 more engines and suddenly you have $4 \times 5 = 20$ classes! **Bridge** solves this "class explosion" by splitting the problem into two independent inheritance trees: a High-Level Abstraction (`Car` → `Sedan`, `SUV`) and a Low-Level Implementation (`Engine` → `PetrolEngine`, `DieselEngine`, `ElectricEngine`). Instead of inheriting an engine, `Car` **has-a** pointer to `Engine` — that pointer is the "bridge" turning $m \times n$ classes into $m + n$.

**🌍 Real-world analogy:**
Think of **shapes and colours** (or **remote controls and TVs**). Instead of manufacturing separate `RedCircle`, `BlueCircle`, `RedSquare`, `BlueSquare`, `RedTriangle`, `BlueTriangle` moulds ($3 \times 2$), you create 3 shapes (`Circle`, `Square`, `Triangle`) that each hold a reference to a `Colour` (`Red`, `Blue`) — just $3 + 2$ independent pieces!

**📌 Key concepts:**

| Term | Meaning | Repo example |
|---|---|---|
| **Abstraction (HLP/HLL)** | High-level control layer holding a reference to Implementor | `Car` holding `Engine* engine` and `drive()` |
| **Refined Abstraction** | Concrete variants of the high-level hierarchy | `Sedan`, `SUV` |
| **Implementor (LLP/LLL)** | Low-level interface providing primitive operations | `Engine` (`IEngine` in UML) with `start()` |
| **Concrete Implementor** | Platform/low-level implementations | `PetrolEngine`, `DieselEngine`, `ElectricEngine` |
| **The Bridge** | The composition link (`Engine*` inside `Car`) connecting HLL & LLL | `Car::Car(Engine* e) : engine(e) {}` |

**⚠️ The problem it solves:**
Using pure inheritance across two varying dimensions causes an $m \times n$ combinatorial explosion of subclasses and tightly couples high-level logic to low-level implementation.

```cpp
// ❌ BAD: Inheritance explosion (m × n subclasses!)
class PetrolSedan : public Sedan {};
class DieselSedan : public Sedan {};
class ElectricSedan : public Sedan {};
class PetrolSUV : public SUV {};
// ... 6 classes now, 12 if you add 1 car & 1 engine!

// ✅ GOOD: Bridge via composition (m + n classes = 2 + 3 = 5)
Car* mySedan = new Sedan(new PetrolEngine());   // Pair any Car with any Engine
Car* mySUV   = new SUV(new ElectricEngine());   // Pair SUV with Electric at runtime
```

**💻 Code walkthrough:**

*From `Lecture 25/C++ Code/BridgePattern.cpp`:*
```cpp
// Implementation Hierarchy (Low-Level Layer)
class Engine {
public:
    virtual void start() = 0;
    virtual ~Engine() {}
};

class PetrolEngine : public Engine {
    void start() override { cout << "Petrol engine starting with ignition!" << endl; }
};
class ElectricEngine : public Engine {
    void start() override { cout << "Electric engine powering up silently!" << endl; }
};

// Abstraction Hierarchy (High-Level Layer)
class Car {
protected:
    Engine* engine;                          // ← THE BRIDGE (composition over inheritance)
public:
    Car(Engine* e) : engine(e) {}
    virtual void drive() = 0;
};

class Sedan : public Car {
public:
    Sedan(Engine* e) : Car(e) {}
    void drive() override {
        engine->start();                     // Delegates low-level work across the bridge
        cout << "Driving a Sedan on the highway." << endl;
    }
};
```
> **Why:** `Sedan` and `SUV` don't care *how* `engine->start()` works — they just invoke it across the bridge (`Engine*`). Adding a `Truck` class needs 1 new file (not 3), and adding a `HybridEngine` needs 1 new file (not 2).

**🖼️ UML / diagram:**

Standard UML (from `Lecture 25/Notes/Standard UML.jpeg`):

![Standard UML](assets/lecture-25/StandardUML.jpeg)

Example UML (from `Lecture 25/Notes/Example UML.jpeg`):

![Example UML](assets/lecture-25/ExampleUML.jpeg)

> **How to read:**
> - **Standard UML:** Left side (**HLP** — High-Level Part) shows `Abstraction` (`m` concrete abstractions) holding `Implementor imp` — that horizontal arrow to the right side (**LLP** — Low-Level Part, `n` concrete implementors) is the **Bridge**, avoiding $m \times n$ subclasses.
> - **Example UML:** `Car` (abstract) has a reference to `IEngine` (abstract); `Sedan`/`SUV` inherit from `Car`, while `PetrolEngine`/`DieselEngine`/`ElectricEngine` inherit from `IEngine`.

**🔗 Connects to:** Applies **Composition over Inheritance** (Lecture 03 & Strategy Lecture 08) and **Dependency Inversion Principle** (Lecture 06 — `Car` depends on the abstract `Engine` interface, not `PetrolEngine`). Compare with **Adapter** (Lecture 16): Adapter is bolted on *after* two incompatible classes already exist; Bridge is designed *upfront* so two hierarchies can vary independently.

**❌ Common mistakes:**
- **Overengineering single-dimension variation as Bridge** — if only one side varies (e.g., multiple sorting algorithms used by one `Sorter` class), that's just **Strategy**, not Bridge. Bridge shines when *both* sides have independent hierarchies ($m > 1$ and $n > 1$).
- **Confusing Bridge with Adapter** — Bridge lets Abstraction and Implementation grow independently from day one; Adapter translates between pre-existing incompatible interfaces.
- **Forgetting memory cleanup / virtual destructor on `Car`** — `BridgePattern.cpp` comments out `delete` calls and omits `virtual ~Car()`. In real C++, decide clearly whether `Car` owns `Engine*` (and delete safely) or uses smart pointers (`unique_ptr<Engine>`).

**🎤 Interview one-liners:**
- "Bridge decouples an abstraction from its implementation using composition so both hierarchies can scale independently — turning an $m \times n$ class explosion into $m + n$."
- "Use Bridge upfront when a system varies along two orthogonal axes (like Shapes × Renderers, or Vehicles × Engines); use Adapter afterward to make incompatible interfaces fit."

**🧪 Self-test:**

1. Suppose you have 4 UI widgets (Button, Slider, Modal, Tooltip) and 3 OS themes/renderers (Windows, Mac, Linux). How many concrete classes do you need with inheritance vs Bridge?
<details><summary>Answer</summary>With inheritance: 4 × 3 = 12 subclasses. With Bridge: 4 + 3 = 7 classes (plus the 2 base abstractions).</details>

2. What does "HLP" and "LLP" mean in the repo's Standard UML for Bridge?
<details><summary>Answer</summary>**HLP** = High-Level Part (Abstraction hierarchy, e.g. `Car` → `Sedan`/`SUV`) and **LLP** = Low-Level Part (Implementor hierarchy, e.g. `Engine` → `PetrolEngine`/`DieselEngine`/`ElectricEngine`).</details>

3. How is Bridge different from Strategy if both use composition with an interface pointer?
<details><summary>Answer</summary>In **Strategy** (Behavioral), the context usually isn't its own polymorphic hierarchy — you just inject a swappable algorithm (`PaymentStrategy`). In **Bridge** (Structural), *both* the Abstraction (`Car`) and Implementor (`Engine`) form separate class hierarchies that change for different reasons.</details>

4. In `BridgePattern.cpp`, why can you pass `new ElectricEngine()` into `SUV` without changing `SUV`?
<details><summary>Answer</summary>Because `SUV` inherits `Engine* engine` from `Car` and delegates via the abstract `Engine::start()` interface (Dependency Inversion).</details>

**⚡ 10-second memory box:**
> - **Bridge = Split along 2 axes** (`Abstraction` → `Implementor` via composition).
> - Fixes **$m \times n$ class explosion** down to **$m + n$** classes.
> - **Bridge = upfront design** (2 hierarchies); **Adapter = afterthought** (fix mismatch); **Strategy = 1 swappable algorithm**.

---

## 📊 Batch Recap — Lectures 21–25

| Lecture | Topic | Core Idea | When to use it |
|---|---|---|---|
| 21 | Proxy | Same-interface stand-in controlling access (Virtual, Protection, Remote) | Lazy loading heavy objects, permission checks, hiding remote calls |
| 22 | Chain of Responsibility | Pass request through linked handlers until fulfilled or chain ends | Multi-step validation/middleware, ATM dispensing, sequential filters |
| 23 | Case Study: Payment Gateway | Template Method + Strategy + Proxy + Factory + Facade Singletons | Designing multi-provider APIs with shared flow and transparent retries |
| 24 | Case Study: Discount Coupon Engine | Strategy (math) + CoR/Template Method (rules) + thread-safe Singleton | Rule engines, promo/coupon stacking, combinable vs exclusive offers |
| 25 | Bridge | Separate Abstraction (HLL) from Implementation (LLL) via composition | Two independent dimensions varying together ($m \times n \rightarrow m + n$) |

---

## 📋 Cheat Sheet — Lectures 21–25

### Structural Patterns (Wrappers & Hierarchies)

| Pattern | Intent | Interface change? | Analogy |
|---|---|---|---|
| **Proxy** (L21) | Control access / lifecycle (Virtual, Protection, Remote) | Same interface | VIP bouncer / lazy placeholder |
| **Bridge** (L25) | Decouple Abstraction × Implementation ($m \times n \rightarrow m + n$) | Two hierarchies joined | Car body × Engine type |
| *Decorator* (L13) | Stack extra features dynamically | Same interface | Coffee + milk + sugar |
| *Adapter* (L16) | Translate incompatible API | Different interface | Travel plug adapter |

### Behavioural Pattern (Request Routing)

| Pattern | Flow style | Can stop early? | Key pointer |
|---|---|---|---|
| **Chain of Responsibility** (L22) | Sequential through handlers | Yes (handled or non-combinable) | `Handler* nextHandler` |

### Case Study Blueprints (Lectures 23 & 24)

```text
Lecture 23 — Payment Gateway:
  PaymentController (Singleton Facade)
    → GatewayFactory (Singleton Simple Factory)
    → PaymentService (Singleton)
        → PaymentGatewayProxy (Proxy: retry loop)
            → PaytmGateway / RazorpayGateway (Template Method: validate → initiate → confirm)
                → BankingSystem (Strategy: PaytmBankingSystem / RazorpayBankingSystem)

Lecture 24 — Discount Coupon Engine:
  CouponManager (Thread-safe Singleton, mutex)
    → Coupon chain (Chain of Responsibility + Template Method: applyDiscount)
        → SeasonalOffer / LoyaltyDiscount / BulkPurchaseDiscount / BankingCoupon
            → DiscountStrategyManager (Singleton Factory)
                → DiscountStrategy (Strategy: Flat / Percent / PercentWithCap)
```

### Golden rules from this batch

1. **Proxy vs Decorator vs Adapter:** Same interface + controls access/lifecycle = **Proxy**; same interface + stacks features = **Decorator**; converts incompatible interface = **Adapter**.
2. **Chain of Responsibility:** Keep every handler single-purpose, link carefully (no cycles!), and always handle the end-of-chain fallback when nothing or not enough remains.
3. **Rule/Pipeline Case Studies:** Put *formulas* in **Strategy**, *order & combinability* in **Chain of Responsibility**, *invariant step order* in **Template Method**, and *cross-cutting retries* in **Proxy**.
4. **Bridge:** Whenever requirements look like *"X types of A combined with Y types of B"*, stop before creating `X*Y` subclasses — bridge `A` to `B` instead.

---

## 🗂️ Concepts Introduced So Far (Running List — Updated for Lectures 21–25)

> *Cross-reference this in later batches.*

| # | Concept | Lecture introduced | Category |
|---|---|---|---|
| 1 | OOP Pillars (Encapsulation, Abstraction, Inheritance, Polymorphism) | 01–03 | Fundamentals |
| 2 | UML Class Diagrams | 04 | Modelling |
| 3 | SOLID Principles (SRP, OCP, LSP, ISP, DIP) | 05–06 | Design Principles |
| 4 | Design Patterns intro (Creational, Structural, Behavioural) | 07 | Patterns |
| 5 | Strategy Pattern | 08 | Behavioural |
| 6 | Factory Pattern (Simple, Method, Abstract) | 09 | Creational |
| 7 | Singleton Pattern | 10 | Creational |
| 8 | Facade Pattern (applied) | 11, 17, 18, 23 | Structural |
| 9 | Observer Pattern | 12 | Behavioural |
| 10 | Decorator Pattern | 13 | Structural |
| 11 | Combining patterns in a system | 11, 14, 18, 23, 24 | System Design |
| 12 | Command Pattern | 15 | Behavioural |
| 13 | Adapter Pattern | 16 | Structural |
| 14 | Facade Pattern (formal) | 17 | Structural |
| 15 | Multi-pattern case study (Music Player) | 18 | System Design |
| 16 | Composite Pattern | 19 | Structural |
| 17 | Template Method Pattern | 20, 23, 24 | Behavioural |
| 18 | **Proxy Pattern (Virtual, Protection, Remote)** | **21, 23** | **Structural** |
| 19 | **Chain of Responsibility Pattern** | **22, 24** | **Behavioural** |
| 20 | **Multi-pattern case study (Payment Gateway)** | **23** | **System Design** |
| 21 | **Multi-pattern case study (Discount Coupon Engine + thread safety)** | **24** | **System Design** |
| 22 | **Bridge Pattern (Abstraction × Implementation)** | **25** | **Structural** |


---

## Lecture 26: Case Study — Zepto Quick-Commerce Clone

**🎯 In one line:** Designs a 10-minute dark-store grocery delivery system using Singletons, Simple Factory, Strategy, and storage abstraction.

**🧠 The big idea (plain words):**
Quick-commerce apps like Zepto or Blinkit don't ship from one huge warehouse far away — they stock small neighbourhood **DarkStores** within ~5 km of the user. This case study models `Product` creation via a **Simple Factory**, hides how inventory is persisted using an abstract `InventoryStore` (**DIP / Bridge**), keeps restocking rules swappable via **Strategy** (`ReplenishStrategy`), and manages nearby stores and orders with **Singletons** (`DarkStoreManager` and `OrderManager`). The signature feature is **smart order fulfillment**: if the closest dark store has everything, 1 delivery partner delivers it; otherwise `OrderManager` automatically splits the order across multiple nearby stores and assigns a partner per store.

**🌍 Real-world analogy:**
Think of ordering milk, bananas, and chocolates on **Zepto / Blinkit**. The store 1 km away has milk and 2 bananas, while the store 2 km away has the 3rd banana and chocolates. Instead of failing your order, the dispatch desk (`OrderManager`) checks nearby dark stores closest-first (`DarkStoreManager`), grabs what it can from Store A with Rider 1, and grabs the rest from Store C and B with Riders 2 and 3.

**📌 Key concepts:**

| Pattern / Component | Class in repo | Role |
|---|---|---|
| **Simple Factory** | `ProductFactory::createProduct(sku)` | Builds `Product(sku, name, price)` from SKU ID (simulating DB lookup) |
| **DIP / Storage Abstraction** | `InventoryStore` ← `DbInventoryStore` | Decouples `InventoryManager` from `std::map` storage details |
| **Strategy** | `ReplenishStrategy` (`ThresholdReplenishStrategy`, `WeeklyReplenishStrategy`) | Swappable restocking rules per `DarkStore` |
| **Singleton** | `DarkStoreManager`, `OrderManager` | Global store locator (distance-sorted) and checkout/order orchestrator |
| **Static Facade Helper** | `ZeptoHelper` | `initialize()` seeds 3 stores; `showAllItems()` aggregates unique SKUs within 5 km |

**⚠️ The problem it solves:**
Without separating store lookup, inventory storage, restocking rules, and order splitting, `OrderManager` would hardcode SQL maps, shipping distances, and restock logic in one brittle class.

```cpp
// ❌ BAD: Order placement directly pokes store maps & fails if 1 store misses 1 item
if (storeA.stock[banana] < 3) throw "Out of stock!"; // fails even when storeC has 5 bananas!

// ✅ GOOD: Closest-first lookup + automatic multi-store splitting
// In main(): cart has Apple(101)x4, Banana(102)x3, Chocolate(103)x2
OrderManager::getInstance()->placeOrder(user, user->cart);
```

*Concrete dry-run trace from `main()` (User `Aditya` at `(1, 1)`, max radius `5.0 km`):*
1. `DarkStoreManager` sorts nearby stores by distance: **`DarkStoreA` `(0,0)` ~1.41 km** → **`DarkStoreC` `(2,3)` ~2.24 km** → **`DarkStoreB` `(4,1)` 3.00 km**.
2. Closest store `DarkStoreA` only has 2 Bananas (needs 3) and 0 Chocolates → `allInFirst = false`, enters split flow:
   - **`DarkStoreA`:** supplies `Apple x4` & `Banana x2` → assigns **`Partner1`** (remaining: Banana x1, Chocolate x2)
   - **`DarkStoreC`:** supplies `Banana x1` → assigns **`Partner2`** (remaining: Chocolate x2)
   - **`DarkStoreB`:** supplies `Chocolate x2` → assigns **`Partner3`** (cart fulfilled → stops loop!)

**💻 Code walkthrough:**

*1. Storage Abstraction & Strategy — from `Lecture 26/C++ Code/ZeptoClone.cpp`:*
```cpp
class InventoryStore {                            // Abstract storage contract
public:
    virtual ~InventoryStore() {}
    virtual void addProduct(Product* prod, int qty) = 0;
    virtual void removeProduct(int sku, int qty) = 0;
    virtual int checkStock(int sku) = 0;
    virtual vector<Product*> listAvailableProducts() = 0;
};

class ReplenishStrategy {                         // STRATEGY: how a DarkStore restocks
public:
    virtual void replenish(InventoryManager* manager, map<int,int> items) = 0;
    virtual ~ReplenishStrategy() {}
};

class ThresholdReplenishStrategy : public ReplenishStrategy {
    int threshold;
public:
    ThresholdReplenishStrategy(int t) : threshold(t) {}
    void replenish(InventoryManager* mgr, map<int,int> items) override {
        for (auto it : items) {
            if (mgr->checkStock(it.first) < threshold) // Restock only low-inventory SKUs
                mgr->addStock(it.first, it.second);
        }
    }
};
```
> **Why:** `InventoryManager` talks only to `InventoryStore`, so swapping `DbInventoryStore` for Redis/Postgres later touches zero business logic. Meanwhile, each `DarkStore` can independently use `ThresholdReplenishStrategy` or `WeeklyReplenishStrategy`.

*2. Distance-sorted lookup & Order Splitting — from `ZeptoClone.cpp`:*
```cpp
// DarkStoreManager sorts nearby stores closest-first
vector<DarkStore*> getNearbyDarkStores(double ux, double uy, double maxDist) {
    vector<pair<double,DarkStore*>> distList;
    for (auto ds : *darkStores) {
        double d = ds->distanceTo(ux, uy);        // Euclidean sqrt((x-ux)^2 + (y-uy)^2)
        if (d <= maxDist) distList.push_back({d, ds});
    }
    sort(distList.begin(), distList.end(), [](auto &a, auto &b){ return a.first < b.first; });
    // ... extract DarkStore* vector
}

// OrderManager::placeOrder checks closest store first; if incomplete, splits greedily:
for (DarkStore* store : nearbyDarkStores) {
    if (allItems.empty()) break;                  // Stop as soon as every SKU is satisfied
    // take min(availableQty, qtyNeeded) for matching SKUs → store->removeStock(...)
    // if anything was taken from this store, assign a DeliveryPartner
}
```
> **Why:** Trying a single closest store first avoids paying 2–3 riders unnecessarily when 1 store can fulfill everything; falling back greedily in distance order minimizes delivery time when splitting is unavoidable.

**🖼️ UML / diagram:**

Full System UML (from `Lecture 26/UML.jpeg`):

![Zepto Clone UML](assets/lecture-26/UML.jpeg)

> **How to read:**
> 1. **Left (`Zepto`, `ProductFactory`, `User`, `Cart`, `DeliveryPartner`):** Entry helper (`ZeptoHelper`), factory creating `Product` models, and `User` owning `Cart`.
> 2. **Top-right (`InventoryStore` ← `DBInventoryStore`, `InventoryManager`, `ReplenishStrategy`, `DarkStore`):** Each `DarkStore` composes an `InventoryManager` (which talks to abstract `InventoryStore`) and a `ReplenishStrategy`.
> 3. **Bottom-right (`DarkStoreManager`, `OrderManager`, `Order`):** Two Singletons — `DarkStoreManager` locates nearby stores; `OrderManager` pulls from `DarkStoreManager` to build `Order` objects with multiple `DeliveryPartner`s.

**🔗 Connects to:** Built with the exact same layered architecture as **Tomato** (Lecture 11 — models, managers, strategies, factories) and uses **Simple Factory** (L09), **Singleton** (L10), **Strategy** (L08), and **DIP** (L06).

**❌ Common mistakes:**
- **Duplicating `InventoryStore` logic inside `DarkStore`** — keep storage (`DbInventoryStore`) separate from `InventoryManager` and store location/orchestration (`DarkStore`).
- **Always splitting orders even when the nearest store has 100% stock** — wasting riders and money; check `allInFirst` before splitting!
- **Watch two real C++ memory bugs in `ZeptoClone.cpp`:**
  1. `DarkStore::addStock` (line 271) allocates `Product* prod = ProductFactory::createProduct(sku);` and never uses or deletes it before calling `inventoryManager->addStock(sku, qty)` (which allocates its own `Product*`). Also `DarkStore`'s constructor leaves `replenishStrategy` uninitialized (`setReplenishStrategy` must be called).
  2. `OrderManager::placeOrder` (lines 594–598) pushes `order` into `orders`, then immediately `delete`s `dp` and `item.first` inside `order`, leaving dangling pointers in `orders`!

**🎤 Interview one-liners:**
- "We isolate storage behind `InventoryStore` (DIP), isolate restocking rules in `ReplenishStrategy` (Strategy), and keep global lookup/dispatch in `DarkStoreManager` and `OrderManager` Singletons."
- "For fulfillment, we check the nearest dark store first to avoid split deliveries, and only fall back to greedy nearest-first splitting when a single store lacks full inventory."

**🧪 Self-test:**

1. Why does `DarkStore` talk to `InventoryManager` → `InventoryStore` instead of holding a `map<int, int>` directly?
<details><summary>Answer</summary>Separating `InventoryStore` (storage mechanism) from `InventoryManager` (operations) and `DarkStore` (physical warehouse + coordinates + replenishment) follows SRP and DIP — you can swap `DbInventoryStore` for Redis/SQL later without changing `DarkStore`.</details>

2. In `main()`, why are **3** delivery partners assigned for Aditya's cart instead of 1?
<details><summary>Answer</summary>Closest `DarkStoreA` has only 2 Bananas (cart needs 3) and 0 Chocolates, so `allInFirst` is `false`. Splitting takes Apple×4 + Banana×2 from `DarkStoreA` (`Partner1`), Banana×1 from `DarkStoreC` (`Partner2`), and Chocolate×2 from `DarkStoreB` (`Partner3`).</details>

3. What guarantees `ZeptoHelper::showAllItems` doesn't show duplicate products when multiple stores sell Apples (`SKU 101`)?
<details><summary>Answer</summary>It collects results into `map<int, double> skuToPrice` checking `if (skuToPrice.count(sku) == 0)` before inserting, deduplicating by SKU across all stores within 5 km.</details>

4. What bug exists in `OrderManager::placeOrder` lines 594–598 if someone later inspects `OrderManager::getAllOrders()`?
<details><summary>Answer</summary>`placeOrder` stores `order` inside `orders`, then deletes every `dp` in `order->partners` and `item.first` in `order->items` — leaving dangling pointers in `orders`! Those cleanups belong in `~Order()`, not at the end of `placeOrder()`.</details>

**⚡ 10-second memory box:**
> - **Zepto = DarkStores within 5 km + Nearest-First Order Splitting.**
> - **Factory** (`ProductFactory`) + **DIP** (`InventoryStore`) + **Strategy** (`ReplenishStrategy`) + **Singletons** (`DarkStoreManager`, `OrderManager`).
> - Rule: **1 store has all → 1 partner**; otherwise **greedy split across sorted nearby stores**.

---

## Lecture 27: Case Study — Tinder Dating App Clone

**🎯 In one line:** Designs a location-aware swipe, match-scoring, and real-time chat system using Observer, Strategy, Factory, and Facade.

**🧠 The big idea (plain words):**
A dating app like Tinder has four core responsibilities: storing user profiles & preferences, discovering nearby candidates using geospatial math (Haversine distance), scoring compatibility (**Strategy + Factory**), and notifying both users when a mutual right-swipe opens a chat room (**Observer**). Wrapping everything behind a `DatingApp` **Facade + Singleton** gives the client simple calls like `findNearbyUsers()`, `swipe()`, and `sendMessage()` while keeping matching, location, and notifications cleanly modular.

**🌍 Real-world analogy:**
Think of **Tinder / Hinge**. You set your location, age/gender preferences, and interests. The app filters nearby profiles within 5 km (**LocationStrategy**), scores candidates (**Matcher** strategy: basic rules vs shared interests vs closeness), quietly records your left/right swipes, and only rings the bell (**NotificationObserver**) and unlocks a private **ChatRoom** when *both* people swipe right!

**📌 Key concepts:**

| Pattern used | Class in repo | Role in the Dating App |
|---|---|---|
| **Observer + Singleton** | `NotificationService` & `UserNotificationObserver` | Users self-register on creation; notified on matches & new messages |
| **Strategy + Singleton** | `LocationService` & `BasicLocationStrategy` | Filters users within `maxDistance` using Haversine Earth distance |
| **Strategy + Simple Factory** | `Matcher` (`BasicMatcher`, `InterestsBasedMatcher`, `LocationBasedMatcher`) & `MatcherFactory` | Layered compatibility scoring algorithms |
| **Facade + Singleton** | `DatingApp` | Orchestrates users, discovery, swiping, `ChatRoom` creation, and messaging |
| **Law of Demeter** | `User::displayProfile()` | Delegates to `profile->display()` instead of leaking `profile` internals |

**⚠️ The problem it solves:**
Without Strategy and Observer, `DatingApp::swipe()` and `findNearbyUsers()` would contain tightly coupled Haversine math, hardcoded matching rules, and direct console/push calls to user objects.

```cpp
// ❌ BAD: Monolithic DatingApp mixing lat/lon math, scoring formulas, and notification logic
double d = earthRadius * ...; if (u1.gender == ... && u1.sharedInterests...) { notify(); }

// ✅ GOOD: Clean Facade + swappable Matcher/Location strategies + Observer notifications
DatingApp* app = DatingApp::getInstance();
vector<User*> feed = app->findNearbyUsers("user1", 5.0); // LocationService + Matcher
app->swipe("user1", "user2", SwipeAction::RIGHT);        // waits for mutual like
app->swipe("user2", "user1", SwipeAction::RIGHT);        // Match! Creates ChatRoom + notifies both!
```

*Concrete dry-run trace from `main()` (`Rohan` vs `Neha`):*
1. **Discovery (`findNearbyUsers("user1", 5.0)`):** `LocationService` measures ~3.14 km between `(1.01, 1.02)` and `(1.03, 1.04)` (`<= 5.0` km). `LocationBasedMatcher` runs `BasicMatcher` (`0.5`: genders, ages 28 & 27, distances all pass) + `InterestsBasedMatcher` (`2/3` shared interests `Travel`, `Music` → `0.5 * 2/3`) + proximity bonus (`<= 0.2`) → score `> 0`, so **Neha** appears in feed!
2. **Swipe 1 (`Rohan` → `RIGHT` on `Neha`):** Records `swipeHistory["user2"] = RIGHT`. `Neha->hasLiked("user1")` is `false` → no notification yet.
3. **Swipe 2 (`Neha` → `RIGHT` on `Rohan`):** `Rohan->hasLiked("user2")` is `true`! Creates `ChatRoom("user2_user1")` and notifies both via `NotificationService`.
4. **Chat:** `sendMessage("user1", "user2", ...)` appends `Message` to `ChatRoom` and notifies `"user2"`.

**💻 Code walkthrough:**

*1. Self-registering Observer + Swipe Match Detection — from `Lecture 27/C++ Code/TinderClone.cpp`:*
```cpp
User::User(const string& userId) {
    id = userId;
    profile = new UserProfile();
    preference = new Preference();
    notificationObserver = new UserNotificationObserver(userId);
    NotificationService::getInstance()->registerObserver(userId, notificationObserver); // auto-subscribe!
}

bool DatingApp::swipe(const string& userId, const string& targetUserId, SwipeAction action) {
    User* user = getUserById(userId);
    User* targetUser = getUserById(targetUserId);
    if (!user || !targetUser) return false;

    user->swipe(targetUserId, action);
    if (action == SwipeAction::RIGHT && targetUser->hasLiked(userId)) { // mutual like check!
        ChatRoom* chatRoom = new ChatRoom(userId + "_" + targetUserId, userId, targetUserId);
        chatRooms.push_back(chatRoom);
        NotificationService::getInstance()->notifyUser(userId, "You have a new match with " + targetUser->getProfile()->getName() + "!");
        NotificationService::getInstance()->notifyUser(targetUserId, "You have a new match with " + user->getProfile()->getName() + "!");
        return true;
    }
    return false;
}
```
> **Why:** Every user gets a `UserNotificationObserver` automatically on construction (and removes it in `~User()`), so `DatingApp` just calls `notifyUser()` without knowing how alerts are delivered.

*2. Composed Matcher Hierarchy (Strategy + Factory) — from `TinderClone.cpp`:*
```cpp
// BasicMatcher returns 0.5 if mutual gender, age, and distance criteria pass (else 0.0)
class InterestsBasedMatcher : public Matcher {
public:
    double calculateMatchScore(User* u1, User* u2) override {
        BasicMatcher basicMatcher;
        double baseScore = basicMatcher.calculateMatchScore(u1, u2); // Reuse basic checks!
        if (baseScore == 0.0) return 0.0;
        // Count shared interests, add up to +0.5 bonus
        return baseScore + interestScore;
    }
};

class LocationBasedMatcher : public Matcher {
public:
    double calculateMatchScore(User* u1, User* u2) override {
        InterestsBasedMatcher interestsMatcher;
        double baseScore = interestsMatcher.calculateMatchScore(u1, u2); // Reuse basic + interests!
        if (baseScore == 0.0) return 0.0;
        // Add up to +0.2 proximity bonus: 0.2 * (1.0 - distance / maxDistance)
        return baseScore + proximityScore;
    }
};
```
> **Why:** Each richer matcher composes the simpler matcher before adding its own bonus points, avoiding copying gender/age/distance validation three times.

**🖼️ UML / diagram:**

Full System UML (from `Lecture 27/UML.jpeg`):

![Tinder Clone UML](assets/lecture-27/UML.jpeg)

> **How to read:**
> 1. **Left (`DatingApp`, `ChatRoom`, `Message`):** Facade Singleton holding all `User`s, `ChatRoom`s, and the current `Matcher`.
> 2. **Top-middle & Right (`NotificationService` → `NotificationObserver`, `User` → `UserProfile`/`Preference`/`Location`/`Interest`):** Domain model + Observer setup where `User` registers its observer and stores `swipeHistory`.
> 3. **Bottom (`LocationService` → `LocationStrategy`; `MatcherFactory` → `Matcher` ← 3 concrete matchers):** Notice the arrows along the bottom between `LocationBasedMatcher` → `InterestBaseMatcher` → `BasicMatcher`, showing how each tier delegates to the previous one.

**🔗 Connects to:** Direct cousin of **Tomato** (L11), **Music Player** (L18), and **Zepto** (L26): **Facade + Singletons + Strategy + Factory**, plus **Self-registering Observer** from Notification System (L14)!

**❌ Common mistakes:**
- **Checking one-sided swipes or creating duplicate chat rooms** — `swipe` only creates a `ChatRoom` when `action == RIGHT && targetUser->hasLiked(userId)`. Notice `findNearbyUsers` also checks `hasInteractedWith()` so already-swiped users don't reappear in your discovery feed!
- **Forgetting to sort candidates by score** — `findNearbyUsers` computes `double score = matcher->calculateMatchScore(...)` and filters `score > 0`, but never actually sorts `filteredUsers` descending by `score` (easy interview follow-up!).
- **Stale observer pointers on destruction** — `User::~User()` calls `NotificationService::getInstance()->removeObserver(id)` before deleting `notificationObserver`; skipping that leaves a dangling pointer in the map.
- **Note `Matcher::calculateMatchScore` stack instantiation** — `InterestsBasedMatcher` instantiates `BasicMatcher` cleanly on the stack, whereas `LocationBasedMatcher` depends directly on `InterestsBasedMatcher` (if you wanted dynamic chaining instead, Decorator or Chain would work).

**🎤 Interview one-liners:**
- "`DatingApp` acts as a Facade coordinating three independent subsystems: geospatial filtering (`LocationService` Strategy), compatibility scoring (`Matcher` Strategy + Factory), and match/chat alerts (`NotificationService` Observer)."
- "Matchers layer on top of one another cleanly — `LocationBasedMatcher` delegates to `InterestsBasedMatcher`, which delegates to `BasicMatcher` — so failing a basic dealbreaker short-circuits early with `0.0`."

**🧪 Self-test:**

1. Why does `User`'s destructor call `NotificationService::getInstance()->removeObserver(id)`?
<details><summary>Answer</summary>Because `User` registered its `notificationObserver` on creation and owns/deletes that observer in `~User()`. Without unregistering first, `NotificationService` would hold a dangling pointer and crash during `notifyAll()`.</details>

2. What is the maximum possible score returned by `LocationBasedMatcher`?
<details><summary>Answer</summary>Up to **1.2** (`0.5` from `BasicMatcher` + up to `0.5` from shared interests + up to `0.2` proximity bonus when distance is `0`).</details>

3. What prevents Rohan from seeing Neha again in `findNearbyUsers("user1")` after swiping left or right on her?
<details><summary>Answer</summary>`findNearbyUsers` checks `if (user->hasInteractedWith(otherUser->getId())) continue;` which checks if `otherUserId` exists in `user`'s `swipeHistory` map.</details>

4. Notice `DatingApp::setMatcher(MatcherType type)` calls `MatcherFactory::createMatcher`. How does that support OCP?
<details><summary>Answer</summary>You can introduce a new `Matcher` (e.g., `EloRatingMatcher`) and wire it into `MatcherFactory` without rewriting `DatingApp::findNearbyUsers()` or `swipe()`.</details>

**⚡ 10-second memory box:**
> - **Tinder = Discovery (Location Strategy) + Scoring (Matcher Strategy/Factory) + Alerts (Observer) under `DatingApp` Facade.**
> - **Mutual Right Swipe:** `RIGHT && target->hasLiked(user)` → create `ChatRoom` + notify both.
> - **Feed rule:** within `maxDistance` ∧ `!hasInteractedWith` ∧ `matchScore > 0`.

---

## Lecture 28: Builder Design Pattern

**🎯 In one line:** Construct complex, immutable objects step-by-step using fluent chaining instead of dozens of overloaded constructors.

**🧠 The big idea (plain words):**
When a class like `HttpRequest` has 2 required fields (`url`, `method`) and 4+ optional fields (`headers`, `queryParams`, `body`, `timeout`), constructors explode into ugly 4-, 5-, and 6-argument overloads where callers easily mix up parameter order or pass dummy values. Exposing public setters fixes readability, *but* makes the object **mutable** and lets callers use a half-built object before required fields are validated. The **Builder** pattern moves object construction into a separate `HttpRequestBuilder` with a **private `HttpRequest()` constructor**, fluent `.withX()` methods returning `*this`, and one `.build()` gate that validates and returns an immutable `HttpRequest` (with **Director** for reusable presets and **Step Builder** to enforce mandatory fields at compile time!).

**🌍 Real-world analogy:**
Think of ordering a **custom Subway sandwich / Pizza**. Instead of memorizing 50 combo menu numbers (`Constructor(bread, size, cheese, veg1, veg2, sauce)` — *telescoping constructors*) or grabbing an empty bun and stuffing fillings yourself mid-meal (*mutable setters*), you tell the sandwich artist step-by-step: *"Italian bread → grilled paneer → extra cheese → no olives → bake it (`build()`)"*. Only after `.build()` do you get your finished, unchangeable sandwich! And **Director** is like asking for *"The Chef's Special Veggie Sub"* preset.

**📌 Key concepts:**

| Variant / Term | Meaning | Repo file |
|---|---|---|
| **Telescoping Constructors** | Multiple overloaded constructors for every param combo (problem!) | `WithoutBuilder.cpp` |
| **Simple / Fluent Builder** | Private target constructor + `friend` Builder + `.withX()` chaining + `.build()` validation | `BuilderPattern.cpp` |
| **Director** | Encapsulates common pre-configured build recipes (`createGetRequest`, `createJsonPostRequest`) | `BuilderWithDirector.cpp` |
| **Step Builder** | Chained step interfaces forcing required fields in exact order **at compile time** | `StepBuilder.cpp` |

**⚠️ The problem it solves:**
Look at the 4 problems listed in `Lecture 28/Notes/Conclusions.jpeg`: **Constructor explosion**, **Inconsistent object states**, **Mutable objects** (from public setters), and **Difficulty in validation**.

```cpp
// ❌ BAD (WithoutBuilder.cpp): Telescoping constructor OR unsafe mutable setters
HttpRequest* r1 = new HttpRequest("https://api.example.com", "POST", 60, headers, params, body);
HttpRequest* r2 = new HttpRequest("https://api.example.com"); // forgot required setup? nothing stops you!
r2->setTimeout(60); // Object is mutable — anyone can change fields anytime later

// ✅ GOOD (BuilderPattern.cpp): Readable, centralized validation, immutable result
HttpRequest req = HttpRequestBuilder()
    .withUrl("https://api.example.com")
    .withMethod("POST")
    .withHeader("Content-Type", "application/json")
    .withTimeout(60)
    .build(); // Private constructor + no setters → immutable after .build()!
```

**💻 Code walkthrough:**

*1. Fluent Builder — from `Lecture 28/C++ Code/BuilderPattern.cpp`:*
```cpp
class HttpRequest {
private:
    string url, method, body;
    map<string, string> headers, queryParams;
    int timeout;
    HttpRequest() {}                              // Private! Only Builder can construct
public:
    friend class HttpRequestBuilder;
    void execute() { /* ... no public setters → object cannot be mutated later! */ }
};

class HttpRequestBuilder {
    HttpRequest req;                              // Holds in-progress draft
public:
    HttpRequestBuilder& withUrl(const string& u)    { req.url = u; return *this; }
    HttpRequestBuilder& withMethod(string m)        { req.method = m; return *this; }
    HttpRequestBuilder& withTimeout(int t)          { req.timeout = t; return *this; }

    HttpRequest build() {                         // Single centralized validation point
        if (req.url.empty()) throw runtime_error("URL cannot be empty");
        return req;
    }
};
```
> **Why:** `HttpRequest` has zero public constructors or setters. Until `.build()` succeeds, no invalid `HttpRequest` escapes; once returned, it stays consistent forever.

*2. Director + Compile-time Step Builder — from `BuilderWithDirector.cpp` & `StepBuilder.cpp`:*
```cpp
// Director: reusable preset builds
class HttpRequestDirector {
public:
    static HttpRequest createGetRequest(const string& url) {
        return HttpRequestBuilder().withUrl(url).withMethod("GET").build();
    }
};

// Step Builder: interfaces force exact compile-time order: Url → Method → Header → Optional → build()
class UrlStep      { public: virtual MethodStep&   withUrl(const string& url) = 0; };
class MethodStep   { public: virtual HeaderStep&   withMethod(string method) = 0; };
class HeaderStep   { public: virtual OptionalStep& withHeader(string k, string v) = 0; };
class OptionalStep {
public:
    virtual ~OptionalStep() {}
    virtual OptionalStep& withBody(const string& body) = 0;
    virtual OptionalStep& withTimeout(int timeout) = 0;
    virtual HttpRequest build() = 0;              // build() ONLY exists on the final optional step!
};
```
> **Why:** In Simple Builder, forgetting `.withUrl()` isn't caught until runtime inside `build()`. In **Step Builder**, `build()` doesn't even exist on `UrlStep` or `MethodStep` — your code **won't compile** unless you call `.withUrl(...)` → `.withMethod(...)` → `.withHeader(...)` in order!

**🖼️ UML / diagram:**

Simple Builder & Builder with Director (from `Lecture 28/Notes/Standard UML1.jpeg`):

![Simple Builder and Director UML](assets/lecture-28/StandardUML1.jpeg)

Step Builder UML (from `Lecture 28/Notes/Standard UML2.jpeg`):

![Step Builder UML](assets/lecture-28/StandardUML2.jpeg)

Summary Comparison Notes (from `Lecture 28/Notes/Conclusions.jpeg`):

![Builder Conclusions](assets/lecture-28/Conclusions.jpeg)

> **How to read:**
> - **Standard UML1:** In Simple Builder, `Client` configures `Builder` which constructs `Target`. With a `Director`, `Client` can either ask `Director` for standard recipes (`1..*` builds using `Builder`) or use `Builder` directly.
> - **Standard UML2:** `StepBuilder` inherits from sequential interfaces (`Step1 → Step2 → Build`); `Client` starts at `Step1`, and each step's return type unlocks only the next allowed interface!
> - **Conclusions:** Summarizes the 4 flaws without Builder on the left vs Normal Builder, Director, and Step Builder benefits on the right.

**🔗 Connects to:** Complements **Factory** (Lecture 09) — both are Creational patterns! **Factory** decides *which concrete subclass* to create in one shot (`Notification*`, `Order*`), whereas **Builder** constructs *one complex object* with many optional/ordered parts cleanly. Also uses method chaining (`return *this`), which is fluent API design.

**❌ Common mistakes:**
- **Adding public setters back onto `HttpRequest`** — breaks immutability! Put setters/`.withX()` only on the Builder, never the final product.
- **Confusing Builder with Factory** — Factory picks *what type* to build (`Car` vs `Bike`); Builder configures *how one complex object* (`HttpRequest` with 10 fields) is assembled safely.
- **Leaving default fields uninitialized in `HttpRequest`** — notice in `BuilderPattern.cpp`, `HttpRequest() {}` leaves `int timeout` uninitialized if `.withTimeout()` isn't called (in `BuilderWithDirector.cpp`, `createGetRequest` omits `.withTimeout()`, printing garbage!). Always give member defaults (`int timeout = 30; string method = "GET";`)!
- **Heap leak in `StepBuilder::getBuilder()`** — `StepBuilder.cpp` line 126 allocates `new HttpRequestStepBuilder()` and never `delete`s it (`delete this;` inside `build()` or returning by smart pointer would be needed in production C++).

**🎤 Interview one-liners:**
- "Builder eliminates telescoping constructors and unsafe mutable setters by letting a fluent Builder validate all parameters centrally in `.build()` before returning an immutable object."
- "Use a **Director** for common presets (`createGetRequest`) and a **Step Builder** when missing a mandatory field should be a compile-time error rather than a runtime exception."

**🧪 Self-test:**

1. Name all 4 problems solved by Builder (listed in `Conclusions.jpeg`).
<details><summary>Answer</summary>1) Constructor explosion (too many overloads), 2) Inconsistent object states (partially filled objects), 3) Mutable objects (public setters), 4) Difficulty centralizing validations.</details>

2. How does `StepBuilder.cpp` stop a programmer from calling `.build()` before `.withUrl()` and `.withMethod()`?
<details><summary>Answer</summary>`getBuilder()` returns `UrlStep&` (which only has `withUrl` returning `MethodStep&`, returning `HeaderStep&`, returning `OptionalStep&`). Since `build()` is only declared on `OptionalStep`, the code won't compile until mandatory steps are completed.</details>

3. What does adding a `Director` (like `HttpRequestDirector`) give you on top of Simple Builder?
<details><summary>Answer</summary>Reusable, standard configurations (`createGetRequest`, `createJsonPostRequest`) so clients don't repeat boilerplate headers/methods across the codebase.</details>

4. Spot the subtle C++ bug in `BuilderWithDirector.cpp` when `createGetRequest()` runs `getRequest.execute()`.
<details><summary>Answer</summary>`HttpRequest` declares `int timeout;` with an empty constructor `HttpRequest() {}`, and `createGetRequest()` never calls `.withTimeout()`. So `timeout` holds uninitialized garbage unless initialized with a default like `int timeout = 30;`.</details>

**⚡ 10-second memory box:**
> - **Builder = Fluent assembly → 1 validation gate (`.build()`) → Immutable object.**
> - Fixes **telescoping constructors** and **mutable setters**.
> - Variants: **Simple** (fluent), **Director** (reusable presets), **Step Builder** (compile-time mandatory steps).

---

## Lecture 29: Iterator Design Pattern

**🎯 In one line:** Provide a uniform `hasNext()` / `next()` way to traverse any collection without exposing its internal data structure.

**🧠 The big idea (plain words):**
Think about traversing a `LinkedList`, a `BinaryTree` (in-order), and a `Playlist` (`vector<Song>`). Internally they are completely different: pointers (`node->next`), tree recursion with a stack (`left → root → right`), and array indexing (`vec[index]`). Without **Iterator**, client code has to know the guts of each structure just to print its items! With Iterator, every container implements `Iterable<T>` (providing `getIterator()`) and hands back a dedicated `Iterator<T>` object with just two methods: `hasNext()` and `next()`. The client runs the exact same `while (it->hasNext())` loop for all three!

**🌍 Real-world analogy:**
Think of the **"Next Channel / Next Track" button on a TV remote or Spotify player**. Whether your songs live in an in-memory array, a linked list queue, or a shuffled tree on disk, you just press **Next** (`it->next()`) until the list ends (`it->hasNext()`) — you never reach inside the TV or hard drive to follow pointers yourself!

**📌 Key concepts:**

| Term | Meaning | Repo example |
|---|---|---|
| **Iterator Interface** | Traversal cursor contract (`hasNext()`, `next()`) | `Iterator<T>` |
| **Iterable Interface** | Container contract returning an iterator (`getIterator()`) | `Iterable<T>` |
| **Concrete Iterables** | Data structures hiding their storage details | `LinkedList`, `BinaryTree`, `Playlist` |
| **Concrete Iterators** | Hold current traversal position/stack independently | `LinkedListIterator`, `BinaryTreeInorderIterator`, `PlaylistIterator` |

**⚠️ The problem it solves:**
Without Iterator, callers couple directly to `.next`, `.left/.right`, or `.songs[i]` — exposing private structure, making DFS/BFS traversal messy for callers, and preventing swapping underlying containers safely.

```cpp
// ❌ BAD: Client must understand pointers, explicit stacks, and vector indices
LinkedList* cur = list; while (cur) { cout << cur->data; cur = cur->next; }
// Plus writing stack-based inorder tree traversal inside main()!

// ✅ GOOD (IteratorPattern.cpp): Uniform traversal loop across ALL collections
Iterator<int>* it1 = list->getIterator();
Iterator<int>* it2 = root->getIterator();      // Hidden stack-based inorder DFS!
Iterator<Song>* it3 = playlist.getIterator();
while (it2->hasNext()) { cout << it2->next() << " "; }
```

**💻 Code walkthrough:**

*From `Lecture 29/C++ Code/IteratorPattern.cpp`:*
```cpp
template<typename T> class Iterator {
public:
    virtual bool hasNext() = 0;
    virtual T next() = 0;
};
template<typename T> class Iterable {
public:
    virtual Iterator<T>* getIterator() = 0;
};

// LinkedList cursor: simply tracks LinkedList* current
class LinkedListIterator : public Iterator<int> {
    LinkedList* current;
public:
    LinkedListIterator(LinkedList* head) : current(head) {}
    bool hasNext() override { return current != nullptr; }
    int next() override { int val = current->data; current = current->next; return val; }
};

// BinaryTree lazy in-order DFS: pauses mid-traversal using an explicit stack!
class BinaryTreeInorderIterator : public Iterator<int> {
    stack<BinaryTree*> stk;
    void pushLefts(BinaryTree* node) { while (node) { stk.push(node); node = node->left; } }
public:
    BinaryTreeInorderIterator(BinaryTree* root) { pushLefts(root); }
    bool hasNext() override { return !stk.empty(); }
    int next() override {
        BinaryTree* node = stk.top(); stk.pop();
        if (node->right) pushLefts(node->right);  // Queue right subtree's left spine lazily
        return node->data;
    }
};
```
> **Why:** `BinaryTreeInorderIterator` doesn't dump the entire tree into an array upfront (`O(N)` memory) — it keeps only `O(h)` height pointers on `stk` and pauses cleanly after each `next()`! Meanwhile `main()` stays oblivious to the stack.

**🖼️ UML / diagram:**

Standard UML (from `Lecture 29/Standard UML.jpeg`):

![Iterator Standard UML](assets/lecture-29/StandardUML.jpeg)

Example UML (from `Lecture 29/Example UML.jpeg`):

![Iterator Example UML](assets/lecture-29/ExampleUML.jpeg)

> **How to read:**
> - **Standard UML:** Left hierarchy is `Iterator` (`hasNext()`, `next()`); right hierarchy is `Iterable` (`getIterator()`, which returns an `Iterator`). Concrete iterators hold a reference back to their `ConcreteIterable` (`has a`).
> - **Example UML:** Shows all three concrete pairs (`LinkedList`/`LinkedListIterator`, `BinaryTree`/`BinaryTreeIterator`, `Playlist`/`PlaylistIterator`) inheriting from `Iterable` and `Iterator` respectively, with `'has a'` arrows connecting each iterator to the container it traverses.

**🔗 Connects to:** Uses **Factory Method** (Lecture 09) subtly — `Iterable::getIterator()` is literally a Factory Method creating the matching `Iterator` object! Pairs constantly with **Composite** (Lecture 19) when traversing trees cleanly, and backs C++ STL iterators (`begin()`/`end()`) & Java's `Iterable`/`Iterator` (`for-each` loops).

**❌ Common mistakes:**
- **Putting traversal state (`current` pointer or `index`) inside the container itself** — if traversal state lives inside `LinkedList` or `Playlist`, two loops traversing the same list concurrently will step on each other! Always store cursor state in the `Iterator` object.
- **Copying the whole collection inside the iterator unnecessarily** — notice `PlaylistIterator(vector<Song> v)` in `IteratorPattern.cpp` copies the vector by value (`vec = v;`)! Passing a `const vector<Song>&` or pointer avoids duplicating a 10,000-song playlist (note also iterating while mutating the collection creates concurrent-modification hazards).
- **Forgetting cleanup / virtual destructors** — `Iterator<T>` and `Iterable<T>` lack `virtual ~Iterator() {}`, and `main()` forgets to `delete iterator1`, `iterator2`, `iterator3`.

**🎤 Interview one-liners:**
- "Iterator decouples traversal algorithms from collection internals — giving callers a single `hasNext()/next()` contract across lists, arrays, and lazy `O(h)` tree traversals."
- "Keeping cursor state inside a separate `Iterator` object instead of the container lets multiple callers traverse the same collection independently at the same time (Single Responsibility Principle)."

**🧪 Self-test:**

1. Why does `BinaryTreeInorderIterator` use `stack<BinaryTree*>` instead of recursion?
<details><summary>Answer</summary>Standard recursion owns the call stack and runs to completion before returning. Storing an explicit `stack` inside `BinaryTreeInorderIterator` lets it **pause after yielding each node** in `next()` and resume on the next call, using only `O(h)` space.</details>

2. Why shouldn't `Playlist` implement `hasNext()` and `next()` directly on itself instead of returning a `PlaylistIterator`?
<details><summary>Answer</summary>Putting cursor state on `Playlist` violates SRP and breaks nested/concurrent loops (two iterators on the same playlist would overwrite the shared `index`).</details>

3. What other pattern does `Iterable::getIterator()` technically represent?
<details><summary>Answer</summary>**Factory Method** (Lecture 09) — subclasses (`LinkedList`, `BinaryTree`, `Playlist`) override `getIterator()` to instantiate the right concrete `Iterator`.</details>

4. Trace the `stk` contents in `BinaryTreeInorderIterator` on the tree `2` (left `1`, right `3`) from `main()`.
<details><summary>Answer</summary>Constructor `pushLefts(2)` pushes `[2, 1]`. Call 1: pops `1`, returns `1`. Call 2: pops `2`, sees `right = 3`, calls `pushLefts(3)` → pushes `[3]`, returns `2`. Call 3: pops `3`, returns `3`. `hasNext()` is now `false`.</details>

**⚡ 10-second memory box:**
> - **Iterator = Cursor separated from Container (`hasNext()` + `next()`).**
> - Hides internal storage (`LinkedList` pointers, `BinaryTree` stack, `Playlist` vector) behind one uniform loop.
> - Enables **multiple simultaneous traversals** and **lazy `O(h)` iteration**.

---

## Lecture 30: Flyweight Design Pattern

**🎯 In one line:** Share heavy, unchanging intrinsic data across millions of objects while passing unique extrinsic coordinates at runtime.

**🧠 The big idea (plain words):**
Imagine a space shooter rendering **1,000,000 asteroids** on screen, made from only 3 visual types (`Red Rocky Iron`, `Blue Metallic Stone`, `Gray Icy Ice`). If every asteroid object stores its own `color`, `texture`, `material`, `length`, `width`, `weight` *plus* its `posX, posY, velocity`, you duplicate those heavy strings **1,000,000 times** — burning ~200+ MB of RAM! **Flyweight** splits every object into two pieces:
1. **Intrinsic state** (shared, read-only): `AsteroidFlyweight` cached inside `AsteroidFactory` — created **only 3 times total**!
2. **Extrinsic state** (unique per instance): `AsteroidContext` stores just a pointer to the shared flyweight + `posX, posY, velocityX, velocityY`, slashing RAM ~8–9×!

**🌍 Real-world analogy:**
Think of **chess pieces, trees in an open-world game, or characters in a Google Doc**. A 50-page document has 100,000 letters `'a'`. Word processors don't store a full 3D font curve, weight, and typeface bitmap 100,000 times! They store **one shared `'a'` Flyweight** per font style (*intrinsic*), and each character slot on screen only stores `(flyweight*, x, y)` (*extrinsic*).

**📌 Key concepts:**

| Term | Meaning | Repo example |
|---|---|---|
| **Intrinsic State** | Shared, invariant properties identical across many objects | `length, width, weight, color, texture, material` inside `AsteroidFlyweight` |
| **Extrinsic State** | Unique context varying per object; passed to `render()` | `posX, posY, velocityX, velocityY` inside `AsteroidContext` |
| **Flyweight** | Lightweight shared object holding only intrinsic state | `AsteroidFlyweight` |
| **Flyweight Factory** | Pool/cache returning existing flyweight for a key instead of creating duplicates | `AsteroidFactory` using `unordered_map<string, AsteroidFlyweight*>` |

**⚠️ The problem it solves:**
Creating millions of full objects exhausts RAM by storing identical textures/meshes/strings over and over again.

```cpp
// ❌ BAD (WithoutFlyWeight.cpp): 1,000,000 objects each copy strings & dimensions (~200+ MB!)
asteroids.push_back(new Asteroid(25, 25, 250, "Red", "Rocky", "Iron", x, y, vx, vy));

// ✅ GOOD (WithFlyWeight.cpp): Only 3 AsteroidFlyweights cached + 1,000,000 tiny contexts (~23 MB!)
AsteroidFlyweight* fw = AsteroidFactory::getAsteroid(25, 25, 250, "Red", "Rocky", "Iron");
asteroids.push_back(new AsteroidContext(fw, x, y, vx, vy)); // just ptr + 4 ints!
```

**💻 Code walkthrough:**

*From `Lecture 30/C++ Code/WithFlyWeight.cpp`:*
```cpp
// 1. Flyweight: INTRINSIC state only (shared & immutable)
class AsteroidFlyweight {
    int length, width, weight;
    string color, texture, material;
public:
    AsteroidFlyweight(int l, int w, int wt, string col, string tex, string mat) { /* ... */ }

    // Extrinsic coordinates are passed IN at call time, not stored here
    void render(int posX, int posY, int velocityX, int velocityY) {
        cout << "Rendering " << color << ", " << texture << ", " << material
             << " asteroid at (" << posX << "," << posY << ")\n";
    }
};

// 2. Flyweight Factory: caches & reuses identical flyweights by composite key
class AsteroidFactory {
    static unordered_map<string, AsteroidFlyweight*> flyweights;
public:
    static AsteroidFlyweight* getAsteroid(int l, int w, int wt,
                                          string col, string tex, string mat) {
        string key = to_string(l) + "_" + to_string(w) + "_" + to_string(wt)
                   + "_" + col + "_" + tex + "_" + mat;
        if (flyweights.find(key) == flyweights.end()) {
            flyweights[key] = new AsteroidFlyweight(l, w, wt, col, tex, mat);
        }
        return flyweights[key];                    // Always reuses cached object for same key
    }
};

// 3. Context: EXTRINSIC state only (tiny: 1 pointer + 4 ints ≈ 24 bytes)
class AsteroidContext {
    AsteroidFlyweight* flyweight;
    int posX, posY, velocityX, velocityY;
public:
    void render() { flyweight->render(posX, posY, velocityX, velocityY); }
};
```
> **Why:** Even when `ASTEROID_COUNT = 1000000`, `AsteroidFactory::getFlyweightCount()` returns just **`3`**. Each `AsteroidContext` drops from `3 strings + 7 ints + ~96 chars` (`~200+ bytes`) down to `sizeof(AsteroidFlyweight*) + 4 ints` (`24 bytes` on 64-bit).

**🖼️ UML / diagram:**

Standard UML (from `Lecture 30/Standard UML.jpeg`):

![Flyweight Standard UML](assets/lecture-30/StandardUML.jpeg)

> **How to read:**
> - **Middle (`Flyweight`):** Stores shared intrinsic state and accepts extrinsic arguments in its methods.
> - **Right (`FlyweightFactory`):** Maintains a `map<>` pool; `getFlyweight()` returns an existing `Flyweight` or creates it once on cache miss.
> - **Left (`ExtrinsicContext`):** Holds a pointer `Flyweight fw` plus per-instance extrinsic data (`posX`, `posY`, etc.).

**🔗 Connects to:** Often mistaken for **Singleton** (Lecture 10) or **Object Pool** — **Singleton** has *1 global instance total*; **Flyweight** caches *N distinct immutable variants* (one per unique intrinsic key) inside a **Factory** (Lecture 09) purely to save memory! Built heavily into real languages (Java `Integer.valueOf(-128..127)`, String interning pools).

**❌ Common mistakes:**
- **Mutating intrinsic state inside a Flyweight** — if one caller changes `flyweight->color = "Green"`, ALL 333,333 asteroids sharing that flyweight suddenly turn green! Intrinsic state MUST be immutable.
- **Trying to apply Flyweight everywhere prematurely** — it makes code harder to read (splitting objects into Flyweight + Context + Factory); use it *only* when profiling shows huge counts of redundant objects draining RAM.
- **Weak cache key design** — forgetting a field in `key` causes two different asteroid types to collide and wrongly share one flyweight.
- **Note tiny repo bugs in `WithoutFlyWeight.cpp` / `WithFlyWeight.cpp`:** Both constructors mistakenly assign `this->weight = w;` instead of `this->weight = wt;` (lines 29 and 26 respectively), and `AsteroidFactory::cleanup()` clears the `unordered_map` without `delete`ing the 3 `AsteroidFlyweight*` pointers first.

**🎤 Interview one-liners:**
- "Flyweight cuts memory drastically when rendering millions of similar objects by sharing immutable intrinsic state via a Factory cache and passing unique extrinsic coordinates at runtime."
- "Unlike Singleton (one instance of a class), Flyweight allows *multiple* shared instances keyed by intrinsic attributes — like Java's String pool or game terrain/tree meshes."

**🧪 Self-test:**

1. In the space game example (`1,000,000` asteroids, `3` types), how many `AsteroidFlyweight` objects and `AsteroidContext` objects exist in memory?
<details><summary>Answer</summary>**3** `AsteroidFlyweight` objects (one per unique key in `AsteroidFactory`) and **1,000,000** lightweight `AsteroidContext` objects.</details>

2. Classify each field of an Asteroid as **Intrinsic** or **Extrinsic**: `texture`, `posX`, `velocityY`, `material`, `color`.
<details><summary>Answer</summary>**Intrinsic (shared):** `texture`, `material`, `color`. **Extrinsic (unique):** `posX`, `velocityY`.</details>

3. Why MUST `AsteroidFlyweight` fields remain immutable after creation?
<details><summary>Answer</summary>Because hundreds of thousands of `AsteroidContext` instances point to the exact same `AsteroidFlyweight` object — modifying it for one asteroid corrupts all others sharing that key.</details>

4. How does Flyweight differ from Singleton and Object Pool?
<details><summary>Answer</summary>**Singleton** enforces strictly 1 instance of a class globally. **Object Pool** lends *mutable* reusable objects exclusively (one borrower at a time). **Flyweight** shares *immutable* objects simultaneously across thousands of contexts at once.</details>

**⚡ 10-second memory box:**
> - **Flyweight = Memory diet via sharing:** Split **Intrinsic** (shared, immutable) vs **Extrinsic** (unique, passed in).
> - **Factory `map` pool** keeps unique variants (`3` flyweights instead of `1,000,000` heavy copies).
> - Mnemonic: **I-S / E-U** → **I**ntrinsic = **S**hared; **E**xtrinsic = **U**nique.

---

## 📊 Batch Recap — Lectures 26–30

| Lecture | Topic | Core Idea | When to use it |
|---|---|---|---|
| 26 | Case Study: Zepto | DarkStore Singletons + `InventoryStore` DIP + `ReplenishStrategy` + multi-store order split | Quick-commerce / warehouse allocation systems with distance sorting |
| 27 | Case Study: Tinder | `DatingApp` Facade + Location/Matcher Strategies + Observer match/chat alerts | Social matching, location discovery, and mutual-trigger notification flows |
| 28 | Builder (+ Director & Step) | Fluent step-by-step assembly + central `.build()` check → immutable object | Classes with many optional params, constructors exploding, or mandatory order |
| 29 | Iterator | Separate `hasNext()/next()` cursor from container (`LinkedList`, `BinaryTree`, `Playlist`) | Traversing diverse collections uniformly without exposing internals |
| 30 | Flyweight | Share immutable Intrinsic state via Factory pool; pass unique Extrinsic state | Millions of similar objects causing high RAM usage (games, docs, icons) |

---

## 📋 Cheat Sheet — Lectures 26–30 (+ Interview Triggers for 21–30)

### Creational, Behavioural & Structural Recap

| Pattern | Category | Solves | Key Mechanism |
|---|---|---|---|
| **Builder** (L28) | Creational | Telescoping constructors & mutable objects | Private ctor + fluent `.withX()` + `.build()` (or Step interfaces) |
| **Iterator** (L29) | Behavioural | Coupled / inconsistent traversal | `Iterable::getIterator()` returns stateful `Iterator<T>` |
| **Flyweight** (L30) | Structural | RAM explosion from millions of copies | Factory caches shared **Intrinsic** object; callers pass **Extrinsic** state |

### Flyweight vs Singleton vs Object Pool

| | Flyweight | Singleton | Object Pool |
|---|---|---|---|
| **Instance count** | 1 per unique intrinsic key (`K` variants) | Strictly 1 global instance | Fixed pool of `N` reusable objects |
| **Shared simultaneously?** | Yes (many contexts point to same flyweight) | Yes (globally accessed) | No (checked out by 1 caller at a time) |
| **State mutability** | **Must be immutable** | Mutable shared state | Mutable (reset between borrows) |

### Builder Variants Quick Guide

```text
Simple Fluent Builder:  Readable chaining + centralized runtime checks in .build()
Builder + Director:     Adds reusable presets (e.g., createGetRequest, createJsonPostRequest)
Step Builder:           Chained interfaces (UrlStep → MethodStep → ... → OptionalStep::build)
                        → forces mandatory fields at COMPILE TIME!
```

### 🎯 Interview Symptom → Pattern Trigger (Lectures 21–30)

| What the interviewer says… | Reach for… | Lecture |
|---|---|---|
| *"Only load heavy data when shown / check user role / hide remote RPC"* | **Proxy** (Virtual / Protection / Remote) | L21 |
| *"Pass through handlers / dispense notes / filter chain / stop early"* | **Chain of Responsibility** | L22, L24 |
| *"Fixed multi-step workflow + swap providers + auto-retry failures"* | **Template Method + Strategy + Proxy** | L23 |
| *"Stackable promo rules + flat/percent/% cap + exclusive coupons"* | **Chain of Responsibility + Strategy + Template Method** | L24 |
| *"M types of X combined with N types of Y (avoid M × N subclasses)"* | **Bridge** | L25 |
| *"Find nearest stores/drivers + split across warehouses + restock rules"* | **Singletons + DIP Store + Strategy + Factory** | L26 |
| *"Match nearby users + multiple scoring algorithms + notify on mutual action"* | **Facade + Strategy/Factory + Observer** | L27 |
| *"Object has 8 optional parameters / must enforce mandatory fields cleanly"* | **Builder (+ Director / Step Builder)** | L28 |
| *"Traverse trees, lists, playlists with one loop without exposing internals"* | **Iterator** | L29 |
| *"Spawning 1,000,000 trees/particles/characters blows up RAM"* | **Flyweight** | L30 |

---

## 🗂️ Concepts Introduced So Far (Running List — Updated for Lectures 21–30)

> *Cross-reference this in later batches.*

| # | Concept | Lecture introduced | Category |
|---|---|---|---|
| 1 | OOP Pillars (Encapsulation, Abstraction, Inheritance, Polymorphism) | 01–03 | Fundamentals |
| 2 | UML Class Diagrams | 04 | Modelling |
| 3 | SOLID Principles (SRP, OCP, LSP, ISP, DIP) | 05–06 | Design Principles |
| 4 | Design Patterns intro (Creational, Structural, Behavioural) | 07 | Patterns |
| 5 | Strategy Pattern | 08 | Behavioural |
| 6 | Factory Pattern (Simple, Method, Abstract) | 09 | Creational |
| 7 | Singleton Pattern | 10 | Creational |
| 8 | Facade Pattern (applied) | 11, 17, 18, 23, 27 | Structural |
| 9 | Observer Pattern | 12, 27 | Behavioural |
| 10 | Decorator Pattern | 13 | Structural |
| 11 | Combining patterns in a system | 11, 14, 18, 23, 24, 26, 27 | System Design |
| 12 | Command Pattern | 15 | Behavioural |
| 13 | Adapter Pattern | 16 | Structural |
| 14 | Facade Pattern (formal) | 17 | Structural |
| 15 | Multi-pattern case study (Music Player) | 18 | System Design |
| 16 | Composite Pattern | 19 | Structural |
| 17 | Template Method Pattern | 20, 23, 24 | Behavioural |
| 18 | Proxy Pattern (Virtual, Protection, Remote) | 21, 23 | Structural |
| 19 | Chain of Responsibility Pattern | 22, 24 | Behavioural |
| 20 | Multi-pattern case study (Payment Gateway) | 23 | System Design |
| 21 | Multi-pattern case study (Discount Coupon Engine + thread safety) | 24 | System Design |
| 22 | Bridge Pattern (Abstraction × Implementation) | 25 | Structural |
| 23 | **Multi-pattern case study (Zepto Quick-Commerce)** | **26** | **System Design** |
| 24 | **Multi-pattern case study (Tinder Dating App + Haversine)** | **27** | **System Design** |
| 25 | **Builder Pattern (Simple, Director, Step Builder)** | **28** | **Creational** |
| 26 | **Iterator Pattern (List, lazy O(h) Tree, Playlist)** | **29** | **Behavioural** |
| 27 | **Flyweight Pattern (Intrinsic vs Extrinsic + Factory pool)** | **30** | **Structural** |
