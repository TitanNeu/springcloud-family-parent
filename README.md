# Spring Cloud Family Demo

多组件连通器 Demo，包含 Eureka 注册中心、服务提供者、服务消费者、Spring Cloud Gateway、Spring Cloud Config Server，以及 Redis/MongoDB/Elasticsearch/Kafka 相关示例。

## 版本基线

| 组件 | 版本 |
| --- | --- |
| Java | 17+，本机已使用 JDK 21 验证 |
| Spring Boot | 3.5.14 |
| Spring Cloud | 2025.0.2 |
| Spring Cloud Netflix | 4.3.x |
| Spring Cloud Gateway | 4.3.x |
| Elasticsearch REST High Level Client | 7.17.29 |
| Hadoop Client | 3.4.2 |
| Kafka Clients | 4.2.0 |
| Commons IO | 2.20.0 |
| Lombok | 1.18.42 |

## 模块说明

| 模块 | 端口 | 说明 |
| --- | --- | --- |
| `eureka-server-zone` | 8761 | Eureka Server，启用 HTTP Basic |
| `eureka-service-provider` | 8081 | 服务提供者，提供 `/provider/**` 示例接口 |
| `eureka-service-consumer` | 8082 | 服务消费者，通过服务名调用 provider/gateway |
| `redis-relative-service` | 8083 | Redis、缓存、MongoDB 示例 |
| `springcloud-config-server` | 8084 | Spring Cloud Config Server |
| `springcloud-gateway` | 8086 | Spring Cloud Gateway，转发 `/proxy/test1` |
| `elasticsearch-relative-service` | 8087 | Elasticsearch、Kafka、BulkProcessor 示例 |

## 环境准备

必须安装：

- JDK 17 或更高版本
- Maven 3.8 或更高版本

按需启动的中间件：

- Redis：`127.0.0.1:6379`
- MongoDB：`localhost:27017`
- Elasticsearch：`localhost:9200`
- Kafka：`localhost:9092`

Config Server 默认读取 Git 仓库 `https://github.com/TitanNeu/project-configs` 的 `/configs-test`。如果仓库需要认证，通过环境变量传入：

```bash
export CONFIG_GIT_USERNAME=your-user
export CONFIG_GIT_PASSWORD=your-token
```

## 构建

```bash
export JAVA_HOME=/Library/Java/JavaVirtualMachines/temurin-21.jdk/Contents/Home
mvn package -DskipTests
```

如需运行测试：

```bash
mvn test
```

注意：部分测试会访问本地 Redis 或 Elasticsearch，未启动对应中间件时会失败。

## 启动顺序

先启动注册中心：

```bash
java -jar eureka-server-zone/target/eureka-server-zone-1.0-SNAPSHOT.jar
```

再按需启动业务组件：

```bash
java -jar eureka-service-provider/target/eureka-service-provider-1.0-SNAPSHOT.jar
java -jar eureka-service-consumer/target/eureka-service-consumer-1.0-SNAPSHOT.jar
java -jar springcloud-gateway/target/springcloud-gateway-1.0-SNAPSHOT.jar
java -jar springcloud-config-server/target/springcloud-config-server-1.0-SNAPSHOT.jar
java -jar redis-relative-service/target/redis-relative-service-1.0-SNAPSHOT.jar
java -jar elasticsearch-relative-service/target/elasticsearch-relative-service-1.0-SNAPSHOT.jar
```

Eureka 控制台：

```text
http://localhost:8761
username: chinadick
password: chinadick
```

## 快速验证

Provider 直连：

```bash
curl http://localhost:8081/provider/test1
```

Consumer 通过 Eureka 调用 Provider：

```bash
curl http://localhost:8082/consumer/test1
```

Gateway 转发：

```bash
curl http://localhost:8086/proxy/test1
```

Consumer 读取 Config：

```bash
curl http://localhost:8082/getConfig
```

## 安全与 CVE 加固点

- 升级 Spring Boot、Spring Cloud、Spring Security、Tomcat、Jackson、Netty、Logback 等由 BOM 管理的基础依赖。
- 移除旧版 `WebSecurityConfigurerAdapter`，改为 Spring Security 6 的 `SecurityFilterChain`。
- 移除明文 Config Git 账号密码，改为 `CONFIG_GIT_USERNAME`、`CONFIG_GIT_PASSWORD` 环境变量。
- Redis 配置键迁移到 `spring.data.redis.*`。
- Redis JSON 序列化移除 `LaissezFaireSubTypeValidator`，改为限定包名的 `BasicPolymorphicTypeValidator`。
- Actuator 默认只暴露 `health,info`，关闭 `shutdown` 端点。
- 测试代码迁移到 JUnit Jupiter。

## 已验证

```bash
mvn package -DskipTests
```

验证结果：父工程及全部 7 个子模块打包成功。

运行验证：`eureka-server-zone` 已在本机 JDK 21 下启动到 `Tomcat started on port 8761` 和 `Started EurekaServerApp`。
