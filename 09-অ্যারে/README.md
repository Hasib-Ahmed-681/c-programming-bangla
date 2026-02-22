# 📘 অধ্যায় ০৯: অ্যারে (Arrays)

## অ্যারে কী?

অ্যারে হলো **একই ডেটা টাইপের একাধিক মান** একটি নামে সংরক্ষণ করার উপায়। অ্যারের প্রতিটি উপাদান **ইনডেক্স** (০ থেকে শুরু) দিয়ে অ্যাক্সেস করা যায়।

```
অ্যারে: numbers[5] = {10, 20, 30, 40, 50}

ইনডেক্স:  [0]   [1]   [2]   [3]   [4]
মান:       10    20    30    40    50
ঠিকানা:  1000  1004  1008  1012  1016  (int = 4 বাইট)
```

---

## ১-মাত্রিক অ্যারে (1D Array)

### ডিক্লারেশন ও ইনিশিয়ালাইজেশন:

```c
#include <stdio.h>

int main() {
    // পদ্ধতি ১: সাইজ দিয়ে ডিক্লেয়ার, পরে মান দেওয়া
    int marks[5];
    marks[0] = 85;
    marks[1] = 92;
    marks[2] = 78;
    marks[3] = 95;
    marks[4] = 88;
    
    // পদ্ধতি ২: ডিক্লারেশনের সাথে ইনিশিয়ালাইজ
    int numbers[5] = {10, 20, 30, 40, 50};
    
    // পদ্ধতি ৩: সাইজ ছাড়া (কম্পাইলার সাইজ ধরে নেবে)
    int ages[] = {18, 22, 25, 30};  // সাইজ: 4
    
    // পদ্ধতি ৪: আংশিক ইনিশিয়ালাইজ (বাকিগুলো 0)
    int arr[10] = {1, 2, 3};  // বাকি ৭টি 0
    
    // পদ্ধতি ৫: সব 0 দিয়ে ইনিশিয়ালাইজ
    int zeros[100] = {0};
    
    // অ্যারে প্রিন্ট
    printf("নম্বর: ");
    for (int i = 0; i < 5; i++) {
        printf("%d ", marks[i]);
    }
    printf("\n");
    
    // অ্যারের সাইজ বের করা
    int size = sizeof(ages) / sizeof(ages[0]);
    printf("ages অ্যারের সাইজ: %d\n", size);  // 4
    
    return 0;
}
```

### ⚠️ সাধারণ ভুল ও সমস্যা:

```c
#include <stdio.h>

int main() {
    int arr[5] = {10, 20, 30, 40, 50};
    
    // ❌ আউট-অফ-বাউন্ড অ্যাক্সেস (ভয়ংকর বাগ!)
    // printf("%d\n", arr[5]);   // ইনডেক্স 5 নেই! গার্বেজ ভ্যালু!
    // printf("%d\n", arr[-1]);  // ভুল! অনির্দেশ্য আচরণ!
    // arr[10] = 100;           // মেমোরি দুর্নীতি হতে পারে!
    
    // ✅ সঠিক: ০ থেকে (সাইজ-১) পর্যন্ত
    for (int i = 0; i < 5; i++) {
        printf("arr[%d] = %d\n", i, arr[i]);
    }
    
    // ⚠️ অ্যারে অ্যাসাইনমেন্ট সরাসরি করা যায় না
    // int b[5] = arr;  // ❌ ভুল!
    // b = arr;         // ❌ ভুল!
    
    return 0;
}
```

---

## অ্যারে অপারেশন

```c
#include <stdio.h>

int main() {
    int arr[] = {45, 12, 78, 34, 56, 23, 89, 67};
    int size = sizeof(arr) / sizeof(arr[0]);
    
    // যোগফল ও গড়
    int sum = 0;
    for (int i = 0; i < size; i++) {
        sum += arr[i];
    }
    printf("যোগফল: %d\n", sum);
    printf("গড়: %.2f\n", (float)sum / size);
    
    // সর্বোচ্চ ও সর্বনিম্ন
    int max = arr[0], min = arr[0];
    int maxIdx = 0, minIdx = 0;
    for (int i = 1; i < size; i++) {
        if (arr[i] > max) { max = arr[i]; maxIdx = i; }
        if (arr[i] < min) { min = arr[i]; minIdx = i; }
    }
    printf("সর্বোচ্চ: %d (ইনডেক্স: %d)\n", max, maxIdx);
    printf("সর্বনিম্ন: %d (ইনডেক্স: %d)\n", min, minIdx);
    
    // উল্টো করা (Reverse)
    printf("উল্টো: ");
    for (int i = size - 1; i >= 0; i--) {
        printf("%d ", arr[i]);
    }
    printf("\n");
    
    // খোঁজা (Linear Search)
    int target = 34;
    int found = -1;
    for (int i = 0; i < size; i++) {
        if (arr[i] == target) {
            found = i;
            break;
        }
    }
    if (found != -1) {
        printf("%d পাওয়া গেছে ইনডেক্স %d এ\n", target, found);
    } else {
        printf("%d পাওয়া যায়নি\n", target);
    }
    
    return 0;
}
```

