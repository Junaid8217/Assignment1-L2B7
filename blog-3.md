# How Generics Build Reusable and Strictly Typed Code in TypeScript

## Introduction

One of the biggest goals in software development is writing code that is reusable, clean, and easy to maintain. Instead of writing similar logic multiple times for different data types, TypeScript provides a powerful feature called **Generics**.

Generics allow developers to write flexible functions, classes, and interfaces that can work with different types of data while still maintaining strict type safety. This makes code more reusable without sacrificing reliability.

## The Problem Without Generics

Without Generics, developers often write separate functions for different types, even when the logic is exactly the same.

Example:

```ts id="96h6oc"
function getString(value: string): string {
  return value;
}

function getNumber(value: number): number {
  return value;
}
```

Both functions do the same thing—they simply return the given value. The only difference is the type. Writing separate functions like this creates unnecessary duplication.

## Using Generics

Generics solve this problem by allowing us to define a placeholder type.

Example:

```ts id="ft1xcm"
function getValue<T>(value: T): T {
  return value;
}
```

Here, `T` is a generic type parameter. It represents any type that is passed into the function.

Usage:

```ts id="gjrhlg"
const name = getValue<string>("Junaid");
const age = getValue<number>(25);
const isActive = getValue<boolean>(true);
```

This single function now works with strings, numbers, booleans, and many other types—without repeating code.

## Generics with Arrays

Generics are also useful when working with arrays.

Example:

```ts id="q4l1pq"
function getFirstElement<T>(arr: T[]): T {
  return arr[0];
}
```

Usage:

```ts id="f31g8u"
const firstNumber = getFirstElement([10, 20, 30]);
const firstString = getFirstElement(["Apple", "Banana", "Orange"]);
```

TypeScript automatically understands the return type based on the array content.

## Generics with Interfaces

Generics can also make interfaces reusable.

Example:

```ts id="svw1lg"
interface ApiResponse<T> {
  success: boolean;
  data: T;
}
```

Usage:

```ts id="gm2t6d"
const userResponse: ApiResponse<{ name: string; age: number }> = {
  success: true,
  data: {
    name: "John Doe",
    age: 21,
  },
};
```

This allows the same interface structure to work with different types of data.

## Benefits of Generics

Generics provide many advantages:

* Reduce code duplication
* Improve code reusability
* Maintain strict type safety
* Make code easier to maintain
* Increase flexibility in large projects

## Conclusion

Generics are one of TypeScript’s most useful features for building reusable and strongly typed code. They allow developers to write code once and use it with different data types safely and efficiently.

In large-scale applications, Generics help create cleaner architecture, reduce repetition, and improve maintainability—making development faster and more reliable.
