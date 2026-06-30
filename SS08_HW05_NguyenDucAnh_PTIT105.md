# BÀI 5: Thực hành Thiết kế Cổng Kiểm toán đối soát giao dịch (Creative/Advanced)

## 1. Mô tả ngắn gọn ý đồ thiết kế quy trình đối soát
Quy trình thiết kế cổng kiểm toán được tôi chia làm 3 giai đoạn lô-gic, đi từ cấp độ kiến trúc (Architecture) đến cấp độ nghiệp vụ (Business Logic) và cuối cùng là cài đặt (Implementation):
- **Bước 1 (Consulting/Trade-offs):** Khảo sát kiến trúc và tính khả thi. Yêu cầu AI phân tích rủi ro khi đối soát 5 triệu bản ghi trên RAM (dễ gây OutOfMemory, tạo áp lực cho Garbage Collector) so với việc tối ưu hóa bằng SQL Join dưới tầng Database. Việc này giúp Developer chọn được chiến lược phù hợp (batch processing vs database level).
- **Bước 2 (What-if Analysis):** Xử lý "cái bẫy" nguy hiểm nhất trong đối soát quốc tế: Sai lệch múi giờ (Timezone Discrepancy). Việc ép AI sử dụng `ZonedDateTime` giúp đảm bảo chuẩn hóa mọi giao dịch về gốc tọa độ thời gian (UTC) trước khi đem ra so sánh.
- **Bước 3 (Code Generation with CoT):** Áp dụng kỹ thuật Prompting Chain-of-Thought để yêu cầu AI không chỉ nhả code mà phải "suy luận từng bước" cách map dữ liệu, cách build cấu trúc Map để tra cứu O(1), cách ném ngoại lệ và ghi log. Điều này giúp mã nguồn sinh ra đạt tiêu chuẩn cao nhất của một Spring Boot `@Service`.

---

## 2. Nội dung của 3 Prompt tương tác

**Prompt 1 (Tư vấn giải pháp & Khảo sát kiến trúc):**
```text
Đóng vai trò là System Designer cho hệ thống SecureBank, hãy đề xuất và so sánh 2 phương án đối soát giao dịch.
- Phương án 1 (In-Memory): Nạp toàn bộ 2 danh sách giao dịch (từ Core Banking và từ đối tác Visa) vào bộ nhớ RAM bằng Java Collection (ví dụ: HashMap) để đối soát.
- Phương án 2 (Database-Level): Đẩy 2 tệp dữ liệu vào các bảng tạm (temp tables) trong Database và thực hiện đối soát bằng câu lệnh SQL Join.
Hãy lập một bảng Markdown so sánh chi tiết về: Hiệu năng (Performance), Mức tiêu thụ RAM (Memory Footprint), và Khả năng mở rộng (Scalability) khi số lượng giao dịch lên tới con số 5 triệu bản ghi/ngày.
```

**Prompt 2 (Phân tích kịch bản What-if về Múi giờ):**
```text
Bảng phân tích rất sắc bén. Bây giờ, hãy xem xét kịch bản What-if cực kỳ quan trọng sau:
"Chuyện gì sẽ xảy ra nếu múi giờ giao dịch của Core Banking mặc định là (GMT+7) trong khi dữ liệu của đối tác Visa gửi về lại theo chuẩn (GMT+0)? Việc so sánh trực tiếp trường ngày tháng dưới dạng chuỗi (String) hoặc `LocalDateTime` chắc chắn sẽ bị sai lệch."
Hãy đề xuất cách giải quyết triệt để vấn đề này bằng Java 8 Date Time API (cụ thể là đối tượng `ZonedDateTime`). Làm thế nào để chuẩn hóa cả 2 nguồn thời gian này về cùng một hệ quy chiếu là UTC trước khi so sánh? Hãy đưa ra một ví dụ code snippet ngắn gọn minh họa cho ý tưởng của bạn.
```

