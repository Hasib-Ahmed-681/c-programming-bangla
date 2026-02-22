# 📘 অধ্যায় ০৮: ফাংশন (Functions)

## ফাংশন কী?

ফাংশন হলো একটি **পুনরায় ব্যবহারযোগ্য কোড ব্লক** যা একটি নির্দিষ্ট কাজ করে। ফাংশন কোডকে সুসংগঠিত, পুনরায় ব্যবহারযোগ্য এবং পড়তে সহজ করে।

```c
// ফাংশনের সিনট্যাক্স:
রিটার্ন_টাইপ ফাংশনের_নাম(প্যারামিটার_তালিকা) {
    // ফাংশনের বডি
    return মান;  // void হলে return দিতে হয় না
}
```

---

## ফাংশনের প্রকারভেদ

### ১. কোন প্যারামিটার নেই, কিছু রিটার্ন করে না

```c
#include <stdio.h>

void greet() {
    printf("স্বাগতম C প্রোগ্রামিংয়ে!\n");
}

int main() {
    greet();   // ফাংশন কল
    greet();   // আবার কল
    return 0;
}
```

### ২. প্যারামিটার আছে, কিছু রিটার্ন করে না

```c
#include <stdio.h>

void printSum(int a, int b) {
    printf("%d + %d = %d\n", a, b, a + b);
}

void printLine(int length, char ch) {
    for (int i = 0; i < length; i++) {
        printf("%c", ch);
    }
    printf("\n");
}

int main() {
    printSum(10, 20);       // 10 + 20 = 30
    printSum(5, 3);         // 5 + 3 = 8
    
    printLine(20, '-');     // --------------------
    printLine(10, '*');     // **********
    
    return 0;
}
```

### ৩. প্যারামিটার আছে, মান রিটার্ন করে

```c
#include <stdio.h>

int add(int a, int b) {
    return a + b;
}

float average(float a, float b, float c) {
    return (a + b + c) / 3.0;
}

int max(int a, int b) {
    return (a > b) ? a : b;
}

int factorial(int n) {
    int result = 1;
    for (int i = 1; i <= n; i++) {
        result *= i;
    }
    return result;
}

int main() {
    int sum = add(15, 25);
    printf("যোগফল: %d\n", sum);
    
    float avg = average(80.0, 90.0, 70.0);
    printf("গড়: %.2f\n", avg);
    
    printf("বড়: %d\n", max(10, 20));
    printf("5! = %d\n", factorial(5));    // 120
    
    return 0;
}
```

---

## ফাংশন প্রোটোটাইপ (Declaration)

`main()` এর আগে ফাংশন ডিক্লেয়ার করলে, সংজ্ঞা পরে দেওয়া যায়:

```c
#include <stdio.h>

// ফাংশন প্রোটোটাইপ (ডিক্লারেশন)
int square(int n);
void printResult(int n, int result);

int main() {
    int num = 7;
    int result = square(num);
    printResult(num, result);
    return 0;
}

// ফাংশন সংজ্ঞা (Definition)
int square(int n) {
    return n * n;
}

void printResult(int n, int result) {
    printf("%d এর বর্গ = %d\n", n, result);
}
```

---

## Call by Value vs Call by Reference

### Call by Value (মান দিয়ে কল):

```c
#include <stdio.h>

void doubleValue(int x) {
    x = x * 2;            // শুধু কপি পরিবর্তন হয়
    printf("ফাংশনে: x = %d\n", x);
}

int main() {
    int num = 10;
    printf("কলের আগে: num = %d\n", num);     // 10
    
    doubleValue(num);      // num এর কপি পাঠায়
    
    printf("কলের পরে: num = %d\n", num);     // 10 (অপরিবর্তিত!)
    return 0;
}
```

### Call by Reference (রেফারেন্স দিয়ে কল — পয়েন্টার ব্যবহার):

```c
#include <stdio.h>

void doubleValue(int *x) {
    *x = *x * 2;          // মূল মান পরিবর্তন হয়
    printf("ফাংশনে: *x = %d\n", *x);
}

void swap(int *a, int *b) {
    int temp = *a;
    *a = *b;
    *b = temp;
}

int main() {
    int num = 10;
    printf("কলের আগে: num = %d\n", num);     // 10
    
    doubleValue(&num);     // num এর ঠিকানা পাঠায়
    
    printf("কলের পরে: num = %d\n", num);     // 20 (পরিবর্তিত!)
    
    // Swap উদাহরণ
    int a = 5, b = 10;
    printf("\nSwap আগে: a=%d, b=%d\n", a, b);
    swap(&a, &b);
    printf("Swap পরে: a=%d, b=%d\n", a, b);
    
    return 0;
}
```

---

## রিকার্সন (Recursion)

যখন একটি ফাংশন নিজেই নিজেকে কল করে:

