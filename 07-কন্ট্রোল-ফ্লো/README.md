# 📘 অধ্যায় ০৭: কন্ট্রোল ফ্লো (Control Flow)

## কন্ট্রোল ফ্লো কী?

কন্ট্রোল ফ্লো বলতে প্রোগ্রামের কোড কোন ক্রমে চলবে তা বোঝায়। শর্ত ও লুপ ব্যবহার করে প্রোগ্রামের গতিপথ নিয়ন্ত্রণ করা হয়।

---

## ১. if স্টেটমেন্ট

```c
#include <stdio.h>

int main() {
    int age = 18;
    
    // সাধারণ if
    if (age >= 18) {
        printf("আপনি ভোট দিতে পারবেন।\n");
    }
    
    // একটি লাইনের জন্য ব্র্যাকেট ঐচ্ছিক (কিন্তু দেওয়া ভালো)
    if (age >= 18)
        printf("প্রাপ্তবয়স্ক\n");
    
    return 0;
}
```

## ২. if-else

```c
#include <stdio.h>

int main() {
    int number = -5;
    
    if (number >= 0) {
        printf("%d ধনাত্মক সংখ্যা\n", number);
    } else {
        printf("%d ঋণাত্মক সংখ্যা\n", number);
    }
    
    // জোড়/বিজোড় চেক
    int num = 7;
    if (num % 2 == 0) {
        printf("%d জোড় সংখ্যা\n", num);
    } else {
        printf("%d বিজোড় সংখ্যা\n", num);
    }
    
    return 0;
}
```

## ৩. if-else if-else (সিঁড়ি/লেডার)

```c
#include <stdio.h>

int main() {
    int marks = 75;
    
    if (marks >= 90) {
        printf("গ্রেড: A+ (চমৎকার!)\n");
    } else if (marks >= 80) {
        printf("গ্রেড: A (অত্যন্ত ভালো)\n");
    } else if (marks >= 70) {
        printf("গ্রেড: B (ভালো)\n");
    } else if (marks >= 60) {
        printf("গ্রেড: C (মোটামুটি)\n");
    } else if (marks >= 50) {
        printf("গ্রেড: D (পাস)\n");
    } else {
        printf("গ্রেড: F (ফেল)\n");
    }
    
    return 0;
}
```

## ৪. নেস্টেড if (Nested if)

```c
#include <stdio.h>

int main() {
    int age = 25;
    int hasLicense = 1;
    int hasInsurance = 1;
    
    if (age >= 18) {
        printf("বয়স যথেষ্ট ✅\n");
        
        if (hasLicense) {
            printf("লাইসেন্স আছে ✅\n");
            
            if (hasInsurance) {
                printf("বীমা আছে ✅\n");
                printf("আপনি গাড়ি চালাতে পারবেন! 🚗\n");
            } else {
                printf("বীমা করুন প্রথমে!\n");
            }
        } else {
            printf("আগে ড্রাইভিং লাইসেন্স পান!\n");
        }
    } else {
        printf("আপনার বয়স ১৮ হয়নি!\n");
    }
    
    return 0;
}
```

---

## ৫. switch স্টেটমেন্ট

একটি ভেরিয়েবলের বিভিন্ন মানের জন্য আলাদা কাজ করতে:

```c
#include <stdio.h>

int main() {
    int day = 3;
    
    switch (day) {
        case 1:
            printf("শনিবার\n");
            break;          // break না দিলে পরের case-ও চলবে!
        case 2:
            printf("রবিবার\n");
            break;
        case 3:
            printf("সোমবার\n");
            break;
        case 4:
            printf("মঙ্গলবার\n");
            break;
        case 5:
            printf("বুধবার\n");
            break;
        case 6:
            printf("বৃহস্পতিবার\n");
            break;
        case 7:
            printf("শুক্রবার\n");
            break;
        default:
            printf("অবৈধ দিন!\n");
            break;
    }
    
    return 0;
}
```

### switch-এ fall-through (break না দিলে):

```c
#include <stdio.h>

int main() {
    char grade = 'B';
    
    switch (grade) {
        case 'A':
            printf("চমৎকার!\n");
            break;
        case 'B':
        case 'C':
            // B এবং C একই কাজ করবে (fall-through)
            printf("ভালো!\n");
            break;
        case 'D':
            printf("পাস!\n");
            break;
        case 'F':
            printf("ফেল!\n");
            break;
        default:
            printf("অবৈধ গ্রেড!\n");
    }
    
    return 0;
}
```

### ক্যালকুলেটর (switch দিয়ে):

