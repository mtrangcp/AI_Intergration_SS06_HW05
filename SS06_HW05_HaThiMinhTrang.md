# 1. Phân Tích Nguyên Nhân

Lỗi 1 (Self-Invocation):
Spring AOP tạo ra một Dynamic Proxy bao bọc bean BankTransactionService. Khi bên ngoài gọi executeTransfer(), cuộc gọi đi qua Proxy. Tuy nhiên, lệnh this.writeAuditLog(...) bên trong class thực chất là gọi trực tiếp trên instance thực (this), không qua Proxy. Do đó, annotation @Async bị bỏ qua và phương thức chạy đồng bộ (blocking thread chính 2 giây).

Lỗi 2 (Trôi Ngữ Cảnh Security / Context Propagation):
SecurityContextHolder theo mặc định sử dụng chiến lược MODE_THREADLOCAL, lưu trữ dữ liệu trong bộ nhớ riêng của từng Thread. Khi một phương thức chạy bất đồng bộ trên một Thread mới (Async Thread Pool), SecurityContext từ Thread chính của HTTP Request không tự động được sao chép sang. Dẫn đến SecurityContextHolder.getContext().getAuthentication() trả về null, gây ra lỗi NullPointerException.

# 2. Mã Nguồn Refactor

File Cấu Hình Task Executor (AsyncSecurityConfig.java)

```Java
package com.rikkeipay.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.scheduling.annotation.EnableAsync;
import org.springframework.scheduling.concurrent.ThreadPoolTaskExecutor;
import org.springframework.security.task.DelegatingSecurityContextAsyncTaskExecutor;

import java.util.concurrent.Executor;

@Configuration
@EnableAsync
public class AsyncSecurityConfig {

    @Bean(name = "auditTaskExecutor")
    public Executor auditTaskExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(5);
        executor.setMaxPoolSize(10);
        executor.setQueueCapacity(25);
        executor.setThreadNamePrefix("AuditThread-");
        executor.initialize();

        // Wrap executor để tự động propagate SecurityContext sang Async Thread
        return new DelegatingSecurityContextAsyncTaskExecutor(executor);
    }
}
```

Lớp Dịch Vụ Audit Log Riêng Biệt (AuditLogService.java)

```Java
package com.rikkeipay.service;

import org.springframework.scheduling.annotation.Async;
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.stereotype.Service;

@Service
public class AuditLogService {

    @Async("auditTaskExecutor")
    public void writeAuditLog(String toAccount, double amount) {
        // Lấy thông tin người dùng từ SecurityContext đã được lan truyền an toàn
        var authentication = SecurityContextHolder.getContext().getAuthentication();
        String currentUser = (authentication != null) ? authentication.getName() : "ANONYMOUS";

        String threadName = Thread.currentThread().getName();
        System.out.println("[" + threadName + "] Audit log: transaction initiated by user " + currentUser);

        try {
            Thread.sleep(2000); // Giả lập ghi log tốn thời gian
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }

        System.out.println("[" + threadName + "] Audit log successfully written to database for transaction to " + toAccount);
    }
}
```

Refactor Service Chính (BankTransactionService.java)

```Java
package com.rikkeipay.service;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;

@Service
public class BankTransactionService {

    private final AuditLogService auditLogService;

    @Autowired
    public BankTransactionService(AuditLogService auditLogService) {
        this.auditLogService = auditLogService;
    }

    public void executeTransfer(String toAccount, double amount) {
        String mainThread = Thread.currentThread().getName();
        System.out.println("[" + mainThread + "] Core Banking: Transferred " + amount + " to account " + toAccount);

        // Gọi phương thức bất đồng bộ thông qua Bean Proxy đã tách
        auditLogService.writeAuditLog(toAccount, amount);

        System.out.println("[" + mainThread + "] Core Banking API Response sent to client instantly!");
    }
}
```

# Console Log

2026-08-19T22:30:00.100+07:00 INFO --- User 'john_doe' authenticated successfully.
[http-nio-8080-exec-1] Core Banking: Transferred 500000.0 to account 987654321
[http-nio-8080-exec-1] Core Banking API Response sent to client instantly!
[AuditThread-1] Audit log: transaction initiated by user john_doe
[AuditThread-1] Audit log successfully written to database for transaction to 987654321
