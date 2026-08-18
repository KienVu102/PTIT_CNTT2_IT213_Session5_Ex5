# BÀI 5: Thiết kế CRM Support Agent tra cứu và áp dụng Voucher tự động

## 1. Mô tả bối cảnh và phân tích giải pháp

CRM Support Agent của R-Hotels cần xử lý yêu cầu:

> “Áp dụng giúp tôi mã giảm giá tốt nhất của tôi vào đơn đặt phòng mã HD999 nhé.”

Để hoàn thành yêu cầu, AI Agent phải thực hiện một chuỗi hành động:

1. Xác định khách hàng;
2. Xác định mã hóa đơn;
3. Truy vấn danh sách voucher còn hiệu lực;
4. Chọn voucher có mức giảm tốt nhất;
5. Áp dụng voucher vào hóa đơn;
6. Tổng hợp kết quả và trả lời người dùng.

Đây không phải một Tool call độc lập mà là một quy trình gọi Tool liên tiếp, còn gọi là **tool chaining**.

### 1.1. Các thành phần chính

| Thành phần | Trách nhiệm |
| --- | --- |
| `ChatMemory` | Lưu ngữ cảnh và Customer ID giữa các lượt chat |
| `MessageChatMemoryAdvisor` | Đọc lịch sử và thêm vào prompt |
| LLM | Phân tích ý định, chọn Tool và tạo tham số |
| `getCustomerVouchers` | Tra cứu voucher còn hiệu lực của khách hàng |
| `applyVoucherToInvoice` | Kiểm tra và cập nhật voucher vào hóa đơn |
| MySQL | Lưu khách hàng, voucher, hóa đơn và chat memory |
| REST Controller | Quản lý `conversationId` và endpoint chat |

### 1.2. Nguyên tắc chịu lỗi

Các Tool không được để lỗi dữ liệu nghiệp vụ làm gián đoạn luồng AI.

Những trường hợp như:

- Thiếu Customer ID;
- Customer ID sai định dạng;
- Thiếu mã hóa đơn;
- Voucher không tồn tại;
- Voucher hết hạn;
- Voucher đã được sử dụng;
- Hóa đơn đã thanh toán;
- Hóa đơn đã bị hủy;
- Hóa đơn đã có voucher;
- Hóa đơn không thuộc khách hàng;

phải được chuyển thành response có cấu trúc:

```json
{
  "isSuccess": false,
  "message": "Hóa đơn HD999 đã được thanh toán nên không thể áp dụng voucher."
}
```

LLM đọc trường `isSuccess` và `message` để trả lời người dùng, thay vì nhận exception làm gián đoạn Tool Calling.

## 2. Sơ đồ luồng xử lý dữ liệu ASCII

```text
+-----------------------+
|      Người dùng       |
| "Áp mã tốt nhất vào   |
| hóa đơn HD999"        |
+-----------+-----------+
            |
            v
+-----------------------+
|    REST Controller    |
| - Nhận message        |
| - Kiểm tra/tạo UUID   |
| - Gắn conversationId  |
+-----------+-----------+
            |
            v
+-----------------------+
| MessageChatMemory     |
| Advisor               |
| - Đọc lịch sử MySQL   |
| - Thêm lịch sử vào    |
|   prompt              |
+-----------+-----------+
            |
            v
+-----------------------+
|          LLM          |
| Kiểm tra lịch sử có   |
| Customer ID chưa?     |
+-----------+-----------+
            |
       +----+----+
       |         |
     Chưa có    Đã có
       |         |
       v         v
+-------------+  +--------------------------+
| Hỏi khách   |  | Gọi Tool 1               |
| cung cấp    |  | getCustomerVouchers       |
| Customer ID |  | customerId = KH888        |
+-------------+  +-------------+------------+
                              |
                              v
                  +--------------------------+
                  |      CRM Database        |
                  | Trả về voucher còn hạn:  |
                  | - VIP20: 20%             |
                  | - WELCOME10: 10%         |
                  +-------------+------------+
                                |
                                v
                  +--------------------------+
                  |           LLM            |
                  | So sánh danh sách và     |
                  | chọn VIP20               |
                  +-------------+------------+
                                |
                                v
                  +--------------------------+
                  | Gọi Tool 2               |
                  | applyVoucherToInvoice     |
                  | invoiceId = HD999         |
                  | voucherCode = VIP20       |
                  +-------------+------------+
                                |
                                v
                  +--------------------------+
                  | Voucher Application      |
                  | Service                  |
                  | - Khóa bản ghi            |
                  | - Kiểm tra hóa đơn        |
                  | - Kiểm tra voucher        |
                  | - Tính số tiền giảm       |
                  | - Cập nhật transaction    |
                  +-------------+------------+
                                |
                     +----------+----------+
                     |                     |
                  Thành công            Thất bại
                     |                     |
                     v                     v
          +--------------------+  +--------------------+
          | Lưu invoice và     |  | Trả response lỗi  |
          | voucher vào MySQL  |  | nghiệp vụ an toàn |
          +---------+----------+  +---------+----------+
                    |                       |
                    +-----------+-----------+
                                |
                                v
                  +--------------------------+
                  |           LLM            |
                  | Tổng hợp kết quả thành   |
                  | câu trả lời tự nhiên     |
                  +-------------+------------+
                                |
                                v
                  +--------------------------+
                  |      Người dùng          |
                  | "Đã áp dụng VIP20..."    |
                  +--------------------------+
```

## 3. Thiết kế DTO cho Tool 1

### 3.1. GetCustomerVouchersRequest.java

```java
package com.rhotels.crm.dto;

import org.springframework.ai.tool.annotation.ToolParam;

public record GetCustomerVouchersRequest(

        @ToolParam(
            description = """
                Mã khách hàng đã được xác minh.
                Có định dạng KH theo sau bởi chữ số, ví dụ KH888.
                Không được tự bịa Customer ID.
                """,
            required = true
        )
        String customerId) {
}
```

### 3.2. VoucherInfo.java

```java
package com.rhotels.crm.dto;

import java.math.BigDecimal;
import java.time.LocalDate;

public record VoucherInfo(
        String voucherCode,
        BigDecimal discountPercent,
        BigDecimal minimumInvoiceAmount,
        LocalDate validUntil) {
}
```

### 3.3. GetCustomerVouchersResponse.java

