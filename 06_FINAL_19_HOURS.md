# 06 — FINAL 19 HOURS → TARGET: DSE (this file is your ONLY file now)

**The decision (made for you):** exam = 3 coding questions. Their own
table says **1 complete solve = DSE offer**. So the whole plan is:
solve the ONE easy question completely, grab partial marks on a second
if time remains, ignore the hard one entirely. Do not open the TAP
portal. Do not read files 01–04. Work only through this file, top to
bottom, on **onlinegdb.com/online_java_compiler** (set language = Java).

**Rule for every drill here:** read the task → try typing it → stuck
5 min? → look at the solution → close it → type it again from memory →
RUN it. Running code is studying. Reading code is not.

---

# THE SCHEDULE (it's 1 PM now)

| Time | Do |
|---|---|
| 1:00–2:30 | PART A — typing bootcamp (6 micro-drills) |
| 2:30–5:30 | PART B — the 10 core drills |
| 5:30–6:00 | Break. Eat. Walk. Non-negotiable. |
| 6:00–9:00 | PART C — the 3 DSE problems, each typed twice |
| 9:00–10:00 | PART D once + retype Part C from memory once |
| 10:00 | SLEEP. A rested brain beats 2 more hours of cramming. |
| 6:30 AM | Retype the 3 DSE solutions once, read PART D again |
| 8:15 AM | Test. You've typed everything before. |

---

# PART A — TYPING BOOTCAMP (90 min)

## A1. The skeleton — type it 5 times in a row, no looking

```java
import java.util.*;
public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.println("ready");
    }
}
```

Every single program tomorrow starts exactly like this. `sc.nextInt()`
reads a number, `System.out.println(x)` prints x. Semicolon ends every
line. Every `{` has a `}`.

## A2. Read two numbers, print their sum
Input: `3 4` → Output: `7`

```java
int a = sc.nextInt();
int b = sc.nextInt();
System.out.println(a + b);
```

## A3. Print 1 to n
Input: `5` → Output: 1 2 3 4 5 (one per line)

```java
int n = sc.nextInt();
for (int i = 1; i <= n; i++) {
    System.out.println(i);
}
```

`for (start; while-this-is-true; step)` — that's the whole loop.

## A4. Read n, then n numbers into an array  ★ THE most important block

```java
int n = sc.nextInt();
int[] a = new int[n];
for (int i = 0; i < n; i++) {
    a[i] = sc.nextInt();
}
```

Boxes are numbered 0 to n-1. `a[0]` first, `a[n-1]` last.
Type this block until your fingers do it alone — every exam question
begins with it.

## A5. Even or odd
`%` = remainder. `n % 2 == 0` means even. `n % k == 0` means divisible by k.

```java
int n = sc.nextInt();
if (n % 2 == 0) {
    System.out.println("Even");
} else {
    System.out.println("Odd");
}
```

## A6. Sum of an array (combine A4 + a running total)
Input: `4` then `10 20 30 40` → Output: `100`

```java
int n = sc.nextInt();
int[] a = new int[n];
for (int i = 0; i < n; i++) a[i] = sc.nextInt();

long sum = 0;
for (int i = 0; i < n; i++) {
    sum += a[i];
}
System.out.println(sum);
```

Use `long` for sums (big numbers overflow `int`).

**Checkpoint:** you can now read input, loop, use arrays, use %.
That is genuinely 70% of the Java you need. Onward.

---

# PART B — THE 10 CORE DRILLS (3 hours)

Every drill assumes the A4 reading block already ran (you have n and a[]).

## B1. Count elements divisible by K
Input: n, array, k. Count how many a[i] % k == 0.

```java
int k = sc.nextInt();
int count = 0;
for (int i = 0; i < n; i++) {
    if (a[i] % k == 0) count++;
}
System.out.println(count);
```

The **counter pattern**: start at 0, walk the array, ++ when a condition
holds. Half of all easy questions are this pattern wearing a costume.

## B2. Largest element (the "champion" pattern)

```java
int max = a[0];
for (int i = 1; i < n; i++) {
    if (a[i] > max) max = a[i];
}
System.out.println(max);
```

Smallest = same with `<`. Both = track two variables in one loop.

## B3. Running total that resets (warm-up for subarray questions)
Print the sum of every prefix: for input `1 2 3 4` print `1 3 6 10`.

```java
long sum = 0;
for (int i = 0; i < n; i++) {
    sum += a[i];
    System.out.println(sum);
}
```

## B4. All subarrays (chunks) — brute force  ★ needed for Lucky Path
A subarray = a contiguous chunk. Outer loop picks the start, inner loop
extends the end, sum grows as you extend:

```java
for (int i = 0; i < n; i++) {
    long sum = 0;
    for (int j = i; j < n; j++) {
        sum += a[j];
        // sum is now the total of chunk a[i..j]
    }
}
```

