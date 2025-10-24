# 📦 Run-Length File Compression – C++

This project implements a **Run-Length Encoding (RLE)** algorithm in C++ to compress and decompress files. The program allows users to compress a `.docx` file into a smaller size and then decompress it back to its original form.

---

## 🌟 Features

* **File Compression** using Run-Length Encoding (RLE).
* **File Decompression** to restore the original file.
* **Binary-safe** operations – works with `.docx` and other binary files.
* Menu-driven interface for **ease of use**.
* Simple **C++ implementation** for learning compression techniques.

---

## 🛠️ Technologies Used

* **C++** – Programming language.
* **File I/O** – `fstream` for reading/writing files in binary mode.
* **Vectors** – Dynamic arrays to handle file data.

---

## 📂 Project Structure

```
Encryption_Algorithm/
│
├── compression algo.cpp       # Main C++ program
├── compression algo.sln       # Visual Studio Solution
├── compression algo.vcxproj   # Visual Studio Project File
├── compression algo.vcxproj.filters
├── compression algo.vcxproj.user
├── compression.docx           # Original file for testing
├── Compressed.txt             # Output compressed file
└── DeCompressed.docx          # Decompressed file output
```

---

## 🚀 How to Run

1. **Open the project** in your C++ IDE (e.g., Visual Studio) or compile via terminal.

2. **Compile**:

```bash
g++ -o compression "compression algo.cpp"
```

3. **Run** the program:

```bash
./compression
```

4. **Menu Options**:

   * `1` → Compress File (`compression.docx` → `Compressed.txt`)
   * `2` → Decompress File (`Compressed.txt` → `DeCompressed.docx`)
   * `3` → Exit

5. Ensure the input file `compression.docx` is in the **same directory** as the program.

---

## 🎯 Outcome

* Original file `compression.docx` is **compressed** into `Compressed.txt`.
* Compressed file can be **decompressed** back into `DeCompressed.docx`.
* Helps understand **basic file compression techniques** and **binary file handling** in C++.

---

## 📌 Skills Highlighted

**C++ · File Handling · Binary Operations · Run-Length Encoding (RLE) · Algorithm Design**
