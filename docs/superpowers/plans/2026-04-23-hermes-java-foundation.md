# Hermes Java Foundation Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build the first runnable Hermes Java foundation that boots as a Maven multi-module Spring Boot project, executes a minimal agent loop, and exposes both CLI and REST chat entry points.

**Architecture:** Start with a modular monolith rooted at `hermes-java/`, keep domain contracts in `hermes-common`, isolate LLM abstractions in `hermes-llm`, keep orchestration in `hermes-core`, and expose transport adapters through `hermes-cli` and `hermes-server`. Use in-memory implementations and a deterministic echo/stub LLM first so the runtime is testable before real providers, MySQL persistence, learning, and gateways are added in later plans.

**Tech Stack:** Java 17, Maven multi-module, Spring Boot 3.x, Spring Web, Jackson, JUnit 5, Mockito, AssertJ.

---

## Scope note

This design spec spans multiple independent subsystems. This plan intentionally covers **Phase 1–3** from the design document only:

1. 基础骨架：多模块、配置、公共模型、Spring Boot 启动
2. 核心闭环：LLM Gateway + AgentLoop + ToolRegistry + 基础内存会话
3. 多入口：CLI + REST API

Deferred to follow-up plans:

- MySQL persistence and long-term memory
- Learning loop and skill review flow
- Sub-agent orchestration
- External gateway adapters
- Observability hardening and security approval flow

## Planned file structure

```text
hermes-java/
├── pom.xml
├── hermes-common/
│   ├── pom.xml
│   └── src/main/java/com/hermes/agent/common/
│       ├── model/
│       ├── exception/
│       └── spi/
├── hermes-llm/
│   ├── pom.xml
│   └── src/main/java/com/hermes/agent/llm/
│       ├── gateway/
│       ├── model/
│       └── support/
├── hermes-tools/
│   ├── pom.xml
│   └── src/main/java/com/hermes/agent/tools/
│       ├── model/
│       ├── registry/
│       └── execution/
├── hermes-core/
│   ├── pom.xml
│   └── src/main/java/com/hermes/agent/core/
│       ├── runtime/
│       ├── loop/
│       ├── session/
│       └── memory/
├── hermes-server/
│   ├── pom.xml
│   └── src/main/java/com/hermes/agent/server/api/
├── hermes-cli/
│   ├── pom.xml
│   └── src/main/java/com/hermes/agent/cli/
├── hermes-app/
│   ├── pom.xml
│   ├── src/main/java/com/hermes/agent/app/
│   ├── src/main/resources/application.yml
│   └── src/test/java/com/hermes/agent/app/
```

Each module has one responsibility:

- `hermes-common`: stable shared contracts only
- `hermes-llm`: provider-neutral LLM abstraction and prompt assembly
- `hermes-tools`: tool registration and execution contracts
- `hermes-core`: agent runtime loop and session state
- `hermes-server`: REST transport only
- `hermes-cli`: CLI transport only
- `hermes-app`: application wiring and Spring Boot launcher

---

### Task 1: Bootstrap the multi-module project

**Files:**
- Create: `hermes-java/pom.xml`
- Create: `hermes-java/hermes-common/pom.xml`
- Create: `hermes-java/hermes-llm/pom.xml`
- Create: `hermes-java/hermes-tools/pom.xml`
- Create: `hermes-java/hermes-core/pom.xml`
- Create: `hermes-java/hermes-server/pom.xml`
- Create: `hermes-java/hermes-cli/pom.xml`
- Create: `hermes-java/hermes-app/pom.xml`
- Create: `hermes-java/hermes-app/src/test/java/com/hermes/agent/app/HermesApplicationTest.java`
- Create: `hermes-java/hermes-app/src/main/java/com/hermes/agent/app/HermesApplication.java`
- Create: `hermes-java/hermes-app/src/main/resources/application.yml`

- [ ] **Step 1: Create the parent and module POM files**

```xml
<!-- hermes-java/pom.xml -->
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.3.2</version>
        <relativePath/>
    </parent>

    <groupId>com.hermes.agent</groupId>
    <artifactId>hermes-java</artifactId>
    <version>0.1.0-SNAPSHOT</version>
    <packaging>pom</packaging>

    <name>hermes-java</name>
    <description>Hermes Java Agent Framework</description>

    <modules>
        <module>hermes-common</module>
        <module>hermes-llm</module>
        <module>hermes-tools</module>
        <module>hermes-core</module>
        <module>hermes-server</module>
        <module>hermes-cli</module>
        <module>hermes-app</module>
    </modules>

    <properties>
        <java.version>17</java.version>
    </properties>
</project>
```

```xml
<!-- Example child POM: hermes-java/hermes-common/pom.xml -->
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>com.hermes.agent</groupId>
        <artifactId>hermes-java</artifactId>
        <version>0.1.0-SNAPSHOT</version>
        <relativePath>../pom.xml</relativePath>
    </parent>

    <artifactId>hermes-common</artifactId>

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>
</project>
```

```xml
<!-- hermes-java/hermes-app/pom.xml -->
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>com.hermes.agent</groupId>
        <artifactId>hermes-java</artifactId>
        <version>0.1.0-SNAPSHOT</version>
        <relativePath>../pom.xml</relativePath>
    </parent>

    <artifactId>hermes-app</artifactId>

    <dependencies>
        <dependency>
            <groupId>com.hermes.agent</groupId>
            <artifactId>hermes-common</artifactId>
            <version>${project.version}</version>
        </dependency>
        <dependency>
            <groupId>com.hermes.agent</groupId>
            <artifactId>hermes-llm</artifactId>
            <version>${project.version}</version>
        </dependency>
        <dependency>
            <groupId>com.hermes.agent</groupId>
            <artifactId>hermes-tools</artifactId>
            <version>${project.version}</version>
        </dependency>
        <dependency>
            <groupId>com.hermes.agent</groupId>
            <artifactId>hermes-core</artifactId>
            <version>${project.version}</version>
        </dependency>
        <dependency>
            <groupId>com.hermes.agent</groupId>
            <artifactId>hermes-server</artifactId>
            <version>${project.version}</version>
        </dependency>
        <dependency>
            <groupId>com.hermes.agent</groupId>
            <artifactId>hermes-cli</artifactId>
            <version>${project.version}</version>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-actuator</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-maven-plugin</artifactId>
        </dependency>
    </dependencies>
</project>
```

- [ ] **Step 2: Write the failing Spring Boot smoke test**

```java
package com.hermes.agent.app;

import org.junit.jupiter.api.Test;
import org.springframework.boot.test.context.SpringBootTest;

@SpringBootTest(classes = HermesApplication.class)
class HermesApplicationTest {

    @Test
    void contextLoads() {
    }
}
```

