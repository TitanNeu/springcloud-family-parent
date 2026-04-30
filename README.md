# Spring Cloud Family Demo

多组件连通器 Demo，包含 Eureka 注册中心、服务提供者、服务消费者、Spring Cloud Gateway、Spring Cloud Config Server，以及 Redis/MongoDB/Elasticsearch/Kafka 相关示例。

## 目录

- [版本基线](#版本基线)
- [模块说明](#模块说明)
- [环境准备](#环境准备)
- [构建](#构建)
- [本地组件适配](#本地组件适配)
- [启动顺序](#启动顺序)
- [快速验证](#快速验证)
- [配置说明](#配置说明)
- [安全与 CVE 加固点](#安全与-cve-加固点)
- [常见问题](#常见问题)
- [已验证](#已验证)

## 版本基线

| 组件 | 版本 |
| --- | --- |
| Java | 本机 JDK 25 运行；编译字节码保持 Java 17 以兼容 Spring 生态 |
| Spring Boot | 4.0.5 |
| Spring Cloud | 2025.1.1 |
| Spring Cloud Netflix | 5.0.x |
| Spring Cloud Gateway | 5.0.x，使用 `spring-cloud-starter-gateway-server-webflux` |
| Elasticsearch | 本机 `elasticsearch-full 7.17.4`，客户端 `7.17.4` |
| Redis | 本机 `8.6.2`，Spring Data Redis/Lettuce 由 Boot 4 BOM 管理 |
| MongoDB | 本机 `8.2.7`，mongosh `2.8.2`，MongoDB Java Driver 由 Boot 4 BOM 管理 |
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

- JDK 25。当前工程使用 `maven.compiler.release=17` 输出 Java 17 字节码，可在 JDK 25 上运行。
- Maven 3.6.3 或更高版本。

按需启动的中间件：

- Redis `8.6.2`：`127.0.0.1:6379`
- MongoDB `8.2.7`：`localhost:27017`
- Elasticsearch `7.17.4`：`localhost:9200`
- Kafka `4.2.0`：`localhost:9092`，示例模块使用 `kafka-clients 4.2.0`。

运行前可先检查端口占用：

```bash
lsof -i :8761
lsof -i :8081
lsof -i :8082
lsof -i :8083
lsof -i :8084
lsof -i :8086
lsof -i :8087
```

Config Server 默认读取 Git 仓库 `https://github.com/TitanNeu/project-configs` 的 `/configs-test`。如果仓库需要认证，通过环境变量传入：

```bash
export CONFIG_GIT_USERNAME=your-user
export CONFIG_GIT_PASSWORD=your-token
```

## 构建

```bash
export JAVA_HOME=/path/to/jdk-25
mvn -v
mvn package -DskipTests
```

如需运行测试：

```bash
mvn test
```

注意：部分测试会访问本地 Redis 或 Elasticsearch，未启动对应中间件时会失败。

单模块构建示例：

```bash
mvn -pl eureka-server-zone -am package -DskipTests
mvn -pl redis-relative-service -am package -DskipTests
mvn -pl elasticsearch-relative-service -am package -DskipTests
```

## 本地组件适配

- Elasticsearch：`elasticsearch-relative-service` 使用 `elasticsearch-rest-high-level-client 7.17.4`，默认连接 `http://localhost:9200`，与本机 `elasticsearch-full 7.17.4` 对齐。
- Redis：`redis-relative-service` 使用 Boot 4 管理的 Spring Data Redis/Lettuce，默认连接 `127.0.0.1:6379`，可直接连接本机 Redis `8.6.2`。
- MongoDB：`redis-relative-service` 默认连接 `localhost:27017/chinadick`，适配本机 MongoDB `8.2.7` 和 `mongosh 2.8.2`。
- Kafka：`elasticsearch-relative-service` 显式固定 `kafka-clients 4.2.0`，与本机 Kafka `4.2` 对齐。
- JDK：Spring Boot `4.0.5` 官方要求 Java 17+，兼容到 Java 26，覆盖本机 JDK 25。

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

如果 `8761` 已被占用，可临时指定端口启动注册中心：

```bash
java -jar eureka-server-zone/target/eureka-server-zone-1.0-SNAPSHOT.jar \
  --server.port=18761 \
  --eureka.instance.hostname=localhost \
  --eureka.client.service-url.defaultZone=http://chinadick:chinadick@localhost:18761/eureka/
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

中间件连通性检查：

```bash
redis-cli -h 127.0.0.1 -p 6379 ping
mongosh --host localhost --port 27017 --eval 'db.runCommand({ ping: 1 })'
curl http://localhost:9200
```

Kafka 4.2 本地 Broker 启动后，可用官方脚本检查 topic：

```bash
kafka-topics.sh --bootstrap-server localhost:9092 --list
```

## 配置说明

| 配置项 | 默认值 | 说明 |
| --- | --- | --- |
| `spring.security.user.name` | `chinadick` | Eureka 控制台账号 |
| `spring.security.user.password` | `chinadick` | Eureka 控制台密码 |
| `eureka.client.service-url.defaultZone` | `http://chinadick:chinadick@localhost:8761/eureka/` | 服务注册中心地址 |
| `spring.data.redis.host` | `127.0.0.1` | Redis 主机 |
| `spring.data.redis.port` | `6379` | Redis 端口 |
| `spring.data.mongodb.host` | `localhost` | MongoDB 主机 |
| `spring.data.mongodb.port` | `27017` | MongoDB 端口 |
| `spring.data.mongodb.database` | `chinadick` | MongoDB 数据库 |
| `elasticsearch.config.clusterNodes` | `localhost:9200` | Elasticsearch HTTP 节点 |
| `CONFIG_GIT_USERNAME` | 空 | Config Server Git 用户名 |
| `CONFIG_GIT_PASSWORD` | 空 | Config Server Git Token 或密码 |

## 安全与 CVE 加固点

- 升级 Spring Boot、Spring Cloud、Spring Security、Tomcat、Jackson、Netty、Logback 等由 BOM 管理的基础依赖。
- 移除旧版 `WebSecurityConfigurerAdapter`，改为 Spring Security 6 的 `SecurityFilterChain`。
- 移除明文 Config Git 账号密码，改为 `CONFIG_GIT_USERNAME`、`CONFIG_GIT_PASSWORD` 环境变量。
- Redis 配置键迁移到 `spring.data.redis.*`。
- Redis JSON 序列化迁移到 Spring Data Redis 4 的 Jackson 3 序列化器，移除 `LaissezFaireSubTypeValidator`，改为限定包名的 `BasicPolymorphicTypeValidator`。
- Actuator 默认只暴露 `health,info`，关闭 `shutdown` 端点。
- 测试代码迁移到 JUnit Jupiter。
- Eureka Server 补充 Jakarta Bean Validation provider，消除 Boot 4 运行时 provider 缺失提示。

## 参考依据

- Spring Boot 4.0.5 系统要求：Java 17+，兼容到 Java 26，Maven 3.6.3+。
- Spring Cloud 2025.1.x 与 Spring Boot 4.0.x 对齐，2025.0.x 对应 Spring Boot 3.5.x。

## 常见问题

### 8761 端口被占用

先定位占用进程：

```bash
lsof -i :8761
```

也可以按上文示例临时使用 `--server.port=18761` 启动注册中心。业务服务默认仍注册到 `8761`，如需改用临时端口，也要同步覆盖各服务的 `eureka.client.service-url.defaultZone`。

### Config Server 拉取 Git 配置失败

确认网络可以访问 `https://github.com/TitanNeu/project-configs`。私有仓库或需要认证时，设置：

```bash
export CONFIG_GIT_USERNAME=your-user
export CONFIG_GIT_PASSWORD=your-token
```

### Redis、MongoDB、Elasticsearch 测试失败

这些测试依赖本机中间件。先确认服务已启动并监听默认端口，或在对应 `application.properties` 中调整连接地址。

### Spring Cloud LoadBalancer 缓存提示

启动时可能出现默认缓存提示，这是开发环境提示，不影响 Demo 运行。生产环境可按提示引入 Caffeine 并配置 `CaffeineCacheManager`。

## 已验证

```bash
mvn package -DskipTests
```

验证结果：父工程及全部 7 个子模块打包成功。

运行验证：`eureka-server-zone` 在临时端口 `18761` 启动到 `Tomcat started on port 18761` 和 `Started EurekaServerApp`；默认 `8761` 端口保留给正常本地启动。