**Prompt 3 (Sinh mã nguồn với CoT - Chain of Thought):**
```text
Giải pháp ZonedDateTime rất chính xác. Bây giờ, đóng vai Senior Java Developer. Hãy áp dụng cấu trúc luồng suy luận từng bước (Chain of Thought - CoT) để thiết kế class `ReconciliationService` (được đánh dấu là `@Service` trong Spring Boot).

**Yêu cầu kỹ thuật:**
1. Khai báo phương thức: `public void reconcile(List<Transaction> coreTxns, List<Transaction> partnerTxns)`
2. Giả định ta thực hiện theo Phương án 1 (In-Memory) nhưng giả lập hệ thống gọi hàm này theo từng lô nhỏ (Batch size = 1000) nên không lo tràn RAM.
3. Ràng buộc xử lý:
   - Chuẩn hóa trường thời gian của cả 2 hệ thống về UTC.
   - Sử dụng một HashMap hoặc Map để tra cứu giao dịch của đối tác theo ID với độ phức tạp O(1).
   - So sánh khớp theo `id`. Nếu tìm thấy ID khớp, tiếp tục kiểm tra: Nếu lệch số tiền (Amount Discrepancy) hoặc trạng thái (Status), hãy ném ngoại lệ tùy chỉnh `ReconciliationException` (hoặc tạo ra một đối tượng DiscrepancyRecord, nhưng ở đây hãy ưu tiên ghi log lỗi).
   - Bắt buộc ghi log chi tiết quá trình bằng Lombok `@Slf4j` ở các cấp độ phù hợp (INFO khi bắt đầu, ERROR khi lệch dữ liệu).

Hãy in ra phần suy luận (CoT) trước, sau đó cung cấp toàn bộ mã nguồn Java của class `ReconciliationService`.
```

---

## 3. Minh chứng thực tế (Toàn bộ log chat phản hồi từ AI)

Dưới đây là bản sao (copy-paste) toàn bộ câu trả lời của AI tương ứng với 3 lượt Prompt trên:

### Lượt trả lời 1: So sánh 2 phương án đối soát
**AI System Designer phản hồi:**
Chào bạn, dưới đây là bảng phân tích và so sánh 2 phương án kiến trúc để thực hiện đối soát 5 triệu giao dịch mỗi ngày.

| Tiêu chí | Phương án 1: In-Memory (Java Collections) | Phương án 2: Database-Level (SQL Join) |
| :--- | :--- | :--- |
| **Cơ chế hoạt động** | Đọc dữ liệu thành các Object, đưa 1 bên vào `HashMap<ID, Txn>` để tra cứu O(1), duyệt bên còn lại để so sánh. | Insert dữ liệu bằng Batch/Bulk Insert vào bảng tạm. Dùng SQL `JOIN` để lấy ra các row không khớp (`amount` khác nhau, hoặc `IS NULL`). |
| **Hiệu năng (Performance)** | Tốc độ tính toán trên CPU cực nhanh. Tuy nhiên, thời gian I/O để serialize 5 triệu JSON thành Java Object mất rất nhiều thời gian. | Tốc độ phụ thuộc lớn vào việc đánh Index trên bảng tạm. Rất hiệu quả nếu sử dụng các tính năng Native Bulk Load của DB. |
| **Memory Footprint (Tiêu thụ RAM)** | **Rất nguy hiểm.** 5 triệu giao dịch (mỗi object ~200 Bytes + Overhead của Map Node) có thể tốn 2GB-4GB RAM. Rất dễ gây `OutOfMemoryError` hoặc Stop-the-world GC Pause làm đứng hệ thống. | **Tối ưu cực tốt.** RAM của App Server gần như không bị ảnh hưởng. Bộ nhớ tiêu hao được đẩy xuống DB Server (buffer cache/temp files). |
| **Scalability (Mở rộng)** | Kém. Khó scale lên 50 triệu giao dịch trừ khi áp dụng kỹ thuật chia nhỏ (Batch Processing/Chunking) hoặc dùng Spark/Hadoop. | Tốt. RDBMS có thể dễ dàng join hai bảng 5 triệu rows nếu đánh Index cột ID chuẩn xác. |
| **Kết luận / Đề xuất** | Không nên dùng trừ khi chia lô (Batching 10,000 txns/lần). | **Được khuyến nghị** cho dữ liệu lớn. Phù hợp cho batch cuối ngày (End of Day). |