Run it printing i, j, sum for input `1 2 3` until the picture is clear:
chunks (1) (1,2) (1,2,3) (2) (2,3) (3).

## B5. Sort, then walk

```java
Arrays.sort(a);           // now a[0] smallest, a[n-1] biggest
```

To walk from BIGGEST down: `for (int i = n - 1; i >= 0; i--)`.
Sort-then-take-biggest-first is the whole trick behind "Minimum
Exercises" (Part C3) and most greedy story questions.

## B6. Reverse a string

```java
String s = sc.next();
String rev = "";
for (int i = s.length() - 1; i >= 0; i--) {
    rev += s.charAt(i);
}
System.out.println(rev);
```

Strings: `s.length()`, `s.charAt(i)`, compare with `.equals()` never `==`.

## B7. Palindrome check (two fingers walking inward)

```java
String s = sc.next();
int i = 0, j = s.length() - 1;
boolean pal = true;
while (i < j) {
    if (s.charAt(i) != s.charAt(j)) { pal = false; break; }
    i++; j--;
}
System.out.println(pal ? "Yes" : "No");
```

## B8. Letter frequency count  ★ needed for Equal Pieces

```java
String s = sc.next();
int[] freq = new int[26];             // one box per letter a..z
for (int i = 0; i < s.length(); i++) {
    freq[s.charAt(i) - 'a']++;        // 'a'→box 0, 'b'→box 1 ...
}
```

`c - 'a'` turns a letter into its box number. Run it on `"banana"` and
print the nonzero boxes: a=3 b=1 n=2.

## B9. GCD (greatest common divisor)  ★ needed for Equal Pieces

```java
static int gcd(int x, int y) {
    while (y != 0) {
        int t = y;
        y = x % y;
        x = t;
    }
    return x;
}
```

Goes NEXT TO main (inside the class, outside main). gcd(12,18)=6.
You don't need to know why it works — you need it to be in your fingers.

## B10. Prime check (still the most-asked warm-up anywhere)

```java
static boolean isPrime(int n) {
    if (n < 2) return false;
    for (int i = 2; (long) i * i <= n; i++)
        if (n % i == 0) return false;
    return true;
}
```

**Checkpoint:** B1–B5 are mandatory. B6–B10 strongly wanted. If you're
behind schedule, B6–B10 can be lighter — Part C matters more.

---

# PART C — THE 3 DSE PROBLEMS (the actual exam, 3 hours)

These are the three questions TAP tags for the DSE band. Tomorrow's easy
question will be one of these or a close cousin. Type each solution,
run it on the sample, then retype from memory.

⚠ The exact wording tomorrow may differ slightly. ALWAYS read their
sample input/output first and match it — the sample is the real
specification.

---

## C1. Lucky Path Counter — count values divisible by K
### (exact version from the TAP bank — EASIER than it looks)

**The story:** each "path" has coordinates (x, y) and a value v. Count
paths whose value is divisible by K.

**The trap that isn't a trap:** the coordinates are DECORATION. The
condition only involves v. So: read the coordinates and throw them
away, then count values with `% K == 0`. This is literally drill B1
(the counter pattern) with two junk reads in front.

**Input format:** first line `N K`, then N lines of coordinates
`x y`, then N values.

```java
import java.util.*;
public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        long k = sc.nextLong();

        for (int i = 0; i < n; i++) {   // skip the coordinates
            sc.nextLong();
            sc.nextLong();
        }

        int count = 0;
        for (int i = 0; i < n; i++) {
            if (sc.nextLong() % k == 0) count++;
        }
        System.out.println(count);
    }
}
```

Read that skip-loop again — `sc.nextLong()` called and result ignored =
"read and discard". That's the whole magic.

**Lesson this problem teaches (their own note says it):** exam stories
add irrelevant detail to scare you. Find the actual condition, ignore
the rest.

---

## C2. Maximum Equal Contiguous Pieces — "rearrange, split into identical pieces"

**Task (typical form):** you may rearrange a string's letters any way
you like, then cut it into identical pieces. Maximum number of pieces?

Sample: `aabb` → 2  (rearrange to `abab`, cut into `ab`+`ab`)
Sample: `aaa`  → 3  (`a`+`a`+`a`)

**The insight:** if you cut into p identical pieces, every letter's
total count must split evenly into p parts — p must divide EVERY
letter's frequency. The biggest such p = **GCD of all the frequencies**.
So: count letters (B8), GCD the counts (B9). Done.

```java
import java.util.*;
public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        String s = sc.next();

        int[] freq = new int[26];
        for (int i = 0; i < s.length(); i++)
            freq[s.charAt(i) - 'a']++;

        int g = 0;
        for (int f : freq)
            if (f > 0) g = gcd(g, f);

        System.out.println(g);
    }

    static int gcd(int x, int y) {
        while (y != 0) { int t = y; y = x % y; x = t; }
        return x;
    }
}
```

