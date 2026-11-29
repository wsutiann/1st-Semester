## Struct and Pointer

### 1. Source Code
```cpp
#include <iostream>
#include <cstdio>
using namespace std;

struct bunga {
    int nkelopak;
    int nwarna;
};

bunga* sunflo;

int main() {
    sunflo = (bunga*)malloc(sizeof(int));
    (*sunflo).nkelopak = 34;
    sunflo->nwarna = 1;

    cout << "Jumlah kelopak = " << sunflo->nkelopak << " dengan " << sunflo->nwarna << " jumlah warna.";

    return 0;
}
```

---

### 2. Logic & Workflow

---

### 3. Key Syntax & Components

---

### 4. How to Run

---

### 5. Program Output
