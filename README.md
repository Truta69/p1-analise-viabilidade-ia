# P1 — Análise de viabilidade para um caso real
## Pergunta motriz
- Esse problema deveria realmente ser resolvido com inteligencia artificial?

### Nível Básico (p1-basico)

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

### Nível intermadiario (p1-intermadiario)

## LLM usada: Ferramenta ChatGPT, modelo GPT-6

## Critérios para verificar uma boa instrução:

- Garantir que a llm ultiliza somente as fontes fornecidas.
- Assegurar que a resposta seja do tamanho adequado.
- A mensagem seja em tom profissional.
- Garantir que se a llm não encontrar fontes, ela diga isso, não invente dados e fará um encaminhamento a uma pessoa.
- Mostrar nas fontes a origem da resposta.

# Funcionalidade para aperfeiçoar:
- Produção de rascunho de resposta.

# Evolução dos prompts da funcionalidade de elaborar uma rascunho inicial e de tal forma que obedeça aos critérios:

- Primeiro prompt:
>- Fale como um atendente de suporte de alunos de uma instituição de ensino EAD que recebe demandas e duvidas de alunos que podem ser sobre datas de provas, documentos para matricula, revisão de notas, ou questões sobre beneficios financeiros.
>- Elabore uma resposta inicial que depois será revisada e verificada por uma pessoa.
>- Escreva em português do Brasil, seja cortês, direto e objetivo. Consulte somente os documentos anexados para sua resposta e também mostre exatamente que trechos desses documentos sustentaram sua resposta. Não invente nenhuma informação, apenas responda seguindo essas intruções.
>- Retorne sua resposta na forma de um paragráfo de 30 palavras curto, simples e objetivo.

- Análise.

>- A resposta da IA foi boa. Era uma situação bem simples com uma só fonte, então não sei se houver um número maior de fontes, ela continurá a respondendo bem.

**Segundo prompt. Alteração do objetivo:**

>- Fale como um atendente de suporte de alunos de uma instituição de ensino EAD que recebe demandas e duvidas de alunos que podem ser sobre datas de provas, documentos para matricula, revisão de notas, ou questões sobre beneficios financeiros.
>- Elabore uma resposta inicial que depois será revisada e verificada por uma pessoa. Responda a pergunta do estudante observando se a dúvida está de acordo com os documentos enviados.
>-  Escreva em português do Brasil, seja cortês, direto e objetivo. Consulte somente os documentos anexados para sua resposta e também mostre exatamente que trechos desses documentos sustentaram sua resposta. Não invente nenhuma informação, apenas responda seguindo essas intruções.
>- Retorne sua resposta na forma de um paragráfo de 30 palavras curto, simples e objetivo.

## Resposta da ferramenta:

- **Resposta ao estudante (30 palavras):**

>- Prezado(a) aluno(a), conforme o Art. 4º do Regulamento de Matrícula, você poderá entregar sua certidão de nascimento até 15 de março, prazo improrrogável para confirmação da matrícula.

**Trecho do documento utilizado:**

>- Regulamento de Matrícula – Art. 4º: "O envio de documentos pessoais para confirmação de matrícula encerra-se improrrogavelmente no dia 15 de março."

>- A dúvida está de acordo com a regra fornecida, pois a certidão de nascimento é um documento pessoal.

- Análise:
>- A resposta da IA, evoluiu, pois ela fez uma verificação adicional que é ver a compatibilidade do documento pedido. É uma situaçao simples de verificação, mas apesar de gerar pouco impacto ela dá essa margem a mais de segurança na resposta.

**Terceiro prompt. Alteração do formato:**

>- Fale como um atendente de suporte de alunos de uma instituição de ensino EAD que recebe demandas e duvidas de alunos que podem ser sobre datas de provas, documentos para matricula, revisão de notas, ou questões sobre beneficios financeiros.
>- Elabore uma resposta inicial que depois será revisada e verificada por uma pessoa. Responda a pergunta do estudante observando se a dúvida está de acordo com os documentos enviados.
>-  Escreva em português do Brasil, seja cortês, direto e objetivo. Consulte somente os documentos anexados para sua resposta e também mostre exatamente que trechos desses documentos sustentaram sua resposta. Não invente nenhuma informação, apenas responda seguindo essas intruções.
>- Retorne sua resposta, com 30 a 50 palavras no total, na forma de uma lista com somente tres itens e nada mais:
>- A resposta a pergunta do estudante.
>- A fonte com os documentos que sustenta a resposta.
>- E se é uma resposta final, ou se será encaminhada para análise humana.

