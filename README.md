# Padrões de Projeto com Spring Boot (API de Clientes)

API REST desenvolvida em **Spring Boot** como parte do desafio prático de Padrões de Projeto (Design Patterns) da DIO. A aplicação gerencia o cadastro de clientes e preenche automaticamente os dados de endereço consultando a API pública do **ViaCEP**.

## Padrões de Projeto Aplicados

- **Singleton:** os componentes gerenciados pelo Spring (`@RestController`, `@Service`, `@Repository`) mantêm uma única instância no contêiner e são injetados via `@Autowired`.
- **Strategy:** a interface `ClienteService` define o contrato das operações de negócio, enquanto `ClienteServiceImpl` fornece a implementação concreta.
- **Facade:** o `ClienteRestController` expõe uma interface REST simples que abstrai a coordenação entre a persistência no banco de dados H2 (via Spring Data JPA) e a consulta externa de endereços no ViaCEP (via OpenFeign em `ViaCepService`).

## Tecnologias

- **Java 17**
- **Spring Boot 3.1.5**
- **Spring Web** (API REST)
- **Spring Data JPA** (persistência)
- **Spring Cloud OpenFeign 2022.0.4** (cliente HTTP declarativo para o ViaCEP)
- **H2 Database** (banco de dados em memória)
- **SpringDoc OpenAPI 2.2.0** (documentação interativa com Swagger UI)
- **Maven**

## Estrutura do Projeto

```text
src/main/java/one/digitalinnovation/gof/
├── Application.java                  # Classe principal (@SpringBootApplication, @EnableFeignClients)
├── controller/
│   └── ClienteRestController.java    # Endpoints REST (/clientes)
├── model/
│   ├── Cliente.java                  # Entidade Cliente (relação @ManyToOne com Endereco)
│   └── Endereco.java                 # Entidade Endereco (chave primária: cep)
├── repository/
│   ├── ClienteRepository.java
│   └── EnderecoRepository.java
└── service/
    ├── ClienteService.java           # Contrato do serviço (Strategy)
    ├── ViaCepService.java            # Cliente Feign para https://viacep.com.br/ws/{cep}/json/
    └── impl/
        └── ClienteServiceImpl.java   # Implementação das regras de cadastro e cache de CEP
```

## Endpoints da API

Base URL: `http://localhost:8080/clientes`

| Método | Rota | Descrição |
| --- | --- | --- |
| `GET` | `/clientes` | Lista todos os clientes cadastrados |
| `GET` | `/clientes/{id}` | Busca um cliente pelo ID |
| `POST` | `/clientes` | Cadastra um novo cliente, consultando o CEP no ViaCEP caso ainda não esteja salvo |
| `PUT` | `/clientes/{id}` | Atualiza os dados de um cliente existente |
| `DELETE` | `/clientes/{id}` | Remove um cliente pelo ID |

### Exemplo de Requisição (`POST /clientes`)

Basta informar o nome e o CEP; os demais campos de endereço são preenchidos automaticamente via ViaCEP:

```json
{
  "nome": "João das Neves",
  "endereco": {
    "cep": "01001000"
  }
}
```

## Como Executar

### Pré-requisitos
- **Java 17** (ou superior compatível)
- **Maven** instalado e disponível no `PATH`

### Passos

1. Clone o repositório e acesse a pasta do projeto:
   ```bash
   git clone https://github.com/gabriersdev/challenge-java-framework.git
   cd challenge-java-framework
   ```

2. Inicie a aplicação com o Maven:
   ```bash
   mvn spring-boot:run
   ```

3. A API ficará disponível na porta `8080`.

## Swagger UI e Console H2

Com a aplicação em execução:

- **Swagger UI:** `http://localhost:8080/swagger-ui.html`
- **H2 Console:** `http://localhost:8080/h2-console`
  - **JDBC URL:** `jdbc:h2:mem:padroes_projeto_db`
  - **User Name:** `sa`
  - **Password:** *(em branco)*

## Referência do Desafio

O enunciado original do desafio está disponível em [PROJECT-SCRIPT.md](./PROJECT-SCRIPT.md).
