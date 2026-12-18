# api-cadastro-usuario

API REST em Java e Spring Boot para cadastrar, listar, atualizar e remover usuários. Projeto de estudo de arquitetura em camadas com Spring Data JPA e H2 em memória.

## Stack

- Java 24 (`java.version` do `pom.xml`)
- Spring Boot 3.5.3 (Web, Data JPA)
- H2 em memória
- Lombok
- Maven (wrapper incluído)

## Estrutura

O projeto Maven fica na pasta `cadastro-usuario/`. Pacote base: `com.fatec.cadastro_usuario`.

- `controller`: `UsuarioController`
- `business`: `UsuarioService`
- `infrastructure/entities`: `Usuario` (`id`, `email`, `nome`)
- `infrastructure/repository`: repositório JPA

A entidade `Usuario` é usada direto nas requisições; não há DTOs nem validação por anotações.

## Como rodar

Requisito: JDK 24.

```bash
cd cadastro-usuario
./mvnw spring-boot:run        # Windows: .\mvnw.cmd spring-boot:run
```

A API sobe em `http://localhost:8080`. O banco é `jdbc:h2:mem:usuario` (usuário `sa`, senha em branco) e os dados somem ao reiniciar.

## Endpoints

| Método | Rota | Descrição |
| --- | --- | --- |
| `POST` | `/usuario` | Cria um usuário (corpo JSON com `email` e `nome`) |
| `GET` | `/usuario` | Lista os usuários |
| `GET` | `/usuario/{email}?email=...` | Busca por e-mail. O controller lê o e-mail do query param `email` |
| `PUT` | `/usuario/{id}` | Atualiza o usuário pelo id |
| `DELETE` | `/usuario?email=...` | Remove o usuário pelo e-mail |

## Licença

MIT. Veja [LICENSE](LICENSE).