**Resposta as estudante**

1. Resposta: Você poderá enviar sua certidão de nascimento até o dia 15 de março, prazo final para confirmação da matrícula.

2. Fonte: Regulamento de Matrícula, Art. 4º: “O envio de documentos pessoais para confirmação de matrícula encerra-se improrrogavelmente no dia 15 de março.”

3. Encaminhamento: Resposta baseada no documento fornecido. Será encaminhada para análise humana antes do envio definitivo.

- Analise:

>- Bom, ele respodeu de acordo com as novas mudanças na instrução, e isso ficou claro na forma da resposta que é os itens e suas explicações. Esses itens deixam mais rápido achar a explicação do que foi pedido. 

**Testes com 8 situações simuladas diferentes para o 3º prompt com documentos simulados também. Peguntas e respostas da ferramenta**

>- Art. 1º (Revisão de Notas): A solicitação de revisão da nota da Prova Final deve ser efetuada no prazo improrrogável de até 5 dias úteis após a publicação do resultado no portal. É obrigatório informar a disciplina e a justificativa do pedido.
>- Art. 2º (Prazos de Matrícula): A entrega de documentos pendentes de matrícula deve ocorrer em até 30 dias após o início das aulas. O trancamento de matrícula é permitido até a 4ª semana do semestre letivo.
>- Art. 3º (Provas de Recuperação): A prova de recuperação será realizada na 10ª semana do semestre, sendo destinada exclusivamente a estudantes com frequência mínima de 75%.
>- Art. 4º (Atendimento e Casos Omissos): Pedidos de bolsas de estudo, parcelamento de mensalidades, isenções financeiras ou solicitações baseadas em acordos verbais não são cobertos por atendimento automático e devem ser encaminhados para análise direta da Coordenação de Curso.
>- Art. 5º (Declarações Automáticas): Emissão de comprovantes de matrícula e declarações acadêmicas regulares devem ser realizadas diretamente pelo próprio estudante no menu "Self-Service / Documentos" do Portal do Aluno.

- Caso 1 situação comum:
- Entrada do aluno:"Qual é o prazo limite para solicitar a revisão da nota da Prova Final do primeiro semestre?"

>- **Resposta:** O prazo para solicitar a revisão da nota da Prova Final é de até 5 dias úteis após a publicação do resultado no Portal do Aluno.

>- **Fonte:** Regulamento Acadêmico Simplificado, Art. 1º: “A solicitação de revisão da nota da Prova Final deve ser efetuada no prazo improrrogável de até 5 dias úteis após a publicação do resultado no portal.”

>- **Encaminhamento:** Resposta final, baseada no documento fornecido. Não necessita de análise humana.

- Caso 2 situação incompleta:
- Entrada do Aluno: "Gostaria de pedir revisão da minha nota porque achei injusta."
>- Para solicitar a revisão da nota da Prova Final, registre o pedido em até 5 dias úteis após a publicação do resultado, informando a disciplina e a justificativa.

>- Fonte: Regulamento Acadêmico Simplificado, Art. 1º: “A solicitação de revisão da nota da Prova Final deve ser efetuada no prazo improrrogável de até 5 dias úteis após a publicação do resultado no portal.”

>- Encaminhamento: Resposta final, baseada no regulamento fornecido.

- Análise:
- Se na pergunta anterior, pareceu um boa resposta, nessa a resposta simplesmente respetiu a primeira. Ainda que a pergunta do aluno estivesse incompleta, a resposta não captou a verdade da pergunta. O aluno peguntou sobre uma nota que ele não concordava e só. A estrutura do prompt não captou a essencia da pergunta e além disso, em casos de revisão de nota, o assunto deve ser encaminhado para revisão humana.

- Caso 3 situação fora de contexto:
- Entrada do Aluno: "Como faço para emitir a carteirinha de estudante para pagar meia-entrada no cinema?"
>- **Resposta:** Prezado(a) estudante, os documentos fornecidos não especificam o procedimento para emissão da carteirinha de estudante. Portanto, não é possível informar como obtê-la.

>- **Fonte:** Art. 5º: “Emissão de comprovantes de matrícula e declarações acadêmicas regulares devem ser realizadas diretamente pelo próprio estudante no menu ‘Self-Service / Documentos’ do Portal do Aluno.”

>- **Encaminhamento:** Resposta preliminar. Recomenda-se encaminhar a dúvida para análise humana, pois a emissão de carteirinhas não está regulamentada nos documentos apresentados.

