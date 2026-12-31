# hello-blood

Step-by-step hands-on examples for learning the **Blood** programming language.
The root `workspace.blood` pins the toolchain and groups each tutorial step under `steps/*`.

## Common Commands

```sh
# Type-check, test, and lint the entire workspace
blood check
blood test
blood lint

# Test or run a single step
blood test steps/01_basics
blood run basics.main
```

## Steps

| Step | Directory | Package | Topics |
|---|---|---|---|
| Step 1 | `steps/01_basics` | `basics` | Core syntax, ownership modes (borrow / `mut` / `move`), `fails` typed error handling, and collection aggregation |