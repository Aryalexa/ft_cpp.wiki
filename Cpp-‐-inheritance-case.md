from 42 cpp mod 05 ex02, a question arises...
# Question
An inheritance question. Having an abstract form and 3 children classes, I have 2 alternatives to implement the "execution" of the forms:

* ALT 1 - child calls parent.check_exec_req inside exec
```
     base
     - public exec = 0
     - protected check_exec_req { <check_req> }

     deriv
     - public exec { check_exec_req(), <real exec> }
```
* ALT 2 - child only implements exec_concrete
```  
     base
     - public exec { <check_req>, exec_concrete() }
     - protected exec_concrete = 0

     deriv
     - private exec_concrete { <real exec> }
```
Which one is more flexible, more KISS, more DRY?

# Answer
Great question! Let's analyze both alternatives using **flexibility, KISS (Keep It Simple, Stupid), and DRY (Don't Repeat Yourself)** principles.

## **Alternative 1: Child Calls `check_exec_req()` Inside `exec()`**
### **Structure**
- The base class declares `exec()` as `pure virtual` (`= 0`).
- The base class provides `check_exec_req()` as a **protected helper function**.
- Each derived class implements its own `exec()`, explicitly calling `check_exec_req()` before execution logic.

### **Code Example**
```cpp
class AForm {
public:
    virtual void exec() = 0; // Abstract function
protected:
    void check_exec_req() { /* Perform execution requirements check */ }
};

class ConcreteForm : public AForm {
public:
    void exec() override {
        check_exec_req();  // Must call this explicitly
        // Perform form execution
    }
};
```

### **Pros**
✅ **More flexible** → Derived classes have **full control** over execution order (e.g., they could call `check_exec_req()` before or after something else).  
✅ **Fine-grained control** → If a child class needs to modify how `check_exec_req()` is used, it can.  

### **Cons**
❌ **Less KISS** → Every child must **remember** to call `check_exec_req()`, increasing cognitive load.  
❌ **Less DRY** → Every child reimplements `exec()`, often with **boilerplate** code (`check_exec_req(); real execution;`).  

---

## **Alternative 2: Template Method Pattern (`exec()` Calls `exec_concrete()`)**
### **Structure**
- The base class implements **`exec()`**, which automatically calls `check_exec_req()` **before** calling a **pure virtual function `exec_concrete()`**.
- Derived classes **only** implement `exec_concrete()`, not worrying about calling `check_exec_req()`.

### **Code Example**
```cpp
class AForm {
public:
    void exec() final {  // Final prevents override in children
        check_exec_req();
        exec_concrete();
    }
protected:
    virtual void exec_concrete() = 0; // Must be implemented by child
    void check_exec_req() { /* Perform execution requirements check */ }
};

class ConcreteForm : public AForm {
protected:
    void exec_concrete() override {
        // Perform form execution (check_exec_req already handled)
    }
};
```

### **Pros**
✅ **More KISS** → Children don’t need to call `check_exec_req()`, reducing mental burden.  
✅ **More DRY** → No redundant `exec()` implementations, only `exec_concrete()`.  
✅ **Encapsulates execution flow in one place** → Parent guarantees correct execution order.  

### **Cons**
❌ **Less flexible** → If a child class wants to call `check_exec_req()` at a **different point**, it can’t.  
❌ **Might be overkill** for very simple inheritance hierarchies.  

---

## **Final Verdict**
| Metric | Alternative 1 (Child Calls `check_exec_req()`) | Alternative 2 (Template Method: `exec()` Calls `exec_concrete()`) |
|--------|---------------------------------|----------------------------------|
| **Flexibility** | ✅ High – Child controls execution flow | ❌ Lower – Parent enforces order |
| **KISS** | ❌ Lower – Every child must remember to call `check_exec_req()` | ✅ Higher – Child only implements execution logic |
| **DRY** | ❌ Lower – Boilerplate `exec()` in each child | ✅ Higher – Parent handles common execution logic |
| **Encapsulation** | ❌ Lower – Child partially manages execution | ✅ Higher – Parent fully manages execution |
| **Safety** | ❌ Lower – Risk of forgetting `check_exec_req()` | ✅ Higher – Always called correctly |

### **Best Choice?**  
✅ **Use Alternative 2 (`exec()` calls `exec_concrete()`)** **if:**
- The execution logic **always** requires `check_exec_req()` before running.
- You want a cleaner, more maintainable design with less redundancy.
- You prefer **encapsulation & enforcing the execution flow**.

✅ **Use Alternative 1 (Child calls `check_exec_req()`)** **if:**
- You need **greater flexibility** (e.g., some derived classes may need extra logic before calling `check_exec_req()`).
- The execution order might **vary between derived classes**.

---

### **Final Thoughts**
**If in doubt, go with Alternative 2** – it follows the **Template Method Pattern**, which is a widely used OOP design principle for similar cases.  

However, if you anticipate **future needs for flexibility**, Alternative 1 gives more control.

# Extra
Better naming alternatives for `exec_concrete`, depending on clarity, readability, and convention.

Common Naming Patterns

|Alternative	|Why?|
|---------------|----|
|`executeImpl()`	|"Impl" (short for Implementation) is common for private/protected functions meant to be overridden.|
|`doExecute()`	|"do" prefix is a convention for template methods, indicating the base class calls it.|
|`onExecute()`	|Suggests a callback-style execution, often used when the function is triggered automatically.|
|`performExecution()`	|More descriptive, ideal if `exec()` involves a process or workflow.|

- If this follows the Template Method Pattern, `doExecute()` is the cleanest and most conventional.
- If you prefer standard C++ naming practices, `executeImpl()` fits well.
- If it's event-driven or an action, `onExecute()` makes sense.

My choice: `doExecute()`