```java
package com.rhotels.crm.dto;

import java.util.List;

public record GetCustomerVouchersResponse(
        boolean isSuccess,
        String customerId,
        List<VoucherInfo> vouchers,
        String message) {

    public static GetCustomerVouchersResponse success(
            String customerId,
            List<VoucherInfo> vouchers,
            String message) {

        return new GetCustomerVouchersResponse(
                true,
                customerId,
                List.copyOf(vouchers),
                message
        );
    }

    public static GetCustomerVouchersResponse failure(
            String message) {

        return new GetCustomerVouchersResponse(
                false,
                null,
                List.of(),
                message
        );
    }
}
```

## 4. Thiết kế DTO cho Tool 2

### 4.1. ApplyVoucherRequest.java

```java
package com.rhotels.crm.dto;

import org.springframework.ai.tool.annotation.ToolParam;

public record ApplyVoucherRequest(

        @ToolParam(
            description = """
                Mã hóa đơn khách hàng yêu cầu cập nhật.
                Có định dạng HD theo sau bởi chữ số, ví dụ HD999.
                """,
            required = true
        )
        String invoiceId,

        @ToolParam(
            description = """
                Mã voucher đã chọn từ kết quả của
                getCustomerVouchers, ví dụ VIP20.
                Không tự tạo mã không có trong kết quả Tool 1.
                """,
            required = true
        )
        String voucherCode) {
}
```

### 4.2. ApplyVoucherResponse.java

```java
package com.rhotels.crm.dto;

import java.math.BigDecimal;

public record ApplyVoucherResponse(
        boolean isSuccess,
        boolean applied,
        String invoiceId,
        String voucherCode,
        BigDecimal originalAmount,
        BigDecimal discountAmount,
        BigDecimal finalAmount,
        String message) {

    public static ApplyVoucherResponse success(
            boolean applied,
            String invoiceId,
            String voucherCode,
            BigDecimal originalAmount,
            BigDecimal discountAmount,
            BigDecimal finalAmount,
            String message) {

        return new ApplyVoucherResponse(
                true,
                applied,
                invoiceId,
                voucherCode,
                originalAmount,
                discountAmount,
                finalAmount,
                message
        );
    }

    public static ApplyVoucherResponse failure(
            String invoiceId,
            String voucherCode,
            String message) {

        return new ApplyVoucherResponse(
                false,
                false,
                invoiceId,
                voucherCode,
                null,
                null,
                null,
                message
        );
    }
}
```

Trường `applied` được tách khỏi `isSuccess` để phân biệt:

- `isSuccess = false`: yêu cầu không thể xử lý;
- `isSuccess = true, applied = true`: voucher vừa được áp dụng;
- `isSuccess = true, applied = false`: voucher đã được áp dụng từ trước, request mang tính idempotent.

## 5. Thiết kế Entity

### 5.1. InvoiceStatus.java

```java
package com.rhotels.crm.entity;

public enum InvoiceStatus {
    PENDING,
    PAID,
    CANCELLED
}
```

### 5.2. InvoiceEntity.java

```java
package com.rhotels.crm.entity;

import java.math.BigDecimal;

import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.EnumType;
import jakarta.persistence.Enumerated;
import jakarta.persistence.Id;
import jakarta.persistence.Table;
import jakarta.persistence.Version;

@Entity
@Table(name = "invoices")
public class InvoiceEntity {

    @Id
    @Column(name = "invoice_id", length = 40)
    private String invoiceId;

    @Column(name = "customer_id", nullable = false, length = 40)
    private String customerId;

    @Enumerated(EnumType.STRING)
    @Column(name = "status", nullable = false, length = 20)
    private InvoiceStatus status;

    @Column(
        name = "original_amount",
        nullable = false,
        precision = 19,
        scale = 2
    )
    private BigDecimal originalAmount;

    @Column(name = "voucher_code", length = 40)
    private String voucherCode;

    @Column(
        name = "discount_amount",
        nullable = false,
        precision = 19,
        scale = 2
    )
    private BigDecimal discountAmount = BigDecimal.ZERO;

    @Column(
        name = "final_amount",
        nullable = false,
        precision = 19,
        scale = 2
    )
    private BigDecimal finalAmount;

    @Version
    private long version;

    protected InvoiceEntity() {
    }

    public String getInvoiceId() {
        return invoiceId;
    }

    public String getCustomerId() {
        return customerId;
    }

    public InvoiceStatus getStatus() {
        return status;
    }

    public BigDecimal getOriginalAmount() {
        return originalAmount;
    }

    public String getVoucherCode() {
        return voucherCode;
    }

    public BigDecimal getDiscountAmount() {
        return discountAmount;
    }

    public BigDecimal getFinalAmount() {
        return finalAmount;
    }

    public void applyVoucher(
            String voucherCode,
            BigDecimal discountAmount,
            BigDecimal finalAmount) {

        this.voucherCode = voucherCode;
        this.discountAmount = discountAmount;
        this.finalAmount = finalAmount;
    }
}
```

### 5.3. CustomerVoucherEntity.java

```java
package com.rhotels.crm.entity;

import java.math.BigDecimal;
import java.time.Instant;
import java.time.LocalDate;

import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.Table;
import jakarta.persistence.Version;

@Entity
@Table(name = "customer_vouchers")
public class CustomerVoucherEntity {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "customer_id", nullable = false, length = 40)
    private String customerId;

    @Column(name = "voucher_code", nullable = false, length = 40)
    private String voucherCode;

    @Column(
        name = "discount_percent",
        nullable = false,
        precision = 5,
        scale = 2
    )
    private BigDecimal discountPercent;

    @Column(
        name = "minimum_invoice_amount",
        nullable = false,
        precision = 19,
        scale = 2
    )
    private BigDecimal minimumInvoiceAmount;

    @Column(name = "valid_until", nullable = false)
    private LocalDate validUntil;

    @Column(name = "used", nullable = false)
    private boolean used;

    @Column(name = "used_invoice_id", length = 40)
    private String usedInvoiceId;

    @Column(name = "used_at")
    private Instant usedAt;

    @Version
    private long version;

    protected CustomerVoucherEntity() {
    }

    public String getCustomerId() {
        return customerId;
    }

    public String getVoucherCode() {
        return voucherCode;
    }

    public BigDecimal getDiscountPercent() {
        return discountPercent;
    }

    public BigDecimal getMinimumInvoiceAmount() {
        return minimumInvoiceAmount;
    }

    public LocalDate getValidUntil() {
        return validUntil;
    }

    public boolean isUsed() {
        return used;
    }

    public String getUsedInvoiceId() {
        return usedInvoiceId;
    }

    public boolean isExpired(LocalDate currentDate) {
        return validUntil.isBefore(currentDate);
    }

    public boolean satisfiesMinimumAmount(BigDecimal invoiceAmount) {
        return invoiceAmount.compareTo(minimumInvoiceAmount) >= 0;
    }

    public void markUsed(
            String invoiceId,
            Instant usedAt) {

        this.used = true;
        this.usedInvoiceId = invoiceId;
        this.usedAt = usedAt;
    }
}
```

