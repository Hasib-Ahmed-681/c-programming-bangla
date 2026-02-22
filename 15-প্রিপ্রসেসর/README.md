# 📘 অধ্যায় ১৫: প্রিপ্রসেসর (Preprocessor)

## প্রিপ্রসেসর কী?

প্রিপ্রসেসর হলো কম্পাইলেশনের **আগে** চালানো একটি প্রোগ্রাম। এটি `#` দিয়ে শুরু হওয়া নির্দেশনা প্রসেস করে।

```
সোর্স কোড (.c) → প্রিপ্রসেসর → প্রিপ্রসেসড ফাইল (.i) → কম্পাইলার
```

---

## #include — হেডার ফাইল ইনক্লুড

```c
// সিস্টেম হেডার (< > দিয়ে) — স্ট্যান্ডার্ড লাইব্রেরি
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <math.h>

// ব্যবহারকারীর হেডার (" " দিয়ে) — নিজের ফাইল
#include "myheader.h"
#include "utils/helper.h"
```

### নিজের হেডার ফাইল তৈরি:

**math_utils.h:**
```c
#ifndef MATH_UTILS_H     // Include Guard — একবারই ইনক্লুড হবে
#define MATH_UTILS_H

#define PI 3.14159265

int add(int a, int b);
int subtract(int a, int b);
float circleArea(float radius);

#endif
```

**math_utils.c:**
```c
#include "math_utils.h"

int add(int a, int b) { return a + b; }
int subtract(int a, int b) { return a - b; }
float circleArea(float radius) { return PI * radius * radius; }
```

**main.c:**
```c
#include <stdio.h>
#include "math_utils.h"

int main() {
    printf("10 + 5 = %d\n", add(10, 5));
    printf("বৃত্তের ক্ষেত্রফল: %.2f\n", circleArea(5.0));
    return 0;
}
```

---

## #define — ম্যাক্রো

### সাধারণ ম্যাক্রো (Object-like):

```c
#include <stdio.h>

#define PI 3.14159265
#define MAX_SIZE 100
#define GREETING "স্বাগতম!"
#define TRUE 1
#define FALSE 0

int main() {
    printf("PI = %f\n", PI);
    printf("%s\n", GREETING);
    
    int arr[MAX_SIZE];  // int arr[100];
    printf("অ্যারে সাইজ: %d\n", MAX_SIZE);
    
    return 0;
}
```

### ফাংশন-লাইক ম্যাক্রো:

```c
#include <stdio.h>

#define SQUARE(x) ((x) * (x))
#define MAX(a, b) ((a) > (b) ? (a) : (b))
#define MIN(a, b) ((a) < (b) ? (a) : (b))
#define ABS(x) ((x) < 0 ? -(x) : (x))
#define SWAP(a, b, type) { type temp = a; a = b; b = temp; }
#define PRINT_VAR(var) printf(#var " = %d\n", var)
#define ARRAY_SIZE(arr) (sizeof(arr) / sizeof(arr[0]))

int main() {
    printf("5² = %d\n", SQUARE(5));         // 25
    printf("MAX(10,20) = %d\n", MAX(10, 20)); // 20
    printf("ABS(-15) = %d\n", ABS(-15));     // 15
    
    int x = 5, y = 10;
    SWAP(x, y, int);
    printf("Swap: x=%d, y=%d\n", x, y);     // x=10, y=5
    
    int age = 25;
    PRINT_VAR(age);  // age = 25 (# অপারেটর স্ট্রিং বানায়)
    
    int arr[] = {1, 2, 3, 4, 5};
    printf("সাইজ: %zu\n", ARRAY_SIZE(arr)); // 5
    
    return 0;
}
```

### ⚠️ ম্যাক্রোর বিপদ:

```c
#include <stdio.h>

#define SQUARE_BAD(x) x * x       // ❌ ব্র্যাকেট নেই!
#define SQUARE_GOOD(x) ((x) * (x)) // ✅ ব্র্যাকেট আছে

int main() {
    printf("BAD:  SQUARE(3+2) = %d\n", SQUARE_BAD(3+2));   // 3+2*3+2 = 11!
    printf("GOOD: SQUARE(3+2) = %d\n", SQUARE_GOOD(3+2));  // (3+2)*(3+2) = 25
    
    // ⚠️ সাইড ইফেক্ট
    int a = 5;
    printf("SQUARE(a++) = %d\n", SQUARE_GOOD(a++)); // অনির্দেশ্য!
    // a++ দুইবার হবে!
    
    return 0;
}
```

---

## #undef — ম্যাক্রো মুছে ফেলা

```c
#define MAX_SIZE 100
// MAX_SIZE ব্যবহার...

#undef MAX_SIZE              // MAX_SIZE আর নেই
#define MAX_SIZE 200         // নতুন মান
```

---

## কন্ডিশনাল কম্পাইলেশন

