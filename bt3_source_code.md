# Mã nguồn API Đăng ký mở tài khoản (Spring Boot)

## 1. Sơ đồ kiến trúc (Architecture Diagram)

```mermaid
sequenceDiagram
    participant Client
    participant Controller as AccountController
    participant Service as AccountService
    participant Repository as AccountRepository
    participant DB as Database

    Client->>Controller: POST /api/v1/accounts/register (RegisterRequestDTO)
    activate Controller
    Controller->>Controller: Validate Input (@Valid)
    alt Invalid Input
        Controller-->>Client: 400 Bad Request (Validation Errors)
    else Valid Input
        Controller->>Service: registerAccount(requestDTO)
        activate Service
        Service->>Repository: existsByCitizenId(citizenId)
        activate Repository
        Repository-->>Service: boolean (false)
        deactivate Repository
        Service->>Service: Generate Account Number
        Service->>Repository: save(AccountEntity)
        activate Repository
        Repository-->>DB: INSERT INTO accounts
        DB-->>Repository: Success (Generated ID)
        Repository-->>Service: AccountEntity (with ID)
        deactivate Repository
        Service-->>Controller: RegisterResponseDTO
        deactivate Service
        Controller-->>Client: 201 Created (RegisterResponseDTO)
    end
    deactivate Controller
```

## 2. Mã nguồn (Source Code)

### 2.1 Entity: `Account.java`
```java
package com.abcbank.ekyc.entity;

import jakarta.persistence.*;
import lombok.Data;
import java.time.LocalDateTime;

/**
 * Lớp Entity đại diện cho bảng 'accounts' trong cơ sở dữ liệu.
 * Lưu trữ thông tin tài khoản ngân hàng cơ bản của khách hàng.
 */
@Entity
@Table(name = "accounts")
@Data
public class Account {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long accountId;

    @Column(nullable = false, unique = true)
    private String accountNumber;

    @Column(nullable = false)
    private String fullName;

    @Column(nullable = false, unique = true)
    private String phone;

    @Column(nullable = false, unique = true)
    private String email;

    @Column(nullable = false, unique = true, length = 12)
    private String citizenId;

    @Column(nullable = false)
    @Enumerated(EnumType.STRING)
    private AccountStatus status;

    private LocalDateTime createdAt;

    @PrePersist
    protected void onCreate() {
        this.createdAt = LocalDateTime.now();
    }
}
```

### 2.2 Enum: `AccountStatus.java`
```java
package com.abcbank.ekyc.entity;

/**
 * Trạng thái của tài khoản trong hệ thống.
 */
public enum AccountStatus {
    PENDING,
    ACTIVE,
    BLOCKED
}
```

### 2.3 Repository: `AccountRepository.java`
```java
package com.abcbank.ekyc.repository;

import com.abcbank.ekyc.entity.Account;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

/**
 * Lớp Repository cung cấp các phương thức thao tác với cơ sở dữ liệu cho Entity Account.
 */
@Repository
public interface AccountRepository extends JpaRepository<Account, Long> {
    // Kiểm tra xem số CCCD đã tồn tại trong hệ thống chưa
    boolean existsByCitizenId(String citizenId);
    
    // Kiểm tra xem email hoặc SĐT đã tồn tại chưa
    boolean existsByEmail(String email);
    boolean existsByPhone(String phone);
}
```

### 2.4 DTO Request: `RegisterRequestDTO.java`
```java
package com.abcbank.ekyc.dto;

import jakarta.validation.constraints.Email;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Pattern;
import lombok.Data;

/**
 * Lớp DTO chứa dữ liệu đầu vào từ phía Client khi yêu cầu mở tài khoản.
 * Có áp dụng Data Validation để đảm bảo dữ liệu hợp lệ trước khi vào Controller.
 */
@Data
public class RegisterRequestDTO {

    @NotBlank(message = "Họ và tên không được để trống")
    private String fullName;

    @NotBlank(message = "Số điện thoại không được để trống")
    @Pattern(regexp = "^(0|\\+84)[3|5|7|8|9][0-9]{8}$", message = "Số điện thoại không đúng định dạng")
    private String phone;

    @NotBlank(message = "Email không được để trống")
    @Email(message = "Email không đúng định dạng")
    private String email;

    @NotBlank(message = "Số CCCD không được để trống")
    @Pattern(regexp = "^[0-9]{12}$", message = "Số CCCD phải bao gồm đúng 12 chữ số")
    private String citizenId;
}
```

### 2.5 DTO Response: `RegisterResponseDTO.java`
```java
package com.abcbank.ekyc.dto;

import com.abcbank.ekyc.entity.AccountStatus;
import lombok.Builder;
import lombok.Data;

/**
 * Lớp DTO chứa dữ liệu trả về cho Client sau khi đăng ký tài khoản thành công.
 */
@Data
@Builder
public class RegisterResponseDTO {
    private Long accountId;
    private String accountNumber;
    private AccountStatus status;
}
```

