[Retornar a Home](https://github.com/MathPLopes/StartDB-ReciclaAlegre/wiki)  
## :vertical_traffic_light: O Backend
Como mostrado na seção de processo, o backend iniciou com uma versão diferente mas foi descartada para reduzir o escopo e a complexidade de codigo.
Mesmo após a refatoração, percebemos de forma tardia que adotar uma versão mais simplificada e construir camadas de complexidade após um MVP teria provavelmente sido uma forma melhor de conduzir o desenvolvimento.

#### Criação do Projeto
Utilizando o ***Spring Initializer*** no VScode criamos um projeto com as seguintes caracteristicas e dependências iniciais:

- Projeto: **Maven**
- Linguagem: **Java Versão 17**
- SpringBoot: **Versão 3.5.8**
- Package: **Jar**
- Configurações: **Properties**
- Dependências Iniciais:
  - Spring Web
  - Spring Boot Dev Tools
  - H2 Database (Banco de dados em memoria para testes)
  - Spring Data JPA
  - **Lombok** (Annotations para abstração de codigo boilerplate)

- Dependências adotadas posteriormente:
  - Spring Boot Validation (Validação)
  - Spring Security
  - JavaJwt
  - **MapStruct** (Mapeamento de entidades-DTO)
  - SpringDoc OpenApi (Documentação com Swagger UI)
  - **Lombok-MapStruct Binding** (Para prevenir erros entre as dependências)
  - MySql Driver (Conexão com banco de dados MySql)
  - Flyway-Core
  - Flyway-MySql

Optamos por utilizar **Java 17** por estabilidade e maior experiência com o uso da mesma por parte da equipe.

A estrutura de diretorios seguiu um padrão em camadas típico, separando a responsabilidade em cada pacote.  
![diretorio](https://i.ibb.co/23NXdvfR/diretorios-backend.png)  

Durante o desenvolvimento encontramos determinados bugs em certas dependências as quais reportaremos [aqui](desafios.md) , o que em algumas ocasiões se mostraram desafiadores de corrigir por uma falta de conhecimento e experiência com a configuração do arquivo de dependências, o que também se mostrou educativo.

A dependência que talvez tenha se demonstrado mais problemática foi o **MapStruct**, principalmente em suas interações com o **Lombok** (previamente a instalação do **Binding**).

As configurações de segurança também se mostraram desafiadoras durante o projeto, dificultando em determinados momentos a fazer a integração com o frontend.
