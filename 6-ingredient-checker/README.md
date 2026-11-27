# A skincare ingredient checker

**Replaces:** a web developer and hours of research

![The ingredient checker showing a result](images/vv-checker.jpg)
*The live tool with a real result.*

## The problem

Ingredient lists are long and hard to read, and most online checkers guess when they don’t know.

## What I built

- Type a product name and it finds the real ingredient list on a trusted source.
- Each ingredient is explained in one line, with an overall clean-or-not verdict.
- Every answer shows its source. If the product isn’t found, it says so and asks for the label.
- It never invents an ingredient list.

## How it works

```mermaid
flowchart LR
    U[Product name] --> L[Trusted source lookup]
    L --> K[Explain each ingredient]
    K --> V[Clean or not, with the source]
```

## Result

A real web app, live on the internet, built in days.

## Your version

A simple tool for your customers that answers the question they always ask you.

---

© 2026 Valentina Vecchio. All rights reserved. Shown for portfolio viewing only: no permission is given to copy, reuse or redistribute any part of this repository.