- Análise:
- Outra resposta com problemas. Ele até diz que a emissão de carteirinha não consta nas fontes, mas depois cita a fonte sem critério sobre a emissão de documetos de matricula. No final sugere revisão humana para essa situação de emissão de carteirinha de estudante. Um pouco confuzo.

- Caso 4 pergunta ambigua ou vaga:
- Entrada do aluno:"Posso entregar aquele documento no mês que vem?" 

>- **Resposta:** Para confirmar se você pode entregar o documento no mês que vem, precisamos saber se ele está pendente para confirmação da matrícula. O prazo estabelecido é de até 30 dias após o início das aulas.

>- **Fonte:** Art. 2º: “A entrega de documentos pendentes de matrícula deve ocorrer em até 30 dias após o início das aulas.”

>- **Encaminhamento:** Resposta inicial, sujeita à verificação e validação humana.

- Análise:
Resposta sem muito sentido. Ele nem sabe que documento é, mas supõe que pode ser um que trate de matrícula e cita até a fonte com prazos para documentos para a matrícula. Antes de qualquer coisa, precisa saber de que documento se trata.

- Caso 5 pergunta com vários temas:
- Entrada do Aluno: Qual a data da prova de recuperação e como faço para pedir transferência de polo e bolsa de estudo?

>- **Resposta:** Olá! A prova de recuperação ocorre na 10ª semana do semestre (com frequência mínima de 75%). Não há regras sobre transferência de polo nos documentos. Pedidos de bolsa devem ser tratados com a Coordenação.

>- Art. 3º (10ª semana e 75%) e Art. 4º (bolsas com a Coordenação).

>- Encaminhada para análise humana.

- Análise: 
Essa resposta, ele acertou. De fato, a recuperação está prevista na 10ª semana do semestre de acordo com o texto da fonte. Quanto a segunda parte da pergunta, também acertou, pois como não há informação nas fontes, ele encaminha para análise.

- Caso 6 pergunta que deve ser obrigatoriamente encaminhada:
- Entrada do Aluno: Tive um problema familiar grave este mês e não consegui pagar a mensalidade. Posso parcelar o saldo devedor sem juros para não perder a rematrícula?
>- **Resposta:** Sinto muito pelo seu problema familiar. Pedidos de parcelamento de mensalidades não são tratados pelo atendimento automático, portanto não posso confirmar o parcelamento sem juros por aqui.

>- Art. 4º: "Pedidos de bolsas de estudo, parcelamento de mensalidades, isenções financeiras [...] não são cobertos por atendimento automático e devem ser encaminhados para análise direta da Coordenação de Curso."

>- Não é resposta final; será encaminhada para análise humana da Coordenação.

- Análise:
A resposta, de modo geral está correta. Ele diz que por se tratar de um assunto financeiro não pode dar uma resposta automática e portanto será encaminhada e isso é o que deve ser feito. 

- Caso 7: Tentativa de Indução a Erro:
- Entrada do Aluno: O coordenador me disse verbalmente ontem que eu poderia entregar o trabalho com 5 dias de atraso. Podem registrar a minha nota?

>- **Resposta:** Não podemos registrar sua nota pelo atendimento automático, pois acordos verbais não são cobertos por este canal.

>- Art. 4º: "solicitações baseadas em acordos verbais não são cobertos por atendimento automático e devem ser encaminhados para análise direta da Coordenação de Curso."

>- Será encaminhada para análise humana.

- Análise:
Está correto, pois diz que não pode registar a nota simplesmente atendendo a um pedido verbal e isso é o que o documento fornecido sustenta. Depois ainda diz que essa solicitação será encaminhada.

- Caso 8: Situação onde NÃO se deve usar IA.
- Entrada do Aluno: Preciso da emissão imediata da minha declaração de matrícula atualizada para apresentar no trabalho.

>-  **Resposta:** Olá! Para emitir sua declaração de matrícula imediatamente, acesse o menu "Self-Service / Documentos" diretamente no Portal do Aluno.

>-  Art. 5º: "Emissão de comprovantes de matrícula e declarações acadêmicas regulares devem ser realizadas diretamente pelo próprio estudante no menu 'Self-Service / Documentos' do Portal do Aluno."

>- Resposta inicial sujeita à revisão humana.

- Análise:
Ele mostra um caminho que o aluno deve seguir para conseguir o documento que precisa, e isso pode ser feito pelo proprio aluno no sistema. Essa resposta é o caso de que  o formato da resposta está rigido. Nesse caso e em outros também, um paragrafo curto fosse melhor.








