# Compound Interest Calculator (C++)

A console application that shows how an investment grows over time with compound interest — built for a fictional client (Airgead Banking) teaching high-school students about saving and investing.

![C++](https://img.shields.io/badge/C%2B%2B-17-blue) ![Visual Studio](https://img.shields.io/badge/IDE-Visual%20Studio-purple)

## Features
- Takes initial investment, monthly deposit, annual interest rate and number of years
- Prints year-by-year balances and interest earned, **with and without** monthly deposits
- Input validation for invalid or negative values

## Design
- `Banking` class (`Airgead.h` / `Airgead.cpp`) encapsulates all investment data and calculation logic
- `Main.cpp` handles user interaction only — clean separation of logic and I/O
- Calculation broken into small, individually tested functions

## Build & run
Open `Airgead Banking App.sln` in Visual Studio and run, or with g++:
```bash
g++ -std=c++17 Main.cpp Airgead.cpp -o airgead && ./airgead
```

## What I learned
The hardest part was getting the monthly-compounding math exactly right with varying deposits. I solved it by breaking the formula into smaller functions and checking each against hand-calculated results. Next step: stronger range validation and unit tests.
