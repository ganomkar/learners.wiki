To achieve a setup where configuration changes do not require redeploying your services, you can add a **refresh mechanism** to your Spring Cloud Config setup. By enabling the **Spring Cloud Bus** with a message broker (e.g., RabbitMQ or Kafka), configuration changes are automatically refreshed across all microservices.

Here’s how to set it up:

### Step 1: Enable Spring Cloud Bus in Config Server and Microservices

1. **Add Spring Cloud Bus Dependency**:
   - Add the Spring Cloud Bus dependency in both the **Config Server** and each microservice's `pom.xml`:

     ```xml
     <dependency>
         <groupId>org.springframework.cloud</groupId>
         <artifactId>spring-cloud-starter-bus-amqp</artifactId> <!-- for RabbitMQ -->
     </dependency>
     ```

   - This example uses RabbitMQ (`bus-amqp`), but you could use `spring-cloud-starter-bus-kafka` for Kafka.

2. **Set Up RabbitMQ (or Kafka)**:
   - Ensure RabbitMQ is running and accessible. Configure it in the `application.properties` of each service (Config Server and Microservices):

     ```properties
     spring.rabbitmq.host=localhost
     spring.rabbitmq.port=5672
     spring.cloud.bus.enabled=true
     ```

3. **Enable Config Refresh in Microservices**:
   - In each microservice, expose the `/actuator/refresh` endpoint to trigger configuration refreshes.

     ```properties
     management.endpoints.web.exposure.include=refresh, bus-refresh
     ```

4. **Configure the Config Server**:
   - The Config Server does not need additional setup to support the refresh mechanism, as it will send refresh events automatically over the bus.

### Step 2: Trigger Refresh Automatically with Git Webhooks

1. **Set Up a Git Webhook**:
   - Configure a webhook in your Git repository (e.g., GitHub, GitLab) to notify your Config Server when changes are made. This could call an endpoint like `/actuator/bus-refresh` on the Config Server:

     ```bash
     curl -X POST "http://config-server-url:8888/actuator/bus-refresh"
     ```

2. **Trigger Auto-Refresh**:
   - When a change is made to configuration files in the Git repository, the webhook sends a POST request to the Config Server’s `/actuator/bus-refresh` endpoint.
   - Spring Cloud Bus will propagate this refresh event across all connected microservices, which will automatically refresh their configurations without restarting or redeployment.

### Step 3: Validate the Setup

1. **Change Configurations** in the Git repository (e.g., `microservice-a.yml`).
2. **Push Changes to Git**.
3. The webhook triggers the `/actuator/bus-refresh` endpoint on the Config Server.
4. **Config Server** propagates the refresh event through RabbitMQ (or Kafka), and all connected microservices automatically refresh their configuration.

### Optional: Manually Trigger Refresh (for Local Testing)

For local or manual testing, you can also trigger refreshes by calling the `/actuator/bus-refresh` endpoint directly:

```bash
curl -X POST "http://localhost:8080/actuator/bus-refresh"
```

This approach ensures that configuration changes take effect immediately without redeployment or restarting services, providing a seamless and dynamic configuration management system across environments and clouds.