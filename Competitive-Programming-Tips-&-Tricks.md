1. Fast I/O:
    ```
    ios::sync_with_stdio(0);
    cin.tie(0);
    ```
2. `"\n"` works faster than `endl`.
3. Reading complete line of input, including spaces: 
    ```
    string s;
    getline(cin, s);
    ```
4. Reading unknown amount of data:
    ```
    while (cin >> x) {
        // code
    }
    ```
5. Using files for I/O:
    ```
    freopen("input.txt", "r", stdin);
    freopen("output.txt", "w", stdout);
    ```
6. Handling negative remainders:
    ```
    x = x%m;
    if (x < 0) x += m;
    ```
7. Printing floating point numbers, `printf("%.9f\n", x)` (prints x up to 9 decimal places).
8. Comparing floating point numbers:
    ```
    if (abs(a-b) < 1e-9) {
        // a and b are equal
    }
    ```
9. Number of digits in a number is, `floor(logb(x) + 1)`, where b is the base of number system.