---

## বাবল সর্ট (Bubble Sort)

```c
#include <stdio.h>

void bubbleSort(int arr[], int n) {
    for (int i = 0; i < n - 1; i++) {
        for (int j = 0; j < n - i - 1; j++) {
            if (arr[j] > arr[j + 1]) {
                // swap
                int temp = arr[j];
                arr[j] = arr[j + 1];
                arr[j + 1] = temp;
            }
        }
    }
}

void printArray(int arr[], int n) {
    for (int i = 0; i < n; i++) printf("%d ", arr[i]);
    printf("\n");
}

int main() {
    int arr[] = {64, 25, 12, 22, 11};
    int n = sizeof(arr) / sizeof(arr[0]);
    
    printf("সর্ট করার আগে: ");
    printArray(arr, n);
    
    bubbleSort(arr, n);
    
    printf("সর্ট করার পরে: ");
    printArray(arr, n);
    
    return 0;
}
```

---

## ২-মাত্রিক অ্যারে (2D Array — ম্যাট্রিক্স)

```c
#include <stdio.h>

int main() {
    // ২ সারি, ৩ কলাম
    int matrix[2][3] = {
        {1, 2, 3},
        {4, 5, 6}
    };
    
    /*
     * চিত্র:
     *          কলাম০  কলাম১  কলাম২
     * সারি০:    1      2      3
     * সারি১:    4      5      6
     */
    
    // প্রিন্ট
    printf("ম্যাট্রিক্স:\n");
    for (int i = 0; i < 2; i++) {
        for (int j = 0; j < 3; j++) {
            printf("%4d", matrix[i][j]);
        }
        printf("\n");
    }
    
    // ম্যাট্রিক্স যোগ
    int A[2][2] = {{1, 2}, {3, 4}};
    int B[2][2] = {{5, 6}, {7, 8}};
    int C[2][2];
    
    printf("\nম্যাট্রিক্স যোগফল:\n");
    for (int i = 0; i < 2; i++) {
        for (int j = 0; j < 2; j++) {
            C[i][j] = A[i][j] + B[i][j];
            printf("%4d", C[i][j]);
        }
        printf("\n");
    }
    
    return 0;
}
```

---

## ম্যাট্রিক্স গুণন (Matrix Multiplication)

```c
#include <stdio.h>

int main() {
    int A[2][3] = {{1, 2, 3}, {4, 5, 6}};
    int B[3][2] = {{7, 8}, {9, 10}, {11, 12}};
    int C[2][2] = {0};  // ফলাফল ম্যাট্রিক্স
    
    // A(2×3) × B(3×2) = C(2×2)
    for (int i = 0; i < 2; i++) {
        for (int j = 0; j < 2; j++) {
            for (int k = 0; k < 3; k++) {
                C[i][j] += A[i][k] * B[k][j];
            }
        }
    }
    
    printf("গুণফল ম্যাট্রিক্স:\n");
    for (int i = 0; i < 2; i++) {
        for (int j = 0; j < 2; j++) {
            printf("%4d", C[i][j]);
        }
        printf("\n");
    }
    
    return 0;
}
```

---

## অনুশীলনী

1. একটি অ্যারে সর্ট করুন (সিলেকশন সর্ট দিয়ে)
2. দুটি সর্টেড অ্যারে মার্জ করুন
3. ম্যাট্রিক্সের ট্রান্সপোজ বের করুন
4. একটি অ্যারেতে ডুপ্লিকেট উপাদান খুঁজে বের করুন

---

## পরবর্তী অধ্যায়

➡️ [অধ্যায় ১০: স্ট্রিং](../10-স্ট্রিং/)
