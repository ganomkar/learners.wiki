technical guide for implementing a cloud-provider-independent configuration setup using **Spring Cloud Config Server** with automatic refreshes via **Spring Cloud Bus**.

---

### Objective

Set up a configuration management system for microservices that:
- Externalizes configuration to a centralized Config Server using Git as the backend.
- Refreshes configuration changes across microservices automatically without redeployment.
- Is cloud-provider-independent and can work across various environments.

### Architecture Overview

1. **Spring Cloud Config Server**: Serves as a central configuration server.
2. **Git Repository**: Stores configurations for each environment and microservice.
3. **Spring Cloud Bus**: Uses a message broker (RabbitMQ/Kafka) to propagate configuration changes.
4. **Microservices**: Each service pulls configurations from the Config Server and refreshes automatically when configurations are updated.

### Prerequisites

- **Spring Boot 2.3+** with Spring Cloud dependencies
- A **Git repository** to store configurations
- **RabbitMQ** (or **Kafka**) for the Spring Cloud Bus
- **Postman** or **curl** for API testing

---

### Step 1: Setting Up the Spring Cloud Config Server

1. **Create a new Spring Boot application** for the Config Server.
2. **Add dependencies** to `pom.xml`:

   ```xml
   <dependency>
       <groupId>org.springframework.cloud</groupId>
       <artifactId>spring-cloud-config-server</artifactId>
   </dependency>
   <dependency>
       <groupId>org.springframework.cloud</groupId>
       <artifactId>spring-cloud-starter-bus-amqp</artifactId> <!-- For RabbitMQ -->
   </dependency>
   ```

3. **Enable Config Server**:
   - In the main application class, add `@EnableConfigServer`:

     ```java
     @EnableConfigServer
     @SpringBootApplication
     public class ConfigServerApplication {
         public static void main(String[] args) {
             SpringApplication.run(ConfigServerApplication.class, args);
         }
     }
     ```

4. **Configure Git Repository in application.properties**:

   ```properties
   server.port=8888
   spring.cloud.config.server.git.uri=https://github.com/your-org/your-config-repo
   spring.rabbitmq.host=localhost
   spring.rabbitmq.port=5672
   ```

   > **Note**: Replace `https://github.com/your-org/your-config-repo` with the URL of your Git repository. This repository will store the configuration files for all microservices and environments.

---

### Step 2: Organize Configuration Files in Git Repository

Create configuration files in the Git repository with the following structure:

```
├── application.yml                # Common configurations
├── microservice-a.yml              # Config specific to Microservice A
├── microservice-b.yml              # Config specific to Microservice B
```

Example contents:
- **application.yml**:

  ```yaml
  logging:
    level:
      root: INFO
  ```

- **microservice-a.yml**:

  ```yaml
  server:
    port: 8081
  microservice:
    name: Microservice A
    feature: "Feature A enabled"
  ```

- **microservice-b.yml**:

  ```yaml
  server:
    port: 8082
  microservice:
    name: Microservice B
    feature: "Feature B enabled"
  ```

---

### Step 3: Setting Up Microservices to Use Config Server

For each microservice (Microservice A and Microservice B):

1. **Add Spring Cloud Config Client and Bus dependencies**:

   ```xml
   <dependency>
       <groupId>org.springframework.cloud</groupId>
       <artifactId>spring-cloud-starter-config</artifactId>
   </dependency>
   <dependency>
       <groupId>org.springframework.cloud</groupId>
       <artifactId>spring-cloud-starter-bus-amqp</artifactId> <!-- For RabbitMQ -->
   </dependency>
   ```

2. **Configure the Config Server URI** in `bootstrap.properties`:

   ```properties
   spring.application.name=microservice-a   # Or microservice-b
   spring.cloud.config.uri=http://localhost:8888
   ```

3. **Enable Refresh and Bus Refresh Actuator Endpoints**:

   ```properties
   management.endpoints.web.exposure.include=refresh, bus-refresh
   ```

4. **Application Class**:
   - Define a simple application with an endpoint that accesses the configuration values:

     ```java
     @SpringBootApplication
     public class MicroserviceAApplication {
         public static void main(String[] args) {
             SpringApplication.run(MicroserviceAApplication.class, args);
         }
     }
     ```

5. **Retrieve Configuration Values in Controller**:

   ```java
   @RestController
   public class FeatureController {

       @Value("${microservice.name}")
       private String microserviceName;

       @Value("${microservice.feature}")
       private String feature;

       @GetMapping("/feature")
       public String showFeature() {
           return "Microservice: " + microserviceName + " | " + feature;
       }
   }
   ```

---

### Step 4: Configure Spring Cloud Bus for Automatic Refreshes

1. **Ensure RabbitMQ (or Kafka) is Running**.
2. **Enable Spring Cloud Bus in Config Server and Microservices**:
   - Configurations for RabbitMQ are already set up in `application.properties`.
3. **Git Webhook for Automatic Refresh**:
   - Set up a webhook in your Git repository to trigger the `/actuator/bus-refresh` endpoint on the Config Server when configuration files are updated.

   Example webhook URL:
   ```
   http://config-server-url:8888/actuator/bus-refresh
   ```

   The webhook triggers the Config Server to send a refresh event over Spring Cloud Bus, notifying all microservices to update their configurations.

---

### Step 5: Testing Configuration Changes

1. **Change a Configuration File** in the Git repository (e.g., `microservice-a.yml`).
2. **Commit and Push Changes**.
3. **Verify Automatic Refresh**:
   - The webhook triggers the Config Server, which sends a refresh event via RabbitMQ.
   - Microservices refresh their configurations without redeployment.

4. **Manual Testing (Optional)**:
   - You can manually test the refresh by calling:

     ```bash
     curl -X POST "http://config-server-url:8888/actuator/bus-refresh"
     ```

5. **Check the Updated Configuration**:
   - Visit `http://localhost:8081/feature` for Microservice A or `http://localhost:8082/feature` for Microservice B to verify that the configuration values reflect the recent changes in Git.

---

### Summary

This setup allows you to:
- Maintain cloud-provider independence.
- Keep configurations centralized and version-controlled.
- Automatically refresh configurations across microservices without redeployment, minimizing downtime and manual intervention.

With Spring Cloud Config Server and Spring Cloud Bus, configuration changes become instantaneous, supporting agile development and dynamic environments effectively.