```c
#include <stdio.h>

int main() {
    float a, b;
    char op;
    
    printf("সংখ্যা ১: ");
    scanf("%f", &a);
    printf("অপারেটর (+, -, *, /): ");
    scanf(" %c", &op);        // %c এর আগে স্পেস দিন!
    printf("সংখ্যা ২: ");
    scanf("%f", &b);
    
    switch (op) {
        case '+':
            printf("%.2f + %.2f = %.2f\n", a, b, a + b);
            break;
        case '-':
            printf("%.2f - %.2f = %.2f\n", a, b, a - b);
            break;
        case '*':
            printf("%.2f × %.2f = %.2f\n", a, b, a * b);
            break;
        case '/':
            if (b != 0)
                printf("%.2f ÷ %.2f = %.2f\n", a, b, a / b);
            else
                printf("ত্রুটি: শূন্য দিয়ে ভাগ করা যায় না!\n");
            break;
        default:
            printf("অবৈধ অপারেটর!\n");
    }
    
    return 0;
}
```

---

## ৬. for লুপ

নির্দিষ্ট সংখ্যকবার কোড পুনরাবৃত্তি করতে:

```c
#include <stdio.h>

int main() {
    // ১ থেকে ১০ পর্যন্ত প্রিন্ট
    printf("=== ১ থেকে ১০ ===\n");
    for (int i = 1; i <= 10; i++) {
        printf("%d ", i);
    }
    printf("\n");
    
    // নামতা (গুণের ছক)
    int num = 5;
    printf("\n=== %d এর নামতা ===\n", num);
    for (int i = 1; i <= 10; i++) {
        printf("%d × %d = %d\n", num, i, num * i);
    }
    
    // উল্টো গণনা
    printf("\n=== উল্টো গণনা ===\n");
    for (int i = 10; i >= 1; i--) {
        printf("%d ", i);
    }
    printf("\nযাত্রা শুরু! 🚀\n");
    
    // জোড় সংখ্যা
    printf("\n=== জোড় সংখ্যা (১-২০) ===\n");
    for (int i = 2; i <= 20; i += 2) {
        printf("%d ", i);
    }
    printf("\n");
    
    return 0;
}
```

### নেস্টেড for লুপ:

```c
#include <stdio.h>

int main() {
    // তারকা প্যাটার্ন
    printf("=== তারকা প্যাটার্ন ===\n");
    for (int i = 1; i <= 5; i++) {
        for (int j = 1; j <= i; j++) {
            printf("* ");
        }
        printf("\n");
    }
    /*
    আউটপুট:
    *
    * *
    * * *
    * * * *
    * * * * *
    */
    
    // গুণের ছক (টেবিল)
    printf("\n=== গুণের ছক ===\n");
    printf("   ");
    for (int j = 1; j <= 5; j++) printf("%4d", j);
    printf("\n   --------------------\n");
    
    for (int i = 1; i <= 5; i++) {
        printf("%2d |", i);
        for (int j = 1; j <= 5; j++) {
            printf("%4d", i * j);
        }
        printf("\n");
    }
    
    return 0;
}
```

---

## ৭. while লুপ

শর্ত সত্য থাকা পর্যন্ত চলতে থাকে:

```c
#include <stdio.h>

int main() {
    // ১ থেকে ১০ পর্যন্ত যোগফল
    int sum = 0, i = 1;
    while (i <= 10) {
        sum += i;
        i++;
    }
    printf("১ থেকে ১০ এর যোগফল: %d\n", sum);  // 55
    
    // সংখ্যার অঙ্কগুলো উল্টো ক্রমে
    int num = 12345;
    printf("উল্টো: ");
    while (num > 0) {
        printf("%d", num % 10);  // শেষ অঙ্ক
        num /= 10;               // শেষ অঙ্ক বাদ
    }
    printf("\n");  // আউটপুট: 54321
    
    // ব্যবহারকারীর ইনপুট পর্যন্ত
    int input;
    printf("\nসংখ্যা দিন (০ দিলে বন্ধ হবে):\n");
    scanf("%d", &input);
    while (input != 0) {
        printf("আপনি দিয়েছেন: %d\n", input);
        scanf("%d", &input);
    }
    printf("প্রোগ্রাম শেষ!\n");
    
    return 0;
}
```

---

## ৮. do-while লুপ

অন্তত একবার চলবে, তারপর শর্ত চেক করবে:

