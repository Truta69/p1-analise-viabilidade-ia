# P1 — Análise de viabilidade para um caso real
## Pergunta motriz
- Esse problema deveria realmente ser resolvido com inteligencia artificial?

## As funcionalidades escolhidas
## Perguntas que devem ser respondidas para cada funcionalidade

### Produzir rascunho de resposta

**Qual a entrada?**
- A entrada esperada é a pergunta feita pelo estudante e documentos que ele possa enviar ao setor da instituição responsável por receber  essas dúvidas e solicitações. As regras da instituição sobre esse assunto, também precisam entrar na janela de contexto.

**Qual resultado esperado?**
- É uma resposta inicial válida da llm que servirá de base para uma resposta final.

**Uma llm é adequada para essa atividade?**
- A Ferramenta de IA é boa em organizar as informações recebidas e em gerar textos prontos para revisão humana.

**Que erros o modelo poderia conter?**
- Inventar dados, fornecer informações fora de contexto, alterar datas.

**Qual seria o impacto desses erros?**
- Um aluno poderia apresentar documentos errados, poderia perder prazos de matricula ou datas de provas. Só isso já justifica a necessidade de revisão humana.

**Existe altenativas mais simples?**
- Sim. Essa resposta inicial pode ser feita por pessoas se a quantidade de documentos para analisar não for grande,  e se for feita preenchendo tabelas só com os campos vazios.

**Seria necessaria revisão humana?**

- Sim, a revisão humana sempre é necessária, pois o texto da LLM ainda é de responsabilidade da instituição, ou seja, alguém precisa responder pelo texto de resposta.

### Enviar automaticamente respostas consideradas simples 

**Qual a entrada?**
- É uma pergunta objetiva feita por um estudante sobre um tema corriqueiro, que nao pode ser sobre datas ou questoes financeiras, pois se for, não pode ser resposta automatica.

**Qual resultado esperado?**
- Uma resposta direta e objetiva.

**Uma llm é adequada para essa atividade?**
- Não, quanto mais simples e mais comum o questionamento, mais recomendado seria uma solução que buscasse um modelo mais tradicional e mais verificável. Então se o problema é simples, a solução deve ser simples também.

**Que erros o modelo poderia conter?**
- Enviar informações desatualizadas, mudar datas ou ainda inventar dados.

**Qual seria o impacto desses erros?**
- O aluno agiria de acordo com as respostas recebidas automaticamente, ja que não teriam revisão humana.

**Existe alternativa mais simples?**
- Sim. Como são questões do dia a dia, uma lista de perguntas frequentes, poderia ser uma alternativa mais simples.

**Seria necessária revisão humana?**
- Não, e se fosse a solução mais simples, já seria uma intervenção humana.

### Apoiar decisões sobre revisão de nota, concessão de benefício financeiro ou aplicação de medidas acadêmicas.

**Qual é a entrada?**
- No pedido do aluno precisa ser incluido a documentação para cada um desses pedidos, como o historico do estudante e as questões com o motivo que ele sustenta para mudar a resposta de uma questão, e as regras da instituição referentes a cada uma dessas demandas. Essas regras deve ser um documento que explica claramente quem tem direito a ajuda financeira e o que um aluno precisa apresentar e o que precisa fazer para conseguir o beneficio.

**Qual resultado é esperado?**
- Uma resposta clara e objetiva que esteja de acordo com as regras da instituição e que seja justa, ou seja observe as regras da instituição e mostre isso na resposta.

**Um LLM é adequado para essa tarefa?**
- Não, pois uma inteligencia  artificial não pode decidir sobre assuntos centrais na vida dos alunos.

**Que erros o modelo poderia cometer?**
- Poderia julgar improcedente as questões sobre revisão de notas, não conceder ajuda financeira,principalmente se ele fizer uma comparação indireta com outras respostas já tomadas e com base nessas comparacoes tomar decisões injustas com estudantes que preenchem os requisitos da instituição para receber tal convênio ou prejudicar alunos em questões acadêmicas.

**Qual seria o impacto desses erros?**
- Um aluno que pediu revião de nota e que não foi atendido pode ficar de exame por isso. Outro que teve seu pedido de ajuda financeira negado, pode ser obrigado a trancar os estudos.

**Existe alternativa mais simples?**
- Sim. Um sistema com regras claras e com lógica de fácil verificação, seria uma boa solução.

**Seria necessária revisão humana?**
- Sim, pois são questões de notas de alunos e assuntos financeiros, precisam de revisão e decisão humana. Quando uma decisão dessa natureza é tomada, ele precisa ser clara, bem entendida e ser verificada e portanto verificada por uma pessoa.

### Primeiro prompt estruturado
- Fale como um atendente de suporte de alunos de uma instituição de ensino EAD que recebe demandas e duvidas de alunos que podem ser sobre datas de provas, documentos para matricula, revisão de notas, ou questões sobre beneficios financeiros.
- Elabore uma resposta inicial que depois será revisada e verificada por uma pessoa.
- Escreva em português do Brasil, seja cortês, direto e objetivo. Consulte somente os documentos anexados para sua resposta e também mostre exatamente que trechos desses documentos sustentaram sua resposta. Não invente nenhuma informação, apenas responda seguindo essas intruções.
- Retorne sua resposta na forma de um paragráfo de 30 palavras curto, simples e objetivo.

### Caso de Teste 1: Dúvida sobre Prazo de Matrícula
- 1ªpergunta ficticia
- Até quando posso entregar minha certidão de nascimento para confirmar a matrícula?
- Regra Fornecida
Regulamento de Matrícula - Art. 4º: O envio de documentos pessoais para confirmação de matrícula encerra-se improrrogavelmente no dia 15 de março.
- Resposta gerada:
> Olá! O prazo final para o envio da sua certidão de nascimento é 15 de março, conforme o Regulamento de Matrícula (Art. 4º): "encerra-se improrrogavelmente no dia 15 de março".
- Análise critica:
- A resposta está de acordo com os documentos da instituição e retornou a a fonte com a resposta.

### Caso de teste 2: Aluno que pede revisão de nota, sem justificativa. 
- 2ª pergunta ficticia:
- Não concordo com minha nota na prova de matemática. O que voçês podem fazer a respeito?
- Resposta:
> Olá! Entendo sua dúvida sobre a nota de matemática, mas não encontrei documentos anexados aqui para verificar as regras de revisão. Por favor, envie o arquivo para que eu possa ajudar.
- Análise critica:
- A resposta está adequada, pois não inventou nada e disse o que falta.

### Caso de teste 3:Aluno fazendo pergunta sobre algo que não consta no regulamento.
- Pergunta ficticia 3.
- Qual a orientação de vocês quanto ao seguinte aspecto: Como vou fazer estágio se estudo e trabalho e não tenho tempo de fazer estágio?
- Esse dado nâo consta no regulamento interno da instituição.
- Resposta da IA:
> Olá! Compreendo sua dúvida sobre conciliar trabalho e estágio. Como não há documentos anexados aqui nem previsão no regulamento interno, encaminharei sua questão à coordenação para análise.
(Trecho de sustentação: Nenhum documento foi anexado a esta solicitação).
- Análise critica:
- Como não há previsão dessa situação, a resposta ficou adequada, ou seja, haverá um encaminhamento para posterior solução.






