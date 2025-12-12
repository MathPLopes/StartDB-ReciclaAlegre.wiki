[Retornar a Home](https://github.com/MathPLopes/StartDB-ReciclaAlegre/wiki)  
## :construction: Testes

### Testes de Integração
Foram criados dois testes no Backend como se encontram na imagem a seguir:  
![TestesJava](https://i.ibb.co/5hMm83wG/Testes-Java.png)  
Tentei seguir recomendações de fontes como Baeldung e Spring.io para o desenvolvimento dos testes.

---

### Browsers Testados
Foram feitos testes de uso da aplicação nos seguintes browsers:  
![Chrome](https://i.ibb.co/G32NKCCT/versao-Chrome.png)  
![MicrosoftEdge](https://i.ibb.co/9mPFGs6t/versao-Edge.png)  
![Firefox](https://i.ibb.co/HJkNXFt/versao-Firefox.png)  

---

### Teste Manual

1. Criamos um [teste manual](https://github.com/MathPLopes/StartDB-ReciclaAlegre/wiki/teste2.md), seguindo o proposto no material das aulas, para cadastro de um usuário em nossa aplicação.  
2. Também foi criado um teste para [login](https://github.com/MathPLopes/StartDB-ReciclaAlegre/wiki/teste4.md).  

### Teste Gherkin

3. Criamos uma especificação no modelo Gherkin para [testar](https://github.com/MathPLopes/StartDB-ReciclaAlegre/wiki/teste1.md) a adição de materiais na solicitação de coleta por um usuário gerador, como foi ensinado em aula.  
4. Também criamos uma outra especificação para quando o usuário [coletor](https://github.com/MathPLopes/StartDB-ReciclaAlegre/wiki/teste3.md) tentar criar uma solicitação, não ser possível concluir a mesma.  

### Pontos de Melhoria/Issues
Ao testar a aplicação, percebemos que não demos o devido tratamento na informação relacionada ao peso do material quando exibida na lista de solicitações, como pode ser visto na [seguinte issue](https://github.com/MathPLopes/StartDB-ReciclaAlegre/issues/60), estaremos buscando uma solução para tornar esse campo intuitivo e informativo para o usuário final da aplicação.  

Também encontramos diferenças na estilização de determinados componentes da aplicação, o que acaba quebrando a padronização visual do projeto, uma [issue](https://github.com/MathPLopes/StartDB-ReciclaAlegre/issues/61) foi aberta para apontar esse erro e solicitar uma modificação.  

Pensando em continuar a melhorar a documentação, deixando informativo e detalhado para quem precisar consultar o projeto, foi criada [essa issue](https://github.com/MathPLopes/StartDB-ReciclaAlegre/issues/62).