### Lượt trả lời 2: Kịch bản What-if về Múi giờ
**AI System Designer phản hồi:**
Nếu múi giờ của Core Banking là (GMT+7) và Visa là (GMT+0), việc so sánh trực tiếp chuỗi `"2023-10-10 14:00:00"` của Core với `"2023-10-10 07:00:00"` của Visa sẽ cho kết quả **SAI** (mặc dù hai giao dịch này diễn ra cùng một thời điểm vật lý).

**Giải pháp:** 
Sử dụng Java 8 `ZonedDateTime` để gắn rõ định danh múi giờ ban đầu (ZoneId) cho từng luồng dữ liệu. Sau đó, ta dùng hàm `.withZoneSameInstant(ZoneOffset.UTC)` để quy đổi cả 2 về chuẩn UTC (GMT+0) trước khi gọi hàm `.equals()` hoặc `isEqual()`.

**Code Snippet minh họa:**
```java
// 1. Dữ liệu từ Core Banking (hiểu ngầm là GMT+7 tức Asia/Ho_Chi_Minh)
LocalDateTime coreLocal = LocalDateTime.parse("2023-10-10T14:00:00");
ZonedDateTime coreZoned = coreLocal.atZone(ZoneId.of("Asia/Ho_Chi_Minh"));

// 2. Dữ liệu từ Visa (đã là chuẩn UTC)
LocalDateTime visaLocal = LocalDateTime.parse("2023-10-10T07:00:00");
ZonedDateTime visaZoned = visaLocal.atZone(ZoneOffset.UTC);

// 3. Chuẩn hóa tất cả về UTC
ZonedDateTime coreUTC = coreZoned.withZoneSameInstant(ZoneOffset.UTC);
ZonedDateTime visaUTC = visaZoned.withZoneSameInstant(ZoneOffset.UTC);

// 4. So sánh
boolean isSameTime = coreUTC.isEqual(visaUTC); 
System.out.println("Cùng thời điểm? " + isSameTime); // Kết quả: true
```


### Lượt trả lời 3: Sinh mã nguồn CoT cho ReconciliationService
**AI Senior Developer phản hồi:**

#### Luồng suy luận từng bước (Chain of Thought - CoT):
1.  **Tiếp nhận yêu cầu:** Tạo hàm `reconcile(coreTxns, partnerTxns)` nhận vào 2 lô dữ liệu (batch 1000). Yêu cầu đối soát In-Memory với độ phức tạp O(1).
2.  **Chuẩn bị cấu trúc dữ liệu tra cứu:** Duyệt qua `partnerTxns` và đưa vào một `HashMap<String, Transaction>` với Key là `id`. Việc này tốn O(N) thời gian nhưng cho phép tra cứu ở O(1).
3.  **Quy trình đối soát (Reconciliation Loop):**
    *   Duyệt qua từng `coreTxn` trong `coreTxns`.
    *   Tra cứu `partnerTxn` tương ứng trong Map bằng `coreTxn.getId()`.
    *   Nếu không tồn tại trong Map -> Lỗi: Giao dịch Core có mà Partner không có (Orphan Transaction).
    *   Nếu có, tiến hành chuẩn hóa Date: Ép Core time về `ZoneId.of("Asia/Ho_Chi_Minh")` rồi chuyển sang UTC. Ép Partner time về `ZoneOffset.UTC`. So sánh 2 thời gian này.
    *   So sánh `amount` bằng `BigDecimal.compareTo`.
    *   So sánh `status` bằng `equals`.