```c
#include <stdio.h>

// ফ্যাক্টোরিয়াল (n! = n × (n-1) × ... × 1)
int factorial(int n) {
    // বেস কেস (থামার শর্ত)
    if (n <= 1) return 1;
    
    // রিকার্সিভ কেস
    return n * factorial(n - 1);
}

/*
factorial(5) এর কাজ:
factorial(5) = 5 × factorial(4)
             = 5 × 4 × factorial(3)
             = 5 × 4 × 3 × factorial(2)
             = 5 × 4 × 3 × 2 × factorial(1)
             = 5 × 4 × 3 × 2 × 1
             = 120
*/

// ফিবোনাচ্চি
int fibonacci(int n) {
    if (n <= 0) return 0;
    if (n == 1) return 1;
    return fibonacci(n - 1) + fibonacci(n - 2);
}

// সংখ্যার অঙ্কের যোগফল
int digitSum(int n) {
    if (n == 0) return 0;
    return (n % 10) + digitSum(n / 10);
}

// পাওয়ার (x^n)
long long power(int base, int exp) {
    if (exp == 0) return 1;
    return base * power(base, exp - 1);
}

int main() {
    printf("5! = %d\n", factorial(5));           // 120
    printf("10! = %d\n", factorial(10));         // 3628800
    
    printf("\nফিবোনাচ্চি সিরিজ: ");
    for (int i = 0; i < 10; i++) {
        printf("%d ", fibonacci(i));
    }
    printf("\n");
    
    printf("\n12345 এর অঙ্কের যোগফল: %d\n", digitSum(12345));  // 15
    printf("2^10 = %lld\n", power(2, 10));       // 1024
    
    return 0;
}
```

> ⚠️ রিকার্সনে সবসময় **বেস কেস** থাকতে হবে, না হলে অসীম লুপ হবে এবং **স্ট্যাক ওভারফ্লো** হবে!

---

## অ্যারে ফাংশনে পাঠানো

```c
#include <stdio.h>

// অ্যারে সবসময় রেফারেন্স হিসেবে পাঠানো হয়
void printArray(int arr[], int size) {
    for (int i = 0; i < size; i++) {
        printf("%d ", arr[i]);
    }
    printf("\n");
}

int findMax(int arr[], int size) {
    int max = arr[0];
    for (int i = 1; i < size; i++) {
        if (arr[i] > max) {
            max = arr[i];
        }
    }
    return max;
}

float findAverage(int arr[], int size) {
    int sum = 0;
    for (int i = 0; i < size; i++) {
        sum += arr[i];
    }
    return (float)sum / size;
}

int main() {
    int numbers[] = {45, 23, 67, 12, 89, 34};
    int size = sizeof(numbers) / sizeof(numbers[0]);
    
    printf("অ্যারে: ");
    printArray(numbers, size);
    printf("সর্বোচ্চ: %d\n", findMax(numbers, size));
    printf("গড়: %.2f\n", findAverage(numbers, size));
    
    return 0;
}
```

---

## স্ট্যাটিক ফাংশন ও ভেরিয়েবল

```c
#include <stdio.h>

// static ফাংশন: শুধু এই ফাইলে ব্যবহারযোগ্য
static int helper(int x) {
    return x * x;
}

// static ভেরিয়েবল: মান মনে রাখে
void counter() {
    static int count = 0;  // শুধু একবার ইনিশিয়ালাইজ হয়
    count++;
    printf("কল #%d\n", count);
}

int main() {
    printf("helper(5) = %d\n", helper(5));
    
    counter();  // কল #1
    counter();  // কল #2
    counter();  // কল #3
    
    return 0;
}
```

---

## ভ্যারিয়াডিক ফাংশন (Variable Arguments)

```c
#include <stdio.h>
#include <stdarg.h>

// যেকোনো সংখ্যক আর্গুমেন্ট নেয়
int sum(int count, ...) {
    va_list args;
    va_start(args, count);
    
    int total = 0;
    for (int i = 0; i < count; i++) {
        total += va_arg(args, int);
    }
    
    va_end(args);
    return total;
}

int main() {
    printf("sum(3, 10, 20, 30) = %d\n", sum(3, 10, 20, 30));      // 60
    printf("sum(5, 1, 2, 3, 4, 5) = %d\n", sum(5, 1, 2, 3, 4, 5)); // 15
    return 0;
}
```

---

## অনুশীলনী

1. দুটি সংখ্যার GCD (গসাগু) বের করুন রিকার্সন দিয়ে
2. একটি সংখ্যা মৌলিক কিনা চেক করার ফাংশন লিখুন
3. টাওয়ার অফ হ্যানয় সমস্যা রিকার্সন দিয়ে সমাধান করুন
4. একটি ফাংশন লিখুন যা স্ট্রিং উল্টে দেয়

---

## পরবর্তী অধ্যায়

➡️ [অধ্যায় ০৯: অ্যারে](../09-অ্যারে/)