## 6. Repository truy cập database

### 6.1. InvoiceRepository.java

```java
package com.rhotels.crm.repository;

import java.util.Optional;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Lock;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;

import com.rhotels.crm.entity.InvoiceEntity;

import jakarta.persistence.LockModeType;

public interface InvoiceRepository
        extends JpaRepository<InvoiceEntity, String> {

    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("""
        select invoice
        from InvoiceEntity invoice
        where invoice.invoiceId = :invoiceId
        """)
    Optional<InvoiceEntity> findByIdForUpdate(
            @Param("invoiceId") String invoiceId);
}
```

### 6.2. CustomerVoucherRepository.java

```java
package com.rhotels.crm.repository;

import java.time.LocalDate;
import java.util.List;
import java.util.Optional;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Lock;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;

import com.rhotels.crm.entity.CustomerVoucherEntity;

import jakarta.persistence.LockModeType;

public interface CustomerVoucherRepository
        extends JpaRepository<CustomerVoucherEntity, Long> {

    List<CustomerVoucherEntity>
            findByCustomerIdIgnoreCaseAndUsedFalseAndValidUntilGreaterThanEqual(
                    String customerId,
                    LocalDate currentDate);

    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("""
        select voucher
        from CustomerVoucherEntity voucher
        where upper(voucher.customerId) = upper(:customerId)
          and upper(voucher.voucherCode) = upper(:voucherCode)
        """)
    Optional<CustomerVoucherEntity> findForUpdate(
            @Param("customerId") String customerId,
            @Param("voucherCode") String voucherCode);
}
```

`PESSIMISTIC_WRITE` giúp hạn chế trường hợp hai Pod đồng thời áp dụng cùng một voucher hoặc cập nhật cùng một hóa đơn.

## 7. Exception nghiệp vụ nội bộ

### 7.1. VoucherBusinessException.java

```java
package com.rhotels.crm.exception;

public class VoucherBusinessException
        extends RuntimeException {

    public VoucherBusinessException(String message) {
        super(message);
    }
}
```

Exception này chỉ được sử dụng bên trong tầng transaction để kích hoạt rollback. Nó không được phép thoát ra ngoài phương thức `@Tool`.

Tool facade sẽ bắt exception và chuyển thành `ApplyVoucherResponse`.

## 8. Service transaction áp dụng voucher

### 8.1. VoucherApplicationService.java

```java
package com.rhotels.crm.service;

import java.math.BigDecimal;
import java.math.RoundingMode;
import java.time.Clock;
import java.time.Instant;
import java.time.LocalDate;

import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import com.rhotels.crm.dto.ApplyVoucherRequest;
import com.rhotels.crm.dto.ApplyVoucherResponse;
import com.rhotels.crm.entity.CustomerVoucherEntity;
import com.rhotels.crm.entity.InvoiceEntity;
import com.rhotels.crm.entity.InvoiceStatus;
import com.rhotels.crm.exception.VoucherBusinessException;
import com.rhotels.crm.repository.CustomerVoucherRepository;
import com.rhotels.crm.repository.InvoiceRepository;

@Service
public class VoucherApplicationService {

    private static final BigDecimal ONE_HUNDRED =
            new BigDecimal("100");

    private final InvoiceRepository invoiceRepository;
    private final CustomerVoucherRepository voucherRepository;
    private final Clock clock;

    public VoucherApplicationService(
            InvoiceRepository invoiceRepository,
            CustomerVoucherRepository voucherRepository,
            Clock clock) {

        this.invoiceRepository = invoiceRepository;
        this.voucherRepository = voucherRepository;
        this.clock = clock;
    }

    @Transactional
    public ApplyVoucherResponse applyVoucher(
            ApplyVoucherRequest request) {

        InvoiceEntity invoice = invoiceRepository
                .findByIdForUpdate(request.invoiceId())
                .orElseThrow(() -> new VoucherBusinessException(
                        "Không tìm thấy hóa đơn "
                        + request.invoiceId()
                        + "."
                ));

        if (invoice.getStatus() == InvoiceStatus.PAID) {
            throw new VoucherBusinessException(
                    "Hóa đơn "
                    + request.invoiceId()
                    + " đã được thanh toán nên không thể áp dụng voucher."
            );
        }

        if (invoice.getStatus() == InvoiceStatus.CANCELLED) {
            throw new VoucherBusinessException(
                    "Hóa đơn "
                    + request.invoiceId()
                    + " đã bị hủy nên không thể áp dụng voucher."
            );
        }

        /*
         * Xử lý idempotency:
         * Client hoặc LLM gọi lại cùng yêu cầu sẽ không bị giảm hai lần.
         */
        if (invoice.getVoucherCode() != null) {
            if (invoice.getVoucherCode()
                    .equalsIgnoreCase(request.voucherCode())) {

                return ApplyVoucherResponse.success(
                        false,
                        invoice.getInvoiceId(),
                        invoice.getVoucherCode(),
                        invoice.getOriginalAmount(),
                        invoice.getDiscountAmount(),
                        invoice.getFinalAmount(),
                        "Voucher "
                        + invoice.getVoucherCode()
                        + " đã được áp dụng vào hóa đơn từ trước."
                );
            }

            throw new VoucherBusinessException(
                    "Hóa đơn "
                    + invoice.getInvoiceId()
                    + " đã có voucher "
                    + invoice.getVoucherCode()
                    + "."
            );
        }

        CustomerVoucherEntity voucher = voucherRepository
                .findForUpdate(
                        invoice.getCustomerId(),
                        request.voucherCode()
                )
                .orElseThrow(() -> new VoucherBusinessException(
                        "Voucher "
                        + request.voucherCode()
                        + " không tồn tại hoặc không thuộc khách hàng "
                        + invoice.getCustomerId()
                        + "."
                ));

        LocalDate currentDate = LocalDate.now(clock);

        if (voucher.isUsed()) {
            throw new VoucherBusinessException(
                    "Voucher "
                    + voucher.getVoucherCode()
                    + " đã được sử dụng."
            );
        }

        if (voucher.isExpired(currentDate)) {
            throw new VoucherBusinessException(
                    "Voucher "
                    + voucher.getVoucherCode()
                    + " đã hết hạn vào ngày "
                    + voucher.getValidUntil()
                    + "."
            );
        }

        if (!voucher.satisfiesMinimumAmount(
                invoice.getOriginalAmount())) {

            throw new VoucherBusinessException(
                    "Hóa đơn chưa đạt giá trị tối thiểu "
                    + voucher.getMinimumInvoiceAmount()
                    + " để sử dụng voucher "
                    + voucher.getVoucherCode()
                    + "."
            );
        }

        BigDecimal discountAmount =
                invoice.getOriginalAmount()
                        .multiply(voucher.getDiscountPercent())
                        .divide(
                            ONE_HUNDRED,
                            2,
                            RoundingMode.HALF_UP
                        );

        BigDecimal finalAmount =
                invoice.getOriginalAmount()
                        .subtract(discountAmount)
                        .max(BigDecimal.ZERO)
                        .setScale(2, RoundingMode.HALF_UP);

        invoice.applyVoucher(
                voucher.getVoucherCode(),
                discountAmount,
                finalAmount
        );

        voucher.markUsed(
                invoice.getInvoiceId(),
                Instant.now(clock)
        );

        /*
         * saveAndFlush giúp lỗi database xuất hiện bên trong
         * transaction, trước khi trả kết quả thành công.
         */
        invoiceRepository.saveAndFlush(invoice);
        voucherRepository.saveAndFlush(voucher);

        return ApplyVoucherResponse.success(
                true,
                invoice.getInvoiceId(),
                voucher.getVoucherCode(),
                invoice.getOriginalAmount(),
                discountAmount,
                finalAmount,
                "Đã áp dụng thành công voucher "
                + voucher.getVoucherCode()
                + " cho hóa đơn "
                + invoice.getInvoiceId()
                + "."
        );
    }
}
```

