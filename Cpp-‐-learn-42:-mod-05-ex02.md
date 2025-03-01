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

# Answer
<html><head></head><body><p>Great question! Let's analyze both alternatives using <strong>flexibility, KISS (Keep It Simple, Stupid), and DRY (Don't Repeat Yourself)</strong> principles.</p>
<hr>
<h2><strong>Alternative 1: Child Calls <code inline="">check_exec_req()</code> Inside <code inline="">exec()</code></strong></h2>
<h3><strong>Structure</strong></h3>
<ul>
<li>The base class declares <code inline="">exec()</code> as <code inline="">pure virtual</code> (<code inline="">= 0</code>).</li>
<li>The base class provides <code inline="">check_exec_req()</code> as a <strong>protected helper function</strong>.</li>
<li>Each derived class implements its own <code inline="">exec()</code>, explicitly calling <code inline="">check_exec_req()</code> before execution logic.</li>
</ul>
<h3><strong>Code Example</strong></h3>
<pre><code class="language-cpp">class AForm {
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
</code></pre>
<h3><strong>Pros</strong></h3>
<p>✅ <strong>More flexible</strong> → Derived classes have <strong>full control</strong> over execution order (e.g., they could call <code inline="">check_exec_req()</code> before or after something else).<br>
✅ <strong>Fine-grained control</strong> → If a child class needs to modify how <code inline="">check_exec_req()</code> is used, it can.</p>
<h3><strong>Cons</strong></h3>
<p>❌ <strong>Less KISS</strong> → Every child must <strong>remember</strong> to call <code inline="">check_exec_req()</code>, increasing cognitive load.<br>
❌ <strong>Less DRY</strong> → Every child reimplements <code inline="">exec()</code>, often with <strong>boilerplate</strong> code (<code inline="">check_exec_req(); real execution;</code>).</p>
<hr>
<h2><strong>Alternative 2: Template Method Pattern (<code inline="">exec()</code> Calls <code inline="">exec_concrete()</code>)</strong></h2>
<h3><strong>Structure</strong></h3>
<ul>
<li>The base class implements <strong><code inline="">exec()</code></strong>, which automatically calls <code inline="">check_exec_req()</code> <strong>before</strong> calling a <strong>pure virtual function <code inline="">exec_concrete()</code></strong>.</li>
<li>Derived classes <strong>only</strong> implement <code inline="">exec_concrete()</code>, not worrying about calling <code inline="">check_exec_req()</code>.</li>
</ul>
<h3><strong>Code Example</strong></h3>
<pre><code class="language-cpp">class AForm {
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
</code></pre>
<h3><strong>Pros</strong></h3>
<p>✅ <strong>More KISS</strong> → Children don’t need to call <code inline="">check_exec_req()</code>, reducing mental burden.<br>
✅ <strong>More DRY</strong> → No redundant <code inline="">exec()</code> implementations, only <code inline="">exec_concrete()</code>.<br>
✅ <strong>Encapsulates execution flow in one place</strong> → Parent guarantees correct execution order.</p>
<h3><strong>Cons</strong></h3>
<p>❌ <strong>Less flexible</strong> → If a child class wants to call <code inline="">check_exec_req()</code> at a <strong>different point</strong>, it can’t.<br>
❌ <strong>Might be overkill</strong> for very simple inheritance hierarchies.</p>
<hr>
<h2><strong>Final Verdict</strong></h2>

Metric | Alternative 1 (Child Calls check_exec_req()) | Alternative 2 (Template Method: exec() Calls exec_concrete())
-- | -- | --
Flexibility | ✅ High – Child controls execution flow | ❌ Lower – Parent enforces order
KISS | ❌ Lower – Every child must remember to call check_exec_req() | ✅ Higher – Child only implements execution logic
DRY | ❌ Lower – Boilerplate exec() in each child | ✅ Higher – Parent handles common execution logic
Encapsulation | ❌ Lower – Child partially manages execution | ✅ Higher – Parent fully manages execution
Safety | ❌ Lower – Risk of forgetting check_exec_req() | ✅ Higher – Always called correctly


<h3><strong>Best Choice?</strong></h3>
<p>✅ <strong>Use Alternative 2 (<code inline="">exec()</code> calls <code inline="">exec_concrete()</code>)</strong> <strong>if:</strong></p>
<ul>
<li>The execution logic <strong>always</strong> requires <code inline="">check_exec_req()</code> before running.</li>
<li>You want a cleaner, more maintainable design with less redundancy.</li>
<li>You prefer <strong>encapsulation &amp; enforcing the execution flow</strong>.</li>
</ul>
<p>✅ <strong>Use Alternative 1 (Child calls <code inline="">check_exec_req()</code>)</strong> <strong>if:</strong></p>
<ul>
<li>You need <strong>greater flexibility</strong> (e.g., some derived classes may need extra logic before calling <code inline="">check_exec_req()</code>).</li>
<li>The execution order might <strong>vary between derived classes</strong>.</li>
</ul>
<hr>
<h3><strong>Final Thoughts</strong></h3>
<p><strong>If in doubt, go with Alternative 2</strong> – it follows the <strong>Template Method Pattern</strong>, which is a widely used OOP design principle for similar cases.</p>
<p>However, if you anticipate <strong>future needs for flexibility</strong>, Alternative 1 gives more control. 🚀</p></body></html>
Which one is more flexible, more KISS, more DRY?