# BÀI 4: Phân tích & Lựa chọn (Prompt học kiến thức kỹ thuật nâng cao)

## Đáp án lựa chọn

**Phương án B**

---

# Phân tích lý do lựa chọn

## 1. Phương án B hỗ trợ học kiến thức nâng cao một cách có hệ thống

Mục tiêu của đề bài không phải chỉ là:

* Viết được code AOP.
* Chạy được chương trình.

Mà còn phải:

* Hiểu bản chất của AOP.
* Hiểu khi nào nên sử dụng.
* Biết sự khác biệt giữa AOP và OOP.
* Biết áp dụng vào dự án thực tế.

Prompt B đáp ứng đầy đủ các mục tiêu trên.

---

## 2. Áp dụng nguyên tắc Level-based Explanation

Một trong những khó khăn lớn nhất khi học Spring AOP là các khái niệm:

* Aspect
* Advice
* Pointcut
* Join Point

rất trừu tượng đối với người mới.

Prompt B yêu cầu:

### Cấp độ 1

Giải thích bằng ví dụ đời sống thực tế.

Ví dụ:

* Trạm kiểm soát giao thông.
* Camera filter.
* Máy quét an ninh sân bay.

Người học dễ hình dung hơn.

---

### Cấp độ 2

Giải thích bằng ngôn ngữ kỹ thuật.

Ví dụ:

```text
Aspect
JoinPoint
Pointcut
Advice
```

Điều này giúp chuyển từ tư duy trực quan sang tư duy kỹ thuật.

---

## 3. Áp dụng Comparative Analysis

Prompt B yêu cầu:

> So sánh AOP và OOP.

Đây là phương pháp học rất hiệu quả.

Người học hiểu:

### OOP

Tập trung vào:

```text
Class
Object
Inheritance
Encapsulation
```

---

### AOP

Tập trung vào:

```text
Cross-cutting Concerns
```

Ví dụ:

* Logging
* Security
* Transaction
* Monitoring

Nhờ đó người học hiểu rõ lý do AOP ra đời.

---

## 4. Có ví dụ thực tiễn

Prompt B yêu cầu:

> Cung cấp ví dụ Spring Boot sử dụng @Aspect và @Before / @After

Điều này giúp:

* Liên hệ lý thuyết với thực hành.
* Áp dụng được ngay trong dự án.

---

## 5. Đầy đủ 5 thành phần Prompt

### Vai trò (Role)

```text
System Architect giàu kinh nghiệm sư phạm
```

---

### Mục tiêu (Goal)

```text
Học hiểu Spring AOP
```

---

### Ngữ cảnh (Context)

```text
Người học đang tìm hiểu Aspect-Oriented Programming
```

---

### Ràng buộc (Constraints)

```text
Giải thích 2 cấp độ
So sánh AOP và OOP
Có ví dụ thực tế
```

---

### Định dạng (Format)

```text
Phần 1
Phần 2
Phần 3
```

Rõ ràng và dễ tiếp thu.

---

## Kết luận

Phương án B là lựa chọn tối ưu nhất vì:

* Giải thích theo nhiều cấp độ.
* Có so sánh khái niệm.
* Có ví dụ thực tế.
* Giúp học hiểu bản chất thay vì chỉ sao chép code.

---

# Phân tích các phương án còn lại

## Phương án A

### Nội dung

> Giải thích Spring AOP là gì và viết cho tôi một ví dụ ghi log bằng Spring AOP.

### Nhược điểm

#### Quá chung chung

Không yêu cầu:

* Giải thích theo cấp độ.
* So sánh với OOP.
* Phân tích khái niệm.

---

#### Dễ dẫn tới học vẹt

AI thường sẽ:

1. Định nghĩa AOP.
2. Viết code.

Người học có thể chạy được nhưng chưa hiểu bản chất.

---

### Kết luận

Phương án A phù hợp để tham khảo nhanh nhưng chưa tối ưu cho việc học kiến thức nâng cao.

---

## Phương án C

### Nội dung

> Hãy viết một class Aspect trong Spring Boot để ghi log khi chạy ứng dụng. Giải thích cách cấu hình trong file pom.xml.

### Nhược điểm

#### Chỉ tập trung vào triển khai

Prompt chủ yếu yêu cầu:

* Code.
* Cấu hình.

Không yêu cầu:

* Giải thích lý thuyết.
* So sánh khái niệm.
* Phân tích bản chất.

---

#### Không hỗ trợ học chuyên sâu

Người học có thể biết:

```java
@Aspect
@Before
@After
```

nhưng vẫn không hiểu:

* Aspect là gì?
* Pointcut là gì?
* Khi nào nên dùng AOP?

---

### Kết luận

Phương án C phù hợp khi đã biết AOP và chỉ cần triển khai, không phù hợp cho mục tiêu học tập.

---

# So sánh AOP và OOP

| Tiêu chí             | OOP                             | AOP                            |
| -------------------- | ------------------------------- | ------------------------------ |
| Mục tiêu             | Tổ chức mã nguồn theo đối tượng | Tách các chức năng dùng chung  |
| Đơn vị chính         | Class, Object                   | Aspect                         |
| Giải quyết           | Logic nghiệp vụ                 | Cross-cutting Concerns         |
| Ví dụ                | UserService, ProductService     | Logging, Security, Transaction |
| Khả năng tái sử dụng | Trung bình                      | Cao                            |

---

# Mã nguồn Java ví dụ Aspect ghi log

```java
package com.example.aop;

import org.aspectj.lang.JoinPoint;
import org.aspectj.lang.annotation.Aspect;
import org.aspectj.lang.annotation.Before;
import org.aspectj.lang.annotation.After;
import org.springframework.stereotype.Component;

@Aspect
@Component
public class LoggingAspect {

    @Before("execution(* com.example.service.*.*(..))")
    public void logBefore(JoinPoint joinPoint) {

        System.out.println(
            "[BEFORE] Đang gọi phương thức: "
            + joinPoint.getSignature().getName()
        );
    }

    @After("execution(* com.example.service.*.*(..))")
    public void logAfter(JoinPoint joinPoint) {

        System.out.println(
            "[AFTER] Hoàn thành phương thức: "
            + joinPoint.getSignature().getName()
        );
    }
}
```

---

# Giải thích ví dụ

### @Aspect

Đánh dấu đây là một Aspect.

```java
@Aspect
```

---

### @Before

Thực thi trước khi phương thức Service chạy.

```java
@Before("execution(* com.example.service.*.*(..))")
```

---

### @After

Thực thi sau khi phương thức kết thúc.

```java
@After("execution(* com.example.service.*.*(..))")
```

---

### JoinPoint

Cho phép truy cập thông tin phương thức đang được gọi.

Ví dụ:

```java
joinPoint.getSignature().getName()
```

trả về tên phương thức.

---

# Ví dụ thực tế

Giả sử có Service:

```java
@Service
public class UserService {

    public void createUser() {
        System.out.println("Create User");
    }
}
```

Khi gọi:

```java
userService.createUser();
```

Kết quả log:

```text
[BEFORE] Đang gọi phương thức: createUser
Create User
[AFTER] Hoàn thành phương thức: createUser
```

Nhờ AOP, chúng ta không cần viết log thủ công trong từng Service.

---

# Kết luận cuối cùng

**Đáp án đúng: B**

Vì đây là phương án duy nhất kết hợp đầy đủ:

* Level-based Explanation.
* Comparative Analysis.
* Practical Examples.

Giúp người học vừa hiểu bản chất Spring AOP, vừa biết cách áp dụng vào dự án Spring Boot thực tế.
