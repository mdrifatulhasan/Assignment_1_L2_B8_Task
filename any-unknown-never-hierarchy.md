# TypeScript Type Hierarchy: any, unknown, and never

## Introduction

In TypeScript’s type system, `any`, `unknown`, and `never` are three special types. They sit at different positions in the type hierarchy. Understanding them properly helps us write safer and more error-free code.

## Detailed Explanation with Code Examples

### any

`any` is a top type. It accepts values of every type and completely turns off type checking. That is why it is dangerous.

```ts
let value: any = "Hello";
value = 42;
value.foo();
```

### unknown

`unknown` is also a top type, but safer than `any`. You must perform a type check before using a value of type `unknown`.

```ts
let data: unknown = "Hello";

if (typeof data === "string") {
  console.log(data.toUpperCase());
}
```

### never

`never` is the bottom type. It represents values that never occur. It is commonly used in functions that never return or for exhaustive checking.

```ts
function throwError(message: string): never {
  throw new Error(message);
}

type Status = "success" | "error";

function handle(status: Status) {
  switch (status) {
    case "success":
      return "OK";
    case "error":
      return "Fail";
    default:
      const _exhaustive: never = status;
      return _exhaustive;
  }
}
```

### Why is unknown always preferred over any?

- `any` destroys type safety.
- `unknown` forces you to do type narrowing, which reduces runtime errors.
- In modern TypeScript, using `unknown` is considered a best practice.

## Conclusion

Avoid `any` as much as possible. Use `unknown` for unknown data and narrow it before use. Use `never` for exhaustive checking to make your code more robust. Using these three types correctly helps you unlock the real power of TypeScript.
