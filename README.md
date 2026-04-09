# A006-BruteForce
EASY
E25------------------------------
import java.util.Arrays;

public class P000_E25 {

    static boolean areAnagrams(String a, String b) {
        if (a.length() != b.length()) return false;

        char[] ca = a.toCharArray();
        char[] cb = b.toCharArray();

        Arrays.sort(ca);
        Arrays.sort(cb);

        return Arrays.equals(ca, cb);
    }

    public static void main(String[] args) {
        String[] A = {"abc", "listen", "aabb", "Hello", "a b"};
        String[] B = {"bca", "silent", "abab", "Olelh", "b a"};

        for (int i = 0; i < A.length; i++) {
            System.out.println(areAnagrams(A[i], B[i]));
        }
    }
}
E01--------------------------------------------------------
public class P000_E01 {

    static int countDigits(int n) {
        if (n == 0) return 1;
        n = Math.abs(n);
        return (int) Math.log10(n) + 1;
    }

    public static void main(String[] args) {
        int[] tests = {0, 7, 42, 1000, -987654};
        for (int n : tests) {
            System.out.println(n + " -> " + countDigits(n));
        }
    }
}
E03------------------------------------------------------------------
public class P000_E03 {

    static int reverseNumber(int n) {
        int sign = n < 0 ? -1 : 1;
        n = Math.abs(n);
        int rev = 0;

        while (n > 0) {
            rev = rev * 10 + n % 10;
            n /= 10;
        }

        return rev * sign;
    }

    public static void main(String[] args) {
        int[] tests = {0, 7, 42, 120, -507};
        for (int n : tests) {
            System.out.println(n + " -> " + reverseNumber(n));
        }
    }
}

MID----------------------------------------------------------------------------------------------------------

M01----------------------------------------------------
import java.util.Arrays;

public class P000_M01 {

    static boolean threeSumExists(int[] a, int S) {
        int n = a.length;
        Arrays.sort(a);

        for (int i = 0; i < n - 2; i++) {
            int left = i + 1;
            int right = n - 1;

            while (left < right) {
                int sum = a[i] + a[left] + a[right];

                if (sum == S) return true;
                if (sum < S) left++;
                else right--;
            }
        }

        return false;
    }

    public static void main(String[] args) {
        int[][] arrays = {
                {1, 2, 3, 4, 5},
                {-1, 0, 1, 2, -2},
                {10, 20, 30},
                {5, 5, 5, 5},
                {3, 7, 9, 2}
        };

        int[] targets = {9, 0, 60, 16, 100};

        for (int i = 0; i < arrays.length; i++) {
            System.out.println("S=" + targets[i] + " -> " + threeSumExists(arrays[i], targets[i]));
        }
    }
}

M02----------------------------------------------------------------
import java.util.Arrays;

public class P000_M02 {

    static int threeSumCount(int[] a, int S) {
        int n = a.length;
        Arrays.sort(a);
        int count = 0;

        for (int i = 0; i < n - 2; i++) {
            int left = i + 1;
            int right = n - 1;

            while (left < right) {
                int sum = a[i] + a[left] + a[right];

                if (sum < S) {
                    left++;
                } else if (sum > S) {
                    right--;
                } else {
                    if (a[left] == a[right]) {
                        int len = right - left + 1;
                        count += len * (len - 1) / 2;
                        break;
                    } else {
                        int leftVal = a[left], rightVal = a[right];
                        int lCount = 0, rCount = 0;

                        while (left < right && a[left] == leftVal) {
                            left++;
                            lCount++;
                        }

                        while (right >= left && a[right] == rightVal) {
                            right--;
                            rCount++;
                        }

                        count += lCount * rCount;
                    }
                }
            }
        }

        return count;
    }

    public static void main(String[] args) {
        int[][] arrays = {
                {1, 2, 3, 4, 5},
                {0, 0, 0, 0},
                {-1, 0, 1, 2, -2},
                {5, 5, 5, 5, 5},
                {2, 2, 2, 2}
        };

        int[] targets = {9, 0, 0, 15, 6};

        for (int i = 0; i < arrays.length; i++) {
            System.out.println("S=" + targets[i] + " -> " + threeSumCount(arrays[i], targets[i]));
        }
    }
}

