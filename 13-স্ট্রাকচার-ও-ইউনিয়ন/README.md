# 📘 অধ্যায় ১৩: স্ট্রাকচার ও ইউনিয়ন (Structures & Unions)

## স্ট্রাকচার কী?

স্ট্রাকচার হলো **বিভিন্ন ডেটা টাইপের ভেরিয়েবল একটি গ্রুপে রাখার উপায়**। যেমন একজন ছাত্রের নাম (char[]), রোল (int), নম্বর (float) একসাথে রাখা।

```c
#include <stdio.h>
#include <string.h>

// স্ট্রাকচার সংজ্ঞা
struct Student {
    char name[50];
    int roll;
    float marks;
    char grade;
};

int main() {
    // স্ট্রাকচার ভেরিয়েবল তৈরি ও ইনিশিয়ালাইজ
    struct Student s1 = {"রাহুল", 101, 85.5, 'A'};
    
    // মান অ্যাক্সেস: ডট (.) অপারেটর
    printf("নাম: %s\n", s1.name);
    printf("রোল: %d\n", s1.roll);
    printf("নম্বর: %.1f\n", s1.marks);
    printf("গ্রেড: %c\n", s1.grade);
    
    // মান পরিবর্তন
    s1.marks = 90.0;
    strcpy(s1.name, "রবি");     // স্ট্রিং কপি করতে হয়
    printf("\nপরিবর্তনের পরে: %s, %.1f\n", s1.name, s1.marks);
    
    return 0;
}
```

---

## typedef দিয়ে সহজ নামকরণ

```c
#include <stdio.h>

// typedef ব্যবহারে প্রতিবার "struct" লিখতে হয় না
typedef struct {
    char name[50];
    int age;
    float salary;
} Employee;

int main() {
    Employee emp1 = {"করিম", 30, 50000.0};  // struct লিখতে হলো না
    Employee emp2 = {"রহিম", 25, 35000.0};
    
    printf("%s, বয়স: %d, বেতন: %.0f\n", emp1.name, emp1.age, emp1.salary);
    printf("%s, বয়স: %d, বেতন: %.0f\n", emp2.name, emp2.age, emp2.salary);
    
    return 0;
}
```

---

## স্ট্রাকচার অ্যারে

```c
#include <stdio.h>

typedef struct {
    char name[30];
    int roll;
    float marks;
} Student;

int main() {
    Student students[3] = {
        {"আসিফ", 1, 85.5},
        {"নিলা", 2, 92.0},
        {"সুমন", 3, 78.0}
    };
    
    // সব ছাত্রের তথ্য
    printf("%-10s %-5s %-8s\n", "নাম", "রোল", "নম্বর");
    printf("────────────────────────\n");
    for (int i = 0; i < 3; i++) {
        printf("%-10s %-5d %-8.1f\n", 
               students[i].name, students[i].roll, students[i].marks);
    }
    
    // সর্বোচ্চ নম্বর খোঁজা
    int topIdx = 0;
    for (int i = 1; i < 3; i++) {
        if (students[i].marks > students[topIdx].marks) {
            topIdx = i;
        }
    }
    printf("\nসর্বোচ্চ: %s (%.1f)\n", 
           students[topIdx].name, students[topIdx].marks);
    
    return 0;
}
```

---

## পয়েন্টার ও স্ট্রাকচার

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

typedef struct {
    char name[50];
    int age;
} Person;

void printPerson(const Person *p) {
    // অ্যারো (->) অপারেটর: পয়েন্টার দিয়ে মেম্বার অ্যাক্সেস
    printf("নাম: %s, বয়স: %d\n", p->name, p->age);
    // p->name এবং (*p).name একই
}

void birthday(Person *p) {
    p->age++;     // বয়স ১ বাড়াও
}

int main() {
    Person p1 = {"করিম", 25};
    Person *ptr = &p1;
    
    // দুটি উপায়ে অ্যাক্সেস:
    printf("ডট:    %s\n", p1.name);
    printf("অ্যারো: %s\n", ptr->name);    // পয়েন্টারের জন্য ->
    printf("বিকল্প: %s\n", (*ptr).name);  // এটিও কাজ করে
    
    printPerson(&p1);
    birthday(&p1);
    printf("জন্মদিনের পরে বয়স: %d\n", p1.age);
    
    // ডায়নামিক স্ট্রাকচার
    Person *dynamic = (Person *)malloc(sizeof(Person));
    strcpy(dynamic->name, "সুমি");
    dynamic->age = 22;
    printPerson(dynamic);
    
    free(dynamic);
    
    return 0;
}
```

---

## নেস্টেড স্ট্রাকচার

```c
#include <stdio.h>

typedef struct {
    int day, month, year;
} Date;

typedef struct {
    char street[100];
    char city[50];
    int zipCode;
} Address;

typedef struct {
    char name[50];
    Date birthDate;       // নেস্টেড স্ট্রাকচার
    Address address;      // নেস্টেড স্ট্রাকচার
} Person;