### 2.6 Service Interface: `AccountService.java`
```java
package com.abcbank.ekyc.service;

import com.abcbank.ekyc.dto.RegisterRequestDTO;
import com.abcbank.ekyc.dto.RegisterResponseDTO;

/**
 * Interface định nghĩa các nghiệp vụ liên quan đến tài khoản.
 */
public interface AccountService {
    /**
     * Đăng ký mở tài khoản ngân hàng cơ bản.
     * @param request thông tin đăng ký từ client
     * @return DTO chứa thông tin tài khoản vừa tạo
     */
    RegisterResponseDTO registerAccount(RegisterRequestDTO request);
}
```

### 2.7 Service Implementation: `AccountServiceImpl.java`
```java
package com.abcbank.ekyc.service.impl;

import com.abcbank.ekyc.dto.RegisterRequestDTO;
import com.abcbank.ekyc.dto.RegisterResponseDTO;
import com.abcbank.ekyc.entity.Account;
import com.abcbank.ekyc.entity.AccountStatus;
import com.abcbank.ekyc.repository.AccountRepository;
import com.abcbank.ekyc.service.AccountService;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.Random;

/**
 * Lớp cài đặt (Implementation) cho các nghiệp vụ tài khoản.
 */
@Service
@RequiredArgsConstructor
public class AccountServiceImpl implements AccountService {

    private final AccountRepository accountRepository;

    @Override
    @Transactional
    public RegisterResponseDTO registerAccount(RegisterRequestDTO request) {
        // 1. Kiểm tra sự tồn tại của CCCD, Email, Phone
        if (accountRepository.existsByCitizenId(request.getCitizenId())) {
            throw new IllegalArgumentException("Số CCCD đã được đăng ký trong hệ thống.");
        }
        if (accountRepository.existsByEmail(request.getEmail())) {
            throw new IllegalArgumentException("Email đã được sử dụng.");
        }
        if (accountRepository.existsByPhone(request.getPhone())) {
            throw new IllegalArgumentException("Số điện thoại đã được sử dụng.");
        }

        // 2. Tạo đối tượng Account mới
        Account account = new Account();
        account.setFullName(request.getFullName());
        account.setEmail(request.getEmail());
        account.setPhone(request.getPhone());
        account.setCitizenId(request.getCitizenId());
        
        // Trạng thái ban đầu luôn là PENDING chờ xác thực eKYC (Khuôn mặt, mặt CCCD)
        account.setStatus(AccountStatus.PENDING);
        
        // Sinh số tài khoản tự động (Ví dụ: 10 số ngẫu nhiên)
        account.setAccountNumber(generateAccountNumber());

        // 3. Lưu vào Database
        Account savedAccount = accountRepository.save(account);

        // 4. Trả về kết quả
        return RegisterResponseDTO.builder()
                .accountId(savedAccount.getAccountId())
                .accountNumber(savedAccount.getAccountNumber())
                .status(savedAccount.getStatus())
                .build();
    }

    /**
     * Hàm phụ trợ (Helper method) để sinh số tài khoản ngẫu nhiên.
     */
    private String generateAccountNumber() {
        Random random = new Random();
        long number = 1000000000L + (long)(random.nextDouble() * 9000000000L);
        return String.valueOf(number);
    }
}
```

### 2.8 Controller: `AccountController.java`
```java
package com.abcbank.ekyc.controller;

import com.abcbank.ekyc.dto.RegisterRequestDTO;
import com.abcbank.ekyc.dto.RegisterResponseDTO;
import com.abcbank.ekyc.service.AccountService;
import jakarta.validation.Valid;
import lombok.RequiredArgsConstructor;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

/**
 * Controller xử lý các yêu cầu HTTP liên quan đến Account.
 */
@RestController
@RequestMapping("/api/v1/accounts")
@RequiredArgsConstructor
public class AccountController {

    private final AccountService accountService;

    /**
     * API Endpoint: Đăng ký mở tài khoản cơ bản.
     * Yêu cầu dữ liệu đầu vào phải đi qua Validation (@Valid).
     * 
     * @param request DTO đầu vào
     * @return Kết quả đăng ký
     */
    @PostMapping("/register")
    public ResponseEntity<RegisterResponseDTO> registerAccount(@Valid @RequestBody RegisterRequestDTO request) {
        // Giao việc xử lý nghiệp vụ cho tầng Service
        RegisterResponseDTO response = accountService.registerAccount(request);
        
        // Trả về status code 201 (Created) khi tạo tài khoản thành công
        return new ResponseEntity<>(response, HttpStatus.CREATED);
    }
}
```
