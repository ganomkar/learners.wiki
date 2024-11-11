To make your configuration cloud-provider independent, you can use **Spring Cloud Config Server**. This method allows you to manage external configuration across multiple environments without depending on a specific cloud provider.

### Steps to Externalize Configuration with Spring Cloud Config Server

1. **Set Up a Spring Cloud Config Server**:
   - Create a new Spring Boot project for your Config Server.
   - Add the dependency for Spring Cloud Config Server in your `pom.xml`:

     ```xml
     <dependency>
         <groupId>org.springframework.cloud</groupId>
         <artifactId>spring-cloud-config-server</artifactId>
     </dependency>
     ```

   - Enable the Config Server in your main application class:

     ```java
     @EnableConfigServer
     @SpringBootApplication
     public class ConfigServerApplication {
         public static void main(String[] args) {
             SpringApplication.run(ConfigServerApplication.class, args);
         }
     }
     ```

2. **Store Configuration Files in a Git Repository**:
   - Keep your application configuration files (such as `application.yml`, `application-dev.yml`) in a version-controlled Git repository. This repository will act as the external configuration source for all environments.

3. **Configure the Config Server**:
   - In `application.properties` of your Config Server, specify the location of the Git repository:

     ```properties
     spring.cloud.config.server.git.uri=https://github.com/your-org/your-config-repo
     ```

4. **Access the Configuration in Your Microservices**:
   - In each Spring Boot microservice, add the dependency for Spring Cloud Config Client:

     ```xml
     <dependency>
         <groupId>org.springframework.cloud</groupId>
         <artifactId>spring-cloud-starter-config</artifactId>
     </dependency>
     ```

   - Set the Config Server URL in the `bootstrap.properties` file of each microservice:

     ```properties
     spring.application.name=your-microservice-name
     spring.cloud.config.uri=http://your-config-server-url:port
     ```

5. **Retrieve Configuration Dynamically**:
   - At startup, each microservice will connect to the Config Server and retrieve its configuration. This setup allows your application to remain cloud-agnostic, as configuration data is fetched from a central repository (Git) that can work on any cloud or on-premises environment.

This approach is scalable, cloud-neutral, and lets you control configurations centrally while supporting multiple environments.