int main() {
    Person p = {
        "রাহুল",
        {15, 8, 1998},
        {"মিরপুর রোড", "ঢাকা", 1216}
    };
    
    printf("নাম: %s\n", p.name);
    printf("জন্ম: %02d/%02d/%d\n", 
           p.birthDate.day, p.birthDate.month, p.birthDate.year);
    printf("ঠিকানা: %s, %s - %d\n", 
           p.address.street, p.address.city, p.address.zipCode);
    
    return 0;
}
```

---

## ইউনিয়ন (Union)

ইউনিয়ন স্ট্রাকচারের মতো, কিন্তু **সব মেম্বার একই মেমোরি শেয়ার করে**। একসাথে শুধু একটি মেম্বার ব্যবহার করা যায়।

```c
#include <stdio.h>

union Data {
    int i;
    float f;
    char c;
};

typedef struct {
    int i;
    float f;
    char c;
} DataStruct;

int main() {
    union Data d;
    
    // ইউনিয়নের সাইজ = সবচেয়ে বড় মেম্বারের সাইজ
    printf("union সাইজ:  %zu বাইট\n", sizeof(union Data));    // 4
    printf("struct সাইজ: %zu বাইট\n", sizeof(DataStruct));     // 12
    
    // ⚠️ শেষে অ্যাসাইন করা মানটিই বৈধ
    d.i = 42;
    printf("\nd.i = %d\n", d.i);    // ✅ 42
    
    d.f = 3.14;
    printf("d.f = %f\n", d.f);     // ✅ 3.14
    printf("d.i = %d\n", d.i);     // ❌ গার্বেজ! (মেমোরি ওভারল্যাপ)
    
    d.c = 'A';
    printf("d.c = %c\n", d.c);     // ✅ A
    
    return 0;
}
```

```
স্ট্রাকচার মেমোরি:                 ইউনিয়ন মেমোরি:
┌────────┐                         ┌────────┐
│ int i  │ ← ৪ বাইট               │        │
├────────┤                         │একই ৪   │ ← i, f, c সব একই জায়গায়!
│ float f│ ← ৪ বাইট               │বাইটে   │
├────────┤                         │সব আছে  │
│ char c │ ← ১ বাইট + প্যাডিং     │        │
└────────┘ মোট: ১২ বাইট            └────────┘ মোট: ৪ বাইট
```

---

## বিট ফিল্ড (Bit Fields)

```c
#include <stdio.h>

// বিট ফিল্ড: মেমোরি বাঁচাতে নির্দিষ্ট বিট ব্যবহার
typedef struct {
    unsigned int isActive : 1;   // ১ বিট (0 বা 1)
    unsigned int role : 3;       // ৩ বিট (0-7)
    unsigned int age : 7;        // ৭ বিট (0-127)
    unsigned int floor : 5;      // ৫ বিট (0-31)
} CompactUser;

int main() {
    printf("CompactUser সাইজ: %zu বাইট\n", sizeof(CompactUser));  // ৪ বাইট!
    
    CompactUser user;
    user.isActive = 1;
    user.role = 5;
    user.age = 25;
    user.floor = 10;
    
    printf("সক্রিয়: %d\n", user.isActive);
    printf("ভূমিকা: %d\n", user.role);
    printf("বয়স: %d\n", user.age);
    printf("তলা: %d\n", user.floor);
    
    return 0;
}
```

---

## enum সহ স্ট্রাকচার

```c
#include <stdio.h>

typedef enum {
    CIRCLE,
    RECTANGLE,
    TRIANGLE
} ShapeType;

typedef struct {
    ShapeType type;
    union {
        struct { float radius; } circle;
        struct { float width, height; } rectangle;
        struct { float base, height; } triangle;
    };
} Shape;

float area(Shape s) {
    switch (s.type) {
        case CIRCLE:
            return 3.14159 * s.circle.radius * s.circle.radius;
        case RECTANGLE:
            return s.rectangle.width * s.rectangle.height;
        case TRIANGLE:
            return 0.5 * s.triangle.base * s.triangle.height;
        default:
            return 0;
    }
}

int main() {
    Shape s1 = {.type = CIRCLE, .circle = {.radius = 5.0}};
    Shape s2 = {.type = RECTANGLE, .rectangle = {.width = 4, .height = 6}};
    
    printf("বৃত্তের ক্ষেত্রফল: %.2f\n", area(s1));
    printf("আয়তক্ষেত্রের ক্ষেত্রফল: %.2f\n", area(s2));
    
    return 0;
}
```

---

## অনুশীলনী

1. একটি Book স্ট্রাকচার তৈরি করুন (নাম, লেখক, দাম, পৃষ্ঠা) এবং ৫টি বইয়ের তথ্য রাখুন
2. linked list-এর জন্য self-referential স্ট্রাকচার তৈরি করুন
3. union ব্যবহার করে একটি ক্যালকুলেটর তৈরি করুন যা int বা float হ্যান্ডেল করে
4. নেস্টেড স্ট্রাকচার দিয়ে একটি ছাত্র ম্যানেজমেন্ট সিস্টেম তৈরি করুন

---

## পরবর্তী অধ্যায়

➡️ [অধ্যায় ১৪: ফাইল ইনপুট/আউটপুট](../14-ফাইল-ইনপুট-আউটপুট/)
