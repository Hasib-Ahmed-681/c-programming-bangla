# 📘 অধ্যায় ১৮: অ্যাডভান্সড পয়েন্টার (Advanced Pointers)

## ফাংশন পয়েন্টার (Function Pointer)

ফাংশন পয়েন্টার একটি **ফাংশনের ঠিকানা** সংরক্ষণ করে।

```c
#include <stdio.h>

int add(int a, int b) { return a + b; }
int subtract(int a, int b) { return a - b; }
int multiply(int a, int b) { return a * b; }

int main() {
    // ফাংশন পয়েন্টার ডিক্লারেশন
    int (*operation)(int, int);
    
    // ফাংশনের ঠিকানা অ্যাসাইন
    operation = add;
    printf("add: %d\n", operation(10, 5));       // 15
    
    operation = subtract;
    printf("subtract: %d\n", operation(10, 5));  // 5
    
    operation = multiply;
    printf("multiply: %d\n", operation(10, 5));  // 50
    
    // ফাংশন পয়েন্টার অ্যারে
    int (*ops[])(int, int) = {add, subtract, multiply};
    const char *names[] = {"যোগ", "বিয়োগ", "গুণ"};
    
    for (int i = 0; i < 3; i++) {
        printf("%s: %d\n", names[i], ops[i](20, 4));
    }
    
    return 0;
}
```

### কলব্যাক ফাংশন (Callback):

```c
#include <stdio.h>

// কলব্যাক টাইপ
typedef int (*Comparator)(int, int);

int ascending(int a, int b) { return a - b; }
int descending(int a, int b) { return b - a; }

// কলব্যাক গ্রহণকারী ফাংশন
void bubbleSort(int arr[], int n, Comparator compare) {
    for (int i = 0; i < n - 1; i++) {
        for (int j = 0; j < n - i - 1; j++) {
            if (compare(arr[j], arr[j+1]) > 0) {
                int temp = arr[j];
                arr[j] = arr[j+1];
                arr[j+1] = temp;
            }
        }
    }
}

void printArray(int arr[], int n) {
    for (int i = 0; i < n; i++) printf("%d ", arr[i]);
    printf("\n");
}

int main() {
    int arr1[] = {5, 2, 8, 1, 9};
    int arr2[] = {5, 2, 8, 1, 9};
    int n = 5;
    
    bubbleSort(arr1, n, ascending);
    printf("ছোট → বড়: ");
    printArray(arr1, n);
    
    bubbleSort(arr2, n, descending);
    printf("বড় → ছোট: ");
    printArray(arr2, n);
    
    return 0;
}
```

---

## void পয়েন্টার (Generic Pointer)

`void *` যেকোনো ডেটা টাইপের ঠিকানা ধরতে পারে — **জেনেরিক পয়েন্টার**।

```c
#include <stdio.h>

void printValue(void *ptr, char type) {
    switch (type) {
        case 'i': printf("int: %d\n", *(int *)ptr); break;
        case 'f': printf("float: %.2f\n", *(float *)ptr); break;
        case 'c': printf("char: %c\n", *(char *)ptr); break;
        case 'd': printf("double: %.4lf\n", *(double *)ptr); break;
    }
}

// জেনেরিক swap ফাংশন
void genericSwap(void *a, void *b, size_t size) {
    char temp[size];    // VLA ব্যবহার
    memcpy(temp, a, size);
    memcpy(a, b, size);
    memcpy(b, temp, size);
}

int main() {
    int i = 42;
    float f = 3.14;
    char c = 'A';
    
    void *ptr;
    
    ptr = &i;
    printValue(ptr, 'i');
    
    ptr = &f;
    printValue(ptr, 'f');
    
    ptr = &c;
    printValue(ptr, 'c');
    
    // ⚠️ void পয়েন্টার সরাসরি ডিরেফারেন্স করা যায় না!
    // *ptr → ❌ ভুল! কাস্ট করতে হবে
    // *(int *)ptr → ✅ সঠিক
    
    // ⚠️ void পয়েন্টারে অ্যারিথমেটিক করা যায় না!
    // ptr++ → ❌ সাইজ জানা নেই
    
    return 0;
}
```

---

## পয়েন্টার টু অ্যারে vs অ্যারে অফ পয়েন্টার

```c
#include <stdio.h>

int main() {
    int arr[5] = {10, 20, 30, 40, 50};
    
    // ১. পয়েন্টার টু অ্যারে: পুরো অ্যারের দিকে পয়েন্ট করে
    int (*pArr)[5] = &arr;
    printf("পয়েন্টার টু অ্যারে:\n");
    for (int i = 0; i < 5; i++) {
        printf("(*pArr)[%d] = %d\n", i, (*pArr)[i]);
    }
    
    // ২. অ্যারে অফ পয়েন্টার: পয়েন্টারের অ্যারে
    int a = 1, b = 2, c = 3;
    int *ptrArr[3] = {&a, &b, &c};
    printf("\nঅ্যারে অফ পয়েন্টার:\n");
    for (int i = 0; i < 3; i++) {
        printf("*ptrArr[%d] = %d\n", i, *ptrArr[i]);
    }
    
    // স্ট্রিং অ্যারে (পয়েন্টার অ্যারে)
    const char *colors[] = {"লাল", "সবুজ", "নীল"};
    for (int i = 0; i < 3; i++) {
        printf("রং: %s\n", colors[i]);
    }
    
    return 0;
}
```

