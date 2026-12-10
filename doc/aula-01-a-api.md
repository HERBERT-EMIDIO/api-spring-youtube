# Aula 1: A API

**Curso:** Primeira API com Spring  
**Canal:** [Academia dos Devs](https://www.youtube.com/@AcademiadosDevs)  
**Vídeo:** [Primeira API com Spring | Aula 1: A API](https://www.youtube.com/watch?v=xl-Xyl1yOIw)  
**Projeto desta pasta:** `projetos_spring/streamverse` (API StreamVerse)

Materiais oficiais da aula: https://acadevs.link/spring-materiais

---

## Índice do vídeo (para estudar por partes)

| Tempo | Assunto |
|------:|---------|
| 0:00 | Abertura (pode pular) |
| 24:05 | Apresentação do evento (pode pular) |
| 58:44 | StreamVerse e o que é uma API |
| 1:13:16 | Criando o projeto com Spring Boot |
| 1:39:36 | Endpoints, controller e GET |
| 2:12:10 | Intervalo (pode pular) |
| 2:18:28 | Buscar por ID, POST, PUT e DELETE |
| 3:09:25 | Encerramento (pode pular) |

---

## 1. O que é uma API?

API = **Application Programming Interface** (Interface de Programação de Aplicações).

Na prática, é um contrato que permite que um sistema (navegador, app mobile, outro backend) **converse** com outro sistema por meio de requisições HTTP.

Fórmula mental usada na aula:

```text
API = localhost + recurso + verbo
```

Exemplos:

| Parte | Exemplo |
|-------|---------|
| Servidor | `http://localhost:8080` |
| Recurso | `/conteudos` ou `/filmes` |
| Verbo | GET (pegar), POST (criar), PUT (atualizar), DELETE (deletar) |

URL completa do primeiro endpoint deste projeto:

```text
GET http://localhost:8080/conteudos
```

---

## 2. O que é o StreamVerse?

É a API de streaming fictícia do curso: um backend Spring Boot que vai expor conteúdos (filmes, séries etc.) via endpoints REST.

Nesta aula o foco é:

1. Entender o que é API
2. Criar o projeto Spring Boot
3. Expor o primeiro endpoint com `@RestController` e `GET`

---

## 3. Criando o projeto com Spring Boot

Ferramentas usadas:

- **Java 17+** (JDK instalado e `JAVA_HOME` apontando para a pasta raiz do JDK, **sem** `\bin`)
- **Spring Initializr** (via start.spring.io ou pelo assistente da IDE)
- Dependência principal desta etapa: **Spring Web** (`spring-boot-starter-webmvc`)

Estrutura relevante do projeto:

```text
projetos_spring/streamverse/
├── pom.xml
├── mvnw / mvnw.cmd
└── src/main/java/br/com/academiadosdevs/streamverse/
    ├── StreamverseApplication.java   ← sobe a aplicação
    └── ConteudoController.java       ← endpoints REST
```

### Classe principal

Arquivo: `StreamverseApplication.java`

- `@SpringBootApplication` marca a classe principal do Spring Boot
- O método `main` chama `SpringApplication.run(...)` e sobe o servidor (porta padrão **8080**)

### Anotações

`@...` = **annotation** (anotação). São metadados que o Spring lê para configurar a aplicação (ex.: “esta classe é um controller REST”).

---

## 4. Endpoints, controller e GET

Arquivo: `ConteudoController.java`

Conceitos:

| Anotação | Função |
|----------|--------|
| `@RestController` | Diz que a classe é um controller REST (resposta vai no corpo HTTP) |
| `@RequestMapping("/conteudos")` | Prefixo da URL do recurso |
| `@GetMapping` | Mapeia o verbo HTTP GET |

Exemplo atual do projeto:

```java
@RestController
@RequestMapping("/conteudos")
public class ConteudoController {

    @GetMapping
    public String listar() {
        return "lista de conteúdos";
    }
}
```

Fluxo:

```text
Cliente (browser/Postman)
        │  GET /conteudos
        ▼
  ConteudoController.listar()
        │
        ▼
  Resposta: "lista de conteúdos"
```

---

## 5. Como rodar o projeto (Windows / PowerShell)

No terminal:

```powershell
$env:JAVA_HOME = "C:\Program Files\Java\jdk-21"
cd C:\herbert\Cursos\CursosJava\Api_Spring_youtube\projetos_spring\streamverse
.\mvnw spring-boot:run
```

Depois abra no navegador:

```text
http://localhost:8080/conteudos
```

### Erro comum: JAVA_HOME

Se aparecer:

```text
The JAVA_HOME environment variable is not defined correctly
```

Causa típica: `JAVA_HOME` apontando para `...\jdk-21\bin` (errado).  
Correto: `C:\Program Files\Java\jdk-21` (sem `\bin`).

---

## 6. Verbos HTTP (visão da aula)

Ainda na Aula 1 o vídeo avança para CRUD completo. Resumo:

| Verbo | Uso | Exemplo de intenção |
|-------|-----|---------------------|
| GET | Ler / listar | Listar conteúdos ou buscar por id |
| POST | Criar | Cadastrar um conteúdo novo |
| PUT | Atualizar | Alterar um conteúdo existente |
| DELETE | Remover | Apagar um conteúdo |

No estado atual deste repositório, o endpoint implementado é o **GET** em `/conteudos`. Os demais verbos entram nas próximas práticas do curso.

---

## 7. Checklist da Aula 1

- [ ] Entendi o que é API (recurso + verbo + URL)
- [ ] Criei/abri o projeto Spring Boot StreamVerse
- [ ] Sei o papel de `@SpringBootApplication`
- [ ] Criei um `@RestController` com `@GetMapping`
- [ ] Rodei com `.\mvnw spring-boot:run`
- [ ] Testei `http://localhost:8080/conteudos` no navegador

---

## 8. Próximos passos sugeridos

1. Revisar o trecho **1:39:36** do vídeo (controller e GET)
2. Seguir o trecho **2:18:28** (ID, POST, PUT, DELETE)
3. Registrar a Aula 2 nesta pasta `doc/` quando avançar

---

## Referências rápidas do código local

- App: [`projetos_spring/streamverse/src/main/java/br/com/academiadosdevs/streamverse/StreamverseApplication.java`](../projetos_spring/streamverse/src/main/java/br/com/academiadosdevs/streamverse/StreamverseApplication.java)
- Controller: [`projetos_spring/streamverse/src/main/java/br/com/academiadosdevs/streamverse/ConteudoController.java`](../projetos_spring/streamverse/src/main/java/br/com/academiadosdevs/streamverse/ConteudoController.java)