- [ ] **Step 3: Run the test to verify it fails**

Run: `mvn -q -f hermes-java/pom.xml -pl hermes-app test`

Expected: FAIL with a compilation error mentioning `HermesApplication` does not exist.

- [ ] **Step 4: Implement the minimal application bootstrap**

```java
package com.hermes.agent.app;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication(scanBasePackages = "com.hermes.agent")
public class HermesApplication {

    public static void main(String[] args) {
        SpringApplication.run(HermesApplication.class, args);
    }
}
```

```yaml
spring:
  application:
    name: hermes-java

hermes:
  agent:
    max-tool-rounds: 4
  cli:
    enabled: false
```

- [ ] **Step 5: Run the test to verify it passes**

Run: `mvn -q -f hermes-java/pom.xml -pl hermes-app test`

Expected: PASS with `Tests run: 1, Failures: 0, Errors: 0`.

- [ ] **Step 6: Commit**

```bash
git add hermes-java/pom.xml hermes-java/hermes-common/pom.xml hermes-java/hermes-llm/pom.xml hermes-java/hermes-tools/pom.xml hermes-java/hermes-core/pom.xml hermes-java/hermes-server/pom.xml hermes-java/hermes-cli/pom.xml hermes-java/hermes-app/pom.xml hermes-java/hermes-app/src/main/java/com/hermes/agent/app/HermesApplication.java hermes-java/hermes-app/src/main/resources/application.yml hermes-java/hermes-app/src/test/java/com/hermes/agent/app/HermesApplicationTest.java
git commit -m "build: bootstrap Hermes multi-module application"
```

### Task 2: Define the shared agent contracts in `hermes-common`

**Files:**
- Create: `hermes-java/hermes-common/src/main/java/com/hermes/agent/common/model/ChannelType.java`
- Create: `hermes-java/hermes-common/src/main/java/com/hermes/agent/common/model/MessageRole.java`
- Create: `hermes-java/hermes-common/src/main/java/com/hermes/agent/common/model/ConversationMessage.java`
- Create: `hermes-java/hermes-common/src/main/java/com/hermes/agent/common/model/AgentRequest.java`
- Create: `hermes-java/hermes-common/src/main/java/com/hermes/agent/common/model/AgentResponse.java`
- Create: `hermes-java/hermes-common/src/main/java/com/hermes/agent/common/model/ToolCallRequest.java`
- Create: `hermes-java/hermes-common/src/main/java/com/hermes/agent/common/model/ToolCallResult.java`
- Create: `hermes-java/hermes-common/src/main/java/com/hermes/agent/common/exception/AgentException.java`
- Create: `hermes-java/hermes-common/src/test/java/com/hermes/agent/common/model/CommonModelTest.java`

- [ ] **Step 1: Write the failing contract test**

```java
package com.hermes.agent.common.model;

import static org.assertj.core.api.Assertions.assertThat;

import java.util.List;
import java.util.Map;
import org.junit.jupiter.api.Test;

class CommonModelTest {

    @Test
    void shouldCreateAgentRequestWithConversationMessages() {
        ConversationMessage message = new ConversationMessage(MessageRole.USER, "hello", Map.of());
        AgentRequest request = new AgentRequest("session-1", "user-1", ChannelType.CLI, List.of(message));

        assertThat(request.sessionId()).isEqualTo("session-1");
        assertThat(request.userId()).isEqualTo("user-1");
        assertThat(request.channelType()).isEqualTo(ChannelType.CLI);
        assertThat(request.messages()).containsExactly(message);
    }

    @Test
    void shouldCreateToolCallResult() {
        ToolCallResult result = new ToolCallResult("call-1", "clock.now", "2026-04-23T10:00:00Z", false);

        assertThat(result.callId()).isEqualTo("call-1");
        assertThat(result.toolName()).isEqualTo("clock.now");
        assertThat(result.output()).contains("2026-04-23");
        assertThat(result.error()).isFalse();
    }
}
```

- [ ] **Step 2: Run the test to verify it fails**

Run: `mvn -q -f hermes-java/pom.xml -pl hermes-common test`

Expected: FAIL with compilation errors for missing model classes.

- [ ] **Step 3: Implement the shared model records and exception**

```java
package com.hermes.agent.common.model;

public enum ChannelType {
    CLI,
    REST,
    GATEWAY
}
```

```java
package com.hermes.agent.common.model;

public enum MessageRole {
    SYSTEM,
    USER,
    ASSISTANT,
    TOOL
}
```

```java
package com.hermes.agent.common.model;

import java.util.Map;

public record ConversationMessage(
        MessageRole role,
        String content,
        Map<String, Object> metadata
) {
}
```

```java
package com.hermes.agent.common.model;

import java.util.List;

public record AgentRequest(
        String sessionId,
        String userId,
        ChannelType channelType,
        List<ConversationMessage> messages
) {
}
```

```java
package com.hermes.agent.common.model;

import java.util.List;

public record AgentResponse(
        String sessionId,
        String content,
        List<ToolCallResult> toolResults
) {
}
```

```java
package com.hermes.agent.common.model;

import java.util.Map;

public record ToolCallRequest(
        String callId,
        String toolName,
        Map<String, Object> arguments
) {
}
```

```java
package com.hermes.agent.common.model;

public record ToolCallResult(
        String callId,
        String toolName,
        String output,
        boolean error
) {
}
```

```java
package com.hermes.agent.common.exception;

public class AgentException extends RuntimeException {

    public AgentException(String message) {
        super(message);
    }

    public AgentException(String message, Throwable cause) {
        super(message, cause);
    }
}
```

- [ ] **Step 4: Run the test to verify it passes**

Run: `mvn -q -f hermes-java/pom.xml -pl hermes-common test`

Expected: PASS with `CommonModelTest` green.

- [ ] **Step 5: Commit**

```bash
git add hermes-java/hermes-common/src/main/java/com/hermes/agent/common/model/ChannelType.java hermes-java/hermes-common/src/main/java/com/hermes/agent/common/model/MessageRole.java hermes-java/hermes-common/src/main/java/com/hermes/agent/common/model/ConversationMessage.java hermes-java/hermes-common/src/main/java/com/hermes/agent/common/model/AgentRequest.java hermes-java/hermes-common/src/main/java/com/hermes/agent/common/model/AgentResponse.java hermes-java/hermes-common/src/main/java/com/hermes/agent/common/model/ToolCallRequest.java hermes-java/hermes-common/src/main/java/com/hermes/agent/common/model/ToolCallResult.java hermes-java/hermes-common/src/main/java/com/hermes/agent/common/exception/AgentException.java hermes-java/hermes-common/src/test/java/com/hermes/agent/common/model/CommonModelTest.java
git commit -m "feat: add shared Hermes agent contracts"
```

