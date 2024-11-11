Here’s a guide to implementing **cloud-provider-independent configuration management** using Spring Cloud Config Server and Spring Cloud Bus, **without relying on Git webhooks** for automatic refresh. Instead, configuration refreshes will be triggered manually whenever a change is needed.

---

### Architecture Overview

1. **Spring Cloud Config Server**: A centralized service that serves configurations to microservices.
2. **Spring Cloud Bus**: Uses a message broker (RabbitMQ or Kafka) to propagate configuration refresh events across microservices.
3. **Microservice A** and **Microservice B**: Two sample microservices that fetch configurations from the Config Server and automatically refresh without redeployment.
4. **Manual Refresh Trigger**: Instead of using Git webhooks, the `/actuator/bus-refresh` endpoint is manually triggered to propagate configuration changes.

---

### Step-by-Step Setup

#### 1. Configure the Spring Cloud Config Server (Third Microservice)

1. **Create a Spring Boot application** to serve as the Config Server.
2. **Add dependencies** in `pom.xml`:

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

   > **Note**: Replace `https://github.com/your-org/your-config-repo` with the actual Git repository URL where configuration files for all microservices and environments are stored.

#### 2. Organize Configuration Files in the Git Repository

In your Git repository, organize the configuration files with the following structure:

```
├── application.yml                # Common configurations
├── microservice-a.yml              # Config specific to Microservice A
├── microservice-b.yml              # Config specific to Microservice B
```

Example configuration:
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

#### 3. Set Up Microservices (Microservice A and Microservice B)

For each microservice:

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

3. **Enable Refresh and Bus Refresh Endpoints**:

   ```properties
   management.endpoints.web.exposure.include=refresh, bus-refresh
   ```

4. **Retrieve Configuration Values in Code**:
   - In each microservice, create a simple REST endpoint to access the configuration values from the Config Server:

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

#### 4. Trigger Manual Configuration Refresh

1. **Make a Change to the Configuration File**:
   - Update a configuration in the Git repository (e.g., modify `microservice-a.yml`):

     ```yaml
     microservice:
       feature: "Feature A updated to v2!"
     ```

   - **Commit and Push** the changes to the Git repository.

2. **Manually Trigger the Refresh**:
   - Instead of using a webhook, you can manually notify the Config Server to broadcast a refresh event by calling the `/actuator/bus-refresh` endpoint.

     Use `curl` or Postman to make a POST request to the Config Server’s `/actuator/bus-refresh` endpoint:

     ```bash
     curl -X POST "http://localhost:8888/actuator/bus-refresh"
     ```

3. **Config Server Propagates Changes via Spring Cloud Bus**:
   - The Config Server uses Spring Cloud Bus and RabbitMQ (or Kafka) to broadcast the refresh event to all connected microservices.
   - Each microservice receives the event, triggering its `/actuator/refresh` endpoint to pull the updated configurations.

4. **Verify the Updated Configuration**:
   - Access the `/feature` endpoint in Microservice A (`http://localhost:8081/feature`), and you should see the updated configuration:

     ```
     Microservice: Microservice A | Feature A updated to v2!
     ```

---

### Summary

In this setup:
- Configuration changes are pulled from the Git repository by the Config Server.
- A manual POST request to `/actuator/bus-refresh` on the Config Server propagates configuration updates via Spring Cloud Bus, without relying on a webhook.
- Microservices listen for the refresh event and automatically apply updated configurations without needing redeployment.

This setup provides:
- A fully cloud-provider-independent configuration management solution.
- Centralized, version-controlled configurations.
- Seamless, on-demand refresh of configurations without restarting or redeploying services.