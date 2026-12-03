# Employee Attendance Hashing Visualizer

An interactive DSA learning project that demonstrates how employee IDs are stored in a hash table using three collision-resolution techniques:

- **Linear Probing** — checks the next slot sequentially.
- **Quadratic Probing** — checks slots using squared offsets.
- **Double Hashing** — uses a second hash function to calculate the probe step.

## Features

- Insert and search employee IDs in all three methods simultaneously.
- Visualize hash-table slots and each operation's probe sequence.
- Change the table capacity (11, 17, 23, or 31).
- View collision counts, total probes, and average probes.
- Observe the load factor and its impact on performance.
- Load sample IDs to compare clustering behavior.
- Responsive, standalone HTML/CSS/JavaScript; no dependencies or installation required.

## Run locally

1. Download or clone this repository.
2. Open `Employee_Attendance_Hashing_Visualizer/index.html` in a modern browser.
3. Enter a non-negative employee ID and select **Insert employee** or **Search ID**.

## Hash functions used

Let `m` be the table capacity and `k` the employee ID:

- Base hash: `h1(k) = k mod m`
- Linear: `(h1(k) + i) mod m`
- Quadratic: `(h1(k) + i²) mod m`
- Double hashing: `(h1(k) + i × h2(k)) mod m`, where `h2(k) = 1 + (k mod (m - 1))`

The demo uses prime table capacities. In double hashing, the step size is non-zero and relatively prime to the prime table capacity, allowing the probe sequence to cover the table.

## Load factor

`α = number of stored keys / table capacity`

As the load factor increases, empty slots become less common, so collisions and probe lengths generally increase. A real system should resize and rehash before the table becomes too full.

## Recommendation

For this application, **double hashing** is recommended among the three open-addressing techniques because its key-dependent step size generally reduces clustering and gives a more uniform probe distribution. For a production attendance system with 10,000 employees, use a suitably sized table, resizing/rehashing, and persistent database storage.

## Project context

Created as a separate project inside the `DSA_Projects` repository.