```c
#include <stdio.h>

int main() {
    // while vs do-while পার্থক্য
    int x = 100;
    
    // while: শর্ত মিথ্যা হলে একবারও চলবে না
    while (x < 10) {
        printf("while: %d\n", x);  // প্রিন্ট হবে না!
        x++;
    }
    
    // do-while: শর্ত মিথ্যা হলেও অন্তত একবার চলবে
    x = 100;
    do {
        printf("do-while: %d\n", x);  // প্রিন্ট হবে!
        x++;
    } while (x < 10);
    
    // মেনু সিস্টেম (do-while এর সেরা ব্যবহার)
    int choice;
    do {
        printf("\n=== মেনু ===\n");
        printf("1. যোগ\n");
        printf("2. বিয়োগ\n");
        printf("3. প্রস্থান\n");
        printf("পছন্দ করুন: ");
        scanf("%d", &choice);
        
        switch (choice) {
            case 1: printf("যোগের কাজ...\n"); break;
            case 2: printf("বিয়োগের কাজ...\n"); break;
            case 3: printf("বিদায়!\n"); break;
            default: printf("ভুল পছন্দ!\n");
        }
    } while (choice != 3);
    
    return 0;
}
```

---

## ৯. break ও continue

### break — লুপ থেকে বের হওয়া:
```c
#include <stdio.h>

int main() {
    // প্রথম ৫ এর গুণিতক খুঁজুন
    for (int i = 1; i <= 100; i++) {
        if (i % 5 == 0) {
            printf("প্রথম ৫ এর গুণিতক: %d\n", i);  // 5
            break;  // লুপ থেকে বের
        }
    }
    
    return 0;
}
```

### continue — পরবর্তী ইটারেশনে যাওয়া:
```c
#include <stdio.h>

int main() {
    // ৩ এর গুণিতক বাদে ১-২০ প্রিন্ট
    printf("৩ এর গুণিতক বাদে: ");
    for (int i = 1; i <= 20; i++) {
        if (i % 3 == 0) {
            continue;  // এই ইটারেশন স্কিপ
        }
        printf("%d ", i);
    }
    printf("\n");
    
    return 0;
}
```

---

## ১০. goto স্টেটমেন্ট (ব্যবহার সুপারিশ করা হয় না)

```c
#include <stdio.h>

int main() {
    int num;
    
    input:  // লেবেল
    printf("একটি ধনাত্মক সংখ্যা দিন: ");
    scanf("%d", &num);
    
    if (num <= 0) {
        printf("ভুল! ধনাত্মক সংখ্যা দিন!\n");
        goto input;  // input লেবেলে ফিরে যাও
    }
    
    printf("আপনি দিয়েছেন: %d\n", num);
    
    return 0;
}
```

> ⚠️ `goto` ব্যবহার এড়িয়ে চলুন! এটি "স্প্যাগেটি কোড" তৈরি করে। লুপ ও ফাংশন দিয়ে একই কাজ করা যায়।

---

## সম্পূর্ণ উদাহরণ: সংখ্যা অনুমান খেলা

```c
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

int main() {
    srand(time(0));                     // র‍্যান্ডম সিড
    int secret = rand() % 100 + 1;     // ১-১০০ এর মধ্যে র‍্যান্ডম সংখ্যা
    int guess, attempts = 0;
    
    printf("=== সংখ্যা অনুমান খেলা ===\n");
    printf("১ থেকে ১০০ এর মধ্যে একটি সংখ্যা ভেবেছি।\n\n");
    
    do {
        printf("আপনার অনুমান: ");
        scanf("%d", &guess);
        attempts++;
        
        if (guess > secret) {
            printf("খুব বড়! ⬇️\n");
        } else if (guess < secret) {
            printf("খুব ছোট! ⬆️\n");
        } else {
            printf("\n🎉 সঠিক! সংখ্যাটি ছিল %d\n", secret);
            printf("আপনার চেষ্টা সংখ্যা: %d\n", attempts);
            
            if (attempts <= 5) {
                printf("অসাধারণ! 🌟\n");
            } else if (attempts <= 10) {
                printf("ভালো! 👍\n");
            } else {
                printf("আরো অনুশীলন করুন! 💪\n");
            }
        }
    } while (guess != secret);
    
    return 0;
}
```

---

## অনুশীলনী

1. ফিবোনাচ্চি সিরিজ প্রিন্ট করুন (for লুপ দিয়ে)
2. একটি সংখ্যা পালিন্ড্রোম কিনা চেক করুন (while লুপ দিয়ে)
3. নক্ষত্র দিয়ে পিরামিড প্যাটার্ন তৈরি করুন (নেস্টেড লুপ)
4. একটি সংখ্যা মৌলিক (prime) কিনা চেক করুন

---

## পরবর্তী অধ্যায়

➡️ [অধ্যায় ০৮: ফাংশন](../08-ফাংশন/)
