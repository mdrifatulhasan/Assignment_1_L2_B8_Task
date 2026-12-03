# Type Aliases vs Interface in TypeScript

## Introduction

In TypeScript, both `type` aliases and `interface` are used to define the shape of an object. Beginners often get confused about when to use which one. In this blog, we will clearly understand the core differences between them and learn when to choose one over the other.

## Detailed Explanation with Code Examples

A **Type Alias** is created using the `type` keyword. It can represent not only objects but also primitives, unions, intersections, and tuples.

```ts
type User = {
  name: string;
  age: number;
};

type ID = string | number;
```

An **Interface** is mainly used to describe the structure of an object. It supports easy extension with `extends` and also supports Declaration Merging.

```ts
interface IUser {
  name: string;
  age: number;
}

interface IAdmin extends IUser {
  role: string;
}
```

### Core Differences

| Feature              | Type Alias | Interface       |
| -------------------- | ---------- | --------------- |
| Union / Intersection | Supported  | Not directly    |
| Declaration Merging  | No         | Yes             |
| Extending            | Using `&`  | Using `extends` |
| Primitive Types      | Yes        | No              |

**When should you choose one over the other?**

- Use `interface` when working with object shapes or classes.
- Use `type` when you need unions, intersections, or complex types.
- Prefer `interface` if you want declaration merging (same name in multiple places).

## Conclusion

Both are powerful tools. For regular object shapes, `interface` is a good choice. For complex or advanced types, go with `type`. Maintaining consistency in your project will make your code cleaner and easier to maintain.
