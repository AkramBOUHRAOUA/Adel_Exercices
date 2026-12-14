# Java exercises from tutoring

Object-oriented programming exercises in Java that I wrote and solved while tutoring a fellow student. Each folder is one session.

- `3mars`: arrays, like finding the maximum of a list or the one number that appears only once
- `14avril`: inheritance and polymorphism with vehicles (`Car`, `Bicycle`) and bank accounts (`SavingsAccount`, `CheckingAccount`)
- `21avril`: a pagination helper, a version manager (major, minor and patch numbers, with rollback), `Fraction` arithmetic and the symmetries of a square (the dihedral group D4)
- `5mai`: a shiritori word game and a coin machine that gives change
- `TP6`: booking tables in a restaurant

The `Exo*.py` files at the root are older Python warm-ups, like adding two binary numbers given as strings or merging two sorted arrays.

To run one:

```bash
cd 21avril/exo2
javac -d bin src/*.java
java -cp bin App
```
