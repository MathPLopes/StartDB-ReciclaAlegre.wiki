[Retornar a Home](https://github.com/MathPLopes/StartDB-ReciclaAlegre/wiki)  
## :dart: Desafios e Aprendizados

### Soluções com IA

1. **Primeiro problema com Dependências**
Enquanto configuravamos a classe de ***EntidadeMapper***, nos deparamos com o primeiro erro referente ao **MapStruct**, tentamos entender o que estava ocorrendo analisando a stacktrace e tentando fazer alterações, depois procurando informações de erros semelhantes no google e não conseguiamos entender o que estava ocorrendo, então utilizamos o auxílio do chatGPT para entender o problema e conseguir uma solução que já fazia uma hora que nos travava no desenvolvimento.
Nesse link tem a [conversa gerada](https://chatgpt.com/share/69364770-a0cc-8013-ba05-7e7cef613a41), como solicitada a questão de **transparência** com uso de ferramentas de **IA**.

Após entender o que estava ocorrendo de errado, fizemos a adição da dependência de binding e configuramos corretamente os annotationProcessorPaths, testando a aplicação e conseguindo exito!

1. **Segundo problema com Dependências**
Ao criar o ***MaterialMapper*** e tentar criar a lógica de adição de materiais na lista de uma solicitação quando ela está sendo gerada, tivemos problemas para mapear devido ao emaranhado de mapeamentos que tivemos que criar para gerar essa solicitação, então mais uma vez após bastante tempo tentando solucionar por conta própria, recorri (**Matheus**) ao **chatGPT** para tentar entender o que ocorreu e solucionar o problema, mas acabou que não foi útil pois logo após o **Cristian** conseguiu encontrar uma solução e a aplicação voltou a funcionar.
Segue a [conversa gerada](https://chatgpt.com/share/693b24a4-6e90-8013-bb4b-95ecc4e3aba9) no **chatGPT** para transparência.
A solução em sí ficou perdida na ausência de documentação pela animação do momento.  


3. **Terceiro problema (Também com dependências)**
Dessa vez nos deparamos novamente com um problema envolvendo o **UsuarioMapper**, e após diversas tentativas de solucionar o problema sozinho, recorremos mais uma vez ao **chatGPT** para tentar entender onde estavamos errando, pois até então a aplicação funcionava corretamente.
Segue a [conversa gerada](https://chatgpt.com/share/693b276a-f3b0-8013-9e3b-4b70bd86330d) no **ChatGPT** para transparência.
Não reparamos que essa duplicação ocorria no arquivo de configuração do **POM** pois até o momento, mesmo com ela presente, não ocorria problema algum, não encontramos a causa aparente no código em si que desencadeou o problema presente na configuração, mas pudemos corrigir esse pequeno detalhe e voltar a compilar e rodar certinho.


### Bug no CORS
Ao tentarmos integrar o Backend com uma pagina teste do Frontend para cadastrar um usuário, encontramos problemas de CORS, tendo em vista que em problemas anteriores esquecemos de guardar informações mais detalhadas para documentar o erro, resolvemos criar uma issue com informações e imagens detalhando o problema de forma a facilitar a progressão da solução e deixar como documentação futura.
Segue o [issue](https://github.com/MathPLopes/StartDB-ReciclaAlegre/issues/47) no GitHub relacionado a esse bug.


### Organização
Durante o projeto percebemos a importância central da organização, uma competência que precisamos reconhecer que poderia ter sido melhor trabalhada desde o inicio, o que nos leva a percepção de que devemos procurar formas de a desenvolver constantemente.

---

#### Acredito que algumas das competências principais que devemos trabalhar para melhorar incluem (mas não se limitam):

- ***Organização***: Vale comentar novamente a importância da organização, não apenas no gerenciamento de tempo, mas também na divisão de tarefas, documentação de projeto e no uso de um modelo sustentavel de entrega de resultados, percebe-se aqui o impacto da aplicação de uma metodologia agil de forma efetiva. Desenvolver essas habilidades será fundamental para a carreira.
- Codigo de **frontend** (Matheus e Cristian): Com o projeto reconhecemos a limitação que temos com **React** e ***CSS/Estilização***, o que estaremos praticando para melhorar e poder atender aos requisitos futuros do programa de estágio.
- **Testes Unitarios** e de **Integração**: Percebemos nossas limitações com o uso de ferramentas de testes para codigos mais complexos, o que acabou dificultando a criação de mais testes. Estaremos praticando de forma progressiva para melhorar nessa competência.
- **Progressão incremental e de complexidade**: Algo que os professores e o próprio documento do desafio nos informou e que falhamos em seguir, a animação com o desafio nos levou a "atropelar" o processo de progressão, adicionando complexidade demais muito cedo na aplicação e por conta disso o desenvolvimento ficou mais complicado do que deveria ser e mais custoso. Uma lição aprendida e a qual certamente nos atentaremos no futuro.


---
## Aprendizado

#### Percepção de progressão durante o desafio
Foi possível perceber que com o passar do tempo algumas coisas foram melhorando e se ajustando, a propria questão de organização teve um leve progresso.

- Matheus: 

 Lidei com um "bloqueio" em relação a testes e tentei criar alguns para o backend, foi uma experiência interessante e estarei praticando mais seguindo a lógica de progressão e incrementação de complexidade.  
 Também pude aprofundar um pouco mais o conhecimento em Java e Spring, conhecendo novas ferramentas (mesmo que superficialmente ainda) e melhorando minha capacidade de entender e desenvolver código com a ajuda do Cristian.  
 No frontend infelizmente não tive como aprender muito, mas passei a conhecer alguns conceitos novos e estarei praticando bastante React e Typescript daqui em diante.  
 Aprendi mais sobre Git e GitHub também, adicionando ao repertório de ferramentas do GitHub o uso de projects e issues, mas preciso ainda melhorar na criação das issues e no uso do actions.  
 Para a criação de diagramas aprendi a utilizar o Astah.
 