## 9. Service chứa hai Tool

### 9.1. CrmSupportTools.java

```java
package com.rhotels.crm.tool;

import java.time.Clock;
import java.time.LocalDate;
import java.util.Comparator;
import java.util.List;
import java.util.Locale;
import java.util.regex.Pattern;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.ai.tool.annotation.Tool;
import org.springframework.dao.DataAccessException;
import org.springframework.stereotype.Service;

import com.rhotels.crm.dto.ApplyVoucherRequest;
import com.rhotels.crm.dto.ApplyVoucherResponse;
import com.rhotels.crm.dto.GetCustomerVouchersRequest;
import com.rhotels.crm.dto.GetCustomerVouchersResponse;
import com.rhotels.crm.dto.VoucherInfo;
import com.rhotels.crm.entity.CustomerVoucherEntity;
import com.rhotels.crm.exception.VoucherBusinessException;
import com.rhotels.crm.repository.CustomerVoucherRepository;
import com.rhotels.crm.service.VoucherApplicationService;

@Service
public class CrmSupportTools {

    private static final Logger LOGGER =
            LoggerFactory.getLogger(CrmSupportTools.class);

    private static final Pattern CUSTOMER_ID_PATTERN =
            Pattern.compile("^KH\\d{3,20}$");

    private static final Pattern INVOICE_ID_PATTERN =
            Pattern.compile("^HD\\d{3,20}$");

    private static final Pattern VOUCHER_CODE_PATTERN =
            Pattern.compile("^[A-Z0-9_-]{3,30}$");

    private final CustomerVoucherRepository voucherRepository;
    private final VoucherApplicationService applicationService;
    private final Clock clock;

    public CrmSupportTools(
            CustomerVoucherRepository voucherRepository,
            VoucherApplicationService applicationService,
            Clock clock) {

        this.voucherRepository = voucherRepository;
        this.applicationService = applicationService;
        this.clock = clock;
    }

    @Tool(description = """
        Lấy danh sách voucher còn hiệu lực của một khách hàng
        đã được xác định bằng Customer ID.

        Chỉ gọi Tool khi đã có Customer ID hợp lệ.

        Nếu isSuccess bằng false, không được tiếp tục gọi
        applyVoucherToInvoice. Hãy đọc message và yêu cầu
        người dùng sửa thông tin.

        Nếu isSuccess bằng true, trường vouchers chứa các voucher
        còn hiệu lực và được sắp xếp theo discountPercent giảm dần.

        Để chọn mã tốt nhất, ưu tiên discountPercent lớn nhất.
        Nếu hai voucher có cùng phần trăm giảm, ưu tiên voucher
        hết hạn sớm hơn.
        """)
    public GetCustomerVouchersResponse getCustomerVouchers(
            GetCustomerVouchersRequest request) {

        if (request == null
                || request.customerId() == null
                || request.customerId().isBlank()) {

            return GetCustomerVouchersResponse.failure(
                    "Thiếu Customer ID. "
                    + "Hãy yêu cầu khách hàng cung cấp mã khách hàng."
            );
        }

        String customerId = request.customerId()
                .strip()
                .toUpperCase(Locale.ROOT);

        if (!CUSTOMER_ID_PATTERN.matcher(customerId).matches()) {
            return GetCustomerVouchersResponse.failure(
                    "Customer ID không đúng định dạng. "
                    + "Giá trị hợp lệ có dạng KH888."
            );
        }

        try {
            LocalDate currentDate = LocalDate.now(clock);

            List<VoucherInfo> vouchers = voucherRepository
                    .findByCustomerIdIgnoreCaseAndUsedFalseAndValidUntilGreaterThanEqual(
                            customerId,
                            currentDate
                    )
                    .stream()
                    .filter(voucher ->
                            !voucher.isExpired(currentDate))
                    .sorted(
                        Comparator
                            .comparing(
                                CustomerVoucherEntity
                                    ::getDiscountPercent
                            )
                            .reversed()
                            .thenComparing(
                                CustomerVoucherEntity
                                    ::getValidUntil
                            )
                    )
                    .map(voucher -> new VoucherInfo(
                            voucher.getVoucherCode(),
                            voucher.getDiscountPercent(),
                            voucher.getMinimumInvoiceAmount(),
                            voucher.getValidUntil()
                    ))
                    .toList();

            if (vouchers.isEmpty()) {
                return GetCustomerVouchersResponse.success(
                        customerId,
                        vouchers,
                        "Khách hàng "
                        + customerId
                        + " hiện không có voucher còn hiệu lực."
                );
            }

            return GetCustomerVouchersResponse.success(
                    customerId,
                    vouchers,
                    "Đã tìm thấy "
                    + vouchers.size()
                    + " voucher còn hiệu lực. "
                    + "Danh sách đã được sắp xếp theo mức giảm giảm dần."
            );
        }
        catch (DataAccessException exception) {
            LOGGER.error(
                    "Không thể truy vấn voucher cho customerId={}",
                    customerId,
                    exception
            );

            return GetCustomerVouchersResponse.failure(
                    "Hệ thống CRM tạm thời chưa thể truy vấn voucher. "
                    + "Vui lòng thử lại sau."
            );
        }
        catch (RuntimeException exception) {
            LOGGER.error(
                    "Lỗi ngoài dự kiến khi truy vấn voucher",
                    exception
            );

            return GetCustomerVouchersResponse.failure(
                    "Hệ thống tạm thời chưa thể xử lý yêu cầu voucher."
            );
        }
    }

    @Tool(description = """
        Áp dụng một voucher đã được chọn vào hóa đơn.

        Chỉ gọi Tool này sau khi:

        1. getCustomerVouchers trả về isSuccess bằng true;
        2. Danh sách vouchers không rỗng;
        3. Đã chọn voucher tốt nhất từ danh sách;
        4. Đã có invoiceId hợp lệ.

        Không được tự tạo voucherCode không xuất hiện trong kết quả
        của getCustomerVouchers.

        Tool sẽ kiểm tra lại quyền sở hữu voucher, hạn sử dụng,
        trạng thái sử dụng, giá trị tối thiểu và trạng thái hóa đơn.

        Chỉ thông báo áp dụng thành công khi response có:
        isSuccess bằng true và applied bằng true.

        Nếu isSuccess bằng false, đọc message và giải thích lỗi
        nghiệp vụ cho người dùng. Không tự động gọi lại cùng tham số.
        """)
    public ApplyVoucherResponse applyVoucherToInvoice(
            ApplyVoucherRequest request) {

        if (request == null) {
            return ApplyVoucherResponse.failure(
                    null,
                    null,
                    "Thiếu thông tin hóa đơn và voucher."
            );
        }

        if (request.invoiceId() == null
                || request.invoiceId().isBlank()) {

            return ApplyVoucherResponse.failure(
                    null,
                    request.voucherCode(),
                    "Thiếu mã hóa đơn."
            );
        }

        if (request.voucherCode() == null
                || request.voucherCode().isBlank()) {

            return ApplyVoucherResponse.failure(
                    request.invoiceId(),
                    null,
                    "Thiếu mã voucher."
            );
        }

        String invoiceId = request.invoiceId()
                .strip()
                .toUpperCase(Locale.ROOT);

        String voucherCode = request.voucherCode()
                .strip()
                .toUpperCase(Locale.ROOT);

        if (!INVOICE_ID_PATTERN.matcher(invoiceId).matches()) {
            return ApplyVoucherResponse.failure(
                    invoiceId,
                    voucherCode,
                    "Mã hóa đơn không đúng định dạng. "
                    + "Giá trị hợp lệ có dạng HD999."
            );
        }

        if (!VOUCHER_CODE_PATTERN.matcher(voucherCode).matches()) {
            return ApplyVoucherResponse.failure(
                    invoiceId,
                    voucherCode,
                    "Mã voucher không đúng định dạng."
            );
        }

        ApplyVoucherRequest normalizedRequest =
                new ApplyVoucherRequest(
                        invoiceId,
                        voucherCode
                );

        try {
            return applicationService.applyVoucher(
                    normalizedRequest
            );
        }
        catch (VoucherBusinessException exception) {
            /*
             * Exception nghiệp vụ bị chặn tại Tool boundary.
             * Nó không được phép làm gián đoạn Spring AI.
             */
            return ApplyVoucherResponse.failure(
                    invoiceId,
                    voucherCode,
                    exception.getMessage()
            );
        }
        catch (DataAccessException exception) {
            LOGGER.error(
                    "Lỗi database khi áp dụng voucher {} vào {}",
                    voucherCode,
                    invoiceId,
                    exception
            );

            return ApplyVoucherResponse.failure(
                    invoiceId,
                    voucherCode,
                    "Hệ thống tạm thời chưa thể cập nhật hóa đơn. "
                    + "Vui lòng thử lại sau."
            );
        }
        catch (RuntimeException exception) {
            LOGGER.error(
                    "Lỗi ngoài dự kiến khi áp dụng voucher",
                    exception
            );

            return ApplyVoucherResponse.failure(
                    invoiceId,
                    voucherCode,
                    "Hệ thống chưa thể áp dụng voucher vào lúc này."
            );
        }
    }
}
```