### Task 3: Add provider-neutral LLM abstractions in `hermes-llm`

**Files:**
- Modify: `hermes-java/hermes-llm/pom.xml`
- Create: `hermes-java/hermes-llm/src/main/java/com/hermes/agent/llm/model/LlmExchange.java`
- Create: `hermes-java/hermes-llm/src/main/java/com/hermes/agent/llm/model/LlmReply.java`
- Create: `hermes-java/hermes-llm/src/main/java/com/hermes/agent/llm/gateway/LlmGateway.java`
- Create: `hermes-java/hermes-llm/src/main/java/com/hermes/agent/llm/gateway/ModelRouter.java`
- Create: `hermes-java/hermes-llm/src/main/java/com/hermes/agent/llm/support/StaticModelRouter.java`
- Create: `hermes-java/hermes-llm/src/main/java/com/hermes/agent/llm/support/PromptBuilder.java`
- Create: `hermes-java/hermes-llm/src/main/java/com/hermes/agent/llm/support/DefaultPromptBuilder.java`
- Create: `hermes-java/hermes-llm/src/main/java/com/hermes/agent/llm/support/EchoLlmGateway.java`
- Create: `hermes-java/hermes-llm/src/test/java/com/hermes/agent/llm/support/DefaultPromptBuilderTest.java`
- Create: `hermes-java/hermes-llm/src/test/java/com/hermes/agent/llm/support/StaticModelRouterTest.java`
- Create: `hermes-java/hermes-llm/src/test/java/com/hermes/agent/llm/support/EchoLlmGatewayTest.java`

- [ ] **Step 1: Add module dependencies and write the failing tests**

```xml
<!-- hermes-java/hermes-llm/pom.xml -->
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>com.hermes.agent</groupId>
        <artifactId>hermes-java</artifactId>
        <version>0.1.0-SNAPSHOT</version>
        <relativePath>../pom.xml</relativePath>
    </parent>

    <artifactId>hermes-llm</artifactId>

    <dependencies>
        <dependency>
            <groupId>com.hermes.agent</groupId>
            <artifactId>hermes-common</artifactId>
            <version>${project.version}</version>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>
</project>
```

```java
package com.hermes.agent.llm.support;

import static org.assertj.core.api.Assertions.assertThat;

import com.hermes.agent.common.model.ConversationMessage;
import com.hermes.agent.common.model.MessageRole;
import com.hermes.agent.llm.model.LlmExchange;
import java.util.List;
import java.util.Map;
import org.junit.jupiter.api.Test;

class DefaultPromptBuilderTest {

    @Test
    void shouldPrependSystemInstructionAndKeepConversationOrder() {
        DefaultPromptBuilder builder = new DefaultPromptBuilder("You are Hermes");

        LlmExchange exchange = builder.build(List.of(
                new ConversationMessage(MessageRole.USER, "hello", Map.of()),
                new ConversationMessage(MessageRole.ASSISTANT, "hi", Map.of())
        ));

        assertThat(exchange.messages()).hasSize(3);
        assertThat(exchange.messages().get(0).role()).isEqualTo(MessageRole.SYSTEM);
        assertThat(exchange.messages().get(0).content()).isEqualTo("You are Hermes");
        assertThat(exchange.messages().get(1).content()).isEqualTo("hello");
        assertThat(exchange.messages().get(2).content()).isEqualTo("hi");
    }
}
```

```java
package com.hermes.agent.llm.support;

import static org.assertj.core.api.Assertions.assertThat;

import com.hermes.agent.common.model.ChannelType;
import org.junit.jupiter.api.Test;

class StaticModelRouterTest {

    @Test
    void shouldReturnConfiguredModelNameForEveryChannel() {
        StaticModelRouter router = new StaticModelRouter("demo-model");

        assertThat(router.route(ChannelType.CLI)).isEqualTo("demo-model");
        assertThat(router.route(ChannelType.REST)).isEqualTo("demo-model");
    }
}
```

```java
package com.hermes.agent.llm.support;

import static org.assertj.core.api.Assertions.assertThat;

import com.hermes.agent.common.model.ConversationMessage;
import com.hermes.agent.common.model.MessageRole;
import com.hermes.agent.llm.model.LlmExchange;
import java.util.List;
import java.util.Map;
import org.junit.jupiter.api.Test;

class EchoLlmGatewayTest {

    @Test
    void shouldReturnAssistantReplyFromLastUserMessage() {
        EchoLlmGateway gateway = new EchoLlmGateway();
        LlmExchange exchange = new LlmExchange(List.of(
                new ConversationMessage(MessageRole.SYSTEM, "You are Hermes", Map.of()),
                new ConversationMessage(MessageRole.USER, "ping", Map.of())
        ), "demo-model");

        assertThat(gateway.generate(exchange).content()).isEqualTo("Echo: ping");
        assertThat(gateway.generate(exchange).toolCalls()).isEmpty();
    }
}
```

- [ ] **Step 2: Run the tests to verify they fail**

Run: `mvn -q -f hermes-java/pom.xml -pl hermes-llm -am test`

Expected: FAIL with missing `DefaultPromptBuilder`, `StaticModelRouter`, and `EchoLlmGateway` classes.

- [ ] **Step 3: Implement the minimal LLM gateway layer**

```java
package com.hermes.agent.llm.model;

import com.hermes.agent.common.model.ConversationMessage;
import java.util.List;

public record LlmExchange(
        List<ConversationMessage> messages,
        String modelName
) {
}
```

```java
package com.hermes.agent.llm.model;

import com.hermes.agent.common.model.ToolCallRequest;
import java.util.List;

public record LlmReply(
        String content,
        List<ToolCallRequest> toolCalls
) {
}
```

```java
package com.hermes.agent.llm.gateway;

import com.hermes.agent.llm.model.LlmExchange;
import com.hermes.agent.llm.model.LlmReply;

public interface LlmGateway {

    LlmReply generate(LlmExchange exchange);
}
```

```java
package com.hermes.agent.llm.gateway;

import com.hermes.agent.common.model.ChannelType;

public interface ModelRouter {

    String route(ChannelType channelType);
}
```