M09----------------------------------------------------------------------
public class P000_M09 {

    static int minSubarraySum(int[] a) {
        int minEndingHere = a[0];
        int minSoFar = a[0];

        for (int i = 1; i < a.length; i++) {
            minEndingHere = Math.min(a[i], minEndingHere + a[i]);
            minSoFar = Math.min(minSoFar, minEndingHere);
        }

        return minSoFar;
    }

    public static void main(String[] args) {
        int[][] tests = {
                {1, -2, 3, 4, -1},
                {-5, -1, -8},
                {5, 4, 3},
                {2, -1, 2, -1, 2},
                {0, 0, 0}
        };

        for (int[] arr : tests) {
            System.out.println(minSubarraySum(arr));
        }
    }
}
HARD--------------------------------------------------------------------------------------------------------------------
Z20
public class P000_Z20 {

    static boolean[][] g;
    static int[] color;
    static int n;

    static boolean can(int v, int c) {
        for (int u = 0; u < n; u++) {
            if (g[v][u] && color[u] == c) return false;
        }
        return true;
    }

    static boolean solve(int v, int k) {
        if (v == n) return true;

        for (int c = 1; c <= k; c++) {
            if (can(v, c)) {
                color[v] = c;
                if (solve(v + 1, k)) return true;
                color[v] = 0;
            }
        }
        return false;
    }

    static int chromaticNumber(boolean[][] graph) {
        g = graph;
        n = g.length;

        for (int k = 1; k <= n; k++) {
            color = new int[n];
            if (solve(0, k)) return k;
        }

        return n;
    }

    static boolean[][] graph(int n, int[][] edges) {
        boolean[][] g = new boolean[n][n];
        for (int[] e : edges) {
            g[e[0]][e[1]] = true;
            g[e[1]][e[0]] = true;
        }
        return g;
    }

    public static void main(String[] args) {
        boolean[][] g1 = graph(5, new int[][]{
                {0,1},{1,2},{2,3},{3,4}
        });

        boolean[][] g2 = graph(4, new int[][]{
                {0,1},{1,2},{2,3},{3,0},{0,2},{1,3}
        });

        System.out.println(chromaticNumber(g1));
        System.out.println(chromaticNumber(g2));
    }
}







1️⃣ Minimum Graph Coloring Number (P000_Z20)

Brute force:

Try k = 1..n, and recursively try all color assignments for all nodes.
Complexity: O(kⁿ), extremely slow for n ≥ 10.

Chosen method:

Backtracking with pruning (constraint solving).
Try coloring node by node. Stop immediately if a color conflicts with previous nodes.
Optionally, nodes can be ordered by degree (more connected nodes first) for better pruning.

Changes made:

Removed the global variable K and instead passed k to the recursive method.
Kept a simple can(v, c) check instead of checking all nodes unnecessarily.
Early return when coloring fails → avoids unnecessary recursive calls.

Why this method:

Standard way to solve exact graph coloring for small graphs.
Much faster than naive brute force.
Still finds the minimum number of colors correctly.
2️⃣ 8-Queens Problem (P000_Z03)

Brute force:

Try placing queens in all possible positions in all rows.
Check for conflicts with all previous queens in O(row) each time.
Complexity: O(8⁸).

Chosen method:

Optimized backtracking using arrays to track columns and diagonals.
Arrays: usedCol, d1 (main diagonal), d2 (anti-diagonal).
Check conflicts in O(1) instead of scanning all previous rows.

Changes made:

Added boolean arrays for diagonals → eliminated O(n) check per row.
Still recursive, but now extremely fast.

Why this method:

This is textbook optimized backtracking for N-Queens.
Reduces unnecessary checks drastically.
3️⃣ Three-Sum Exists (P000_M01)

Brute force:

Triple nested loops (i<j<k), check sum.
Complexity: O(n³).