## 10. Cấu hình Clock nghiệp vụ

### 10.1. TimeConfig.java

```java
package com.rhotels.crm.config;

import java.time.Clock;
import java.time.ZoneId;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration(proxyBeanMethods = false)
public class TimeConfig {

    @Bean
    public Clock businessClock() {
        return Clock.system(
                ZoneId.of("Asia/Ho_Chi_Minh")
        );
    }
}
```

Inject `Clock` thay vì gọi trực tiếp `LocalDate.now()` giúp:

- Thống nhất múi giờ nghiệp vụ;
- Dễ viết unit test;
- Có thể giả lập voucher hết hạn;
- Tránh kết quả khác nhau giữa các máy chủ.

## 11. System Prompt cho CRM Support Agent

```text
[VAI TRÒ]

Bạn là CRM Support Agent của R-Hotels.

[NHIỆM VỤ]

Bạn hỗ trợ khách hàng tra cứu voucher và áp dụng voucher tốt nhất
vào hóa đơn đặt phòng.

[QUY TẮC XÁC ĐỊNH KHÁCH HÀNG]

1. Đọc lịch sử hội thoại được cung cấp bởi ChatMemory.
2. Chỉ sử dụng Customer ID đã được người dùng cung cấp hoặc đã
   được hệ thống xác minh.
3. Customer ID có dạng KH theo sau bởi chữ số, ví dụ KH888.
4. Nếu chưa có Customer ID, phải hỏi người dùng.
5. Tuyệt đối không tự bịa hoặc suy đoán Customer ID.
6. Không được dùng số điện thoại trực tiếp làm Customer ID.
   Nếu chỉ có số điện thoại nhưng chưa có cơ chế tra cứu ánh xạ,
   hãy yêu cầu Customer ID hoặc sử dụng dịch vụ định danh được
   hệ thống cung cấp.

[QUY TRÌNH ÁP DỤNG VOUCHER]

1. Xác định Customer ID.
2. Xác định invoiceId mà người dùng yêu cầu.
3. Gọi getCustomerVouchers.
4. Kiểm tra isSuccess của Tool 1.
5. Nếu isSuccess = false, dừng quy trình và giải thích message.
6. Nếu vouchers rỗng, thông báo khách hàng không có voucher hợp lệ.
7. Nếu có voucher, chọn mã có discountPercent lớn nhất.
8. Nếu bằng nhau, chọn mã có validUntil sớm hơn.
9. Gọi applyVoucherToInvoice bằng đúng invoiceId của người dùng
   và voucherCode đã chọn từ Tool 1.
10. Kiểm tra isSuccess và applied của Tool 2.
11. Chỉ tuyên bố áp dụng thành công khi:
    isSuccess = true và applied = true.
12. Nếu isSuccess = true và applied = false, giải thích rằng
    voucher đã được áp dụng từ trước.
13. Nếu isSuccess = false, đọc message và thông báo lỗi nghiệp vụ.
14. Không gọi lại Tool liên tục với cùng bộ tham số bị lỗi.

[QUY TẮC AN TOÀN]

- Không áp dụng voucher nếu người dùng chưa yêu cầu hành động đó.
- Không đổi invoiceId do người dùng cung cấp.
- Không tự tạo voucherCode.
- Không sử dụng voucher không xuất hiện trong Tool 1.
- Không bỏ qua trạng thái hóa đơn.
- Không tiết lộ lỗi SQL, stack trace hoặc thông tin nội bộ.
- Không khẳng định database đã cập nhật nếu Tool 2 chưa xác nhận.

[ĐỊNH DẠNG PHẢN HỒI]

Khi thành công, thông báo:

- Mã voucher;
- Phần trăm giảm;
- Số tiền trước giảm;
- Số tiền được giảm;
- Số tiền cuối cùng;
- Mã hóa đơn.

Khi thất bại, giải thích ngắn gọn lỗi nghiệp vụ và hướng xử lý.
```