```java
package com.hermes.agent.llm.support;

import com.hermes.agent.common.model.ChannelType;
import com.hermes.agent.llm.gateway.ModelRouter;

public class StaticModelRouter implements ModelRouter {

    private final String modelName;

    public StaticModelRouter(String modelName) {
        this.modelName = modelName;
    }

    @Override
    public String route(ChannelType channelType) {
        return modelName;
    }
}
```

```java
package com.hermes.agent.llm.support;

import com.hermes.agent.common.model.ConversationMessage;
import com.hermes.agent.llm.model.LlmExchange;
import java.util.List;

public interface PromptBuilder {

    LlmExchange build(List<ConversationMessage> messages);
}
```

```java
package com.hermes.agent.llm.support;

import com.hermes.agent.common.model.ConversationMessage;
import com.hermes.agent.common.model.MessageRole;
import com.hermes.agent.llm.model.LlmExchange;
import java.util.ArrayList;
import java.util.List;
import java.util.Map;

public class DefaultPromptBuilder implements PromptBuilder {

    private final String systemInstruction;

    public DefaultPromptBuilder(String systemInstruction) {
        this.systemInstruction = systemInstruction;
    }

    @Override
    public LlmExchange build(List<ConversationMessage> messages) {
        List<ConversationMessage> finalMessages = new ArrayList<>();
        finalMessages.add(new ConversationMessage(MessageRole.SYSTEM, systemInstruction, Map.of()));
        finalMessages.addAll(messages);
        return new LlmExchange(finalMessages, null);
    }
}
```

```java
package com.hermes.agent.llm.support;

import com.hermes.agent.common.model.ConversationMessage;
import com.hermes.agent.common.model.MessageRole;
import com.hermes.agent.llm.gateway.LlmGateway;
import com.hermes.agent.llm.model.LlmExchange;
import com.hermes.agent.llm.model.LlmReply;
import java.util.List;

public class EchoLlmGateway implements LlmGateway {

    @Override
    public LlmReply generate(LlmExchange exchange) {
        String lastUserMessage = exchange.messages().stream()
                .filter(message -> message.role() == MessageRole.USER)
                .reduce((first, second) -> second)
                .map(ConversationMessage::content)
                .orElse("");
        return new LlmReply("Echo: " + lastUserMessage, List.of());
    }
}
```

- [ ] **Step 4: Run the tests to verify they pass**

Run: `mvn -q -f hermes-java/pom.xml -pl hermes-llm -am test`

Expected: PASS with all three `hermes-llm` tests green.

- [ ] **Step 5: Commit**

```bash
git add hermes-java/hermes-llm/pom.xml hermes-java/hermes-llm/src/main/java/com/hermes/agent/llm/model/LlmExchange.java hermes-java/hermes-llm/src/main/java/com/hermes/agent/llm/model/LlmReply.java hermes-java/hermes-llm/src/main/java/com/hermes/agent/llm/gateway/LlmGateway.java hermes-java/hermes-llm/src/main/java/com/hermes/agent/llm/gateway/ModelRouter.java hermes-java/hermes-llm/src/main/java/com/hermes/agent/llm/support/StaticModelRouter.java hermes-java/hermes-llm/src/main/java/com/hermes/agent/llm/support/PromptBuilder.java hermes-java/hermes-llm/src/main/java/com/hermes/agent/llm/support/DefaultPromptBuilder.java hermes-java/hermes-llm/src/main/java/com/hermes/agent/llm/support/EchoLlmGateway.java hermes-java/hermes-llm/src/test/java/com/hermes/agent/llm/support/DefaultPromptBuilderTest.java hermes-java/hermes-llm/src/test/java/com/hermes/agent/llm/support/StaticModelRouterTest.java hermes-java/hermes-llm/src/test/java/com/hermes/agent/llm/support/EchoLlmGatewayTest.java
git commit -m "feat: add provider-neutral llm abstractions"
```

### Task 4: Build the tool registry and core agent loop

**Files:**
- Modify: `hermes-java/hermes-tools/pom.xml`
- Modify: `hermes-java/hermes-core/pom.xml`
- Create: `hermes-java/hermes-tools/src/main/java/com/hermes/agent/tools/model/ToolDefinition.java`
- Create: `hermes-java/hermes-tools/src/main/java/com/hermes/agent/tools/registry/ToolRegistry.java`
- Create: `hermes-java/hermes-tools/src/main/java/com/hermes/agent/tools/registry/InMemoryToolRegistry.java`
- Create: `hermes-java/hermes-tools/src/main/java/com/hermes/agent/tools/execution/ToolExecutor.java`
- Create: `hermes-java/hermes-tools/src/main/java/com/hermes/agent/tools/execution/MapBackedToolExecutor.java`
- Create: `hermes-java/hermes-core/src/main/java/com/hermes/agent/core/session/SessionManager.java`
- Create: `hermes-java/hermes-core/src/main/java/com/hermes/agent/core/session/InMemorySessionManager.java`
- Create: `hermes-java/hermes-core/src/main/java/com/hermes/agent/core/runtime/AgentRuntime.java`
- Create: `hermes-java/hermes-core/src/main/java/com/hermes/agent/core/runtime/DefaultAgentRuntime.java`
- Create: `hermes-java/hermes-core/src/main/java/com/hermes/agent/core/loop/AgentLoop.java`
- Create: `hermes-java/hermes-core/src/main/java/com/hermes/agent/core/loop/DefaultAgentLoop.java`
- Create: `hermes-java/hermes-core/src/test/java/com/hermes/agent/core/loop/DefaultAgentLoopTest.java`

- [ ] **Step 1: Add dependencies and write the failing loop test**

```xml
<!-- hermes-java/hermes-tools/pom.xml -->
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>com.hermes.agent</groupId>
        <artifactId>hermes-java</artifactId>
        <version>0.1.0-SNAPSHOT</version>
        <relativePath>../pom.xml</relativePath>
    </parent>

    <artifactId>hermes-tools</artifactId>

    <dependencies>
        <dependency>
            <groupId>com.hermes.agent</groupId>
            <artifactId>hermes-common</artifactId>
            <version>${project.version}</version>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>
</project>
```

```xml
<!-- hermes-java/hermes-core/pom.xml -->
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>com.hermes.agent</groupId>
        <artifactId>hermes-java</artifactId>
        <version>0.1.0-SNAPSHOT</version>
        <relativePath>../pom.xml</relativePath>
    </parent>

    <artifactId>hermes-core</artifactId>

    <dependencies>
        <dependency>
            <groupId>com.hermes.agent</groupId>
            <artifactId>hermes-common</artifactId>
            <version>${project.version}</version>
        </dependency>
        <dependency>
            <groupId>com.hermes.agent</groupId>
            <artifactId>hermes-llm</artifactId>
            <version>${project.version}</version>
        </dependency>
        <dependency>
            <groupId>com.hermes.agent</groupId>
            <artifactId>hermes-tools</artifactId>
            <version>${project.version}</version>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>
</project>
```

