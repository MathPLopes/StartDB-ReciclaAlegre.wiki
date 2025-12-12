## Processo de Desenvolvimento do Projeto
Nessa seção explicaremos como se deu o processo de desenvolvimento do projeto, desde a sua concepção até a conclusão.

#### O desafio técnico
Na primeira etapa do processo de desenvolvimento recebemos o desafio da DB com o tema de Sustentabilidade e Reciclagem.
![ContextualizaçãoDesafio](
<img width="570" height="458" alt="contextDesafio" src="https://github.com/user-attachments/assets/ecfd4b0c-8c06-49a7-8c3a-328c7ab2388f" />
)
Nos foi fornecido uma série de informações para a realização do trabalho e foi deixado ao cargo dos alunos a decisão de como formar os grupos (compostos por 3 membros).
Inicialmente nosso [grupo](./colaboradores.md) era formado por Cristian, Joyce e Matheus, mas ao final do desafio o Lucas entrou no programa e foi acolhido em nossa equipe, o que se provou de grande importância ao trazer seu conhecimento principalmente no Frontend, nos ajudando muito.

#### Pesquisa e Brainstorm
Após formarmos o grupo, consultamos o material sugerido no documento do desafio e pesquisamos referências para decidir o foco de nosso projeto e iniciarmos o planejamento e desenvolvimento.
Dentre as referências que adotamos para extrair idéias para nossa aplicação, as principais são [Cataki](https://cataki.org/) e [seu repositório](https://github.com/PimpAPP/pimpapp-api), o [Recicla365](https://github.com/lucasplcorrea/Recicla365) e nosso querido [Spring petclinic REST](https://github.com/spring-petclinic/spring-petclinic-rest) utilizado como referência em codigo Java.
Discutindo ideias decidimos por criar um aplicativo que atue na intermediação entre geradores de resíduos e coletores, e partimos para a primeira tentativa, fazendo um levantamento de requisitos e criando diagramas para tentar guiar nosso projeto.

---
![Levantamento de Requisitos v1](
<img width="584" height="747" alt="ColetaDeRequisitos_v1" src="https://github.com/user-attachments/assets/04a5cd2e-dfb9-4f82-9052-2f53abb52e15" />
)

---
![Diagrama de Classes v1](
<img width="1283" height="851" alt="DiagramaDeClasses_v1" src="https://github.com/user-attachments/assets/4153629b-dd2c-4e73-826c-b253f353caab" />
)

---
![Diagrama de Caso de Uso v1](
<img width="677" height="511" alt="DiagramaCasoDeUso_v1" src="https://github.com/user-attachments/assets/762d9fcf-dd66-40b0-8e10-05504286de40" />
)

---
Esboço inicial durante planejamento do projeto (descartado)
![Esboço de paginas](
<img width="1853" height="701" alt="esboco_telas_1" src="https://github.com/user-attachments/assets/cc413301-cd11-4a54-8771-ba3704a041e8" />
)

#### Backend
Com o planejamento pronto, demos inicio ao processo de desenvolvimento do backend, deixarei para expor as informações mais tecnicas [nesse documento](backend.md), mas ao colocarmos a mão no codigo e criarmos toda a estrutura de pastas e classes necessárias para o projeto, percebemos que nossa abordagem inicial precisava de ajustes em relação ao seus escopo e classes, considerando isso repensamos o projeto e adotamos uma versão 2.0.0 onde deixamos mais enxuta as classes de entidade de forma a facilitar a implementação e tornar menos propenso a erros nosso código(o que ainda acabou se mostrando desafiador).
Essa parte foi conduzida pelo Cristian com parceria do Matheus, onde na maior parte ocorreu em formato de pair coding, tornando uma experiência de aprendizado e compartilhamento de conhecimento, também tornando mais fácil lidar com os eventuais erros que encontramos no processo, a Joyce também participou de algumas das sessões de pair coding e contribuiu em um controller e service.
O Lucas por sua chegada tardia e foco em concluir o frontend não pode contribuir muito no back, mas apresentamos o codigo pra ele e explicamos todo o conceito da aplicação e ajudou a editar algumas partes para melhorar o codigo.

---

Versão 2.0.0 do projeto
![Diagrama de Classes v2](
<img width="1280" height="695" alt="DiagramaDeClasses_v2" src="https://github.com/user-attachments/assets/b277104e-0d35-4587-b09e-1fc883ac8ec4" />
)

---
![Diagrama de Caso de Uso v2](
<img width="676" height="511" alt="DiagramaCasoDeUso_v2_1" src="https://github.com/user-attachments/assets/96bcb2f1-a328-4507-b8da-310b27068a7e" />
)

---
![Sketch de fluxo dos endpoints](
<img width="1800" height="754" alt="sketch_fluxo_endpoints" src="https://github.com/user-attachments/assets/9cbd611b-8c04-4b87-858f-5bc110bf938a" />
)

---

#### Frontend
O frontend foi desenvolvido mais tardiamente por uma série de fatores, mas de inicio a Joyce tomou a dianteira e começou planejando junto da equipe a abordagem visual que adotariamos, optando por um design mais simples e intuitivo, ela começou a criar prototipos em HTML e CSS para a apresentação de uma estrutura, mas com o atraso no backend e uma abordagem no processo de desenvolvimento que acabou dificultando o progresso, tivemos problemas em desenvolver o frontend com React e Typescript, com a entrada do Lucas na equipe e sua experiência com desenvolvimento em front, ele se disponibilizou em juntamente da Joyce tocar essa parte e entregar o frontend funcional para integrar com o backend e que atendesse os requisitos minimos do desafio.
