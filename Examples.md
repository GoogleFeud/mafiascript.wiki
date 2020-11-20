## Fibonacci sequence 

### loop (faster)
```
let fibonacci = (n) => {
   if (!n) return 0;
   const arr = [0, 1];
   loop (let i=2, i <= n, i += 1) {
      arr[i] = arr[i - 1] + arr[i - 2];
   };
   return arr[n];
};
```
### recursive (slower)

```
let fibonacci = (n) => {
   if (n < 1) return 0;
   if (n <= 2) return 1;
   return fibonacci(n - 1) + fibonacci(n - 2);
};
```

## Fizzbuzz

```
let fizzbuzz = (n) => {
   loop (let i = 1, i <= n, i++) {
      if ((i % 3) == 0 && (i % 5) == 0) print("FizzBuzz")
      else if ((i % 3) == 0) print("Fizz")
      else if ((i % 5) == 0) print("Buzz")
      else print(i); 
   };
}; 
```
