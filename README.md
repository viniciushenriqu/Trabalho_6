## 🚀 Como rodar o projeto

Você vai precisar abrir dois terminais.

### 1. Backend (Spring Boot)

No primeiro terminal, entre na pasta `backend/api`:

```bash
# 1. Entre na pasta do backend
cd backend/api

# 2. Rode o servidor
mvn spring-boot:run
```

O backend vai rodar em http://localhost:8088.

### 2. Frontend (Vue.js)

No segundo terminal, entre na pasta `frontend`:

```bash
# 1. Entre na pasta do frontend
cd frontend

# 2. Instale as dependências (só na primeira vez)
npm install

# 3. Rode o servidor de desenvolvimento
npm run dev
```

O frontend vai estar disponível em http://localhost:5173.

## 🔧 Resolução de Erros Comuns

### Erro de Porta no Frontend
Se o frontend estiver chamando a porta errada (ex.: 8080 em vez de 8088), verifique o arquivo `frontend/src/services/tarefaService.js` e ajuste a URL da API para `http://localhost:8088/api/tarefas`.

### Erro 404
Se aparecer erro 404, verifique se o caminho no controller do backend não está duplicado (ex.: `/api/api/tarefas` em vez de `/api/tarefas`).

### Erro de CORS
Se o navegador bloquear as requisições com erro "Access to XMLHttpRequest at 'http://localhost:8088/api/tarefas' from origin 'http://localhost:5173' has been blocked by CORS policy", isso ocorre porque o backend não permite requisições do frontend.

Para corrigir, certifique-se de que a classe `WebConfig.java` no backend esteja configurada corretamente para permitir CORS:

```java
package br.com.tarefas.api.config;

import org.springframework.context.annotation.Configuration;
import org.springframework.web.servlet.config.annotation.CorsRegistry;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;

@Configuration
public class WebConfig implements WebMvcConfigurer {

    @Override
    public void addCorsMappings(CorsRegistry registry) {
        registry.addMapping("/**")
            .allowedOrigins("http://localhost:5173")
            .allowedMethods("GET", "POST", "PUT", "PATCH", "DELETE", "OPTIONS")
            .allowedHeaders("*")
            .allowCredentials(true);
    }
}
```
