# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Phát hiện lỗi logic lặp)

## 1. Phân tích lý do Prompt thô dễ bỏ sót lỗi

Prompt:

```text
Mã này bị lỗi gì?
```

Prompt trên quá chung chung và không cung cấp ngữ cảnh kiểm thử cụ thể. Do đoạn mã hoàn toàn đúng cú pháp, biên dịch thành công và không phát sinh lỗi runtime ngay lập tức, AI có xu hướng chỉ kiểm tra lỗi cú pháp hoặc các lỗi lập trình phổ biến mà bỏ qua việc mô phỏng luồng thực thi thực tế.

Ngoài ra, prompt không yêu cầu AI phân tích bằng dữ liệu đầu vào cụ thể nên AI có thể không nhận ra lỗi logic nằm ở vòng lặp bên trong:

```java
for (int j = i; j < arr.length; j++)
```

Khi `j = i`, chương trình sẽ so sánh:

```java
arr[i] == arr[i]
```

Biểu thức này luôn đúng nên hàm luôn trả về phần tử đầu tiên của mảng ngay ở lần lặp đầu tiên, kể cả khi mảng không chứa phần tử trùng lặp.

Ví dụ:

```java
int[] arr = {1, 2, 3, 4};
```

Kết quả mong muốn:

```text
null
```

Kết quả thực tế:

```text
1
```

Do đó, prompt cần yêu cầu AI đóng vai trò kiểm toán mã nguồn (Code Auditor), thực hiện kiểm thử bằng dữ liệu cụ thể và phân tích lỗi logic thay vì chỉ kiểm tra khả năng biên dịch.

---

## 2. Prompt tối ưu mới

```text
Bạn hãy đóng vai trò là một Code Auditor chuyên kiểm tra lỗi logic và hiệu năng trong Java.

Hãy phân tích đoạn mã dưới đây bằng cách mô phỏng từng bước thực thi với bộ dữ liệu kiểm thử:

int[] arr = {1, 2, 3, 4};

Yêu cầu:

1. Xác định kết quả thực tế mà chương trình trả về.
2. So sánh với kết quả mong muốn.
3. Giải thích chính xác nguyên nhân gây ra lỗi logic.
4. Đánh giá độ phức tạp thuật toán hiện tại.
5. Refactor lại chương trình sử dụng HashSet để:
   - Tìm phần tử trùng lặp đầu tiên.
   - Giảm độ phức tạp từ O(N²) xuống O(N).
   - Giữ nguyên kiểu dữ liệu đầu vào và đầu ra.
6. Trả về mã nguồn Java hoàn chỉnh kèm giải thích ngắn gọn.

Mã nguồn cần kiểm tra:

public class DuplicateFinder {

    public static Integer findDuplicate(int[] arr) {

        for (int i = 0; i < arr.length; i++) {

            for (int j = i; j < arr.length; j++) {

                if (arr[i] == arr[j]) {

                    return arr[i];

                }

            }

        }

        return null;

    }

}
```

---

## 3. Mã nguồn Java đã sửa hoàn chỉnh sử dụng HashSet

```java
import java.util.HashSet;
import java.util.Set;

public class DuplicateFinder {

    public static Integer findDuplicate(int[] arr) {

        if (arr == null || arr.length == 0) {
            return null;
        }

        Set<Integer> visited = new HashSet<>();

        for (int number : arr) {

            if (visited.contains(number)) {
                return number;
            }

            visited.add(number);
        }

        return null;
    }

    public static void main(String[] args) {

        int[] arr1 = {1, 2, 3, 4};
        int[] arr2 = {1, 2, 3, 2, 5};

        System.out.println(findDuplicate(arr1));
        // null

        System.out.println(findDuplicate(arr2));
        // 2
    }
}
```

### Giải thích

* Sử dụng `HashSet` để lưu các phần tử đã xuất hiện.
* Khi gặp một phần tử đã tồn tại trong `HashSet`, đó chính là phần tử trùng lặp đầu tiên.
* Mỗi thao tác `contains()` và `add()` có độ phức tạp trung bình O(1).
* Tổng thời gian thực thi giảm từ O(N²) xuống O(N).
* Không còn lỗi tự so sánh phần tử với chính nó như phiên bản ban đầu.