```c
#include <stdio.h>

#define DEBUG         // ডিবাগ মোড চালু
#define VERSION 2

int main() {
    // #ifdef: ম্যাক্রো সংজ্ঞায়িত থাকলে
    #ifdef DEBUG
        printf("[ডিবাগ] প্রোগ্রাম শুরু হয়েছে\n");
    #endif
    
    // #ifndef: ম্যাক্রো সংজ্ঞায়িত না থাকলে
    #ifndef RELEASE
        printf("এটি রিলিজ বিল্ড নয়\n");
    #endif
    
    // #if, #elif, #else
    #if VERSION == 1
        printf("ভার্সন ১\n");
    #elif VERSION == 2
        printf("ভার্সন ২\n");
    #else
        printf("অজানা ভার্সন\n");
    #endif
    
    // #if defined (ifdef এর বিকল্প, && || ব্যবহার করা যায়)
    #if defined(DEBUG) && VERSION >= 2
        printf("[ডিবাগ v2+] বিস্তারিত লগিং চালু\n");
    #endif
    
    printf("কাজ সম্পন্ন!\n");
    
    return 0;
}
```

### কম্পাইল টাইমে ম্যাক্রো সংজ্ঞায়িত করা:

```bash
# DEBUG চালু করে কম্পাইল
gcc -DDEBUG program.c -o program

# VERSION মান দিয়ে কম্পাইল
gcc -DVERSION=3 program.c -o program
```

---

## প্ল্যাটফর্ম-নির্ভর কোড

```c
#include <stdio.h>

int main() {
    #ifdef _WIN32
        printf("Windows অপারেটিং সিস্টেম\n");
        // Windows-নির্দিষ্ট কোড
    #elif __linux__
        printf("Linux অপারেটিং সিস্টেম\n");
    #elif __APPLE__
        printf("macOS অপারেটিং সিস্টেম\n");
    #else
        printf("অজানা OS\n");
    #endif
    
    // কম্পাইলার চেক
    #ifdef __GNUC__
        printf("GCC কম্পাইলার (%d.%d)\n", __GNUC__, __GNUC_MINOR__);
    #elif _MSC_VER
        printf("MSVC কম্পাইলার\n");
    #endif
    
    return 0;
}
```

---

## পূর্বনির্ধারিত ম্যাক্রো (Predefined Macros)

```c
#include <stdio.h>

int main() {
    printf("ফাইল:    %s\n", __FILE__);     // বর্তমান ফাইলের নাম
    printf("লাইন:    %d\n", __LINE__);     // বর্তমান লাইন নম্বর
    printf("তারিখ:   %s\n", __DATE__);     // কম্পাইলের তারিখ
    printf("সময়:    %s\n", __TIME__);     // কম্পাইলের সময়
    printf("ফাংশন:  %s\n", __func__);     // বর্তমান ফাংশনের নাম
    
    #ifdef __STDC__
        printf("ANSI C সমর্থিত\n");
    #endif
    
    #ifdef __STDC_VERSION__
        printf("C স্ট্যান্ডার্ড: %ldL\n", __STDC_VERSION__);
    #endif
    
    return 0;
}
```

---

## #pragma

```c
// ওয়ার্নিং বন্ধ (কম্পাইলার-নির্ভর)
#pragma warning(disable: 4996)   // MSVC
#pragma GCC diagnostic ignored "-Wunused-variable"  // GCC

// স্ট্রাকচার প্যাকিং
#pragma pack(push, 1)    // ১-বাইট অ্যালাইনমেন্ট
typedef struct {
    char a;      // ১ বাইট
    int b;       // ৪ বাইট
} PackedStruct;  // মোট: ৫ বাইট (প্যাডিং ছাড়া)
#pragma pack(pop)

// একবারই ইনক্লুড (#ifndef এর বিকল্প)
#pragma once     // অনেক কম্পাইলারে সমর্থিত
```

---

## মাল্টি-লাইন ম্যাক্রো

```c
#include <stdio.h>

// ব্যাকস্ল্যাশ দিয়ে একাধিক লাইন
#define LOG_ERROR(msg) do { \
    fprintf(stderr, "[ERROR] %s:%d: %s\n", \
            __FILE__, __LINE__, msg); \
} while(0)

#define ASSERT(condition, msg) do { \
    if (!(condition)) { \
        fprintf(stderr, "Assertion failed: %s\n", msg); \
        fprintf(stderr, "At %s:%d\n", __FILE__, __LINE__); \
    } \
} while(0)

int main() {
    LOG_ERROR("কিছু ভুল হয়েছে!");
    
    int x = 5;
    ASSERT(x > 0, "x ধনাত্মক হতে হবে");
    ASSERT(x > 10, "x ১০ এর বেশি হতে হবে");
    
    return 0;
}
```

---

## অনুশীলনী

1. নিজের হেডার ফাইল তৈরি করুন (গাণিতিক ফাংশনের লাইব্রেরি)
2. কন্ডিশনাল কম্পাইলেশন দিয়ে DEBUG/RELEASE মোড তৈরি করুন
3. প্ল্যাটফর্ম-নির্ভর কোড লিখুন (Windows ও Linux)
4. নিরাপদ ম্যাক্রো লিখুন (ব্র্যাকেট সহ) MAX, MIN, CLAMP

---

## পরবর্তী অধ্যায়

➡️ [অধ্যায় ১৬: বিটওয়াইজ অপারেশন](../16-বিটওয়াইজ-অপারেশন/)