## 12. Cấu hình ChatMemory và ChatClient

### 12.1. CrmAgentConfig.java

```java
package com.rhotels.crm.config;

import javax.sql.DataSource;

import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.chat.client.advisor
        .MessageChatMemoryAdvisor;
import org.springframework.ai.chat.memory.ChatMemory;
import org.springframework.ai.chat.memory.MessageWindowChatMemory;
import org.springframework.ai.chat.memory.repository.jdbc
        .JdbcChatMemoryRepository;
import org.springframework.ai.chat.memory.repository.jdbc
        .JdbcChatMemoryRepositoryDialect;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.transaction.PlatformTransactionManager;

import com.rhotels.crm.tool.CrmSupportTools;

@Configuration(proxyBeanMethods = false)
public class CrmAgentConfig {

    private static final String CRM_SYSTEM_PROMPT = """
        Bạn là CRM Support Agent của R-Hotels.

        Hãy đọc lịch sử hội thoại để tìm Customer ID đã được
        người dùng cung cấp.

        Nếu chưa có Customer ID, hãy hỏi lại. Không tự bịa ID.

        Khi người dùng yêu cầu áp dụng voucher tốt nhất:

        1. Gọi getCustomerVouchers;
        2. Chỉ tiếp tục nếu isSuccess bằng true;
        3. Chọn voucher có discountPercent lớn nhất;
        4. Nếu bằng nhau, chọn voucher hết hạn sớm hơn;
        5. Gọi applyVoucherToInvoice;
        6. Chỉ báo thành công khi Tool 2 xác nhận thành công.

        Nếu Tool trả về isSuccess bằng false, hãy đọc message,
        giải thích cho người dùng và không lặp lại cùng Tool call.

        Không được tiết lộ lỗi kỹ thuật nội bộ.
        """;

    @Bean
    public JdbcChatMemoryRepository crmChatMemoryRepository(
            JdbcTemplate jdbcTemplate,
            DataSource dataSource,
            PlatformTransactionManager transactionManager) {

        return JdbcChatMemoryRepository.builder()
                .jdbcTemplate(jdbcTemplate)
                .dialect(
                    JdbcChatMemoryRepositoryDialect.from(dataSource)
                )
                .transactionManager(transactionManager)
                .build();
    }

    @Bean
    public ChatMemory crmChatMemory(
            JdbcChatMemoryRepository repository) {

        return MessageWindowChatMemory.builder()
                .chatMemoryRepository(repository)
                .maxMessages(40)
                .build();
    }

    @Bean
    public ChatClient crmChatClient(
            ChatClient.Builder builder,
            ChatMemory crmChatMemory,
            CrmSupportTools crmSupportTools) {

        MessageChatMemoryAdvisor memoryAdvisor =
                MessageChatMemoryAdvisor.builder(crmChatMemory)
                        .build();

        return builder
                .defaultSystem(CRM_SYSTEM_PROMPT)
                .defaultAdvisors(memoryAdvisor)
                .defaultTools(crmSupportTools)
                .build();
    }
}
```

## 13. DTO cho REST API

### 13.1. CrmChatRequest.java

```java
package com.rhotels.crm.api;

import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Size;

public record CrmChatRequest(

        @Size(
            max = 36,
            message = "conversationId không hợp lệ"
        )
        String conversationId,

        @NotBlank(message = "message không được để trống")
        @Size(
            max = 4000,
            message = "message không được dài quá 4000 ký tự"
        )
        String message) {
}
```

### 13.2. CrmChatResponse.java

```java
package com.rhotels.crm.api;

public record CrmChatResponse(
        String conversationId,
        boolean newConversation,
        String answer) {
}
```

## 14. REST Controller tích hợp ChatMemory động

### 14.1. CrmChatController.java

```java
package com.rhotels.crm.api;

import java.util.UUID;

import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.chat.memory.ChatMemory;
import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.http.HttpStatus;
import org.springframework.util.StringUtils;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.server.ResponseStatusException;

import jakarta.validation.Valid;

@RestController
@RequestMapping("/api/crm")
public class CrmChatController {

    private final ChatClient chatClient;

    public CrmChatController(
            @Qualifier("crmChatClient")
            ChatClient chatClient) {

        this.chatClient = chatClient;
    }

    @PostMapping("/chat")
    public CrmChatResponse chat(
            @Valid @RequestBody CrmChatRequest request) {

        ResolvedConversation conversation =
                resolveConversationId(
                    request.conversationId()
                );

        String answer = this.chatClient
                .prompt()
                .user(request.message().strip())
                .advisors(advisor -> advisor.param(
                        ChatMemory.CONVERSATION_ID,
                        conversation.conversationId()
                ))
                .call()
                .content();

        return new CrmChatResponse(
                conversation.conversationId(),
                conversation.newConversation(),
                answer
        );
    }

    private ResolvedConversation resolveConversationId(
            String rawConversationId) {

        if (!StringUtils.hasText(rawConversationId)) {
            return new ResolvedConversation(
                    UUID.randomUUID().toString(),
                    true
            );
        }

        String normalizedId = rawConversationId.strip();

        try {
            UUID uuid = UUID.fromString(normalizedId);
            String canonicalId = uuid.toString();

            if (!canonicalId.equalsIgnoreCase(normalizedId)) {
                throw new IllegalArgumentException(
                        "UUID không ở dạng chuẩn"
                );
            }

            return new ResolvedConversation(
                    canonicalId,
                    false
            );
        }
        catch (IllegalArgumentException exception) {
            throw new ResponseStatusException(
                    HttpStatus.BAD_REQUEST,
                    "conversationId phải là UUID hợp lệ",
                    exception
            );
        }
    }

    private record ResolvedConversation(
            String conversationId,
            boolean newConversation) {
    }
}
```

