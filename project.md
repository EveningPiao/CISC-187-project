# CISC 187 Project

## Task 1

**Algorithm**: Put every basketball player's full name into an set, then iterate over the football players and check each one with an $O(1)$ lookup.

```cpp
#include <iostream>
#include <vector>
#include <string>
#include <unordered_set>

struct Player {
    std::string first_name;
    std::string last_name;
    std::string team;
};

std::vector<std::string> findDualSportPlayers(
    const std::vector<Player>& basketball_players,
    const std::vector<Player>& football_players)
{
    std::unordered_set<std::string> basketball_names;
    basketball_names.reserve(basketball_players.size());

    for (const auto& p : basketball_players) {
        basketball_names.insert(p.first_name + " " + p.last_name);
    }

    std::vector<std::string> dual_players;
    for (const auto& p : football_players) {
        std::string full_name = p.first_name + " " + p.last_name;
        if (basketball_names.find(full_name) != basketball_names.end()) {
            dual_players.push_back(full_name);
        }
    }
    return dual_players;
}

int main() {
    std::vector<Player> basketball_players = {
        {"Jill",  "Huang",     "Gators"},
        {"Janko", "Barton",    "Sharks"},
        {"Wanda", "Vakulskas", "Sharks"},
        {"Jill",  "Moloney",   "Gators"},
        {"Luuk",  "Watkins",   "Gators"}
    };

    std::vector<Player> football_players = {
        {"Hanzla", "Radosti",   "32ers"},
        {"Tina",   "Watkins",   "Barleycorns"},
        {"Alex",   "Patel",     "32ers"},
        {"Jill",   "Huang",     "Barleycorns"},
        {"Wanda",  "Vakulskas", "Barleycorns"}
    };

    auto result = findDualSportPlayers(basketball_players, football_players);
    std::cout << "Dual-sport players: [";
    for (size_t i = 0; i < result.size(); ++i) {
        std::cout << "\"" << result[i] << "\"";
        if (i + 1 < result.size()) std::cout << ", ";
    }
    std::cout << "]\n";
    return 0;
}
```

**Complexity**: Time $O(N + M)$, Space $O(N)$.

---

## Task 2

**Algorithm**: The sum of integers from 0 to N is N(N+1)/2. Subtract the actual sum of the array from this expected sum, and the difference is the missing number.

```cpp
#include <iostream>
#include <vector>

int findMissingNumber(const std::vector<int>& nums) {
    long long n = nums.size();
    long long expected_sum = n * (n + 1) / 2;

    long long actual_sum = 0;
    for (int x : nums) {
        actual_sum += x;
    }
    return expected_sum - actual_sum;
}

int main() {
    std::vector<int> a = {2, 3, 0, 6, 1, 5};
    std::vector<int> b = {8, 2, 3, 9, 4, 7, 5, 0, 6};

    std::cout << "Missing in a: " << findMissingNumber(a) << "\n"; // 4
    std::cout << "Missing in b: " << findMissingNumber(b) << "\n"; // 1
    return 0;
}
```

**Complexity**: Time $O(N)$, Space $O(1)$.

---

## Task 3

**Algorithm**: Walk through the array once, keeping track of the lowest price seen so far. For each day, compute the profit of selling on that day and update the running maximum.

```cpp
#include <iostream>
#include <vector>
#include <algorithm>

int maxProfit(const std::vector<int>& prices) {
    if (prices.size() < 2) return 0;

    int min_price  = prices[0];
    int max_profit = 0;

    for (size_t i = 1; i < prices.size(); ++i) {
        max_profit = std::max(max_profit, prices[i] - min_price);
        min_price  = std::min(min_price, prices[i]);
    }
    return max_profit;
}

int main() {
    std::vector<int> prices = {10, 7, 5, 8, 11, 2, 6};
    std::cout << "Max profit: $" << maxProfit(prices) << "\n"; // 6
    return 0;
}
```

**Complexity**: Time $O(N)$, Space $O(1)$.

---

## Task 4