```java
package com.hermes.agent.core.loop;

import static org.assertj.core.api.Assertions.assertThat;

import com.hermes.agent.common.model.AgentRequest;
import com.hermes.agent.common.model.ChannelType;
import com.hermes.agent.common.model.ConversationMessage;
import com.hermes.agent.common.model.MessageRole;
import com.hermes.agent.common.model.ToolCallRequest;
import com.hermes.agent.common.model.ToolCallResult;
import com.hermes.agent.core.runtime.DefaultAgentRuntime;
import com.hermes.agent.core.session.InMemorySessionManager;
import com.hermes.agent.llm.gateway.LlmGateway;
import com.hermes.agent.llm.gateway.ModelRouter;
import com.hermes.agent.llm.model.LlmExchange;
import com.hermes.agent.llm.model.LlmReply;
import com.hermes.agent.llm.support.DefaultPromptBuilder;
import com.hermes.agent.tools.execution.MapBackedToolExecutor;
import com.hermes.agent.tools.registry.InMemoryToolRegistry;
import java.util.List;
import java.util.Map;
import java.util.concurrent.atomic.AtomicInteger;
import org.junit.jupiter.api.Test;

class DefaultAgentLoopTest {

    @Test
    void shouldExecuteToolCallAndReturnFinalAssistantReply() {
        AtomicInteger round = new AtomicInteger();
        LlmGateway gateway = exchange -> {
            if (round.getAndIncrement() == 0) {
                return new LlmReply("", List.of(new ToolCallRequest("call-1", "clock.now", Map.of())));
            }
            return new LlmReply("The time is 2026-04-23T10:00:00Z", List.of());
        };

        DefaultAgentRuntime runtime = new DefaultAgentRuntime(
                new DefaultAgentLoop(gateway, new DefaultPromptBuilder("You are Hermes"), new StaticModelRouterStub(), new MapBackedToolExecutor(Map.of(
                        "clock.now", arguments -> new ToolCallResult("call-1", "clock.now", "2026-04-23T10:00:00Z", false)
                ))),
                new InMemorySessionManager()
        );

        AgentRequest request = new AgentRequest(
                "session-1",
                "user-1",
                ChannelType.CLI,
                List.of(new ConversationMessage(MessageRole.USER, "what time is it?", Map.of()))
        );

        assertThat(runtime.handle(request).content()).isEqualTo("The time is 2026-04-23T10:00:00Z");
    }

    private static class StaticModelRouterStub implements ModelRouter {
        @Override
        public String route(ChannelType channelType) {
            return "demo-model";
        }
    }
}
```

- [ ] **Step 2: Run the test to verify it fails**

Run: `mvn -q -f hermes-java/pom.xml -pl hermes-core -am test -Dtest=DefaultAgentLoopTest`

Expected: FAIL with missing runtime, loop, session, and tool executor classes.

- [ ] **Step 3: Implement the minimal tool and runtime pipeline**

```java
package com.hermes.agent.tools.model;

public record ToolDefinition(
        String name,
        String description
) {
}
```

```java
package com.hermes.agent.tools.registry;

import com.hermes.agent.tools.model.ToolDefinition;
import java.util.Optional;

public interface ToolRegistry {

    Optional<ToolDefinition> findByName(String toolName);
}
```

```java
package com.hermes.agent.tools.registry;

import com.hermes.agent.tools.model.ToolDefinition;
import java.util.Map;
import java.util.Optional;

public class InMemoryToolRegistry implements ToolRegistry {

    private final Map<String, ToolDefinition> definitions;

    public InMemoryToolRegistry(Map<String, ToolDefinition> definitions) {
        this.definitions = definitions;
    }

    @Override
    public Optional<ToolDefinition> findByName(String toolName) {
        return Optional.ofNullable(definitions.get(toolName));
    }
}
```

```java
package com.hermes.agent.tools.execution;

import com.hermes.agent.common.model.ToolCallRequest;
import com.hermes.agent.common.model.ToolCallResult;

public interface ToolExecutor {

    ToolCallResult execute(ToolCallRequest request);
}
```

```java
package com.hermes.agent.tools.execution;

import com.hermes.agent.common.model.ToolCallRequest;
import com.hermes.agent.common.model.ToolCallResult;
import java.util.Map;
import java.util.function.Function;

public class MapBackedToolExecutor implements ToolExecutor {

    private final Map<String, Function<Map<String, Object>, ToolCallResult>> handlers;

    public MapBackedToolExecutor(Map<String, Function<Map<String, Object>, ToolCallResult>> handlers) {
        this.handlers = handlers;
    }

    @Override
    public ToolCallResult execute(ToolCallRequest request) {
        Function<Map<String, Object>, ToolCallResult> handler = handlers.get(request.toolName());
        if (handler == null) {
            return new ToolCallResult(request.callId(), request.toolName(), "Tool not found", true);
        }
        return handler.apply(request.arguments());
    }
}
```

```java
package com.hermes.agent.core.session;

import com.hermes.agent.common.model.ConversationMessage;
import java.util.List;

public interface SessionManager {

    List<ConversationMessage> getMessages(String sessionId);

    void appendMessages(String sessionId, List<ConversationMessage> messages);
}
```

```java
package com.hermes.agent.core.session;

import com.hermes.agent.common.model.ConversationMessage;
import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

public class InMemorySessionManager implements SessionManager {

    private final Map<String, List<ConversationMessage>> sessions = new HashMap<>();

    @Override
    public List<ConversationMessage> getMessages(String sessionId) {
        return new ArrayList<>(sessions.getOrDefault(sessionId, List.of()));
    }

    @Override
    public void appendMessages(String sessionId, List<ConversationMessage> messages) {
        sessions.computeIfAbsent(sessionId, key -> new ArrayList<>()).addAll(messages);
    }
}
```

```java
package com.hermes.agent.core.runtime;

import com.hermes.agent.common.model.AgentRequest;
import com.hermes.agent.common.model.AgentResponse;

public interface AgentRuntime {

    AgentResponse handle(AgentRequest request);
}
```

```java
package com.hermes.agent.core.loop;

import com.hermes.agent.common.model.AgentRequest;
import com.hermes.agent.common.model.AgentResponse;

public interface AgentLoop {

    AgentResponse run(AgentRequest request);
}
```

