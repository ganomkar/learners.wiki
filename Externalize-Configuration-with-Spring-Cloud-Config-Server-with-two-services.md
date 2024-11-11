To create a cloud-provider-independent configuration setup using **Spring Cloud Config Server** for two microservices, let’s go through the example in detail.

In this setup:
- We’ll have a **Config Server** that retrieves configuration from a **Git repository**.
- **Microservice A** and **Microservice B** will use this Config Server to externalize their configurations.

### Step-by-Step Setup

#### 1. Set Up the Config Server

1. **Create a new Spring Boot project** for the Config Server:
   - Add the Spring Cloud Config Server dependency in `pom.xml`:

     ```xml
     <dependency>
         <groupId>org.springframework.cloud</groupId>
         <artifactId>spring-cloud-config-server</artifactId>
     </dependency>
     ```

2. **Enable the Config Server**:
   - In the main application class, annotate it with `@EnableConfigServer`:

     ```java
     @EnableConfigServer
     @SpringBootApplication
     public class ConfigServerApplication {
         public static void main(String[] args) {
             SpringApplication.run(ConfigServerApplication.class, args);
         }
     }
     ```

3. **Configure the Git Repository**:
   - In the `application.properties` or `application.yml` of the Config Server, specify the Git repository URL where the configuration files are stored.

     ```properties
     server.port=8888
     spring.cloud.config.server.git.uri=https://github.com/your-org/your-config-repo
     ```

   - In your Git repository, organize the configuration files like so:

     ```
     ├── application.yml                # Default configurations
     ├── microservice-a.yml              # Config specific to Microservice A
     ├── microservice-b.yml              # Config specific to Microservice B
     ```

4. **Example Configurations in Git Repository**:
   - **application.yml** (default configuration):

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

#### 2. Configure Microservice A and Microservice B

For both microservices, we’ll make them clients of the Config Server.

1. **Add Spring Cloud Config Client Dependency**:
   - In both `Microservice A` and `Microservice B`, add the following dependency in `pom.xml`:

     ```xml
     <dependency>
         <groupId>org.springframework.cloud</groupId>
         <artifactId>spring-cloud-starter-config</artifactId>
     </dependency>
     ```

2. **Set the Config Server URL**:
   - In the `bootstrap.properties` file for each microservice (this file is loaded before `application.properties`), point to the Config Server.

     ```properties
     spring.application.name=microservice-a   # or microservice-b
     spring.cloud.config.uri=http://localhost:8888
     ```

3. **Application Class for Each Microservice**:
   - Define the main application classes for `Microservice A` and `Microservice B`:

     ```java
     @SpringBootApplication
     public class MicroserviceAApplication {
         public static void main(String[] args) {
             SpringApplication.run(MicroserviceAApplication.class, args);
         }
     }
     ```

     ```java
     @SpringBootApplication
     public class MicroserviceBApplication {
         public static void main(String[] args) {
             SpringApplication.run(MicroserviceBApplication.class, args);
         }
     }
     ```

#### 3. Accessing Configuration in Microservices

Each microservice will fetch its configuration from the Config Server at startup. Here’s how to access the values.

- **Inject Config Properties in Microservice A**:
   - In `Microservice A`, use `@Value` to retrieve configuration properties:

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

   - When you access `http://localhost:8081/feature`, it will display the feature information specific to Microservice A.

- **Inject Config Properties in Microservice B**:
   - Similarly, in `Microservice B`, you can retrieve its unique configurations:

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

   - Accessing `http://localhost:8082/feature` will display information specific to Microservice B.

#### 4. Start All Three Services

1. Start the **Config Server** (on port 8888 as per configuration).
2. Start **Microservice A** and **Microservice B**.
3. Both microservices will pull configurations dynamically from the Config Server, which fetches the data from the Git repository.

This setup allows:
- Centralized and version-controlled configuration management.
- Cloud-provider independence, as Git can be hosted anywhere (e.g., GitHub, Bitbucket, on-premises).
- Configurations are dynamic and environment-specific without changing the deployment process.

This method works seamlessly across different cloud providers or on-prem environments, achieving a truly cloud-independent setup.