4.  **Xử lý Lệch dữ liệu (Discrepancy):** Nếu bất kỳ tiêu chí nào (amount, status, time) không khớp, ta log ERROR chi tiết bằng `@Slf4j` và ném ra `ReconciliationException` (có thể tùy chỉnh ngắt luồng hoặc gom vào danh sách lỗi tùy thiết kế, ở đây theo yêu cầu sẽ log và throw Exception).
5.  **Clean Code:** Gom các khối logic kiểm tra thành private method để hàm chính dễ đọc.

#### Mã nguồn Java Spring Boot (`ReconciliationService.java`)

```java
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;

import java.math.BigDecimal;
import java.time.ZoneId;
import java.time.ZoneOffset;
import java.time.ZonedDateTime;
import java.util.List;
import java.util.Map;
import java.util.stream.Collectors;

// Ngoại lệ tùy chỉnh
class ReconciliationException extends RuntimeException {
    public ReconciliationException(String message) {
        super(message);
    }
}

@Slf4j
@Service
public class ReconciliationService {

    private static final ZoneId CORE_ZONE = ZoneId.of("Asia/Ho_Chi_Minh");

    public void reconcile(List<Transaction> coreTxns, List<Transaction> partnerTxns) {
        log.info("Bắt đầu đối soát lô giao dịch. Số lượng Core: {}, Partner: {}", 
                coreTxns.size(), partnerTxns.size());

        if (coreTxns.isEmpty() || partnerTxns.isEmpty()) {
            log.warn("Dữ liệu một trong hai hệ thống trống. Dừng đối soát.");
            return;
        }

        // Đưa dữ liệu đối tác vào Map để tra cứu O(1)
        Map<String, Transaction> partnerMap = partnerTxns.stream()
                .collect(Collectors.toMap(Transaction::getId, t -> t));

        int discrepancyCount = 0;

        // Duyệt đối soát
        for (Transaction coreTxn : coreTxns) {
            Transaction partnerTxn = partnerMap.get(coreTxn.getId());

            if (partnerTxn == null) {
                log.error("Lệch dữ liệu: Giao dịch ID [{}] tồn tại ở Core nhưng không có ở Partner.", coreTxn.getId());
                discrepancyCount++;
                continue;
            }

            try {
                verifyTransactionDetails(coreTxn, partnerTxn);
            } catch (ReconciliationException ex) {
                log.error("Phát hiện chênh lệch đối soát (Discrepancy) tại ID [{}]: {}", coreTxn.getId(), ex.getMessage());
                discrepancyCount++;
                // Ném exception nếu business yêu cầu fail-fast, 
                // hoặc gom lỗi lại. Ở đây ghi log và đếm lỗi.
            }
        }

        log.info("Hoàn tất đối soát. Phát hiện tổng cộng {} lỗi lệch dữ liệu.", discrepancyCount);
    }

    private void verifyTransactionDetails(Transaction core, Transaction partner) {
        // 1. Đối soát số tiền
        if (core.getAmount().compareTo(partner.getAmount()) != 0) {
            throw new ReconciliationException(
                    String.format("Lệch số tiền. Core: %s, Partner: %s", core.getAmount(), partner.getAmount()));
        }

        // 2. Đối soát trạng thái
        if (!core.getStatus().equals(partner.getStatus())) {
            throw new ReconciliationException(
                    String.format("Lệch trạng thái. Core: %s, Partner: %s", core.getStatus(), partner.getStatus()));
        }

        // 3. Chuẩn hóa và đối soát thời gian về cùng UTC
        ZonedDateTime coreUtcTime = core.getLocalDateTime()
                .atZone(CORE_ZONE)
                .withZoneSameInstant(ZoneOffset.UTC);

        ZonedDateTime partnerUtcTime = partner.getLocalDateTime()
                .atZone(ZoneOffset.UTC);

        if (!coreUtcTime.isEqual(partnerUtcTime)) {
            throw new ReconciliationException(
                    String.format("Lệch thời gian sau khi chuẩn hóa UTC. Core: %s, Partner: %s", coreUtcTime, partnerUtcTime));
        }
    }
}
```