```java
package com.hermes.agent.core.loop;

import com.hermes.agent.common.model.AgentRequest;
import com.hermes.agent.common.model.AgentResponse;
import com.hermes.agent.common.model.ConversationMessage;
import com.hermes.agent.common.model.MessageRole;
import com.hermes.agent.common.model.ToolCallRequest;
import com.hermes.agent.common.model.ToolCallResult;
import com.hermes.agent.llm.gateway.LlmGateway;
import com.hermes.agent.llm.gateway.ModelRouter;
import com.hermes.agent.llm.model.LlmExchange;
import com.hermes.agent.llm.model.LlmReply;
import com.hermes.agent.llm.support.PromptBuilder;
import com.hermes.agent.tools.execution.ToolExecutor;
import java.util.ArrayList;
import java.util.List;
import java.util.Map;

public class DefaultAgentLoop implements AgentLoop {

    private final LlmGateway llmGateway;
    private final PromptBuilder promptBuilder;
    private final ModelRouter modelRouter;
    private final ToolExecutor toolExecutor;

    public DefaultAgentLoop(LlmGateway llmGateway, PromptBuilder promptBuilder, ModelRouter modelRouter, ToolExecutor toolExecutor) {
        this.llmGateway = llmGateway;
        this.promptBuilder = promptBuilder;
        this.modelRouter = modelRouter;
        this.toolExecutor = toolExecutor;
    }

    @Override
    public AgentResponse run(AgentRequest request) {
        List<ConversationMessage> workingMessages = new ArrayList<>(request.messages());
        List<ToolCallResult> toolResults = new ArrayList<>();

        while (true) {
            LlmExchange exchange = promptBuilder.build(workingMessages);
            LlmReply reply = llmGateway.generate(new LlmExchange(exchange.messages(), modelRouter.route(request.channelType())));

            if (reply.toolCalls().isEmpty()) {
                return new AgentResponse(request.sessionId(), reply.content(), toolResults);
            }

            for (ToolCallRequest toolCall : reply.toolCalls()) {
                ToolCallResult result = toolExecutor.execute(toolCall);
                toolResults.add(result);
                workingMessages.add(new ConversationMessage(MessageRole.TOOL, result.output(), Map.of(
                        "toolName", result.toolName(),
                        "callId", result.callId()
                )));
            }
        }
    }
}
```

```java
package com.hermes.agent.core.runtime;

import com.hermes.agent.common.model.AgentRequest;
import com.hermes.agent.common.model.AgentResponse;
import com.hermes.agent.core.loop.AgentLoop;
import com.hermes.agent.core.session.SessionManager;

public class DefaultAgentRuntime implements AgentRuntime {

    private final AgentLoop agentLoop;
    private final SessionManager sessionManager;

    public DefaultAgentRuntime(AgentLoop agentLoop, SessionManager sessionManager) {
        this.agentLoop = agentLoop;
        this.sessionManager = sessionManager;
    }

    @Override
    public AgentResponse handle(AgentRequest request) {
        sessionManager.appendMessages(request.sessionId(), request.messages());
        AgentResponse response = agentLoop.run(request);
        return response;
    }
}
```

- [ ] **Step 4: Run the loop test to verify it passes**

Run: `mvn -q -f hermes-java/pom.xml -pl hermes-core -am test -Dtest=DefaultAgentLoopTest`

Expected: PASS with the tool-call round trip verified.

- [ ] **Step 5: Commit**

```bash
git add hermes-java/hermes-tools/pom.xml hermes-java/hermes-core/pom.xml hermes-java/hermes-tools/src/main/java/com/hermes/agent/tools/model/ToolDefinition.java hermes-java/hermes-tools/src/main/java/com/hermes/agent/tools/registry/ToolRegistry.java hermes-java/hermes-tools/src/main/java/com/hermes/agent/tools/registry/InMemoryToolRegistry.java hermes-java/hermes-tools/src/main/java/com/hermes/agent/tools/execution/ToolExecutor.java hermes-java/hermes-tools/src/main/java/com/hermes/agent/tools/execution/MapBackedToolExecutor.java hermes-java/hermes-core/src/main/java/com/hermes/agent/core/session/SessionManager.java hermes-java/hermes-core/src/main/java/com/hermes/agent/core/session/InMemorySessionManager.java hermes-java/hermes-core/src/main/java/com/hermes/agent/core/runtime/AgentRuntime.java hermes-java/hermes-core/src/main/java/com/hermes/agent/core/runtime/DefaultAgentRuntime.java hermes-java/hermes-core/src/main/java/com/hermes/agent/core/loop/AgentLoop.java hermes-java/hermes-core/src/main/java/com/hermes/agent/core/loop/DefaultAgentLoop.java hermes-java/hermes-core/src/test/java/com/hermes/agent/core/loop/DefaultAgentLoopTest.java
git commit -m "feat: add minimal tool executor and agent loop"
```

### Task 5: Expose the runtime through the REST API

**Files:**
- Modify: `hermes-java/hermes-server/pom.xml`
- Create: `hermes-java/hermes-server/src/main/java/com/hermes/agent/server/api/ChatRequestDto.java`
- Create: `hermes-java/hermes-server/src/main/java/com/hermes/agent/server/api/ChatResponseDto.java`
- Create: `hermes-java/hermes-server/src/main/java/com/hermes/agent/server/api/ChatController.java`
- Create: `hermes-java/hermes-app/src/main/java/com/hermes/agent/app/HermesRuntimeConfiguration.java`
- Create: `hermes-java/hermes-app/src/test/java/com/hermes/agent/app/ChatControllerIntegrationTest.java`

- [ ] **Step 1: Add web dependencies and write the failing integration test**

```xml
<!-- hermes-java/hermes-server/pom.xml -->
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>com.hermes.agent</groupId>
        <artifactId>hermes-java</artifactId>
        <version>0.1.0-SNAPSHOT</version>
        <relativePath>../pom.xml</relativePath>
    </parent>

    <artifactId>hermes-server</artifactId>

    <dependencies>
        <dependency>
            <groupId>com.hermes.agent</groupId>
            <artifactId>hermes-common</artifactId>
            <version>${project.version}</version>
        </dependency>
        <dependency>
            <groupId>com.hermes.agent</groupId>
            <artifactId>hermes-core</artifactId>
            <version>${project.version}</version>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>
</project>
```

