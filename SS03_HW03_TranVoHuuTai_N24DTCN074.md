# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Code Tracing & AI Verification)

**Họ và tên:** Trần Võ Hữu Tài
**Mã sinh viên:** N24DTCN074

## 1. Phân tích lý do thất bại của prompt thô
Câu lệnh gốc *"Code này có chạy được không?"* thất bại vì đây là một câu hỏi đóng (Yes/No) và thiếu ngữ cảnh (Context). Đối với các mô hình ngôn ngữ lớn (LLM), khi đối mặt với một câu hỏi chung chung, chúng thường giả định "Happy Path" (trường hợp lý tưởng: người dùng nhập vào mảng có chứa các số nguyên bình thường). Trong trường hợp lý tưởng đó, code hoàn toàn đúng cú pháp và chạy ra kết quả. Việc thiếu vắng thành phần **Role** (Vai trò QA/Tester) và **Goal** (Mục tiêu tìm lỗi biên) khiến AI không kích hoạt cơ chế tư duy phản biện để tìm ra các rủi ro tiềm ẩn (như chia cho 0 hoặc NullPointerException).

## 2. Nội dung Prompt tối ưu mới
```text
Hãy đóng vai trò là một Chuyên gia Kiểm thử phần mềm (QA/Tester) sắc bén. Nhiệm vụ của bạn là kiểm tra hàm tính trung bình cộng Java dưới đây để rà soát lỗi.
Ràng buộc: Không chỉ đánh giá Happy Path, hãy phân tích sâu để tìm ra các trường hợp biên (edge cases) có thể làm sập chương trình, đặc biệt là khi mảng đầu vào trống (`isEmpty()`) hoặc bị null.
Định dạng đầu ra:
1. Nêu ngắn gọn các lỗi logic phát hiện được.
2. Sinh ra mã nguồn Java hoàn chỉnh đã được sửa đổi và chặn lỗi an toàn.
3. Viết mã nguồn JUnit test case để kiểm thử các trường hợp biên đã đề cập.

Đoạn code cần kiểm tra:
[Dán code AverageCalculator vào đây]
```

## 3. Phản hồi từ AI (Đoạn mã nguồn sửa lỗi và Test case)

```java
// --- 1. MÃ NGUỒN JAVA ĐÃ ĐƯỢC SỬA LỖI ---
import java.util.List;

public class AverageCalculator {

    public static double calculateAverage(List<Integer> numbers) {
        // Chặn trường hợp biên: Danh sách null hoặc trống (Tránh NullPointerException và lỗi chia cho 0)
        if (numbers == null || numbers.isEmpty()) {
            throw new IllegalArgumentException("Danh sách không hợp lệ: Không được null hoặc trống.");
        }

        // Sử dụng kiểu long cho tổng để tránh lỗi tràn số (Integer Overflow) nếu mảng có nhiều số lớn
        long sum = 0; 
        int validCount = 0;

        for (Integer num : numbers) {
            // Loại bỏ các phần tử null bên trong mảng để tránh NullPointerException khi unboxing
            if (num != null) {
                sum += num;
                validCount++;
            }
        }

        if (validCount == 0) {
            throw new IllegalArgumentException("Danh sách không chứa số liệu hợp lệ.");
        }

        return (double) sum / validCount;
    }
}
```

```java
// --- 2. MÃ NGUỒN JUNIT TEST CASE ---
import org.junit.jupiter.api.Test;
import java.util.Arrays;
import java.util.Collections;
import java.util.List;

import static org.junit.jupiter.api.Assertions.*;

public class AverageCalculatorTest {

    @Test
    public void testCalculateAverage_HappyPath() {
        List<Integer> numbers = Arrays.asList(2, 4, 6, 8);
        double result = AverageCalculator.calculateAverage(numbers);
        assertEquals(5.0, result, 0.001);
    }

    @Test
    public void testCalculateAverage_NullList_ThrowsException() {
        Exception exception = assertThrows(IllegalArgumentException.class, () -> {
            AverageCalculator.calculateAverage(null);
        });
        assertEquals("Danh sách không hợp lệ: Không được null hoặc trống.", exception.getMessage());
    }

    @Test
    public void testCalculateAverage_EmptyList_ThrowsException() {
        Exception exception = assertThrows(IllegalArgumentException.class, () -> {
            AverageCalculator.calculateAverage(Collections.emptyList());
        });
        assertEquals("Danh sách không hợp lệ: Không được null hoặc trống.", exception.getMessage());
    }
    
    @Test
    public void testCalculateAverage_ListWithNullElements_CalculatesCorrectly() {
        List<Integer> numbers = Arrays.asList(10, null, 20);
        double result = AverageCalculator.calculateAverage(numbers);
        assertEquals(15.0, result, 0.001);
    }
}
```
