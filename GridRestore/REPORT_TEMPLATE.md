CPSC 335 Final Project Report
Export this file as a PDF named Report_<GridRestore>_<Rojas>_<Price>.pdf and submit it on Canvas.

1. Team and project
Project option: GridRestore

Student A (Parts 1, 2, 3, 8): Diego Rojas

Student B (Parts 4, 5, 6, 7): Steven Price

Why we chose this project : We chose GridRestore it shows how algoritms can be applied to real world problems, like restoring power after a windstorm. This project helped us by looking at how different algoritms can improve resource allocation, route planning and decision making.

2. Links
Live app (Streamlit Community Cloud): https://cpsc335finalproject-ae8edpgkrtumu4yc4zsvdz.streamlit.app/
GitHub repository: https://github.com/ihuegi/CPSC335FinalProject

4. Self-check result
Paste a screenshot of python check_project.py (the summary lines).

5. Big-O table

| Part | Function | Time Complexity | One Sentence: Why |
| :--- | :--- | :--- | :--- |
| 1 | `build_index` | `O(n)` expected | Visits each record once using dictionary lookups. |
| 2 | `merge_sort` | `O(n log n)` | Uses recursion to divide the list and merges sorted halves. |
| 2 | `lower_bound` | `O(log n)` | Eliminates half of the search space each iteration. |
| 3 | `MinHeap.push` / `pop` | `O(log n)` | Moves an element up or down the height of the heap. |
| 4 | `greedy_select` | `O(n log n)` | Sorting the items by value-to-weight ratio with merge sort dominates. |
| 5 | `dp_select` | `O(n * capacity)` | Fills one table cell per item and capacity. |
| 6 | `bfs_reachable` | `O(V + E)` | Each node and edge is visited once. |
| 6 | `dijkstra` | `O((V + E) log V)` | Heap operations cost logarithmic time per edge. |
| 6 | `mst_kruskal` | `O(E log E)` | Sorting edges dominates. |
| 7 | `kmp_search` | `O(n + m)` | The text pointer never moves backward. |
| 8 | `tour_brute_force` | `O(n * n!)` | Looks at every permutation and calculates its cost. |
| 8 | `tour_heuristic` | `O(k * n^3)` | Evaluates possible segment reversals over `k` passes. |

**Run the doubling test for TWO functions. For each, paste the table (or a screenshot) and answer:**

**What ratio do you see when n doubles?**

Merge Sort: The doubling ratio averaged around 2.01. Most of the ratios were a little above 2. Except when input was increased from 4,000 to 8,000

(Remove once added)

**Does it match your Big-O? If not, why might that be?**

Merge Sort: The results are consistent with merge sorts O(nlogn) time complexity. When input size dbls, exceution time will double. The results can vary prob bc of other things running in the background or differences in cpu performance during testing.

(Remove once added)

6. Greedy vs dynamic programming

DP beats greedy here because greedy picks outages one at a time by points per hour and never reconsiders, so its early picks can use up the 5 hour shift in a way that leaves hours idle or blocks a better pairing. DP, through the best[i][c] table, compares skipping and taking every item at every capacity so it always finds the true maximum. With 27 candidates there were enough outages that could be combined within the shift for greedy's ordering to go wrong, which cost it 297 points (1174 vs. 1471). 

7. The NP-hard part

Up to how many stops does brute force finish in under 5 seconds on your laptop?

- Brute force was able to calc the exact solution for 9 stops, evaluating all 362,880 possible permuatations. Nine stops is also max allowed for brute force in our application.

In one example, how far was the heuristic from the exact answer?

- Using 9 stops, brute force returned a coute cose of 91 mins, while the heuristic returned a route cost of 106 mins. The heuristic was 15 mins longer then the optimal solution, which was abt 16.48% worse.

In 2-3 sentences: why can't we use brute force for 50 stops?

- Brute force is not practical for 50 stops because the number of possible routes grows factorially as more stops are added. With 50 the algo would have to evaulate at 50! which would take a lot of time. The heuristic is a faster alternative but doesnt always gurantee an optimal solution. 

8. Limitations

- **Single-edge failure modeling:** The BFS check blocks a single edge, so it cannot model multiple power lines failing simultaneously.
- **Fixed drive times:** Drive times are fixed, which supports consistent modeling but is less accurate in real-world conditions.
- **Unaccounted travel time in scheduling:** Travel time between repair sites in parts 4 and 5 is not factored into shift length.
- **DP capacity sensitivity:** `dp_select` runs in `O(n × capacity)`, so it works well for small integer shift lengths but slows down significantly with large capacities or fractional hours.
- **Single outage per meter ID:** The index maps each meter ID to a single record, so a second legitimate outage for the same meter would be skipped.
- **No real-time tracking:** The system does not track live updates or real-time conditions.
- **Site-type priority dominance:** Site type overrides other factors—including affected people count—in part 3, which can produce unbalanced prioritizations.

9. Contributions

Diego: worked on functions 1-3 and also 8. This included hash tables, merge sort, binary search and min heap algoritms. Worked on the string matching and traveling salesman algo too. I implemented both brute force and heuristic approaches for route optimization and compared their results. I also tested my implementations, and fixed erros on my own functions. For Part 8, the heuristic approach uses nearest neightbor to build the initial route, then the 2-opt to improve the route by reversing segments that reduce the total travel cost. 

Steven: I implemented parts 4 - 7 primarily. I implemented a greedy algorithm that ranks items by value to weight ratio in part 4 that chose the locally best choice. In part 5 I implemented a dynamic programming algorithm to tackle the same problem as in part 4 wherein the goal was to pick the set of outages that earns the most restoration points without going over the shift length similar to the knapsack problem. In part 6 I implemented three graph algorithms, Dijkstra, MST, and BFS to find the shortest routes to each neighborhood from the main substation, find the cheapest set of power lines that keeps every neighborhood connected to the substation, and to find which lines (if cut) would result in cutting off power to a neighborhood. In part 7 I implemented a KMP algorithm to scan incoming customer texts for danger words, so that dangerous outages get higher priority.
