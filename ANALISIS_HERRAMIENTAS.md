# Herramientas de Análisis - Guía Detallada

## 📊 Comparativa de Herramientas

### 1. SonarQube vs Alternatives

| Característica | SonarQube | SpotBugs | Checkstyle |
|---|---|---|---|
| **Análisis Estático** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐ |
| **Vulnerabilidades** | ⭐⭐⭐⭐⭐ | ⭐⭐ | ⭐ |
| **Code Smells** | ⭐⭐⭐⭐⭐ | ⭐⭐ | ⭐⭐⭐ |
| **Coverage** | ⭐⭐⭐⭐ | ✗ | ✗ |
| **Duplication** | ⭐⭐⭐⭐⭐ | ✗ | ✗ |
| **Complejidad** | ⭐⭐⭐⭐⭐ | ✗ | ✗ |
| **UI Dashboard** | ⭐⭐⭐⭐⭐ | Mínima | Mínima |
| **Costo** | Community Free | Gratuito | Gratuito |

### 2. Testing & Coverage

| Herramienta | Propósito | Enfoque |
|---|---|---|
| **JaCoCo** | Code Coverage | Línea/Branch/Complejidad |
| **Testcontainers** | Integration Testing | BD/Servicios Real |
| **Arquillian** | Container Testing | Java EE |
| **Mockito** | Unit Testing | Mocking |
| **JUnit 5** | Testing Framework | Assertions |

### 3. Performance Analysis

| Herramienta | Real-time | Historical | Memory | CPU |
|---|---|---|---|---|
| **JProfiler** | ✅ | ✅ | ✅ | ✅ |
| **VisualVM** | ✅ | ✅ | ✅ | ✅ |
| **Async Profiler** | ✅ | ✅ | ✅ | ⭐ |
| **Micrometer** | ✅ | ✅ | ✅ | ✅ |
| **Spring Boot Actuator** | ✅ | Limitado | ✅ | ✅ |

### 4. Security Analysis

| Herramienta | Dependencias | SAST | DAST |
|---|---|---|---|
| **OWASP Dependency-Check** | ⭐⭐⭐⭐⭐ | ⭐ | ✗ |
| **Snyk** | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ✗ |
| **Checkmarx** | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐ |
| **Sonarqube Security** | ⭐⭐⭐ | ⭐⭐⭐⭐ | ✗ |

---

## 🛠️ Configuración por Proyecto

### Mall - E-commerce

**Prioridad 1: Performance**
```bash
mvn clean package
java -jar target/mall-admin-*.jar &
java -jar target/mall-search-*.jar &
java -jar target/mall-portal-*.jar &

# Monitoreo
jvisualvm  # Conectar a procesos
```

**Prioridad 2: Seguridad**
```bash
mvn dependency-check:check
mvn spotbugs:check
```

**Prioridad 3: Cobertura**
```bash
mvn clean test jacoco:report
open target/site/jacoco/index.html
```

### RuoYi-Vue-Pro - Gestión Empresarial

**Prioridad 1: Calidad Código**
```bash
mvn clean verify sonar:sonar \
  -Dsonar.projectKey=ruoyi-vue-pro \
  -Dsonar.host.url=http://localhost:9000
```

**Prioridad 2: Arquitectura Multi-Módulo**
```bash
mvn verify
# Analiza dependencias entre módulos
```

**Prioridad 3: Integraciones**
```bash
mvn integration-test
# Tests con Testcontainers
```

### VHR - Sistema RRHH

**Prioridad 1: WebSocket y Real-time**
```bash
# Usar JProfiler para análisis de threads
# Monitorear conexiones WebSocket
```

**Prioridad 2: Message Queue (RabbitMQ)**
```bash
# Verificar throughput
# Analizar dead letters
```

### Novel - Stack Moderno

**Prioridad 1: Spring AI Integration**
```bash
mvn clean test
# Verificar Prompts y Responses
```

**Prioridad 2: Cache Performance**
```bash
# Caffeine + Redis
mvn spring-boot:run
# Monitorear hit ratios
```

### lamp-cloud - Microservicios

**Prioridad 1: Service Mesh Observability**
```bash
# Configurar SkyWalking
# Rastreo distribuido de llamadas
```

**Prioridad 2: Multi-tenancy Isolation**
```bash
# Verificar filtros de tenant
# Aislar datos por tenant
```

**Prioridad 3: Distributed Transactions**
```bash
# Monitorear Seata
# Verificar rollbacks
```

---

## 📊 Comandos Maven Útiles

### Compilación y Testing
```bash
# Compilar sin tests
mvn clean package -DskipTests

# Compilar y ejecutar todos los tests
mvn clean package

# Solo tests
mvn test

# Tests específicos
mvn test -Dtest=NombreTest

# Tests de integración
mvn verify

# Con logs detallados
mvn clean package -X
```

### Análisis de Código
```bash
# SonarQube
mvn sonar:sonar

# SpotBugs
mvn spotbugs:check
mvn spotbugs:gui  # Interfaz gráfica

# Checkstyle
mvn checkstyle:check
mvn checkstyle:checkstyle  # Generar reporte

# PMD (Similar a SpotBugs)
mvn pmd:check
mvn pmd:pmd

# FindBugs (Antiguo, usa SpotBugs)
mvn findbugs:check
```

