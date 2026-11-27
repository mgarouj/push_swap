<div align="center">

# 🔢 push_swap

**Sort a stack of integers using two stacks and the fewest possible operations.**

![Language](https://img.shields.io/badge/language-C-00599C?style=for-the-badge&logo=c&logoColor=white)
![School](https://img.shields.io/badge/school-1337%20%7C%2042-000000?style=for-the-badge&logo=42&logoColor=white)
![Bonus](https://img.shields.io/badge/bonus-checker-blueviolet?style=for-the-badge)

</div>

---

## 📖 About

You get a list of integers in **stack A** and an empty **stack B**. Using a limited set of instructions, sort stack A in ascending order — with as few moves as possible. The program prints the list of instructions it used.

This project is all about **algorithms, complexity and optimization**.

## 🎮 Operations

| Op | Description |
|:---:|---|
| `sa` / `sb` / `ss` | Swap the first two elements of A / B / both |
| `pa` / `pb` | Push the top of B onto A / top of A onto B |
| `ra` / `rb` / `rr` | Rotate up: first element becomes last (A / B / both) |
| `rra` / `rrb` / `rrr` | Reverse rotate: last element becomes first (A / B / both) |

## 🧠 Algorithm

- **2–3 numbers:** hard-coded optimal sort (`sort_three`).
- **Larger inputs:** a **cost-based ("cheapest move") algorithm**:
  1. Every value is replaced by its **index** (rank) to simplify comparisons.
  2. Push the smaller half to B first, then push everything except 3 elements.
  3. Sort the 3 remaining in A.
  4. For each element in B, compute the **cost** to rotate it and its target position in A to the top (negative = reverse rotate).
  5. Move the **cheapest** element, combining `rr` / `rrr` when both stacks rotate the same way.
  6. Finally rotate A so the smallest value is on top.

## ✅ Error handling

Prints `Error` to stderr for non-numeric input, values outside the `int` range, and duplicates. Accepts numbers as separate arguments **or** as a single quoted string.

## 🛠️ Build & run

```bash
git clone https://github.com/mgarouj/push_swap.git
cd push_swap
make           # builds push_swap
make bonus     # builds checker
```

```bash
./push_swap 3 2 5 1 4
./push_swap "42 -7 0 13"

# count the moves
ARG=$(seq 1 500 | sort -R | tr '\n' ' '); ./push_swap $ARG | wc -l

# verify with the checker
ARG="4 67 3 87 23"; ./push_swap $ARG | ./checker $ARG   # -> OK
```

### ⭐ Bonus — `checker`

Reads instructions from stdin, applies them to the given stack and prints `OK` if the result is sorted (and B is empty), `KO` otherwise.

---

<div align="center">Made with ☕ by <a href="https://github.com/mgarouj">mgarouj</a> at 1337 / 42 Network</div>