(`gcd(0, f)` returns f, so starting g at 0 is safe.)
Check by hand: `aabb` → counts 2,2 → gcd 2 ✓. `aaabbb` → 3,3 → 3 ✓.

---

## C3. Minimum Exercises to Become Tired — sort + greedy
### (exact version from the TAP bank)

**Task:** you have energy E and n exercises; exercise i burns a[i]
energy and can be used **at most twice**. Fewest uses to reach total
burn ≥ E? Print −1 if even using everything twice isn't enough.

**Input format (careful — E comes FIRST):** first line `E N`, then N
exercise values.

**The idea (greedy):** fewest uses = always burn the biggest available.
"Usable twice" has a beautiful shortcut: put every value in the list
TWICE, sort, take from the top until the total reaches E.

```java
import java.util.*;
public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int e = sc.nextInt();
        int n = sc.nextInt();

        int[] v = new int[2 * n];          // each exercise twice
        for (int i = 0; i < n; i++) {
            int x = sc.nextInt();
            v[2 * i] = x;
            v[2 * i + 1] = x;
        }

        Arrays.sort(v);                    // ascending
        long sum = 0;
        int count = 0;
        for (int i = v.length - 1; i >= 0; i--) {   // walk from biggest
            sum += v[i];
            count++;
            if (sum >= e) {
                System.out.println(count);
                return;
            }
        }
        System.out.println(-1);            // used all 2n, still not tired
    }
}
```

Trace it by hand once: E=14, values 5 3 4 → doubled 5 5 4 4 3 3 →
take 5 (5), 5 (10), 4 (14) → 14 ≥ 14 → answer 3. Do this trace on
paper; it locks the idea in.

---

**After typing all three:** close everything and retype all three from
blank files. That second typing is what makes tomorrow feel familiar.

---

# PART E — BONUS: the two "mediums" that are secretly easy
### (ONLY if Part C is solid and it's before 9 PM. Otherwise skip.)

If tomorrow's second question is one of these two, you can steal it.

## E1. Maximum Consecutive Vacation Days (sliding window)
n days, m busy days, you may cancel at most k obligations. Longest
stretch of consecutive free days?

**Picture:** a caterpillar crawling over the days. Head (`right`) moves
forward every step; if the window ever contains more than k busy days,
the tail (`left`) shrinks forward until it's legal again. Track the
biggest window seen.

```java
import java.util.*;
public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt(), m = sc.nextInt(), k = sc.nextInt();
        boolean[] busy = new boolean[n + 1];
        for (int i = 0; i < m; i++) {
            int d = sc.nextInt();
            if (d >= 1 && d <= n) busy[d] = true;
        }
        int left = 1, obligations = 0, ans = 0;
        for (int right = 1; right <= n; right++) {
            if (busy[right]) obligations++;
            while (obligations > k) {
                if (busy[left]) obligations--;
                left++;
            }
            ans = Math.max(ans, right - left + 1);
        }
        System.out.println(ans);
    }
}
```

## E2. Traffic Signal Sync (marked "Hard" — actually just simulation!)
The bank solution is: for each query, copy the range, multiply values
≥ threshold by 5, sort descending, add the top K. No clever algorithm —
just careful reading + loops you already know. If this appears, don't
be scared by the "Hard" label; brute-force simulation IS the accepted
answer.

**Explicit skip list for tomorrow** (don't even read them twice):
Manuscript (03), Monsters (05), Divisible Arrays (06), Bitwise LIS (07),
Ugliness (08), XOR Subset (09), XOR Sum (10), Min Base (11), Downward
Road (13), Mountain (14), Villains (17). They need tools (heaps, DP,
binary search) that cannot be built in one day — and DSE doesn't need them.

---

# PART D — EXAM PROTOCOL (read tonight and at 6:30 AM)

1. **Login flow:** Wingspan code → credentials → compatibility check →
   "Start Assessment" → wait for the last-minute PASSKEY. Don't panic
   when the button alone doesn't start the test — that's by design.
2. **First 5 minutes:** open all 3 questions. Rank them. The one that
   looks like counting / strings / sort-and-take is YOUR question.
3. **Spend up to 45–60 min on your question.** Type skeleton → read
   input → reproduce their sample BY HAND on paper → code that logic →
   run on their sample → only submit when the sample matches EXACTLY
   (`Yes` ≠ `YES`; a stray space matters).
4. **Then** attempt the second question with brute force (two nested
   loops solve a scary number of "medium" problems). Partial test cases
   still score. Submit whatever runs.
5. **Never open** the XOR / DP / segment-tree one except as a tourist.
6. Compile error you can't fix in 2 min? Check: missing `;`, unbalanced
   `{}`, `.equals` for strings, array index going to `n` instead of `n-1`.
7. One complete solve = DSE = you pass. That is the finish line. Calm,
   not clever, wins this.
