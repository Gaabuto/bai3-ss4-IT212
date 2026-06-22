1. Phân tích lý do prompt thô dễ bỏ sót lỗi

Prompt:

"Mã này bị lỗi gì?"

là một prompt quá chung chung nên AI dễ bỏ sót lỗi logic vì các lý do sau:

Không cung cấp ngữ cảnh kiểm thử
AI chỉ nhìn vào cú pháp và cấu trúc chương trình.
Đoạn mã biên dịch hoàn toàn bình thường, không có lỗi compile hay cảnh báo cú pháp.
Không mô tả hành vi sai thực tế
AI không biết kết quả mong đợi là gì.
Nếu không chạy thử với dữ liệu cụ thể, lỗi logic rất khó phát hiện.
Lỗi thuộc nhóm Logic Bug chứ không phải Syntax Bug
for (int j = i; j < arr.length; j++) là cú pháp hợp lệ.
Trình biên dịch Java không thể nhận biết đây là lỗi nghiệp vụ.
Thiếu ca kiểm thử phản ví dụ (Counter Example)
Với mảng {1, 2, 3, 4} đáng lẽ kết quả phải là null.

Nhưng do j = i, ngay lần đầu tiên:

arr[0] == arr[0]

luôn đúng nên hàm trả về 1.

Không yêu cầu AI đánh giá hiệu năng

AI có thể chỉ sửa thành:

for (int j = i + 1; j < arr.length; j++)
Cách này sửa đúng logic nhưng vẫn giữ độ phức tạp O(N²), bỏ lỡ cơ hội tối ưu bằng HashSet.

Bạn hãy đóng vai trò là một Code Auditor chuyên phân tích lỗi logic và tối ưu hiệu năng trong Java.

Mục tiêu:
Phân tích đoạn mã dưới đây để tìm lỗi logic, giải thích nguyên nhân gốc rễ, chứng minh lỗi bằng ca kiểm thử cụ thể và đề xuất phiên bản tối ưu hơn.

Mã nguồn:

```java
public class DuplicateFinder {

    // Lỗi logic: j bắt đầu từ i dẫn đến việc phần tử tự so sánh với chính nó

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

Ca kiểm thử bắt buộc phải phân tích:

```java
int[] arr = {1, 2, 3, 4};
```

Kết quả mong đợi:

* Không có phần tử trùng lặp.
* Hàm phải trả về null.

Kết quả thực tế:

* Hàm trả về 1.

Ràng buộc:

1. Giải thích chính xác vì sao lỗi xảy ra.
2. Chỉ rõ dòng mã gây lỗi.
3. Phân tích kết quả của ca kiểm thử đã cho.
4. Đề xuất giải pháp sử dụng HashSet.
5. Nâng độ phức tạp thời gian từ O(N²) xuống O(N).
6. Giữ nguyên chữ ký phương thức:
   `public static Integer findDuplicate(int[] arr)`
7. Sinh ra mã nguồn Java hoàn chỉnh sau khi sửa.

Định dạng đầu ra:

1. Root Cause Analysis.
2. Phân tích ca kiểm thử.
3. So sánh độ phức tạp trước và sau khi sửa.
4. Mã nguồn Java hoàn chỉnh.

import java.util.HashSet;
import java.util.Set;

public class DuplicateFinder {

    public static Integer findDuplicate(int[] arr) {

        Set<Integer> seen = new HashSet<>();

        for (int value : arr) {
            if (seen.contains(value)) {
                return value;
            }
            seen.add(value);
        }

        return null;
    }

}