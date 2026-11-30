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
