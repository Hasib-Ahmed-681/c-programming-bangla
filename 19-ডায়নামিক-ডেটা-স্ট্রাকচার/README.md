# 📘 অধ্যায় ১৯: ডায়নামিক ডেটা স্ট্রাকচার (Dynamic Data Structures)

## সিঙ্গলি লিংকড লিস্ট (Singly Linked List)

```
head → [10|→] → [20|→] → [30|→] → [40|NULL]
```

```c
#include <stdio.h>
#include <stdlib.h>

// নোড স্ট্রাকচার
typedef struct Node {
    int data;
    struct Node *next;    // পরবর্তী নোডের পয়েন্টার (self-referential)
} Node;

// নতুন নোড তৈরি
Node* createNode(int data) {
    Node *newNode = (Node *)malloc(sizeof(Node));
    if (newNode == NULL) {
        printf("মেমোরি বরাদ্দ ব্যর্থ!\n");
        exit(1);
    }
    newNode->data = data;
    newNode->next = NULL;
    return newNode;
}

// শুরুতে যোগ
void insertFront(Node **head, int data) {
    Node *newNode = createNode(data);
    newNode->next = *head;
    *head = newNode;
}

// শেষে যোগ
void insertEnd(Node **head, int data) {
    Node *newNode = createNode(data);
    if (*head == NULL) {
        *head = newNode;
        return;
    }
    Node *temp = *head;
    while (temp->next != NULL) {
        temp = temp->next;
    }
    temp->next = newNode;
}

// নির্দিষ্ট মান মুছা
void deleteNode(Node **head, int data) {
    if (*head == NULL) return;
    
    // প্রথম নোড মুছতে হলে
    if ((*head)->data == data) {
        Node *temp = *head;
        *head = (*head)->next;
        free(temp);
        return;
    }
    
    Node *current = *head;
    while (current->next != NULL && current->next->data != data) {
        current = current->next;
    }
    
    if (current->next != NULL) {
        Node *temp = current->next;
        current->next = temp->next;
        free(temp);
    }
}

// প্রিন্ট
void printList(Node *head) {
    Node *temp = head;
    while (temp != NULL) {
        printf("[%d] → ", temp->data);
        temp = temp->next;
    }
    printf("NULL\n");
}

// পুরো লিস্ট মুছে ফেলা
void freeList(Node **head) {
    Node *current = *head;
    while (current != NULL) {
        Node *next = current->next;
        free(current);
        current = next;
    }
    *head = NULL;
}

// খোঁজা
Node* search(Node *head, int data) {
    while (head != NULL) {
        if (head->data == data) return head;
        head = head->next;
    }
    return NULL;
}

// উল্টো করা
void reverseList(Node **head) {
    Node *prev = NULL, *current = *head, *next = NULL;
    while (current != NULL) {
        next = current->next;
        current->next = prev;
        prev = current;
        current = next;
    }
    *head = prev;
}

int main() {
    Node *head = NULL;
    
    insertEnd(&head, 10);
    insertEnd(&head, 20);
    insertEnd(&head, 30);
    insertFront(&head, 5);
    
    printf("লিস্ট: ");
    printList(head);       // [5] → [10] → [20] → [30] → NULL
    
    deleteNode(&head, 20);
    printf("20 মুছে: ");
    printList(head);       // [5] → [10] → [30] → NULL
    
    reverseList(&head);
    printf("উল্টো:  ");
    printList(head);       // [30] → [10] → [5] → NULL
    
    Node *found = search(head, 10);
    printf("10 %s\n", found ? "পাওয়া গেছে" : "পাওয়া যায়নি");
    
    freeList(&head);
    return 0;
}
```

---

## স্ট্যাক (Stack — LIFO)

```
Last In, First Out (শেষে ঢুকেছে, আগে বের হবে)

push(10) → push(20) → push(30) → pop()=30 → pop()=20

    ┌────┐
    │ 30 │ ← top (শীর্ষ)
    ├────┤
    │ 20 │
    ├────┤
    │ 10 │
    └────┘
```

