[Retornar a testes](https://github.com/MathPLopes/StartDB-ReciclaAlegre/wiki/testes.md)  
[Retornar a Home](https://github.com/MathPLopes/StartDB-ReciclaAlegre/wiki)  
## Teste Gherkin

**Narrativa**: Para ajudar a manter minha cidade mais sustentável ambientalmente, como um gerador de resíduos consciente, quero criar uma solicitação de coleta para meu plástico gerado!


**Cenário**: Devo adicionar 5kg de plástico a lista de materiais da solicitação  

**Dado** que cliquei no botão Adicionar Material  
**E** selecionei Plástico no menu dropdown de Tipo  
**E** inseri 5 no campo de Peso (kg)  
**E** inseri Descrição no campo Descrição  

**Quando** clickar no botão de Criar Solicitação   

**Então** deve ser gerada uma solicitação com o atributo Materiais contendo Plastico (MEDIO)  


---

![Passo 1](http://i.ibb.co/5hwY0Std/adicionando-material2.png)  
![Passo 2](https://i.ibb.co/yFPZQ7yQ/adicionando-material3.png)  