```java
package com.hermes.agent.app;

import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.post;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.jsonPath;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;

import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.AutoConfigureMockMvc;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.http.MediaType;
import org.springframework.test.web.servlet.MockMvc;

@SpringBootTest
@AutoConfigureMockMvc
class ChatControllerIntegrationTest {

    @Autowired
    private MockMvc mockMvc;

    @Test
    void shouldReturnAssistantReplyFromChatEndpoint() throws Exception {
        mockMvc.perform(post("/api/chat")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content("""
                                {
                                  \"sessionId\": \"session-1\",
                                  \"userId\": \"user-1\",
                                  \"message\": \"hello\"
                                }
                                """))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.sessionId").value("session-1"))
                .andExpect(jsonPath("$.content").value("Echo: hello"));
    }
}
```

- [ ] **Step 2: Run the test to verify it fails**

Run: `mvn -q -f hermes-java/pom.xml -pl hermes-app -am test -Dtest=ChatControllerIntegrationTest`

Expected: FAIL with missing controller and runtime bean definitions.

- [ ] **Step 3: Implement the REST transport and application wiring**

```java
package com.hermes.agent.server.api;

public record ChatRequestDto(
        String sessionId,
        String userId,
        String message
) {
}
```

```java
package com.hermes.agent.server.api;

public record ChatResponseDto(
        String sessionId,
        String content
) {
}
```

```java
package com.hermes.agent.server.api;

import com.hermes.agent.common.model.AgentRequest;
import com.hermes.agent.common.model.ChannelType;
import com.hermes.agent.common.model.ConversationMessage;
import com.hermes.agent.common.model.MessageRole;
import com.hermes.agent.core.runtime.AgentRuntime;
import java.util.List;
import java.util.Map;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/api")
public class ChatController {

    private final AgentRuntime agentRuntime;

    public ChatController(AgentRuntime agentRuntime) {
        this.agentRuntime = agentRuntime;
    }

    @PostMapping("/chat")
    public ChatResponseDto chat(@RequestBody ChatRequestDto request) {
        return new ChatResponseDto(
                request.sessionId(),
                agentRuntime.handle(new AgentRequest(
                        request.sessionId(),
                        request.userId(),
                        ChannelType.REST,
                        List.of(new ConversationMessage(MessageRole.USER, request.message(), Map.of()))
                )).content()
        );
    }
}
```

```java
package com.hermes.agent.app;

import com.hermes.agent.core.loop.DefaultAgentLoop;
import com.hermes.agent.core.runtime.AgentRuntime;
import com.hermes.agent.core.runtime.DefaultAgentRuntime;
import com.hermes.agent.core.session.InMemorySessionManager;
import com.hermes.agent.llm.gateway.ModelRouter;
import com.hermes.agent.llm.support.DefaultPromptBuilder;
import com.hermes.agent.llm.support.EchoLlmGateway;
import com.hermes.agent.llm.support.PromptBuilder;
import com.hermes.agent.llm.support.StaticModelRouter;
import com.hermes.agent.tools.execution.MapBackedToolExecutor;
import java.util.Map;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class HermesRuntimeConfiguration {

    @Bean
    public PromptBuilder promptBuilder() {
        return new DefaultPromptBuilder("You are Hermes.");
    }

    @Bean
    public ModelRouter modelRouter() {
        return new StaticModelRouter("demo-model");
    }

    @Bean
    public AgentRuntime agentRuntime(PromptBuilder promptBuilder, ModelRouter modelRouter) {
        return new DefaultAgentRuntime(
                new DefaultAgentLoop(
                        new EchoLlmGateway(),
                        promptBuilder,
                        modelRouter,
                        new MapBackedToolExecutor(Map.of())
                ),
                new InMemorySessionManager()
        );
    }
}
```

- [ ] **Step 4: Run the integration test to verify it passes**

Run: `mvn -q -f hermes-java/pom.xml -pl hermes-app -am test -Dtest=ChatControllerIntegrationTest`

Expected: PASS with `/api/chat` returning `Echo: hello`.

- [ ] **Step 5: Commit**

```bash
git add hermes-java/hermes-server/pom.xml hermes-java/hermes-server/src/main/java/com/hermes/agent/server/api/ChatRequestDto.java hermes-java/hermes-server/src/main/java/com/hermes/agent/server/api/ChatResponseDto.java hermes-java/hermes-server/src/main/java/com/hermes/agent/server/api/ChatController.java hermes-java/hermes-app/src/main/java/com/hermes/agent/app/HermesRuntimeConfiguration.java hermes-java/hermes-app/src/test/java/com/hermes/agent/app/ChatControllerIntegrationTest.java
git commit -m "feat: expose Hermes runtime through rest api"
```

### Task 6: Add the CLI entry point and end-to-end transport verification

**Files:**
- Modify: `hermes-java/hermes-cli/pom.xml`
- Modify: `hermes-java/hermes-app/src/main/resources/application.yml`
- Create: `hermes-java/hermes-cli/src/main/java/com/hermes/agent/cli/CliRepl.java`
- Create: `hermes-java/hermes-cli/src/main/java/com/hermes/agent/cli/HermesCliRunner.java`
- Create: `hermes-java/hermes-cli/src/test/java/com/hermes/agent/cli/CliReplTest.java`

- [ ] **Step 1: Add CLI dependencies and write the failing test**

```xml
<!-- hermes-java/hermes-cli/pom.xml -->
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>com.hermes.agent</groupId>
        <artifactId>hermes-java</artifactId>
        <version>0.1.0-SNAPSHOT</version>
        <relativePath>../pom.xml</relativePath>
    </parent>

    <artifactId>hermes-cli</artifactId>

    <dependencies>
        <dependency>
            <groupId>com.hermes.agent</groupId>
            <artifactId>hermes-common</artifactId>
            <version>${project.version}</version>
        </dependency>
        <dependency>
            <groupId>com.hermes.agent</groupId>
            <artifactId>hermes-core</artifactId>
            <version>${project.version}</version>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>
</project>
```

```java
package com.hermes.agent.cli;

import static org.assertj.core.api.Assertions.assertThat;

import com.hermes.agent.common.model.AgentRequest;
import com.hermes.agent.common.model.AgentResponse;
import com.hermes.agent.core.runtime.AgentRuntime;
import java.io.ByteArrayInputStream;
import java.io.ByteArrayOutputStream;
import java.nio.charset.StandardCharsets;
import java.util.List;
import org.junit.jupiter.api.Test;

class CliReplTest {

    @Test
    void shouldPrintAssistantReplyAndStopOnExit() {
        AgentRuntime runtime = request -> new AgentResponse(request.sessionId(), "Echo: hello", List.of());
        CliRepl cliRepl = new CliRepl(runtime);

        ByteArrayInputStream input = new ByteArrayInputStream("hello\n/exit\n".getBytes(StandardCharsets.UTF_8));
        ByteArrayOutputStream output = new ByteArrayOutputStream();

        cliRepl.run("session-1", "user-1", input, output);

        assertThat(output.toString(StandardCharsets.UTF_8)).contains("Hermes CLI ready");
        assertThat(output.toString(StandardCharsets.UTF_8)).contains("assistant> Echo: hello");
        assertThat(output.toString(StandardCharsets.UTF_8)).contains("bye");
    }
}
```