Chosen method:

Sort array + fix first element + two pointers for remaining two.
Complexity: O(n²).

Changes made:

Replaced triple loop with sorting and two-pointer scan.
Early exit when sum < or > target → increment/decrement pointers.

Why this method:

Standard solution in algorithms textbooks.
Much faster for larger arrays.
Exact and simple.
4️⃣ Three-Sum Count (P000_M02)

Brute force:

Triple nested loops, count all triples.
Complexity: O(n³).

Chosen method:

Sort array + fix first element + two-pointer scan
Count duplicates correctly when a[left] == a[right] or multiple identical numbers.
Complexity: O(n²).

Changes made:

Added counting logic for multiple equal elements.
Avoided triple loop.

Why this method:

Standard O(n²) approach for counting 3-sums.
Works for arrays with duplicates.
Much faster than brute force for n > 100.
5️⃣ Minimum Subarray Sum (P000_M09)

Brute force:

Check sum of all contiguous subarrays.
Complexity: O(n²).

Chosen method:

Kadane’s algorithm for minimum sum:
Track minEndingHere = min sum ending at current index.
Track minSoFar = minimum across all minEndingHere.
Complexity: O(n).

Changes made:

Removed nested loops.
Single pass through array.

Why this method:

Widely used in finance / performance analysis.
Linear time, optimal.
6️⃣ Anagram Check (P000_E25)

Brute force / your version:

Count frequency of all characters (array of size 256).
O(n), very efficient.

Chosen method:

Sort strings and compare.
Complexity: O(n log n).

Changes made:

Switched from counting array → sorting → Arrays.equals.

Why this method:

More standard “algorithm textbook” method.
Works for general Unicode as well.
Counting method is faster for small fixed charset, so your original method was already optimal.
7️⃣ Count Digits of an Integer (P000_E01)

Brute force:

Divide repeatedly by 10, count divisions.
Complexity: O(digits).

Chosen method:

Math.log10(n) + 1
Complexity: O(1)

Changes made:

Removed loop.
Handle 0 as a special case.

Why this method:

Direct mathematical formula.
Constant time instead of linear in number of digits.
8️⃣ Reverse Digits of an Integer (P000_E03)

Brute force:

Read digits from right to left, build reversed number.
Complexity: O(digits).

Chosen method:

Same algorithm, slightly cleaned.
Track sign separately.

Changes made:

Removed temporary digit variable.
Clean single-line calculation rev = rev * 10 + n % 10.

Why this method:

Already optimal for integers.
String-based method could be used for huge numbers.

✅ Summary of Approach Across All Tasks

I replaced nested loops / brute force with either:
Backtracking with pruning (graph coloring, 8-queens)
Two pointers after sorting (3-sum)
Kadane’s algorithm (min subarray sum)
Math formula (digit count)
Sorting / standard methods (anagram)
Always chose textbook optimal / standard method for that problem, not just “faster loops”.
All changes maintain exact correctness, but reduce complexity from O(n³ / O(n²)) → O(n² / O(n) / O(1)) where possible.
Z03----------------------------------------------------------------
public class P000_Z03 {

    static int[] col = new int[8];
    static boolean[] usedCol = new boolean[8];
    static boolean[] d1 = new boolean[15];
    static boolean[] d2 = new boolean[15];

    static boolean solve(int row) {
        if (row == 8) return true;

        for (int c = 0; c < 8; c++) {
            if (!usedCol[c] && !d1[row - c + 7] && !d2[row + c]) {
                col[row] = c;
                usedCol[c] = d1[row - c + 7] = d2[row + c] = true;

                if (solve(row + 1)) return true;

                usedCol[c] = d1[row - c + 7] = d2[row + c] = false;
            }
        }
        return false;
    }

    static void print() {
        for (int r = 0; r < 8; r++) {
            for (int c = 0; c < 8; c++) {
                System.out.print(col[r] == c ? "Q " : ". ");
            }
            System.out.println();
        }
    }

    public static void main(String[] args) {
        solve(0);
        print();
    }
}




