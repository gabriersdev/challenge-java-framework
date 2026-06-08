# Padrões de Projeto com Spring Boot (API de Clientes)

Este repositório contém o projeto desenvolvido como resposta ao desafio do laboratório sobre a consolidação do conhecimento em **Design Patterns (Padrões de Projeto)**, utilizando a produtividade do framework **Spring Boot**.

A aplicação consiste em uma **API REST** para gerenciamento de clientes que integra o preenchimento automático de endereço usando a API pública do **ViaCEP**.

## Padrões de Projeto Aplicados

Durante a estruturação do projeto, aplicamos na prática três padrões de projeto consolidados pela Gang of Four (GoF):

1. **Singleton**:
   - **Conceito**: Garantir que uma classe tenha apenas uma instância em toda a execução do sistema.
   - **Na Prática**: Aproveitamos o ecossistema do Spring, onde os beans (`@RestController`, `@Service`, `@Repository`) são tratados como **Singletons** nativos pelo contêiner de injeção de dependências do Spring.

2. **Strategy**:
   - **Conceito**: Definir uma família de algoritmos, encapsulá-los e torná-los intercambiáveis. Permite que a regra de negócio varie de forma independente.
   - **Na Prática**: Definimos a interface `ClienteService` abstraindo a assinatura dos nossos serviços. O controlador usa a abstração e delega a implementação concreta para o `ClienteServiceImpl`.

3. **Facade**:
   - **Conceito**: Fornecer uma interface unificada para um conjunto de interfaces em um subsistema. Define uma interface de nível mais alto que facilita a usabilidade do subsistema.
   - **Na Prática**: Usamos o **Spring Cloud OpenFeign** com a interface `ViaCepService`, o que mascara e abstrai totalmente a complexidade de instanciar clientes HTTP, fazer o fetch e serializar o JSON de resposta ao consultar endereços a partir de um CEP.

## Tecnologias e Dependências

O projeto foi inicializado através do **Spring Initializr** com o modelo de construção do **Maven** e conta com as seguintes ferramentas:

- **Java 24**
- **Spring Boot (3.1.5)**
- **Spring Web** (Construção da API RESTful)
- **Spring Data JPA** (Persistência de entidades no banco de dados)
- **H2 Database** (Banco de dados de testes em memória)
- **OpenFeign** (Cliente HTTP declarativo)
- **SpringDoc OpenAPI (Swagger)** (Documentação e testes fáceis da API)

##  Como rodar o projeto

1. Tenha o Java instalado na sua máquina ou use uma IDE (como IntelliJ ou Eclipse).
2. Opcionalmente, pela linha de comando, basta executar:
   ```bash
   mvn spring-boot:run
   ```choco

> NOTA: se o Maven não estiver instalado no seu ambiente, faça o download. Recomendo usar o Chocolatey: <https://community.chocolatey.org/packages/maven>
 
5. A aplicação estará rodando na porta `8080`.

## Utilização e Documentação da API

Após inicializar a aplicação, você pode ver os endpoints e testá-los visualmente abrindo o link do Swagger em seu navegador:

- **Acessar Swagger**: [http://localhost:8080/swagger-ui.html](http://localhost:8080/swagger-ui.html)

### Exemplo de Uso (Criar Cliente)

A API cuidará de buscar e completar automaticamente as informações do endereço através da comunicação com o ViaCEP, exigindo apenas o nome do cliente e um CEP válido no ato do cadastro:

**`POST /clientes`**
```json
{
  "nome": "João das Neves",
  "endereco": {
    "cep": "01001000"
  }
}
```

## Acesso ao Banco de Dados (H2)

Para visualizar os dados inseridos em memória, entre no H2 Console:
- **Acessar**: [http://localhost:8080/h2-console](http://localhost:8080/h2-console)
- **JDBC URL**: `jdbc:h2:mem:padroes_projeto_db`
- **Username**: `sa`
- **Password**: *(Deixe em branco)*

---
*PS: O enunciado e instruções originais do desafio podem ser encontrados no arquivo `PROJECT-SCRIPT.md`.*
