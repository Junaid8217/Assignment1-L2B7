# How Pick and Omit Utility Types Keep TypeScript Code DRY

## Introduction

In software development, repeating the same code in multiple places makes projects harder to maintain. If one part changes, developers may need to update several interfaces or types manually. This creates unnecessary work and increases the chance of errors.

TypeScript provides built-in utility types such as **Pick** and **Omit** to solve this problem. These utility types help developers create smaller, specialized versions of a larger interface without rewriting code.

This keeps code **DRY (Don't Repeat Yourself)**, clean, and easy to maintain.

## The Problem Without Pick and Omit

Suppose we have a master interface:

```ts id="a1d4k9"
interface User {
  id: number;
  name: string;
  email: string;
  password: string;
  role: string;
}
```

Now imagine we need a type for displaying user profile information:

```ts id="k7m2bz"
interface UserProfile {
  id: number;
  name: string;
  email: string;
}
```

And another type for registration:

```ts id="r9v3nc"
interface RegisterUser {
  name: string;
  email: string;
  password: string;
}
```

Here, we are repeating properties from the `User` interface. If the original interface changes, we must update every related interface manually.

## Using Pick

The **Pick** utility type allows us to select only specific properties from an existing interface.

Example:

```ts id="j5p8lx"
interface User {
  id: number;
  name: string;
  email: string;
  password: string;
  role: string;
}

type UserProfile = Pick<User, "id" | "name" | "email">;
```

Now `UserProfile` automatically gets only those selected properties.

This avoids duplication and keeps the code connected to the master interface.

## Using Omit

The **Omit** utility type does the opposite—it removes selected properties and keeps the rest.

Example:

```ts id="v2q6md"
interface User {
  id: number;
  name: string;
  email: string;
  password: string;
  role: string;
}

type PublicUser = Omit<User, "password">;
```

Now `PublicUser` contains everything except `password`.

This is useful when sending user data to the frontend without exposing sensitive information.

## Why Pick and Omit Are Useful

Benefits include:

* Reduce duplicate code
* Make interfaces reusable
* Keep types synchronized
* Improve maintainability
* Make code cleaner and easier to read

## Conclusion

`Pick` and `Omit` are powerful utility types in TypeScript that help developers create specialized slices of a master interface without repeating code.

By using them, projects stay **DRY**, easier to manage, and more scalable—especially in large applications where interfaces are used in many places.