**Algorithm**: With negative numbers in play, the largest product is either the two largest values multiplied together, or the two smallest values multiplied together (negative times negative is positive). One pass is enough to track all four.

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
#include <climits>
#include <stdexcept>

int highestProductOfTwo(const std::vector<int>& nums) {
    if (nums.size() < 2) {
        throw std::invalid_argument("Array must contain at least two numbers");
    }

    int max1 = INT_MIN, max2 = INT_MIN;
    int min1 = INT_MAX, min2 = INT_MAX;

    for (int x : nums) {
        if (x > max1) {
            max2 = max1;
            max1 = x;
        } else if (x > max2) {
            max2 = x;
        }

        if (x < min1) {
            min2 = min1;
            min1 = x;
        } else if (x < min2) {
            min2 = x;
        }
    }
    return std::max(max1 * max2, min1 * min2);
}

int main() {
    std::vector<int> nums = {5, -10, -6, 9, 4};
    std::cout << "Highest product: " << highestProductOfTwo(nums) << "\n"; // 60
    return 0;
}
```

**Complexity**: Time $O(N)$, Space $O(1)$.

---

## Task 5

**Algorithm**: Temperatures fall between $97.0$ and $99.0$ with one decimal place, giving only 21 possible values. Multiply each reading by 10 to get an integer bucket index, count the occurrences, then read the buckets back out in order — this is counting sort.

```cpp
#include <iostream>
#include <vector>
#include <cmath>

std::vector<double> sortTemperatures(const std::vector<double>& temps) {
    constexpr int MIN_INDEX = 970;
    constexpr int RANGE = 21;

    std::vector<int> counts(RANGE, 0);

    for (double t : temps) {
        int idx = static_cast<int>(std::round(t * 10.0)) - MIN_INDEX;
        if (idx >= 0 && idx < RANGE) {
            counts[idx]++;
        }
    }

    std::vector<double> sorted;
    sorted.reserve(temps.size());
    for (int i = 0; i < RANGE; ++i) {
        for (int c = 0; c < counts[i]; ++c) {
            sorted.push_back((i + MIN_INDEX) / 10.0);
        }
    }
    return sorted;
}

int main() {
    std::vector<double> temps = {98.6, 98.0, 97.1, 99.0, 98.9,
                                 97.8, 98.5, 98.2, 98.0, 97.1};

    auto sorted = sortTemperatures(temps);
    std::cout << "Sorted: [";
    for (size_t i = 0; i < sorted.size(); ++i) {
        std::cout << sorted[i];
        if (i + 1 < sorted.size()) std::cout << ", ";
    }
    std::cout << "]\n";
    return 0;
}
```

**Complexity**: Time $O(N)$, Space $O(1)$ (the range size of 21 is a fixed constant).

---

## Task 6

**Algorithm**: Drop all values into an set. Then only start counting a run from a number `x` when `x - 1` is not in the set — that is, when `x` is the first element of its run. This way each value is visited at most twice across the entire scan.

```cpp
#include <iostream>
#include <vector>
#include <unordered_set>
#include <algorithm>

int longestConsecutiveSequence(const std::vector<int>& nums) {
    std::unordered_set<int> num_set(nums.begin(), nums.end());

    int longest = 0;
    for (int x : nums) {
        if (num_set.find(x - 1) == num_set.end()) {
            int current = x;
            int length  = 1;

            while (num_set.find(current + 1) != num_set.end()) {
                current++;
                length++;
            }
            longest = std::max(longest, length);
        }
    }
    return longest;
}

int main() {
    std::vector<int> a = {10, 5, 12, 3, 55, 30, 4, 11, 2};
    std::vector<int> b = {19, 13, 15, 12, 18, 14, 17, 11};

    std::cout << "Longest in a: " << longestConsecutiveSequence(a) << "\n"; // 4 (2-3-4-5)
    std::cout << "Longest in b: " << longestConsecutiveSequence(b) << "\n"; // 5 (11-12-13-14-15)
    return 0;
}
```

**Complexity**: Time $O(N)$, Space $O(N)$.