## 15. Ví dụ hoạt động

### 15.1. Lượt đầu chưa có Customer ID

Request:

```json
{
  "message": "Áp dụng mã giảm giá tốt nhất vào hóa đơn HD999."
}
```

AI kiểm tra ChatMemory nhưng chưa thấy Customer ID.

Response:

```json
{
  "conversationId": "2136d57d-83e7-4ed9-84c9-4e0c94193548",
  "newConversation": true,
  "answer": "Bạn vui lòng cung cấp mã khách hàng để tôi tra cứu voucher còn hiệu lực."
}
```

### 15.2. Người dùng cung cấp Customer ID

```json
{
  "conversationId": "2136d57d-83e7-4ed9-84c9-4e0c94193548",
  "message": "Mã khách hàng của tôi là KH888."
}
```

Customer ID được lưu trong ChatMemory thông qua lịch sử hội thoại.

### 15.3. Người dùng yêu cầu tiếp tục

```json
{
  "conversationId": "2136d57d-83e7-4ed9-84c9-4e0c94193548",
  "message": "Tiếp tục áp dụng mã tốt nhất vào HD999 giúp tôi."
}
```

LLM đọc lại lịch sử và thấy:

```text
Customer ID = KH888
Invoice ID = HD999
```

LLM gọi Tool 1:

```json
{
  "customerId": "KH888"
}
```

Tool 1 trả về:

```json
{
  "isSuccess": true,
  "customerId": "KH888",
  "vouchers": [
    {
      "voucherCode": "VIP20",
      "discountPercent": 20,
      "minimumInvoiceAmount": 1000000,
      "validUntil": "2026-12-31"
    },
    {
      "voucherCode": "WELCOME10",
      "discountPercent": 10,
      "minimumInvoiceAmount": 0,
      "validUntil": "2026-11-30"
    }
  ],
  "message": "Đã tìm thấy 2 voucher còn hiệu lực."
}
```

LLM so sánh:

```text
VIP20       = 20%
WELCOME10   = 10%
```

LLM chọn `VIP20` và gọi Tool 2:

```json
{
  "invoiceId": "HD999",
  "voucherCode": "VIP20"
}
```

Tool 2 trả về:

```json
{
  "isSuccess": true,
  "applied": true,
  "invoiceId": "HD999",
  "voucherCode": "VIP20",
  "originalAmount": 5000000,
  "discountAmount": 1000000,
  "finalAmount": 4000000,
  "message": "Đã áp dụng thành công voucher VIP20 cho hóa đơn HD999."
}
```

AI tổng hợp câu trả lời:

> “Tôi đã áp dụng thành công mã VIP20 giảm 20% vào hóa đơn HD999. Giá trị ban đầu là 5.000.000 đồng, số tiền được giảm là 1.000.000 đồng và tổng thanh toán còn lại là 4.000.000 đồng.”

## 16. Phân tích kỹ thuật tool chaining

### 16.1. LLM không gọi trực tiếp phương thức Java

LLM không truy cập trực tiếp `CrmSupportTools`.

Spring AI gửi cho model Tool Definition gồm:

- Tên Tool;
- Description;
- JSON Schema của request;
- Kiểu dữ liệu các trường;
- Trường bắt buộc.

Model trả về một yêu cầu gọi Tool có cấu trúc.

Ví dụ:

```json
{
  "name": "getCustomerVouchers",
  "arguments": {
    "customerId": "KH888"
  }
}
```

Spring AI ánh xạ JSON vào:

```java
GetCustomerVouchersRequest
```

và gọi:

```java
getCustomerVouchers(request)
```

### 16.2. Kết quả Tool 1 được gửi lại cho LLM

Sau khi Tool 1 thực thi, Spring AI serialize:

```java
GetCustomerVouchersResponse
```

thành dữ liệu có cấu trúc và gửi lại cho model dưới dạng Tool Response.

Model nhìn thấy danh sách:

```text
VIP20 → 20%
WELCOME10 → 10%
```

Model áp dụng quy tắc trong System Prompt để chọn `VIP20`.

### 16.3. Model chủ động tạo Tool call thứ hai

Spring AI không tự động lấy trường đầu tiên của Tool 1 rồi gọi Tool 2 bằng mã Java cố định.

Thực tế, LLM đóng vai trò điều phối:

```text
Kết quả Tool 1
→ LLM phân tích
→ LLM quyết định Tool tiếp theo
→ LLM tạo arguments cho Tool 2
```

Model tạo:

```json
{
  "name": "applyVoucherToInvoice",
  "arguments": {
    "invoiceId": "HD999",
    "voucherCode": "VIP20"
  }
}
```

Spring AI thực thi Tool 2, gửi kết quả trở lại model và tiếp tục vòng lặp.

Vòng lặp kết thúc khi model trả về câu trả lời thông thường và không yêu cầu gọi thêm Tool.

### 16.4. Vai trò của ChatMemory

ChatMemory không trực tiếp truyền dữ liệu từ Tool 1 sang Tool 2 trong cùng một lượt.

Trong cùng request, lịch sử trung gian của Tool Calling được Spring AI duy trì trong vòng lặp Tool Calling.

ChatMemory có nhiệm vụ duy trì ngữ cảnh giữa các request khác nhau, ví dụ:

```text
Lượt 1: Người dùng cung cấp Customer ID KH888
Lượt 2: Người dùng yêu cầu áp dụng voucher vào HD999
```

Khi lượt 2 bắt đầu, `MessageChatMemoryAdvisor` tải lại lượt 1 để LLM biết Customer ID là `KH888`.

### 16.5. Vì sao cần DTO có cấu trúc?

Nếu Tool 1 chỉ trả về chuỗi:

```text
VIP20 20%, WELCOME10 10%
```

LLM phải phân tích chuỗi tự do và có thể đọc sai.

