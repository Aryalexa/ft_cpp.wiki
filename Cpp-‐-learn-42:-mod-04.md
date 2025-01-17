Subtype polymorphism, abstract classes, interfaces

### polymorphism
- it allows you to use a single interface to represent different types of objects.
#### types
- Compile-Time Polymorphism (Static Binding):
  - Achieved via function overloading and operator overloading.
  - The function to call is determined at compile-time.
```c++
printer.print(42);            // Calls print(int)
printer.print("Hello");       // Calls print(string)
```

- Runtime Polymorphism (Dynamic Binding):
  - Achieved via virtual functions.
  - The function to call is determined at runtime based on the type of the object, not the type of the pointer or reference.
```c++
class Animal {
public:
    virtual void sound() const {
        std::cout << "Animal makes a sound\n";
    }
};
...

Dog dog;
Cat cat;

makeAnimalSound(dog); // Output: Dog barks
makeAnimalSound(cat); // Output: Cat meows
```

### Virtual keyword
Use the `virtual` keyword in the base class to enable polymorphism.
When a member function is declared as virtual, the function to call is determined at runtime based on the type of the object, not the type of the pointer/reference.

- If you’re using polymorphism, the base class should always have a virtual destructor to ensure that the derived class destructor is called when deleting an object through a base class pointer.
```c++
int main() {
    Base* ptr = new Derived();
    delete ptr; // Calls both Derived and Base destructors
    return 0;
}
```