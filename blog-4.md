# How the Four Pillars of OOP Help Manage Complexity in TypeScript Projects

## Introduction

As software projects grow larger, managing code becomes more difficult. Logic becomes scattered, repeated code increases, and maintaining the project becomes challenging.

Object-Oriented Programming (OOP) helps solve these problems through four core principles:

* Inheritance
* Polymorphism
* Abstraction
* Encapsulation

These are known as the **four pillars of OOP**, and they help developers organize logic and reduce complexity in large TypeScript applications.

## Inheritance

Inheritance allows one class to reuse properties and methods from another class.

Example:

```ts id="p4n8tc"
class Person {
  constructor(public name: string, public age: number) {}
}

class Student extends Person {
  constructor(name: string, age: number, public grade: string) {
    super(name, age);
  }
}
```

Here, `Student` inherits `name` and `age` from `Person`.

This reduces repeated code and improves reusability.

## Polymorphism

Polymorphism means the same method can behave differently depending on the object using it.

Example:

```ts id="f6w2rd"
class Animal {
  makeSound(): string {
    return "Some sound";
  }
}

class Dog extends Animal {
  makeSound(): string {
    return "Bark";
  }
}

class Cat extends Animal {
  makeSound(): string {
    return "Meow";
  }
}
```

The same method `makeSound()` gives different outputs based on the class.

This makes code flexible and easy to extend.

## Abstraction

Abstraction hides complex implementation details and only exposes what is necessary.

Example:

```ts id="m3y7kb"
abstract class Payment {
  abstract processPayment(): string;
}

class CardPayment extends Payment {
  processPayment(): string {
    return "Payment processed";
  }
}
```

Users only need to know how to call `processPayment()`, not how it works internally.

This reduces complexity.

## Encapsulation

Encapsulation protects data by restricting direct access.

Example:

```ts id="x8c1jh"
class BankAccount {
  private balance: number = 0;

  deposit(amount: number): void {
    this.balance += amount;
  }

  getBalance(): number {
    return this.balance;
  }
}
```

The `balance` cannot be changed directly from outside the class.

This improves security and data integrity.

## Benefits in Large Projects

The four pillars help by:

* Reducing duplicated logic
* Improving code organization
* Making applications easier to maintain
* Increasing flexibility for future changes
* Protecting important data and logic

## Conclusion

The four pillars of OOP—Inheritance, Polymorphism, Abstraction, and Encapsulation—are essential for building scalable TypeScript applications.

They help developers manage complexity, organize logic properly, and create software that is cleaner, safer, and easier to maintain over time.
