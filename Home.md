# Welcome to the PDFxTMD Wiki!

## Quick Start

### 0. Requirements
1. Install g++:
   ```bash
   sudo apt install g++
   ```
2. Install GSL (GNU Scientific Library) development files:
   ```bash
   sudo apt install libgsl-dev
   ```

### 1. Download the Release
Download the `.deb` file (limited to Ubuntu or Ubuntu-based OS) from the [Releases](https://github.com/your-repo/releases) section of GitHub. For example, download the current release: `PDFxTMDLib-0.1.1-Linux.deb`.

### 2. Install the Library
Install the downloaded file using the following command (replace the filename with the latest release):
```bash
sudo dpkg -i PDFxTMDLib-0.1.1-Linux.deb
```

### 3. Write Your Program
Create a `main.cpp` file with the following code:

```cpp
#include <iostream>
#include <PDFxTMDLib/Factory.h>

int main()
{
    using namespace PDFxTMD;
    GenericCPDFFactory cPDF;
    auto CJ12min = cPDF.mkCPDF("CJ12min", 0);
    double x = 0.01;
    double mu2 = 100;
    std::cout << CJ12min.pdf(PartonFlavor::u, x, mu2) << std::endl;

    return 0;
}
```

### 4. Compile Your Program
Compile the program using the following command:
```bash
g++ main.cpp -I/usr/include/PDFxTMDLib -lPDFxTMDLib -o test.out
```

### 5. Execute Your Program
Run the compiled program:
```bash
./test.out
```

### 6. Verify PDF Set Availability
If the specified PDF set (e.g., `CJ12min`) is available in the environment paths defined by `PDFxTMD_PATH`, the program will output the results directly. 

If the PDF set is not found, the program will guide you through:
1. Downloading the required PDF set.
2. Decompressing it to your desired location.

After setup, your program will calculate the results as expected!