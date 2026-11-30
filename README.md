# fortran90-fundamentals

Introductory Fortran 90 programs written while learning the language: data types, operators, relational and logical operators, loops, strings and arrays, and two small geometry problems.

## Contents

| File | What it shows |
|---|---|
| [`first fortran code.f90`](<first fortran code.f90>) | Program structure and comments |
| [`BasicOperators.f90`](BasicOperators.f90) | Arithmetic operators |
| [`RelationalAndLogicalOPs.f90`](RelationalAndLogicalOPs.f90) | Relational and logical operators |
| [`Loops.f90`](Loops.f90) | `do` loops and integer kinds |
| [`CharactersAndArray.f90`](CharactersAndArray.f90) | Character variables and arrays |
| [`AreaOfTriangle.f90`](AreaOfTriangle.f90) | Area of a triangle from its sides (Heron's formula) |
| [`DistanceOfaPoint.f90`](DistanceOfaPoint.f90) | Quadrant and distance of a point |

Build with `gfortran`. Compiled binaries (`*.exe`, object files) are gitignored and not committed.

## Build and run

```bash
gfortran Loops.f90 -o loops
./loops
```

## Author

Punya Malaiya Jain, IIT Madras · https://punya-personal-site.vercel.app

## License

MIT License, see [`LICENSE`](LICENSE). © 2026 Punya Malaiya Jain.
