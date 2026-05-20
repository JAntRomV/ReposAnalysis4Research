# Quick Start - Comienza en 5 minutos

## 🚀 Setup Más Rápido: newbee-mall

### ¡Setup en 2 segundos!

```bash
# 1. Clonar
git clone https://github.com/newbee-ltd/newbee-mall.git
cd newbee-mall

# 2. Base de datos
mysql -u root -p < sql/newbee_mall.sql

# 3. Ejecutar
mvn spring-boot:run

# ✅ Listo en http://localhost:8080
```

---

## 📊 Setup Spring Boot Examples (Modular)

### Por Patrón Específico

```bash
git clone https://github.com/ityouknow/spring-boot-examples.git
cd spring-boot-examples

# Elegir ejemplo
cd spring-boot-web
mvn spring-boot:run
# http://localhost:8080
```

**Ejemplos populares:**
- `spring-boot-web` - MVC básico
- `spring-boot-redis` - Caché
- `spring-boot-jpa` - ORM
- `spring-boot-rabbitmq` - Messaging

---

## 🏗️ Setup Profesional: mall

### Con Docker Compose

```bash
git clone https://github.com/macrozheng/mall.git
cd mall

# Todos los servicios en un comando
docker-compose up -d

# Esperar 30 segundos
sleep 30

# ✅ Acceder
echo "Admin: http://localhost:8081/index.html"
echo "Frontend: http://localhost:8080"
```

### Manual (Sin Docker)

```bash
# 1. MySQL
mysql -u root -p -e "CREATE DATABASE mall;"
mysql -u root -p mall < sql/mall.sql

# 2. Configurar
# Editar: src/main/resources/application.yml
# Cambiar DB credentials

# 3. Ejecutar módulos
mvn clean install

# Terminal 1: Admin Backend
cd mall-admin
mvn spring-boot:run

# Terminal 2: Search Backend
cd ../mall-search
mvn spring-boot:run

# Terminal 3: Portal Backend
cd ../mall-portal
mvn spring-boot:run
```

---

## 🎓 Setup Educativo: novel

### Stack Moderno (Spring Boot 3.3 + Vue 3)

```bash
git clone https://github.com/201206030/novel.git
cd novel

# Backend
mysql -u root -p < doc/sql/novel.sql
mvn spring-boot:run

# Frontend (nueva terminal)
cd novel-front-web
npm install
npm run dev

# ✅ Acceder
echo "Frontend: http://localhost:5173"
echo "API: http://localhost:8080/swagger-ui.html"
```

---

## 🏢 Setup Empresarial: ruoyi-vue-pro

### Con Docker Compose para BD

```bash
git clone https://github.com/YunaiV/ruoyi-vue-pro.git
cd ruoyi-vue-pro

# Base de datos (Docker)
cd sql/tools
docker compose up -d mysql
sleep 5

# Importar datos
cd ../..
mysql -u root -p123456 -h 127.0.0.1 ruoyi_vue_pro < sql/mysql/ruoyi-vue-pro.sql

# Backend
mvn clean install
mvn spring-boot:run

# Frontend (nueva terminal)
cd yudao-ui-admin-vue3
npm install
npm run dev

# ✅ Acceder
echo "Backend: http://localhost:8080"
echo "Frontend: http://localhost:5173"
echo "Usuario: admin / admin123"
```

---

## 🔬 Setup Microservicios: lamp-cloud

### Arquitectura SaaS

```bash
# 1. Dependencia (lamp-util)
git clone https://github.com/zuihou/lamp-util.git
cd lamp-util
git checkout java17/5.x
mvn clean install

# 2. Aplicación principal
cd ..
git clone https://github.com/dromara/lamp-cloud.git
cd lamp-cloud
git checkout java17/5.x

# 3. Base de datos
cd sql/tools
docker compose up -d mysql
sleep 5

# 4. Compilar e iniciar
cd ../..
mvn clean install

# Seguir instrucciones de documentación oficial
# https://tangyh.top/doc
```

---

## 🧪 Análisis Completo en 1 Comando

### Script de Análisis

```bash
#!/bin/bash
echo "🔍 Iniciando análisis..."

# Compilar
mvn clean package -DskipTests

# Tests
mvn test

# Coverage
mvn jacoco:report

# SpotBugs
mvn spotbugs:check

# Checkstyle
mvn checkstyle:check

# OWASP
mvn dependency-check:check

echo "✅ Análisis completado!"
echo "📊 Reportes en target/"
```

Guardar como `analyze.sh` y ejecutar:
```bash
chmod +x analyze.sh
./analyze.sh
```

---

## 🛠️ Setup Herramientas

### SonarQube (Docker)

```bash
docker run -d --name sonarqube \
  -p 9000:9000 \
  sonarqube:latest

# Esperar 30 segundos
sleep 30

# Acceder: http://localhost:9000
# Usuario: admin / admin
```

### Análisis con SonarQube

```bash
mvn clean verify sonar:sonar \
  -Dsonar.projectKey=mi-proyecto \
  -Dsonar.host.url=http://localhost:9000 \
  -Dsonar.login=admin
```

---

## 📋 Checklist de Setup

### ✅ Verificación Inicial

- [ ] Git instalado
- [ ] JDK 8+ instalado (`java -version`)
- [ ] Maven 3.5+ instalado (`mvn -v`)
- [ ] MySQL 5.7+ corriendo (`mysql --version`)
- [ ] Puerto 8080 disponible (`lsof -i :8080`)

### ✅ Después del Setup

- [ ] Backend ejecutándose (http://localhost:8080)
- [ ] Frontend ejecutándose (http://localhost:5173 o 8081)
- [ ] Base de datos conectada
- [ ] Logs sin errores
- [ ] Página principal carga correctamente

---

## 🐛 Troubleshooting

### "Connection refused" en MySQL

```bash
# Verificar MySQL corriendo
mysql -u root -p -e "SELECT 1;"

# O iniciar con Docker
docker run -d --name mysql \
  -e MYSQL_ROOT_PASSWORD=root \
  -p 3306:3306 \
  mysql:8.0
```

### "Port 8080 already in use"

```bash
# Encontrar proceso
lsof -i :8080

# Cambiar puerto en application.yml
server:
  port: 8081
```

### "Dependencies not resolving"

```bash
# Limpiar cache Maven
mvn clean
rm -rf ~/.m2/repository

# Reinstalar
mvn clean install
```

### "JDK version mismatch"

```bash
# Verificar JDK
java -version

# Cambiar en pom.xml
<properties>
  <java.version>17</java.version>
</properties>

# O establecer variable de entorno
export JAVA_HOME=/path/to/jdk17
```

---

## 📚 Próximos Pasos

1. **Análisis de Código**: Ejecutar `analyze.sh`
2. **Revisar Reportes**: Abrir `target/site/jacoco/index.html`
3. **SonarQube Dashboard**: Ir a http://localhost:9000
4. **Documentación Oficial**: Ver links en guía principal
5. **Contribuir**: Fork + PR al repositorio

---

## 🆘 Soporte

**Para problemas:**
1. Revisar README del proyecto
2. Ver issues en GitHub
3. Consultar documentación oficial
4. Crear issue nuevo con:
   - Sistema operativo
   - Versión de JDK
   - Versión de Maven
   - Logs de error completos

---

**¡Listo para analizar!** 🚀