```c
#include <stdio.h>
#include <stdlib.h>

#define MAX_SIZE 100

typedef struct {
    int items[MAX_SIZE];
    int top;
} Stack;

void init(Stack *s) {
    s->top = -1;
}

int isEmpty(Stack *s) {
    return s->top == -1;
}

int isFull(Stack *s) {
    return s->top == MAX_SIZE - 1;
}

void push(Stack *s, int item) {
    if (isFull(s)) {
        printf("স্ট্যাক পূর্ণ! (Stack Overflow)\n");
        return;
    }
    s->items[++s->top] = item;
}

int pop(Stack *s) {
    if (isEmpty(s)) {
        printf("স্ট্যাক খালি! (Stack Underflow)\n");
        return -1;
    }
    return s->items[s->top--];
}

int peek(Stack *s) {
    if (isEmpty(s)) return -1;
    return s->items[s->top];
}

int main() {
    Stack s;
    init(&s);
    
    push(&s, 10);
    push(&s, 20);
    push(&s, 30);
    
    printf("শীর্ষ: %d\n", peek(&s));   // 30
    printf("pop: %d\n", pop(&s));       // 30
    printf("pop: %d\n", pop(&s));       // 20
    printf("শীর্ষ: %d\n", peek(&s));   // 10
    
    return 0;
}
```

---

## কিউ (Queue — FIFO)

```
First In, First Out (আগে ঢুকেছে, আগে বের হবে)

enqueue(10) → enqueue(20) → enqueue(30) → dequeue()=10

    সামনে                    পেছনে
    ┌────┬────┬────┐
    │ 10 │ 20 │ 30 │
    └────┴────┴────┘
    ↑ dequeue       ↑ enqueue
```

```c
#include <stdio.h>
#include <stdlib.h>

typedef struct Node {
    int data;
    struct Node *next;
} Node;

typedef struct {
    Node *front;    // সামনে
    Node *rear;     // পেছনে
    int count;
} Queue;

void initQueue(Queue *q) {
    q->front = q->rear = NULL;
    q->count = 0;
}

int isQueueEmpty(Queue *q) {
    return q->front == NULL;
}

void enqueue(Queue *q, int data) {
    Node *newNode = (Node *)malloc(sizeof(Node));
    newNode->data = data;
    newNode->next = NULL;
    
    if (q->rear == NULL) {
        q->front = q->rear = newNode;
    } else {
        q->rear->next = newNode;
        q->rear = newNode;
    }
    q->count++;
}

int dequeue(Queue *q) {
    if (isQueueEmpty(q)) {
        printf("কিউ খালি!\n");
        return -1;
    }
    
    Node *temp = q->front;
    int data = temp->data;
    q->front = q->front->next;
    
    if (q->front == NULL) {
        q->rear = NULL;
    }
    
    free(temp);
    q->count--;
    return data;
}

void printQueue(Queue *q) {
    Node *temp = q->front;
    printf("কিউ: ");
    while (temp) {
        printf("[%d] ", temp->data);
        temp = temp->next;
    }
    printf("(মোট: %d)\n", q->count);
}

void freeQueue(Queue *q) {
    while (!isQueueEmpty(q)) {
        dequeue(q);
    }
}

int main() {
    Queue q;
    initQueue(&q);
    
    enqueue(&q, 10);
    enqueue(&q, 20);
    enqueue(&q, 30);
    printQueue(&q);          // [10] [20] [30]
    
    printf("dequeue: %d\n", dequeue(&q));  // 10
    printQueue(&q);          // [20] [30]
    
    freeQueue(&q);
    return 0;
}
```

---

## বাইনারি সার্চ ট্রি (BST)

```
        50
       /  \
      30    70
     / \   / \
    20  40 60  80
```

