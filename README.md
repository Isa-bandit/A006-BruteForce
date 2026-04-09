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




