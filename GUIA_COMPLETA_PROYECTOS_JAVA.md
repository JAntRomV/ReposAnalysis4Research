# Guía Completa: Setup y Análisis de Código para 9 Proyectos Java Ideales

**Documentación compilada**: 20 de Mayo de 2026

---

## 📋 Tabla de Contenidos

1. [mall - Sistema E-Commerce](#1-mall---sistema-e-commerce)
2. [ruoyi-vue-pro - Sistema de Gestión Empresarial](#2-ruoyi-vue-pro---sistema-de-gestión-empresarial)
3. [vhr - Sistema de RRHH](#3-vhr---sistema-de-rrhh)
4. [novel - Sistema de Novelas](#4-novel---sistema-de-novelas)
5. [spring-boot-examples - Ejemplos Educativos](#5-spring-boot-examples---ejemplos-educativos)
6. [newbee-mall - E-Commerce Educativo](#6-newbee-mall---e-commerce-educativo)
7. [lamp-cloud - Plataforma Multi-Tenant](#7-lamp-cloud---plataforma-multi-tenant)
8. [sample-micronaut-microservices - Microservicios Micronaut](#8-sample-micronaut-microservices---microservicios-micronaut)
9. [SpringBoot_EducationalMS - Sistema Académico](#9-springboot_educationalms---sistema-académico)
10. [Herramientas Recomendadas](#herramientas-de-análisis-estático-y-dinámico)

---

## 1. mall - Sistema E-Commerce

**⭐ Stars:** 83,651 | **🔗 Repo:** https://github.com/macrozheng/mall

### 📊 Descripción
Sistema de e-commerce completo con frontend y backend. Incluye gestión de productos, pedidos, usuarios y promociones.

### 🔧 Setup Paso a Paso

#### Requisitos Previos
```
JDK: 17
MySQL: 5.7+
Redis: 7.0
MongoDB: 5.0 (opcional)
RabbitMQ: 3.10.5 (opcional)
Elasticsearch: 7.17.3 (opcional)
Maven: 3.5+
```

#### Opción 1: Setup Local (Windows)

1. **Clonar repositorio:**
```bash
git clone https://github.com/macrozheng/mall.git
cd mall
```

2. **Configurar base de datos:**
   - Crear base de datos en MySQL: `CREATE DATABASE mall;`
   - Importar script: `mall/sql/mall.sql`

3. **Configurar conexión (application.yml):**
```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/mall
    username: root
    password: tu_contraseña
  redis:
    host: localhost
    port: 6379
```

4. **Compilar y ejecutar:**
```bash
mvn clean install
mvn spring-boot:run
```

5. **Acceder:**
   - Aplicación: http://localhost:8080
   - Admin: http://localhost:8081/index.html

#### Opción 2: Setup con Docker Compose (Recomendado)

```bash
cd mall
docker-compose up -d
```

### 📊 Análisis de Código Recomendado

| Aspecto | Herramienta | Configuración |
|--------|-----------|---------------|
| **Análisis Estático** | SonarQube | Ver sección herramientas |
| **Calidad de Código** | Checkstyle | `mvn checkstyle:check` |
| **Cobertura de Tests** | JaCoCo | `mvn jacoco:report` |
| **Vulnerabilidades** | OWASP Dependency-Check | `mvn dependency-check:check` |
| **Rendimiento** | JProfiler | Interfaz visual |
| **Seguridad** | SpotBugs | `mvn spotbugs:check` |

### 🔗 Recursos
- **Documentación:** https://www.macrozheng.com
- **Tutorial Mall:** https://github.com/macrozheng/mall-learning
- **Video Tutorial:** https://www.macrozheng.com/mall/catalog/mall_video.html

---

## 2. ruoyi-vue-pro - Sistema de Gestión Empresarial

**⭐ Stars:** 37,190 | **🔗 Repo:** https://github.com/YunaiV/ruoyi-vue-pro

### 📊 Descripción
Plataforma profesional con RBAC, múltiples bases de datos, soporte multi-tenant, workflows, y APIs de terceros.

### 🔧 Setup Paso a Paso

#### Requisitos Previos
```
JDK: 8+ o 17+ (hay ramas diferentes)
MySQL: 5.7+ o superior
Redis: 6.0+
Maven: 3.5+
Node.js: 14+ (para frontend)
```

#### Setup Backend

1. **Clonar y seleccionar rama:**
```bash
# Para JDK 8 + Spring Boot 2.7
git clone https://github.com/YunaiV/ruoyi-vue-pro.git
cd ruoyi-vue-pro
git checkout master

# Para JDK 17 + Spring Boot 3.2
# git checkout master-jdk17
```

2. **Inicializar base de datos:**
```bash
# Opción 1: Usando Docker Compose (recomendado)
cd sql/tools
docker compose up -d mysql

# Opción 2: Manual con MySQL existente
mysql -u root -p ruoyi_vue_pro < sql/mysql/ruoyi-vue-pro.sql
```

3. **Configurar propiedades:**
Editar `application-dev.yml`:
```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/ruoyi_vue_pro
    username: root
    password: 123456
  redis:
    host: localhost
    port: 6379
```

4. **Compilar y ejecutar:**
```bash
mvn clean install
mvn spring-boot:run
```

5. **Acceder:**
   - URL: http://localhost:8080
   - Usuario: admin
   - Contraseña: admin123

#### Setup Frontend

```bash
cd yudao-ui-admin-vue3

# Instalar dependencias
npm install

# Desarrollo
npm run dev

# Producción
npm run build
```

### 📊 Análisis de Código Recomendado

| Aspecto | Herramienta | Comando |
|--------|-----------|----------|
| **Análisis SonarQube** | SonarQube Scanner | `mvn sonar:sonar` |
| **Coverage** | JaCoCo | `mvn jacoco:report` |
| **Dependencias** | Maven Dependency Check | `mvn dependency-check:check` |
| **Formato Código** | Spotless | `mvn spotless:apply` |

### 🎯 Características Ideales para Análisis
- ✅ 113,770 líneas de Java + 42,462 líneas de comentarios
- ✅ Múltiples patrones de diseño
- ✅ Arquitectura modular completa
- ✅ Tests unitarios incluidos

### 🔗 Recursos
- **Documentación:** https://doc.iocoder.cn
- **Inicio Rápido:** https://doc.iocoder.cn/quick-start/
- **Vídeos:** https://doc.iocoder.cn/video/

---

## 3. vhr - Sistema de RRHH

**⭐ Stars:** 28,095 | **🔗 Repo:** https://github.com/lenve/vhr

### 📊 Descripción
Sistema de gestión de recursos humanos frontend/backend separados con tecnologías empresariales.

### 🔧 Setup Paso a Paso

#### Requisitos Previos
```
JDK: 8+
MySQL: 5.7+
Redis: 4.0+
RabbitMQ: 3.0+ (opcional pero recomendado)
Maven: 3.5+
Node.js: 12+ (para frontend)
```

#### Setup Backend

1. **Clonar:**
```bash
git clone https://github.com/lenve/vhr.git
cd vhr
```

2. **Crear base de datos:**
```bash
mysql -u root -p -e "CREATE DATABASE vhr;"
```

3. **Configurar (application.properties):**
```properties
spring.datasource.url=jdbc:mysql://localhost:3306/vhr
spring.datasource.username=root
spring.datasource.password=123456
spring.redis.host=localhost
spring.redis.port=6379
spring.rabbitmq.host=localhost
spring.rabbitmq.port=5672
```

4. **Ejecutar:**
```bash
cd mailserver
mvn spring-boot:run

# En otra terminal
cd ../vhr-web
mvn spring-boot:run
```

#### Setup Frontend

```bash
cd vuehr
npm install
npm run serve
```

5. **Acceder:**
   - Backend: http://localhost:8081
   - Frontend: http://localhost:8080

### 📊 Análisis de Código Recomendado

- **Patrón Seguridad:** Spring Security + JWT
- **ORM:** MyBatis
- **Caché:** Redis + Spring Cache
- **Mensajería:** RabbitMQ
- **Comunicación Real-time:** WebSocket

### 🔗 Recursos
- **Wiki Completa:** https://github.com/lenve/vhr/wiki
- **Versión 2.0 (SpringBoot3):** https://github.com/lenve/vhr2.0
- **Proyecto Hermano:** https://github.com/lenve/tienchin

---

## 4. novel - Sistema de Novelas

**⭐ Stars:** 5,727 | **🔗 Repo:** https://github.com/201206030/novel

### 📊 Descripción
Sistema de lectura de novelas con versión monolítica y microservicios. Stack más moderno: Spring Boot 3.3 + Vue 3.

### 🔧 Setup Paso a Paso

#### Requisitos Previos
```
JDK: 21 (recomendado) o 17
MySQL: 8.0
Redis: 7.0
Elasticsearch: 8.2.0 (opcional)
RabbitMQ: 3.10.2 (opcional)
XXL-JOB: 2.3.1 (opcional)
Maven: 3.8+
Node.js: 16.14+
```

#### Setup Backend

1. **Clonar:**
```bash
git clone https://github.com/201206030/novel.git
cd novel
```

2. **Inicializar BD:**
```bash
mysql -u root -p < doc/sql/novel.sql
mysql -u root -p < doc/sql/xxl-job.sql  # si activas
mysql -u root -p < doc/sql/shardingsphere-jdbc.sql  # si activas
```

3. **Configurar (application.yml):**
```yaml
server:
  port: 8080
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/novel
    username: root
    password: root
  redis:
    host: localhost
    port: 6379
novel:
  elasticsearch:
    enable: false
  rabbitmq:
    enable: false
```

4. **Ejecutar:**
```bash
mvn clean package
java -jar target/novel-*.jar
```

#### Setup Frontend

```bash
cd novel-front-web
npm install
npm run dev
```

5. **Acceder:**
   - Frontend: http://localhost:5173
   - Swagger API: http://localhost:8080/swagger-ui.html

### 📊 Análisis de Código Recomendado

| Herramienta | Uso |
|-----------|-----|
| **SonarQube** | Análisis estático |
| **JaCoCo** | Cobertura de tests |
| **Spring Boot Admin** | Monitoreo en tiempo real |
| **Micrometer** | Métricas |
| **Actuator** | Endpoint de salud |

### 🎯 Puntos de Interés para Análisis
- ✅ Manejo de caché con Caffeine + Redis
- ✅ Implementación de Redisson (locks distribuidos)
- ✅ Integración con Spring AI
- ✅ Sentinel para control de flujo
- ✅ Patrón CQRS parcial

### 🔗 Recursos
- **Documentación:** https://docs.xxyopen.com/course/novel
- **Tutorial Completo:** Incluido en el README
- **Versión Microservicios:** https://github.com/201206030/novel-cloud

---

## 5. spring-boot-examples - Ejemplos Educativos

**⭐ Stars:** 30,592 | **🔗 Repo:** https://github.com/ityouknow/spring-boot-examples

### 📊 Descripción
Colección de ejemplos modulares de Spring Boot. Perfecto para aprender patrones individuales.

### 🔧 Setup Paso a Paso

#### Requisitos Previos
```
JDK: 8+ (versiones múltiples disponibles)
Maven: 3.5+
```

#### Estructura de Ramas
```
main        → Spring Boot 3.0 (Actual)
2.x         → Spring Boot 2.x
1.x         → Spring Boot 1.x
```

#### Setup de Ejemplos Específicos

**Opción 1: Hello World**
```bash
git clone https://github.com/ityouknow/spring-boot-examples.git
cd spring-boot-examples
cd spring-boot-hello
mvn spring-boot:run
```

**Opción 2: Web MVC**
```bash
cd spring-boot-web
mvn spring-boot:run
```

**Opción 3: MyBatis**
```bash
cd spring-boot-mybatis
mvn spring-boot:run
```

**Opción 4: Docker Compose Multi-Stack**
```bash
cd dockercompose-springboot-mysql-nginx
docker-compose up -d
```

### 📊 Análisis de Código Recomendado

| Ejemplo | Análisis Ideal | Herramienta |
|---------|-----------------|-------------|
| spring-boot-jpa | ORM Analysis | Hibernate Validator |
| spring-boot-redis | Cache Performance | Redis Memory Analysis |
| spring-boot-rabbitmq | Message Queue Analysis | RabbitMQ Admin |
| spring-boot-elasticsearch | Search Index | Kibana |
| spring-boot-webflux | Async/Reactive | JProfiler |

### 🎯 Ejemplos Clave para Análisis
- ✅ `spring-boot-web`: MVC básico
- ✅ `spring-boot-jpa`: Persistencia con JPA
- ✅ `spring-boot-mybatis`: Persistencia con MyBatis
- ✅ `spring-boot-redis`: Caché distribuido
- ✅ `spring-boot-rabbitmq`: Messaging
- ✅ `spring-boot-websocket`: Comunicación real-time
- ✅ `spring-boot-actuator`: Monitoreo

### 🔗 Recursos
- **Repositorio:** https://github.com/ityouknow/spring-boot-examples
- **Gitee Mirror:** https://gitee.com/ityouknow/spring-boot-examples
- **Blog del Autor:** http://www.ityouknow.com

---

## 6. newbee-mall - E-Commerce Educativo

**⭐ Stars:** 11,564 | **🔗 Repo:** https://github.com/newbee-ltd/newbee-mall

### 📊 Descripción
E-commerce educativo orientado a enseñar patrones empresariales. Setup muy sencillo (2 segundos).

### 🔧 Setup Paso a Paso

#### Requisitos Previos
```
JDK: 8+
MySQL: 5.7+
Maven: 3.5+
Node.js: 12+ (opcional para frontend avanzado)
```

#### Setup Rápido (¡2 segundos!)

1. **Clonar:**
```bash
git clone https://github.com/newbee-ltd/newbee-mall.git
cd newbee-mall
```

2. **Configurar Base de Datos:**
```bash
mysql -u root -p -e "CREATE DATABASE newbee_mall;"
mysql -u root -p newbee_mall < sql/newbee_mall.sql
```

3. **Configurar Propiedades (application.yml):**
```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/newbee_mall
    username: root
    password: root
  jpa:
    show-sql: true
    hibernate:
      ddl-auto: validate
```

4. **Ejecutar:**
```bash
mvn spring-boot:run
```

5. **Acceder:**
   - URL: http://localhost:8080
   - Admin: http://localhost:8080/admin
   - Demo Online: http://mall.newbee.ltd

#### Ramas Disponibles
| Rama | Spring Boot | Estado |
|------|-----------|----------|
| spring-boot-2.3.7 | 2.3.7 | Mantenida |
| spring-boot-2.6.x | 2.6.3 | Mantenida |
| main | 2.7.5 | Actual |
| spring-boot-3.x | 3.1.0 | Actual |

### 📊 Análisis de Código Recomendado

**Modelos para Análisis:**
- CRUD operations
- Pagination
- File upload
- Transaction management
- Exception handling

### 🎯 Características Ideales para Aprendizaje
- ✅ Setup ultra sencillo
- ✅ Código limpio y documentado
- ✅ Modelos de negocio claros
- ✅ Flujos de usuario completos
- ✅ Cursos disponibles en Juejin

### 🔗 Recursos
- **Repositorio:** https://github.com/newbee-ltd/newbee-mall
- **Gitee:** https://gitee.com/newbee-ltd/newbee-mall
- **Curso Juejin:** https://juejin.cn/book/6844733814074245133
- **Demo:** http://mall.newbee.ltd

---

## 7. lamp-cloud - Plataforma Multi-Tenant

**⭐ Stars:** 5,745 | **🔗 Repo:** https://github.com/dromara/lamp-cloud

### 📊 Descripción
Plataforma profesional de microservicios con arquitectura SaaS, multi-tenant y aislamiento de datos.

### 🔧 Setup Paso a Paso

#### Requisitos Previos
```
JDK: 17 o 21 (rama java17/5.x recomendada)
MySQL: 8.0
Redis: 7.0
Maven: 3.8+
Node.js: 16+ (para frontend)
```

#### Dependencias Internas
⚠️ **Importante:** lamp-cloud depende de lamp-util

1. **Clonar Repositorios:**
```bash
# 1. Primero: lamp-util (dependencia)
git clone https://github.com/zuihou/lamp-util.git
cd lamp-util
git checkout java17/5.x
mvn clean install

# 2. Segundo: lamp-cloud (aplicación)
cd ..
git clone https://github.com/dromara/lamp-cloud.git
cd lamp-cloud
git checkout java17/5.x
```

2. **Inicializar Base de Datos:**
```bash
# Opción 1: Docker Compose (recomendado)
cd sql/tools
docker compose up -d mysql

# Opción 2: Manual
mysql -u root -p < sql/mysql/lamp_*.sql
```

3. **Configurar (application-dev.yml):**
```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/lamp_cloud
    username: root
    password: root
    driver-class-name: com.mysql.cj.jdbc.Driver
  redis:
    host: localhost
    port: 6379
  nacos:
    server-addr: localhost:8848
server:
  port: 8080
```

4. **Compilar:**
```bash
mvn clean install
```

5. **Ejecutar:**
```bash
mvn spring-boot:run
```

### 📊 Análisis de Código Recomendado

| Aspecto | Herramienta |
|--------|-------------|
| Microservicios | Spring Cloud Alibaba |
| Service Discovery | Nacos |
| Config Center | Nacos Config |
| Circuito Breaker | Sentinel |
| Rastreo Distribuido | SkyWalking |
| Message Queue | RabbitMQ |
| Transaction Control | Seata |

### 🎯 Patrones Avanzados para Analizar
- ✅ Multi-tenant con aislamiento de datos
- ✅ Tenant nesting (tenants dentro de tenants)
- ✅ RBAC dinámico por tenant
- ✅ Aislamiento a nivel de esquema/campo
- ✅ Caché elegante con prevención de stampede
- ✅ Transacciones distribuidas

### 🔗 Recursos
- **Sitio Oficial:** https://tangyh.top
- **Documentación:** https://tangyh.top/doc
- **Demostraciones:**
  - Datasource Mode: https://datasource.tangyh.top
  - Column Mode: https://column.tangyh.top
  - Non-Tenant Mode: https://none.tangyh.top

---

## 8. sample-micronaut-microservices - Microservicios Micronaut

**⭐ Estrellas:** Moderado | **🔗 Repo:** https://github.com/piomin/sample-micronaut-microservices

### 📊 Descripción
Ejemplo de microservicios con Micronaut demostrando patrones como service discovery y distributed tracing.

### 🔧 Setup Paso a Paso

#### Requisitos Previos
```
JDK: 11+
Maven: 3.6+
Docker: (opcional pero recomendado)
```

#### Setup Manual

1. **Clonar:**
```bash
git clone https://github.com/piomin/sample-micronaut-microservices.git
cd sample-micronaut-microservices
```

2. **Estructura del Proyecto:**
```
sample-micronaut-microservices/
├── gateway-service
├── account-service
├── customer-service
├── order-service
└── docker-compose.yml
```

3. **Compilar Cada Módulo:**
```bash
mvn clean package
```

4. **Ejecutar Servicios:**

**Opción 1: Individual**
```bash
cd account-service
java -jar target/account-service-*.jar
```

**Opción 2: Docker Compose**
```bash
docker-compose up -d
```

5. **Acceder:**
   - Gateway: http://localhost:8080
   - Consul UI: http://localhost:8500
   - Zipkin: http://localhost:9411

### 📊 Análisis de Código Recomendado

**Patrones de Microservicios para Analizar:**
- Service Discovery (Consul)
- Distributed Config
- Inter-service Communication
- Distributed Tracing (Zipkin)
- Circuit Breaker
- Load Balancing

### 🎯 Puntos Clave
- ✅ Bajo overhead de Micronaut
- ✅ Startup ultra rápido
- ✅ Patrón cloud-native
- ✅ Ideal para análisis de performance

### 🔗 Recursos
- **GitHub:** https://github.com/piomin/sample-micronaut-microservices
- **Blog Autor:** https://piomin.medium.com

---

## 9. SpringBoot_EducationalMS - Sistema Académico

**⭐ Stars:** 128 | **🔗 Repo:** https://github.com/LiuJiaJun123/SpringBoot_EducationalMS

### 📊 Descripción
Sistema de gestión educativa específicamente diseñado para instituciones académicas. Orientado a sector educativo.

### 🔧 Setup Paso a Paso

#### Requisitos Previos
```
JDK: 8+
MySQL: 5.7+
Maven: 3.5+
```

#### Setup

1. **Clonar:**
```bash
git clone https://github.com/LiuJiaJun123/SpringBoot_EducationalMS.git
cd SpringBoot_EducationalMS
```

2. **Base de Datos:**
```bash
mysql -u root -p -e "CREATE DATABASE educational_ms;"
```

3. **Configuración (application.properties):**
```properties
spring.datasource.url=jdbc:mysql://localhost:3306/educational_ms
spring.datasource.username=root
spring.datasource.password=root
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
spring.jpa.hibernate.ddl-auto=update
```

4. **Ejecutar:**
```bash
mvn spring-boot:run
```

5. **Acceder:**
   - URL: http://localhost:8080

### 📊 Análisis de Código Recomendado

**Módulos Académicos para Analizar:**
- Gestión de estudiantes
- Gestión de cursos
- Calificaciones
- Asistencia
- Horarios

### 🎯 Caso de Uso Perfecto Para
- ✅ Análisis de entidades educativas
- ✅ Relaciones complejas (estudiante-curso-calificación)
- ✅ Reportes académicos
- ✅ Validación de negocio educativo

### 🔗 Recursos
- **Repositorio:** https://github.com/LiuJiaJun123/SpringBoot_EducationalMS

---

## 🛠️ Herramientas de Análisis Estático y Dinámico

### 📊 1. SONARQUBE - Análisis de Calidad

#### Instalación
```bash
# Docker (Recomendado)
docker run -d --name sonarqube \
  -p 9000:9000 \
  sonarqube:latest
```

#### Uso
```bash
mvn clean verify sonar:sonar \
  -Dsonar.projectKey=mi_proyecto \
  -Dsonar.sources=src \
  -Dsonar.host.url=http://localhost:9000 \
  -Dsonar.login=squ_xxxxx
```

#### Métricas Analizadas
- Code Smells
- Bugs
- Vulnerabilities
- Code Coverage
- Duplications
- Complexity

---

### 📊 2. JACOCO - Cobertura de Tests

#### Configuración en pom.xml
```xml
<plugin>
    <groupId>org.jacoco</groupId>
    <artifactId>jacoco-maven-plugin</artifactId>
    <version>0.8.8</version>
    <executions>
        <execution>
            <goals>
                <goal>prepare-agent</goal>
            </goals>
        </execution>
        <execution>
            <id>report</id>
            <phase>test</phase>
            <goals>
                <goal>report</goal>
            </goals>
        </execution>
    </executions>
</plugin>
```

#### Generación de Reporte
```bash
mvn clean test jacoco:report
# Ver reporte en: target/site/jacoco/index.html
```

---

### 📊 3. SPOTBUGS - Detección de Bugs

#### Instalación
```bash
<plugin>
    <groupId>com.github.spotbugs</groupId>
    <artifactId>spotbugs-maven-plugin</artifactId>
    <version>4.7.3.4</version>
</plugin>
```

#### Ejecución
```bash
mvn spotbugs:check
# Reporte: target/spotbugsXml.xml
```

---

### 📊 4. CHECKSTYLE - Estilo de Código

#### Configuración
```bash
mvn checkstyle:check
```

#### Archivos de Configuración Predefinidos
```bash
# Google Style Guide
https://github.com/checkstyle/checkstyle/blob/master/src/main/resources/google_checks.xml

# Sun Code Conventions
https://github.com/checkstyle/checkstyle/blob/master/src/main/resources/sun_checks.xml
```

---

### 📊 5. OWASP DEPENDENCY-CHECK - Vulnerabilidades

#### Instalación
```bash
<plugin>
    <groupId>org.owasp</groupId>
    <artifactId>dependency-check-maven</artifactId>
    <version>8.0.0</version>
</plugin>
```

#### Ejecución
```bash
mvn dependency-check:check
# Reporte: target/dependency-check-report.html
```

---

### 📊 6. JPROFILER - Profiling Dinámico

#### Características
- Memory profiling
- CPU profiling
- Thread analysis
- Database monitoring
- Real-time monitoring

#### Uso
```bash
java -agentpath=/path/to/jprofiler/bin/linux-x64/libjprofilerti.so=port=8849 \
     -jar target/mi-app.jar
```

---

### 📊 7. VISUALVM - Monitoreo JVM

#### Instalación
```bash
$JAVA_HOME/bin/jvisualvm
# O instalación standalone
https://visualvm.github.io/
```

#### Monitoreo
```bash
jvisualvm --jdkhome /path/to/jdk
```

---

### 📊 8. SPRING BOOT ACTUATOR - Métricas

#### Configuración
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

#### application.yml
```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,metrics,prometheus
  metrics:
    export:
      prometheus:
        enabled: true
```

#### Acceso
```
Health: http://localhost:8080/actuator/health
Metrics: http://localhost:8080/actuator/metrics
Prometheus: http://localhost:8080/actuator/prometheus
```

---

### 📊 9. SPRING BOOT ADMIN - Dashboard

#### Setup en Cliente
```xml
<dependency>
    <groupId>de.codecentric</groupId>
    <artifactId>spring-boot-admin-starter-client</artifactId>
    <version>3.0.0</version>
</dependency>
```

#### application.yml
```yaml
spring:
  boot:
    admin:
      client:
        url: http://localhost:8081
        instance:
          name: mi-app
```

---

### 📊 10. TESTCONTAINERS - Tests con Contenedores

#### Ejemplo con MySQL
```java
@ExtendWith(MixedTestcontainersExtension.class)
class DatabaseTest {
    @Container
    static MySQLContainer mysql = new MySQLContainer<>("mysql:8.0");

    @Test
    void testDatabase() {
        // Tests con BD real en contenedor
    }
}
```

---

## 📋 Matriz de Herramientas por Proyecto

| Proyecto | SonarQube | JaCoCo | SpotBugs | Checkstyle | OWASP | JProfiler |
|----------|-----------|--------|----------|-----------|-------|----------|
| mall | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| ruoyi-vue-pro | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| vhr | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| novel | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| spring-boot-examples | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| newbee-mall | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| lamp-cloud | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| sample-micronaut | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| SpringBoot_EducationalMS | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

---

## 🚀 Quick Start - Script de Análisis Completo

Guarda esto como `analyze.sh`:

```bash
#!/bin/bash

PROJECT_NAME=$1

if [ -z "$PROJECT_NAME" ]; then
    echo "Usage: ./analyze.sh <project_name>"
    exit 1
fi

echo "🔍 Iniciando análisis completo para: $PROJECT_NAME"

# 1. Compilar
echo "📦 Compilando..."
mvn clean package -DskipTests

# 2. Tests y JaCoCo
echo "🧪 Ejecutando tests..."
mvn test jacoco:report

# 3. SpotBugs
echo "🐛 Análisis SpotBugs..."
mvn spotbugs:check

# 4. Checkstyle
echo "✨ Verificando estilo..."
mvn checkstyle:check

# 5. OWASP Dependency Check
echo "🔐 Verificando vulnerabilidades..."
mvn dependency-check:check

# 6. SonarQube (si está configurado)
if command -v sonar-scanner &> /dev/null; then
    echo "📊 Análisis SonarQube..."
    mvn clean verify sonar:sonar
fi

echo "✅ Análisis completado!"
echo "📈 Revisa los reportes en: target/"
```

Uso:
```bash
chmod +x analyze.sh
./analyze.sh mi-proyecto
```

---

## 📚 Resumen y Recomendaciones Finales

### Proyectos por Nivel de Complejidad

**🟢 Principiante**
1. spring-boot-examples
2. newbee-mall
3. SpringBoot_EducationalMS

**🟡 Intermedio**
1. vhr
2. novel
3. mall

**🔴 Avanzado**
1. ruoyi-vue-pro
2. lamp-cloud
3. sample-micronaut-microservices

### Setup Más Fácil
1. **newbee-mall** - 2 segundos
2. **spring-boot-examples** - Ejemplos individuales
3. **SpringBoot_EducationalMS** - Setup básico

### Mejor para Análisis Educativo
1. **spring-boot-examples** - Patrones claros
2. **novel** - Stack moderno
3. **ruoyi-vue-pro** - Arquitectura profesional

### Mejor para Análisis Empresarial
1. **mall** - Sistema completo real
2. **ruoyi-vue-pro** - Características avanzadas
3. **lamp-cloud** - Arquitectura SaaS

---

**Generado:** 20 de Mayo, 2026
**Versión:** 1.0
**Autor:** GitHub Copilot