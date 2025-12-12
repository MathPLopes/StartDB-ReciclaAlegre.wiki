[Retornar a testes](https://github.com/MathPLopes/StartDB-ReciclaAlegre/wiki/testes.md)  
[Retornar a Home](https://github.com/MathPLopes/StartDB-ReciclaAlegre/wiki)  
## Teste Gherkin

**Narrativa**: Para ajudar a manter minha cidade mais sustentável ambientalmente, como um coletor de material reciclável, devo realizar coletas, não gerar solicitações!  


**Cenário**: Ao tentar criar uma solicitação de coleta na aplicação, como um usuário coletor, não deve ser possível cadastrar a mesma.  

**Dado** que cliquei no botão Adicionar Material  
**E** selecionei Papel no menu dropdown de Tipo  
**E** inseri 1 no campo de Peso (kg)  
**E** inseri Descrição no campo Descrição  

**Quando** clickar no botão de Criar Solicitação  

**Então** deve exibir uma mensagem de *"Não foi possível criar solicitação"* em vermelho na tela.  

---

![imagem teste coletor](https://i.ibb.co/XkDZYRZG/teste-Coletor-Criar-Negado.png)