```
int (*p)[5]  → p হলো একটি পয়েন্টার যা ৫ উপাদানের int অ্যারের দিকে পয়েন্ট করে
int *p[5]    → p হলো ৫টি int পয়েন্টারের অ্যারে
```

---

## ফাংশন পয়েন্টার ও কলব্যাক প্যাটার্ন

```c
#include <stdio.h>
#include <string.h>

// ইভেন্ট হ্যান্ডলার প্যাটার্ন
typedef void (*EventHandler)(const char *event, void *data);

void onButtonClick(const char *event, void *data) {
    printf("বাটনে ক্লিক: %s, ডেটা: %s\n", event, (char *)data);
}

void onKeyPress(const char *event, void *data) {
    printf("কী চাপা: %s, কী: %c\n", event, *(char *)data);
}

// ইভেন্ট ডিসপ্যাচার
void dispatchEvent(const char *event, void *data, 
                   EventHandler handlers[], int count) {
    for (int i = 0; i < count; i++) {
        if (handlers[i]) {
            handlers[i](event, data);
        }
    }
}

// qsort-এ ফাংশন পয়েন্টার (স্ট্যান্ডার্ড লাইব্রেরি)
int compareInts(const void *a, const void *b) {
    return (*(int *)a - *(int *)b);
}

int main() {
    // ইভেন্ট হ্যান্ডলার
    EventHandler handlers[] = {onButtonClick, onKeyPress};
    char *btnData = "OK বাটন";
    char key = 'A';
    
    handlers[0]("click", btnData);
    handlers[1]("keypress", &key);
    
    // qsort উদাহরণ
    int arr[] = {50, 20, 80, 10, 40};
    int n = sizeof(arr) / sizeof(arr[0]);
    
    qsort(arr, n, sizeof(int), compareInts);
    
    printf("\nসর্টেড: ");
    for (int i = 0; i < n; i++) printf("%d ", arr[i]);
    printf("\n");
    
    return 0;
}
```

---

## রিস্ট্রিক্ট পয়েন্টার (restrict — C99)

```c
#include <stdio.h>

// restrict বলে দেয় যে এই পয়েন্টার একমাত্র এই মেমোরি অ্যাক্সেস করবে
// কম্পাইলার অপটিমাইজ করতে পারে
void fastCopy(int *restrict dest, const int *restrict src, int n) {
    for (int i = 0; i < n; i++) {
        dest[i] = src[i];
    }
}

int main() {
    int src[] = {1, 2, 3, 4, 5};
    int dest[5];
    
    fastCopy(dest, src, 5);
    
    for (int i = 0; i < 5; i++) {
        printf("%d ", dest[i]);
    }
    printf("\n");
    
    return 0;
}
```

---

## জটিল পয়েন্টার ডিক্লারেশন পড়ার নিয়ম

**Clockwise/Spiral Rule** (ঘড়ির কাঁটার নিয়ম):

```c
// ডানে যাও, তারপর বামে, তারপর ডানে... (ঘড়ির কাঁটার মতো)

int *p;                    // p হলো int-এর পয়েন্টার
int **p;                   // p হলো int পয়েন্টারের পয়েন্টার
int *p[10];                // p হলো ১০টি int পয়েন্টারের অ্যারে
int (*p)[10];              // p হলো ১০ int-এর অ্যারের পয়েন্টার
int (*p)(int);             // p হলো ফাংশন পয়েন্টার (int নেয়, int দেয়)
int (*p[5])(int, int);     // p হলো ৫টি ফাংশন পয়েন্টারের অ্যারে

// typedef দিয়ে সহজ করা:
typedef int (*MathFunc)(int, int);
MathFunc operations[5];    // অনেক পরিষ্কার!
```

---

## অনুশীলনী

1. ফাংশন পয়েন্টার দিয়ে একটি ক্যালকুলেটর তৈরি করুন (মেনু ভিত্তিক)
2. void পয়েন্টার দিয়ে জেনেরিক স্ট্যাক তৈরি করুন
3. qsort কলব্যাক দিয়ে স্ট্রাকচার অ্যারে সর্ট করুন
4. একটি সাধারণ ইভেন্ট সিস্টেম তৈরি করুন (রেজিস্টার + ডিসপ্যাচ)

---

## পরবর্তী অধ্যায়

➡️ [অধ্যায় ১৯: ডায়নামিক ডেটা স্ট্রাকচার](../19-ডায়নামিক-ডেটা-স্ট্রাকচার/)
