# The basics
## 1.1 Introduction
- Giới thiệu các nền tảng cơ bản.

## 1.2 Programs

- C++ is a **compiled language** (ngôn ngữ cần được biên dịch trước khi chạy).
    ![i](img/image.png)

- Compiler là chương trình dịch source code C++ thành mã máy hoặc mã trung gian dạng object file.

- Linker là chương trình nối các object files lại với nhau.
- Executable program là file cuối cùng có thể chạy được.

- Core language features (`char`, `int`, `for`, `while`, etc).
- Standard-library components (`vector`, `map`, `<<`, `getline()`)

### 1.2.1 Hello World!
1. Chương trình C++ bắt đầu chạy từ main().
2. #include <iostream> giúp dùng std::cout.
3. std::cout dùng để in ra màn hình.
4. \n là xuống dòng.
5. Function là một khối code có tên, có thể gọi lại nhiều lần.
6. void nghĩa là function không trả về giá trị.

```c++
#include <iostream>

int main()
{
    std::cout << "Hello, World!\n";
}
```

## 1.3 Functions

- **Function overloading**: Nếu có hai function cùng tên nhưng khác kiểu argument, compiler sẽ chọn function phù hợp nhất cho mỗi lần gọi.
- Nhưng nếu compiler không biết nên chọn phiên bản nào, lời gọi sẽ bị xem là ambiguous và gây lỗi.

## 1.4 Types, Variables, and Arithmetic

![](img\1.jpg)
![alt text](img/image1.png)
![alt text](img/image2.png)
![alt text](img/image3.png)