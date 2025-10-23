# Turbine Demo ⚡

[![Java](https://img.shields.io/badge/Java-11-orange.svg)](https://www.oracle.com/java/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-2.1.4-brightgreen.svg)](https://spring.io/projects/spring-boot)
[![Spring Cloud](https://img.shields.io/badge/Spring%20Cloud-Greenwich.SR1-blue.svg)](https://spring.io/projects/spring-cloud)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## 專案介紹

Turbine Demo 是一個基於 Spring Cloud Netflix Turbine 的服務監控聚合器，主要用於收集和聚合多個微服務的 Hystrix 熔斷器指標數據。透過 Turbine，我們可以將分散在不同服務實例上的 Hystrix Stream 統一聚合，提供一個集中的監控入口點。

### 🎯 專案特色

- **服務聚合監控** - 自動發現並聚合多個服務實例的 Hystrix 指標
- **即時監控** - 提供即時的熔斷器狀態和性能指標
- **服務發現整合** - 與 Consul 服務註冊中心無縫整合
- **統一監控入口** - 為 Hystrix Dashboard 提供統一的數據源

> 💡 **為什麼選擇 Turbine？**
> - 解決分散式環境下多服務實例監控困難的問題
> - 提供統一的監控入口，簡化監控配置
> - 支援多種服務發現機制（Eureka、Consul、Zookeeper 等）

## 技術棧

### 核心框架
- **Spring Boot 2.1.4** - 應用程式基礎框架
- **Spring Cloud Greenwich.SR1** - 微服務生態系統
- **Netflix Turbine** - Hystrix 指標聚合器

### 服務發現與監控
- **Spring Cloud Consul Discovery** - 服務註冊與發現
- **Spring Boot Actuator** - 應用程式監控端點
- **Netflix Hystrix** - 熔斷器模式實現

### 開發工具與輔助
- **Maven** - 專案建置與依賴管理
- **Java 11** - 程式語言

## 專案結構

```
turbine-demo/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── tw/fengqing/spring/cloud/turbine/
│   │   │       └── TurbineDemoApplication.java    # 主應用程式類別
│   │   └── resources/
│   │       ├── application.properties             # 應用程式配置
│   │       └── bootstrap.properties               # 啟動配置
│   └── test/
│       └── java/
│           └── tw/fengqing/spring/cloud/turbine/
│               └── TurbineDemoApplicationTests.java
├── pom.xml                                        # Maven 配置
└── README.md
```

## 快速開始

### 前置需求
- Java 11 或以上版本
- Maven 3.6 或以上版本
- Consul 服務註冊中心（可透過 Docker 快速啟動）

### 安裝與執行

1. **啟動 Consul 服務註冊中心：**
```bash
# 使用 Docker 啟動 Consul
docker run -d --name consul -p 8500:8500 consul:latest
```

2. **克隆此專案：**
```bash
git clone <repository-url>
cd turbine-demo
```

3. **編譯專案：**
```bash
mvn clean compile
```

4. **執行應用程式：**
```bash
mvn spring-boot:run
```

5. **驗證服務啟動：**
```bash
# 檢查 Turbine 服務狀態
curl http://localhost:9000/actuator/health

# 訪問 Turbine Stream
curl http://localhost:9000/turbine.stream?cluster=customer-service
```

## 配置說明

### 核心配置

```properties
# application.properties 主要設定
server.port=9000

# 健康檢查端點配置
management.endpoint.health.show-details=always

# Consul 服務發現配置
spring.cloud.consul.host=localhost
spring.cloud.consul.port=8500
spring.cloud.consul.discovery.prefer-ip-address=true

# Turbine 聚合配置
turbine.aggregator.cluster-config=customer-service
turbine.app-config=customer-service
```

### 重要程式碼說明

```java
@SpringBootApplication
@EnableTurbine  // 啟用 Turbine 功能
public class TurbineDemoApplication {
    
    public static void main(String[] args) {
        SpringApplication.run(TurbineDemoApplication.class, args);
    }
}
```

**程式碼註解：**
- `@EnableTurbine` 註解啟用 Turbine 功能，自動配置 Hystrix 指標聚合
- Turbine 會自動發現配置的服務實例並聚合其 Hystrix Stream

## 使用方式

### 1. 配置 Hystrix Dashboard

在 Hystrix Dashboard 中配置 Turbine Stream URL：
```
http://localhost:9000/turbine.stream?cluster=customer-service
```

### 2. 監控多個服務

修改 `application.properties` 中的配置：
```properties
# 監控多個服務
turbine.aggregator.cluster-config=customer-service,waiter-service
turbine.app-config=customer-service,waiter-service
```

### 3. 自定義集群配置

```properties
# 自定義集群名稱
turbine.aggregator.cluster-config=my-custom-cluster
turbine.app-config=customer-service
```

## 監控端點

| 端點 | 說明 | 範例 |
|------|------|------|
| `/actuator/health` | 服務健康狀態 | `GET /actuator/health` |
| `/turbine.stream` | Turbine 聚合流 | `GET /turbine.stream?cluster=customer-service` |
| `/actuator/info` | 應用程式資訊 | `GET /actuator/info` |

## 進階配置

### 環境變數配置
```bash
# 生產環境配置
export CONSUL_HOST=consul.production.com
export CONSUL_PORT=8500
export TURBINE_CLUSTER=customer-service,waiter-service
```

### 自定義 Turbine 配置
```properties
# 自定義 Turbine 配置
turbine.instanceUrlSuffix=/hystrix.stream
turbine.aggregator.cluster-config=customer-service
turbine.app-config=customer-service
turbine.clusterNameExpression="'customer-service'"
```

## 故障排除

### 常見問題

| 問題 | 原因 | 解決方案 |
|------|------|----------|
| 無法連接到 Consul | Consul 服務未啟動 | 檢查 Consul 服務狀態 |
| Turbine Stream 為空 | 目標服務未提供 Hystrix Stream | 確認目標服務已啟用 Hystrix |
| 服務發現失敗 | 網路連線問題 | 檢查網路配置和防火牆設定 |

### 日誌配置
```properties
# 啟用 Turbine 詳細日誌
logging.level.com.netflix.turbine=DEBUG
logging.level.org.springframework.cloud.netflix.turbine=DEBUG
```

## 最佳實踐

### 🔒 生產環境建議

- **高可用性** - 部署多個 Turbine 實例確保監控不中斷
- **安全性** - 配置適當的網路安全組和防火牆規則
- **效能優化** - 根據服務數量調整 Turbine 的聚合配置
- **監控告警** - 整合現有監控系統，設定適當的告警規則

### ⚠️ 重要提醒

| 項目 | 說明 | 建議做法 |
|------|------|----------|
| 服務發現 | 確保 Consul 高可用 | 部署 Consul 集群 |
| 網路連線 | Turbine 與服務間連線 | 配置適當的網路策略 |
| 資源使用 | 監控 Turbine 資源消耗 | 定期檢查記憶體和 CPU 使用率 |

## 參考資源

- [Spring Cloud Netflix Turbine 官方文件](https://cloud.spring.io/spring-cloud-netflix/multi/multi__circuit_breaker_hystrix_clients.html#_turbine)
- [Netflix Turbine GitHub](https://github.com/Netflix/Turbine)
- [Spring Cloud 微服務實戰課程](https://blog.fengqing.tw/)

## 授權說明

本專案採用 MIT 授權條款，詳見 LICENSE 檔案。

## 關於我們

我們主要專注在敏捷專案管理、物聯網（IoT）應用開發和領域驅動設計（DDD）。喜歡把先進技術和實務經驗結合，打造好用又靈活的軟體解決方案。

## 聯繫我們

- **FB 粉絲頁**：[風清雲談 | Facebook](https://www.facebook.com/profile.php?id=61576838896062)
- **LinkedIn**：[linkedin.com/in/chu-kuo-lung](https://www.linkedin.com/in/chu-kuo-lung)
- **YouTube 頻道**：[雲談風清 - YouTube](https://www.youtube.com/channel/UCXDqLTdCMiCJ1j8xGRfwEig)
- **風清雲談 部落格**：[風清雲談](https://blog.fengqing.tw/)
- **電子郵件**：[fengqing.tw@gmail.com](mailto:fengqing.tw@gmail.com)

---

**📅 最後更新：2025年1月**  
**👨‍💻 維護者：風清雲談團隊**