Khi Tool trả về Record:

```java
List<VoucherInfo> vouchers
```

model nhận dữ liệu có trường rõ ràng:

```text
voucherCode
discountPercent
minimumInvoiceAmount
validUntil
```

Điều này giúp tool chaining ổn định hơn và giảm ảo tưởng tham số.

## 17. Phân tích chịu lỗi chuyên sâu

### 17.1. Tool 2 phải kiểm tra lại voucher

Không được tin tưởng việc LLM đã chọn đúng voucher.

Ngay cả khi Tool 1 trả về danh sách đúng, LLM vẫn có thể:

- Chọn nhầm voucher;
- Tạo sai voucherCode;
- Dùng voucher của khách hàng khác;
- Gọi Tool 2 sau khi voucher vừa hết hạn;
- Gọi Tool 2 nhiều lần.

Vì vậy, Tool 2 kiểm tra lại toàn bộ điều kiện trong transaction.

### 17.2. Chống áp dụng voucher hai lần

`PESSIMISTIC_WRITE` khóa hóa đơn và voucher trong transaction.

Ngoài ra, Tool kiểm tra:

```java
invoice.getVoucherCode()
```

Nếu cùng voucher đã được áp dụng, Tool trả kết quả idempotent thay vì giảm tiền lần thứ hai.

### 17.3. Transaction nguyên tử

Việc cập nhật gồm hai thao tác:

1. Cập nhật hóa đơn;
2. Đánh dấu voucher đã sử dụng.

Hai thao tác phải nằm trong cùng một transaction.

Nếu cập nhật voucher thất bại, cập nhật hóa đơn cũng phải rollback. Không được để trạng thái:

```text
Hóa đơn đã giảm tiền
nhưng voucher vẫn chưa được đánh dấu sử dụng
```

### 17.4. Không để exception thoát khỏi Tool boundary

`VoucherApplicationService` có thể ném exception nội bộ để rollback.

Tuy nhiên, `CrmSupportTools` bắt exception và chuyển thành response:

```java
ApplyVoucherResponse.failure(...)
```

Nhờ đó, Spring AI vẫn nhận được Tool Response và LLM có thể tiếp tục trả lời người dùng.

## 18. Các lưu ý bảo mật và nghiệp vụ

### 18.1. Customer ID trong ChatMemory không phải bằng chứng xác thực

Một người dùng có thể nhập:

```text
Mã khách hàng của tôi là KH888
```

nhưng điều đó không chứng minh họ thực sự sở hữu tài khoản KH888.

Trong Production, Customer ID nên được lấy từ:

- JWT;
- Session đăng nhập;
- CRM Identity Service;
- OTP xác minh số điện thoại;
- Mapping tài khoản đã xác thực.

ChatMemory chỉ nên dùng để duy trì ngữ cảnh, không thay thế authentication.

### 18.2. Trường hợp chỉ có số điện thoại

Đề bài cho biết người dùng có thể cung cấp số điện thoại hoặc Customer ID. Tuy nhiên, Tool 1 chỉ nhận `customerId`.

LLM không thể tự chuyển số điện thoại thành Customer ID một cách đáng tin cậy.

Hệ thống cần một trong hai giải pháp:

1. Thêm Tool `resolveCustomerIdByPhone`;
2. Tra Customer ID từ hồ sơ người dùng đã đăng nhập.

Nếu chưa có cơ chế này, AI phải yêu cầu người dùng cung cấp Customer ID, không được tự suy đoán.

### 18.3. Kiểm tra quyền sở hữu hóa đơn

Tool 2 lấy `customerId` trực tiếp từ hóa đơn rồi truy vấn voucher của chính khách hàng đó.

Nhờ vậy, voucher của khách hàng A không thể được áp dụng vào hóa đơn của khách hàng B.

Trong Production vẫn cần kiểm tra người dùng đang đăng nhập có quyền truy cập hóa đơn đó.

### 18.4. “Voucher tốt nhất” có thể phức tạp hơn phần trăm giảm

Trong bài tập, voucher tốt nhất được định nghĩa là mã có `discountPercent` lớn nhất.

Trong hệ thống thực, có thể cần xét:

- Mức giảm tối đa;
- Điều kiện tối thiểu;
- Loại phòng;
- Ngày lưu trú;
- Khách sạn áp dụng;
- Thuế và phí;
- Voucher cộng dồn;
- Quyền lợi thành viên.

Đối với nghiệp vụ tài chính quan trọng, nên đưa logic chọn voucher tốt nhất vào service Java thay vì phụ thuộc hoàn toàn vào suy luận của LLM.

Có thể bổ sung Tool:

```text
applyBestVoucherToInvoice(customerId, invoiceId)
```

để backend tự chọn và áp dụng theo thuật toán xác định.

## 19. Kết luận

CRM Support Agent sử dụng Tool Chaining để thực hiện quy trình:

```text
ChatMemory
→ Xác định Customer ID
→ getCustomerVouchers
→ LLM chọn voucher tốt nhất
→ applyVoucherToInvoice
→ Transaction cập nhật database
→ LLM tổng hợp phản hồi
```

Giải pháp đáp ứng các yêu cầu:

- Sử dụng DTO Record thay cho tham số rời rạc;
- Tạo JSON Schema rõ ràng;
- Duy trì Customer ID bằng ChatMemory;
- Tự động gọi liên tiếp hai Tool;
- Chọn voucher có mức giảm cao nhất;
- Kiểm tra dữ liệu phòng thủ;
- Không để lỗi nghiệp vụ làm crash Tool Calling;
- Kiểm tra lại voucher ở backend;
- Chống áp dụng voucher hai lần;
- Sử dụng transaction và khóa database;
- Không công bố thành công khi database chưa xác nhận;
- Trả lỗi nghiệp vụ an toàn cho LLM.

Điểm quan trọng nhất là LLM chỉ đóng vai trò điều phối. Mọi quy tắc ảnh hưởng trực tiếp đến tiền, quyền sở hữu hóa đơn, trạng thái thanh toán và hiệu lực voucher vẫn phải được kiểm tra lại bằng mã Java trong transaction.

## Tài liệu tham khảo

- [Spring AI Reference – Tool Calling](https://docs.spring.io/spring-ai/reference/api/tools.html)
- [Spring AI Reference – Chat Memory](https://docs.spring.io/spring-ai/reference/api/chat-memory.html)
- [Spring AI Reference – Advisors API](https://docs.spring.io/spring-ai/reference/api/advisors.html)
- [Spring Framework – Transaction Management](https://docs.spring.io/spring-framework/reference/data-access/transaction.html)