- [ ] **Step 2: Run the test to verify it fails**

Run: `mvn -q -f hermes-java/pom.xml -pl hermes-cli -am test -Dtest=CliReplTest`

Expected: FAIL with missing `CliRepl` class.

- [ ] **Step 3: Implement the CLI loop and conditional runner**

```java
package com.hermes.agent.cli;

import com.hermes.agent.common.model.AgentRequest;
import com.hermes.agent.common.model.ChannelType;
import com.hermes.agent.common.model.ConversationMessage;
import com.hermes.agent.common.model.MessageRole;
import com.hermes.agent.core.runtime.AgentRuntime;
import java.io.InputStream;
import java.io.OutputStream;
import java.io.PrintWriter;
import java.nio.charset.StandardCharsets;
import java.util.Map;
import java.util.Scanner;

public class CliRepl {

    private final AgentRuntime agentRuntime;

    public CliRepl(AgentRuntime agentRuntime) {
        this.agentRuntime = agentRuntime;
    }

    public void run(String sessionId, String userId, InputStream inputStream, OutputStream outputStream) {
        Scanner scanner = new Scanner(inputStream, StandardCharsets.UTF_8);
        PrintWriter writer = new PrintWriter(outputStream, true, StandardCharsets.UTF_8);

        writer.println("Hermes CLI ready. Type /exit to quit.");

        while (scanner.hasNextLine()) {
            String line = scanner.nextLine();
            if ("/exit".equals(line)) {
                writer.println("bye");
                return;
            }

            String reply = agentRuntime.handle(new AgentRequest(
                    sessionId,
                    userId,
                    ChannelType.CLI,
                    java.util.List.of(new ConversationMessage(MessageRole.USER, line, Map.of()))
            )).content();
            writer.println("assistant> " + reply);
        }
    }
}
```

```java
package com.hermes.agent.cli;

import jakarta.annotation.PostConstruct;
import java.nio.charset.StandardCharsets;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.boot.ApplicationArguments;
import org.springframework.boot.ApplicationRunner;
import org.springframework.stereotype.Component;

@Component
public class HermesCliRunner implements ApplicationRunner {

    private final CliRepl cliRepl;
    private final boolean enabled;

    public HermesCliRunner(com.hermes.agent.core.runtime.AgentRuntime agentRuntime,
                           @Value("${hermes.cli.enabled:false}") boolean enabled) {
        this.cliRepl = new CliRepl(agentRuntime);
        this.enabled = enabled;
    }

    @Override
    public void run(ApplicationArguments args) {
        if (!enabled) {
            return;
        }
        cliRepl.run("cli-session", "cli-user", System.in, System.out);
    }
}
```

```yaml
spring:
  application:
    name: hermes-java

hermes:
  agent:
    max-tool-rounds: 4
  cli:
    enabled: false
```

- [ ] **Step 4: Run the CLI test and the full application test suite**

Run: `mvn -q -f hermes-java/pom.xml -pl hermes-cli -am test -Dtest=CliReplTest`

Expected: PASS with the CLI flow verified.

Run: `mvn -q -f hermes-java/pom.xml test`

Expected: PASS with all module tests green.

- [ ] **Step 5: Smoke test the transports manually**

Run the server:

```bash
mvn -q -f hermes-java/pom.xml -pl hermes-app spring-boot:run
```

Expected startup line: `Started HermesApplication`.

In another terminal, verify REST:

```bash
curl -s http://localhost:8080/api/chat -H 'Content-Type: application/json' -d '{"sessionId":"rest-1","userId":"demo","message":"hello"}'
```

Expected output:

```json
{"sessionId":"rest-1","content":"Echo: hello"}
```

Verify CLI:

```bash
mvn -q -f hermes-java/pom.xml -pl hermes-app spring-boot:run -Dspring-boot.run.arguments=--hermes.cli.enabled=true
```

Type:

```text
hello
/exit
```

Expected output:

```text
Hermes CLI ready. Type /exit to quit.
assistant> Echo: hello
bye
```

- [ ] **Step 6: Commit**

```bash
git add hermes-java/hermes-cli/pom.xml hermes-java/hermes-cli/src/main/java/com/hermes/agent/cli/CliRepl.java hermes-java/hermes-cli/src/main/java/com/hermes/agent/cli/HermesCliRunner.java hermes-java/hermes-cli/src/test/java/com/hermes/agent/cli/CliReplTest.java hermes-java/hermes-app/src/main/resources/application.yml
git commit -m "feat: add Hermes cli entry point"
```

## Self-review

### 1. Spec coverage for this plan

Covered from the design spec:

- Section 2.1 multi-module structure
- Section 4.1 shared request/response/tool contracts
- Section 4.2 minimal LLM abstraction and prompt assembly
- Section 4.3 agent runtime, loop, and session manager
- Section 4.6 minimal tool registry and tool executor
- Section 4.7 CLI entry point
- Section 4.8 REST API `POST /api/chat`
- Section 12 phases 1–3
- Section 13 items 1 and part of 3 via CLI/REST plus in-memory tool execution

Deferred gaps to later plans by design:

- Real provider adapters and multi-provider switching
- MySQL persistence and memory tables
- learning loop and skill draft review
- sub-agent manager and orchestration
- stream API, session query API, models API, memories API, skills review API
- observability, audit logs, security policy approval

### 2. Placeholder scan

No `TBD`, `TODO`, “similar to”, or “write tests later” placeholders remain. Every coding step names exact files, commands, and expected outputs.

### 3. Type consistency

Confirmed consistent names across tasks:

- `AgentRequest`, `AgentResponse`, `ConversationMessage`, `ToolCallRequest`, `ToolCallResult`
- `AgentRuntime#handle`
- `DefaultAgentLoop`
- `PromptBuilder#build`
- `ModelRouter#route`
- `ChatController` uses the same shared contracts defined in `hermes-common`

## Next plans after this one

1. **Plan 2 — Memory + MySQL**: persistent sessions, long-term memory, retrieval
2. **Plan 3 — Learning + Skills**: experience capture, skill drafts, review flow
3. **Plan 4 — Sub-agents + Gateways + Hardening**: orchestration, channel adapters, observability, security controls