```c
#include <stdio.h>
#include <stdlib.h>

typedef struct TreeNode {
    int data;
    struct TreeNode *left;
    struct TreeNode *right;
} TreeNode;

TreeNode* createTreeNode(int data) {
    TreeNode *node = (TreeNode *)malloc(sizeof(TreeNode));
    node->data = data;
    node->left = node->right = NULL;
    return node;
}

// ঢোকানো
TreeNode* insert(TreeNode *root, int data) {
    if (root == NULL) return createTreeNode(data);
    
    if (data < root->data)
        root->left = insert(root->left, data);
    else if (data > root->data)
        root->right = insert(root->right, data);
    
    return root;
}

// ইনঅর্ডার ট্রাভার্সাল (বাম → মূল → ডান) — সর্টেড আউটপুট!
void inorder(TreeNode *root) {
    if (root == NULL) return;
    inorder(root->left);
    printf("%d ", root->data);
    inorder(root->right);
}

// প্রিঅর্ডার (মূল → বাম → ডান)
void preorder(TreeNode *root) {
    if (root == NULL) return;
    printf("%d ", root->data);
    preorder(root->left);
    preorder(root->right);
}

// পোস্টঅর্ডার (বাম → ডান → মূল)
void postorder(TreeNode *root) {
    if (root == NULL) return;
    postorder(root->left);
    postorder(root->right);
    printf("%d ", root->data);
}

// খোঁজা
TreeNode* search(TreeNode *root, int data) {
    if (root == NULL || root->data == data) return root;
    
    if (data < root->data)
        return search(root->left, data);
    return search(root->right, data);
}

// ট্রি মুছে ফেলা
void freeTree(TreeNode *root) {
    if (root == NULL) return;
    freeTree(root->left);
    freeTree(root->right);
    free(root);
}

int main() {
    TreeNode *root = NULL;
    
    root = insert(root, 50);
    insert(root, 30);
    insert(root, 70);
    insert(root, 20);
    insert(root, 40);
    insert(root, 60);
    insert(root, 80);
    
    printf("ইনঅর্ডার:  ");
    inorder(root);         // 20 30 40 50 60 70 80
    printf("\n");
    
    printf("প্রিঅর্ডার:  ");
    preorder(root);        // 50 30 20 40 70 60 80
    printf("\n");
    
    printf("পোস্টঅর্ডার: ");
    postorder(root);       // 20 40 30 60 80 70 50
    printf("\n");
    
    TreeNode *found = search(root, 40);
    printf("\n40 %s\n", found ? "পাওয়া গেছে" : "পাওয়া যায়নি");
    
    freeTree(root);
    return 0;
}
```

---

## হ্যাশ টেবিল (Hash Table)

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#define TABLE_SIZE 10

typedef struct Entry {
    char *key;
    int value;
    struct Entry *next;   // চেইনিং (collision handling)
} Entry;

typedef struct {
    Entry *buckets[TABLE_SIZE];
} HashTable;

// হ্যাশ ফাংশন
unsigned int hash(const char *key) {
    unsigned int h = 0;
    while (*key) {
        h = h * 31 + *key;
        key++;
    }
    return h % TABLE_SIZE;
}

HashTable* createTable() {
    HashTable *table = (HashTable *)calloc(1, sizeof(HashTable));
    return table;
}

void put(HashTable *table, const char *key, int value) {
    unsigned int idx = hash(key);
    
    // বিদ্যমান কী আপডেট
    Entry *entry = table->buckets[idx];
    while (entry) {
        if (strcmp(entry->key, key) == 0) {
            entry->value = value;
            return;
        }
        entry = entry->next;
    }
    
    // নতুন এন্ট্রি
    Entry *newEntry = (Entry *)malloc(sizeof(Entry));
    newEntry->key = strdup(key);
    newEntry->value = value;
    newEntry->next = table->buckets[idx];
    table->buckets[idx] = newEntry;
}

int get(HashTable *table, const char *key, int *value) {
    unsigned int idx = hash(key);
    Entry *entry = table->buckets[idx];
    while (entry) {
        if (strcmp(entry->key, key) == 0) {
            *value = entry->value;
            return 1;  // পাওয়া গেছে
        }
        entry = entry->next;
    }
    return 0;  // পাওয়া যায়নি
}

void freeTable(HashTable *table) {
    for (int i = 0; i < TABLE_SIZE; i++) {
        Entry *entry = table->buckets[i];
        while (entry) {
            Entry *next = entry->next;
            free(entry->key);
            free(entry);
            entry = next;
        }
    }
    free(table);
}

int main() {
    HashTable *table = createTable();
    
    put(table, "age", 25);
    put(table, "height", 170);
    put(table, "weight", 65);
    
    int value;
    if (get(table, "age", &value)) {
        printf("age = %d\n", value);
    }
    if (get(table, "height", &value)) {
        printf("height = %d\n", value);
    }
    
    freeTable(table);
    return 0;
}
```

---

## অনুশীলনী

1. ডাবলি লিংকড লিস্ট তৈরি করুন (prev ও next পয়েন্টার)
2. দুটি স্ট্যাক দিয়ে একটি কিউ তৈরি করুন
3. BST থেকে নোড মুছে ফেলার ফাংশন লিখুন
4. হ্যাশ টেবিল দিয়ে একটি শব্দ গণনাকারী তৈরি করুন

---

## পরবর্তী অধ্যায়

➡️ [অধ্যায় ২০: এরর হ্যান্ডলিং](../20-এরর-হ্যান্ডলিং/)