### Dependencias
```bash
# Ver árbol de dependencias
mvn dependency:tree

# Verificar vulnerabilidades
mvn dependency-check:check

# Limpiar cache local
mvn dependency:purge-local-repository

# Actualizar a versiones más nuevas
mvn versions:display-dependency-updates
```

### Reportes
```bash
# JaCoCo Coverage
mvn clean test jacoco:report

# Javadoc
mvn javadoc:javadoc

# Site Report (Completo)
mvn site

# Cambios recientes
mvn changelog:changelog
```

---

## 🔐 Seguridad - Checklist

### ✅ Antes de Producción

- [ ] Ejecutar `mvn dependency-check:check`
- [ ] Revisar reportes de SpotBugs para issues críticas
- [ ] Verificar no hay secretos en el código (API keys, passwords)
- [ ] Ejecutar SAST (SonarQube) con perfil de seguridad
- [ ] Validar todas las dependencias tienen parches de seguridad
- [ ] Verificar Spring Security está configurado correctamente
- [ ] Revisar SQL Injection en consultas dinámicas
- [ ] Verificar CORS y CSRF protections
- [ ] Analizar logs para información sensible
- [ ] Ejecutar tests de penetración básicos

### 🔍 Vulnerabilidades Comunes a Buscar

1. **SQL Injection**
```bash
# SonarQube detecta automáticamente
# Buscar consultas dinámicas en código
grep -r "String.*sql" src/
```

2. **XSS (Cross-Site Scripting)**
```bash
# Verificar escaping en templates
# Thymeleaf usa `th:text` (safe)
# Evitar `th:utext` con datos de usuario
```

3. **CSRF (Cross-Site Request Forgery)**
```bash
# Spring Security habilita CSRF por defecto
# Verificar token en formularios
```

4. **Información Sensible en Logs**
```bash
grep -r "password\|token\|secret" src/ --include="*.java"
```

5. **Desserialización Insegura**
```bash
# Buscar ObjectInputStream
grep -r "ObjectInputStream" src/
```

---

## 📈 Interpretación de Métricas

### SonarQube

**Technical Debt**
- < 5% = Excelente
- 5-10% = Bueno
- 10-20% = Aceptable
- > 20% = Necesita mejora

**Code Coverage**
- > 80% = Excelente
- 60-80% = Bueno
- 40-60% = Aceptable
- < 40% = Necesita mejora

**Complexity**
- 1-5 = Simple
- 6-10 = Medio
- 11-20 = Complejo
- > 20 = Muy complejo

### JaCoCo

**Coverage Types**
- **Line Coverage**: % de líneas ejecutadas
- **Branch Coverage**: % de ramas (if/else) ejecutadas
- **Cyclomatic Complexity**: Número de caminos diferentes en el código

**Targets Recomendados**
- Classes: 80%
- Methods: 80%
- Lines: 80%
- Branches: 75%

---

## 🚀 Pipeline CI/CD con Análisis

### GitHub Actions Ejemplo

```yaml
name: Code Analysis

on: [push, pull_request]

jobs:
  analysis:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      
      - name: Set up JDK 17
        uses: actions/setup-java@v2
        with:
          java-version: '17'
          distribution: 'adopt'
      
      - name: Cache Maven packages
        uses: actions/cache@v2
        with:
          path: ~/.m2
          key: ${{ runner.os }}-m2-${{ hashFiles('**/pom.xml') }}
      
      - name: Build and Tests
        run: mvn clean package
      
      - name: JaCoCo Report
        run: mvn jacoco:report
      
      - name: SpotBugs Analysis
        run: mvn spotbugs:check
      
      - name: Checkstyle
        run: mvn checkstyle:check
      
      - name: OWASP Dependency Check
        run: mvn dependency-check:check
      
      - name: SonarQube Analysis
        env:
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
        run: |
          mvn clean verify sonar:sonar \
            -Dsonar.projectKey=mi-proyecto \
            -Dsonar.host.url=https://sonarcloud.io \
            -Dsonar.login=$SONAR_TOKEN
      
      - name: Upload Coverage Reports
        uses: codecov/codecov-action@v2
        with:
          files: ./target/site/jacoco/jacoco.xml
```

---

## 📚 Referencias y Documentación

- [SonarQube Docs](https://docs.sonarqube.org)
- [JaCoCo Maven Plugin](https://www.jacoco.org/jacoco/trunk/doc/maven.html)
- [SpotBugs Maven Plugin](https://spotbugs.github.io/maven.html)
- [Checkstyle](https://checkstyle.sourceforge.io/)
- [OWASP Dependency-Check](https://owasp.org/www-project-dependency-check/)
- [Spring Boot Actuator](https://spring.io/guides/gs/actuator-service/)
- [JProfiler](https://www.ej-technologies.com/products/jprofiler/overview.html)
- [VisualVM](https://visualvm.github.io/)

---

**Última actualización:** Mayo 2026