# ccc-project

## Project Overview

`ccc-project` is a Python terminal application that demonstrates two approaches for solving the 0/1 Knapsack problem:

- Greedy algorithm based on value-to-weight ratio
- Dynamic programming for the optimal solution

The project helps users compare approximate and optimal solutions and understand how each approach behaves for resource allocation problems.

## Features

- Input item details (name, value, weight)
- Display items in a readable table
- Compute a greedy knapsack solution
- Compute an exact dynamic programming knapsack solution
- Compare results and total values

## Files

- `main.py` — main implementation of the knapsack algorithms and user interaction
- `markdown.md` — project description and explanatory notes
- `README.md` — project overview and usage instructions

## How It Works

### Greedy Algorithm

The greedy algorithm sorts items by their value-to-weight ratio and selects them until the capacity is full. It is fast, but it does not always produce the optimal result.

### Dynamic Programming

The dynamic programming implementation builds a table of best values for each item count and capacity. It returns the optimal item selection for the given capacity.

## Requirements

- Python 3.x

## Usage

1. Open a terminal.
2. Navigate to the project folder:

```bash
cd /Users/ruchirpal/ccc
```

3. Run the program:

```bash
python main.py
```

4. Follow the prompts to enter items and capacity.

## Sample Input

```text
Enter number of items: 3

Item 1:
Enter item name: A
Enter value: 60
Enter weight: 10

Item 2:
Enter item name: B
Enter value: 100
Enter weight: 20

Item 3:
Enter item name: C
Enter value: 120
Enter weight: 30

Enter total capacity: 50
```

## Sample Output

```text
====== SMART RESOURCE ALLOCATION SYSTEM ======

Items List:
---------------------------------
Name	Value	Weight
---------------------------------
A	60	10
B	100	20
C	120	30
---------------------------------

Running Greedy Algorithm...

Running Dynamic Programming...

====== RESULTS ======

Greedy Approach:
Selected Items: ['A', 'B']
Total Value: 160

Dynamic Programming Approach:
Selected Items: ['B', 'C']
Total Value: 220

====== COMPARISON ======
DP gives better (optimal) result than Greedy.
```

## Performance

- Greedy: O(n log n) due to sorting
- Dynamic Programming: O(n × capacity)

## Notes

- The greedy solution is useful for quick approximations.
- The DP solution guarantees the best possible selection.
- The project is ideal for learning algorithm comparison and knapsack concepts.

## Future Enhancements

- Add a menu-driven interface
- Save results to a file
- Show the DP table for visualization
- Compare runtime for both methods

## Author

Ruchir Kumar Pal

## License

This project is for educational purposes.
