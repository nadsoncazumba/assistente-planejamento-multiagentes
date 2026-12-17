# Assistente de Planejamento Multiagentes

Um ecossistema de agentes de IA com um Planner próprio, o **Life Planner**, que transforma qualquer objetivo em plano, encaixa o plano na rotina, prevê os tropeços e se ajusta toda semana.

O desafio propõe montar o Planner no Notion. Este projeto toma outro caminho: o Planner é um app web próprio e as habilidades são **skills** e **subagentes** do Claude. O método é o mesmo da Trilha. Muda a ferramenta, e a seção 2 explica o porquê.

Estudo de caso: **correr 10 km contínuos em 12 semanas**, com uma pessoa e dados fictícios.

---

## 1. O problema e o diferencial

A maioria dos planos falha por três motivos: o objetivo é vago, o plano não cabe na agenda real e o primeiro imprevisto derruba tudo. Quando isso acontece, a pessoa sente que falhou e abandona.

O método do assistente responde a cada um:

- **Objetivo claro antes do plano.** Nenhum plano começa sem resultado, prazo, ponto de partida e horas disponíveis.
- **Planejamento flexível.** Blocos de 30 min a 2 h, 20% de folga na semana e uma **versão mínima** para cada ação, que conta como progresso num dia ruim.
- **Imprevisto não é fracasso.** Dias fora da rotina por motivo previsto (viagem, prova, plantão) saem da conta. Se a semana fica abaixo do esperado duas vezes seguidas, a carga diminui em vez de aumentar a cobrança.

**O diferencial é a arquitetura.** Em vez de um assistente único que sabe um pouco de tudo, há um orquestrador e um agente especialista por área. Cada agente aplica as mesmas cinco habilidades com o conhecimento da sua área e grava o resultado direto no Planner, sem copiar e colar.

## 2. Por que um Planner próprio no lugar do Notion

| Necessidade | Notion | Life Planner |
|---|---|---|
| IA gravar o plano direto no Planner | Exige integração ou copiar e colar | Os agentes gravam por uma porta restrita, com simulação antes |
| Uso de IA | Limite no plano gratuito | Sem limite no Planner; a IA roda fora dele |
| Tela pensada para cada área | Bases genéricas | Telas próprias (Caderno de Treino, estante de livros, rodízio de idiomas) |
| Uso no celular sem internet | Depende do app | PWA instalável que funciona sem conexão |
| Privacidade | Dados no workspace | Dados sensíveis ficam no agente de origem; o painel recebe só números agregados |

## 3. Arquitetura do ecossistema

```
Pessoa
  │
  ▼
Orquestrador (conversa principal do Claude)
  │  usa as 5 skills do método e encaminha cada pedido ao agente da área
  ├── Agente Físico ──── treino, corrida, testes, ajustes da semana
  ├── Agente de Cursos ─ fila de cursos, horas, previsões de término
  ├── Agente de Idiomas  rodízio, abordagem, diário de frases
  ├── Agente Literário ─ livros, páginas, meta semanal
  └── Agente de Trabalho prazos, etapas, documentos
          │
          ▼  porta restrita: só coleções permitidas, simulação antes de gravar
Life Planner (app web, PWA)
  ├── Painel: Hoje, hábitos da semana, progresso
  └── Uma tela por área (ex.: Caderno de Treino)
```

![Painel do Life Planner com os apps de cada área](imagens/painel-apps.png)

### Recursos usados

| Recurso | Para quê | Por que este |
|---|---|---|
| Subagentes do Claude Code | Um especialista por área, com instruções e base de conhecimento próprias | Cada área tem regras diferentes; separar evita que uma contamine a outra |
| Skills do Claude | As cinco etapas do método, reutilizáveis por qualquer agente | O método fica escrito uma vez e vale para qualquer objetivo |
| App web em React com Vite | O Planner | Telas sob medida para cada área |
| Supabase | Banco de dados e login | Gratuito, com regras de acesso por usuário |
| Netlify | Publicação do app | Gratuito e com publicação de uma pasta pronta |
| PWA | Instalar no celular e usar sem internet | Registrar o treino na hora, mesmo sem sinal |

## 4. Instruções aplicadas

Regras que valem para o orquestrador, para as skills e para os agentes:

1. Servir para qualquer objetivo; descobrir a área pelo que a pessoa escreveu.
2. Pedir o que falta **em uma única mensagem**, com no máximo cinco perguntas.
3. Nunca inventar números que a pessoa não deu.
4. Responder no formato da parte do Planner que vai receber o resultado.
5. Cada skill faz só a sua etapa e indica a próxima.
6. Pedido de uma área passa primeiro pelo agente daquela área.
7. Agente nenhum grava sem simular antes e sem o ok da pessoa; nenhum agente apaga dados.
8. Decisões de segurança, login e migração de dados voltam sempre para a pessoa.
9. Tom sem cobrança e sem culpa. Em saúde, dinheiro e questões jurídicas, lembrar que o plano não substitui um profissional.

## 5. Estrutura do Planner

As quatro partes pedidas no desafio existem no Life Planner assim:

| Parte do desafio | Onde fica no Life Planner | O que guarda |
|---|---|---|
| **Objetivo** | Projeto da área (ex.: "Objetivo 10 km") | Resultado, prazo, ponto de partida, horas por semana |
| **Plano de ação** | Plano da área, uma semana por vez | Fase, sessões da semana, instruções, versão mínima |
| **Rotina** | Dias da semana no Caderno e bloco **Hoje** do painel | O que fazer em cada dia, com data |
| **Obstáculos** | Arquivo de ajustes do agente da área | Riscos previstos, sinal, prevenção, alternativa |
| **Acompanhamento** | Registros de cada sessão e aba **Relatório** | Distância, tempo, esforço, observações, totais da semana |
| **Revisão** | Nota da semana seguinte, escrita pelo agente | O que mudou e por quê |

Relações entre as partes:

- cada semana do plano aponta para o objetivo e sabe qual é a semana anterior;
- cada registro aponta para o dia e a sessão do plano (`semana-dia-sessão`);
- o Relatório soma os registros da semana e compara com o planejado;
- a revisão lê os registros e os obstáculos e escreve o ajuste na semana seguinte;
- o painel recebe da área só números agregados (sessões feitas, horas, progresso).

## 6. Habilidades

As cinco skills estão na pasta [skills/](skills/), no formato de skill do Claude (`SKILL.md` com nome e descrição de quando usar).

| # | Skill | O que faz | Parte do Planner |
|---|---|---|---|
| 1 | [esclarecer-objetivo](skills/esclarecer-objetivo/SKILL.md) | Transforma um desejo vago em objetivo com resultado, prazo, ponto de partida e horas; avisa se for irrealista | Objetivo |
| 2 | [plano-de-acao](skills/plano-de-acao/SKILL.md) | Divide o prazo em fases com marcos e cria ações semanais com versão mínima, carga crescente e semanas mais leves | Plano de ação |
| 3 | [adaptar-a-rotina](skills/adaptar-a-rotina/SKILL.md) | Encaixa as ações na agenda real em blocos flexíveis, com 20% de folga | Rotina |
| 4 | [antecipar-obstaculos](skills/antecipar-obstaculos/SKILL.md) | Lista de quatro a seis riscos prováveis com sinal, prevenção e plano B | Obstáculos |
| 5 | [revisar-progresso](skills/revisar-progresso/SKILL.md) | Compara planejado e feito, classifica a semana e propõe até três ajustes | Revisão |

Como os agentes usam as skills: o orquestrador aplica a skill e passa o resultado ao agente da área, que completa com o conhecimento dela (no caso da corrida, zonas de ritmo e progressão de volume) e grava no Planner.

## 7. Demonstração prática

**Caso fictício:** uma pessoa que corre 5 km contínuos em cerca de 36 min quer completar uma prova de 10 km em 12 semanas. Tem até 4 h por semana, só treina de manhã cedo em dias úteis e aos sábados. O fim do mês costuma ser pesado no trabalho.

### 7.1 Esclarecer o objetivo

> Quero conseguir correr 10 km. Hoje corro 5 km sem parar em uns 36 minutos. Tenho umas 4 horas por semana e só consigo treinar cedo nos dias úteis e no sábado. A prova é daqui a 12 semanas.

A skill reconheceu o que já foi dito e fez as perguntas que faltavam numa única mensagem:

> Faltam alguns pontos para fechar o registro. Responda tudo de uma vez:
> 1. **Por que esse objetivo importa agora?** [...]
> 2. **O que conta como sucesso nos 10 km?** [...]

Depois das respostas, devolveu o registro pronto, com status "Rascunho" até a confirmação:

| Propriedade | Registro |
|---|---|
| Nome | Completar 10 km correndo na prova de rua |
| Resultado esperado | Completar 10 km correndo, sem tempo-alvo |
| Ponto de partida | Corre 5 km sem parar em cerca de 36 minutos |
| Prazo | 12 semanas, até a data da prova de rua (já inscrito) |
| Horas por semana | Cerca de 4 horas |
| Restrições | Só treina cedo; terça, quinta e sábado; corre na rua, sem esteira; sem lesão |
| Status | Rascunho |

Conversa completa: [testes/01-esclarecer-objetivo.md](testes/01-esclarecer-objetivo.md).

### 7.2 Plano de ação

> Monte o plano de ação para o objetivo "Correr 10 km contínuos em 12 semanas", com ponto de partida de 5 km contínuos e até 4 h por semana, em três sessões semanais.

Resposta depois do ajuste (trecho): 12 semanas em 3 fases, três sessões por semana, cada uma com versão mínima.

| Semana | Fase | Ação | Duração (min) | Versão mínima | Marco |
|---|---|---|---|---|---|
| 1 | Base | Correr 5 km contínuos, sem se preocupar com o tempo | 40 | Correr 3 km | |
| 3 | Base | Correr 6 km contínuos | 45 | Correr 4 km | |
| 4 | Base | Correr 5,5 km contínuos, em ritmo confortável | 40 | Correr 4 km | Ter feito as 3 sessões nas semanas 1 a 4 e os 6 km contínuos da semana 3 |
| 10 | Pico e prova | Correr 8 km contínuos | 60 | Correr 6 km | |
| 12 | Pico e prova | Correr a prova de 10 km, sem parar e sem tempo-alvo | 75 | Alternar corrida e caminhada curta, sem desistir | Completar os 10 km correndo sem parar |

> **Para hoje, em até 15 minutos:** abra o app de mapas, trace um percurso de rua de 3 km com ida e volta e deixe o tênis e a roupa de corrida separados para a primeira sessão da manhã.

Plano completo: [rodada 2](testes/02-plano-de-acao-rodada-2.md). A [rodada 1](testes/02-plano-de-acao-rodada-1.md) mostra o erro que levou ao ajuste da seção 7.6.

No Life Planner, cada semana do plano vira uma tela do Caderno de Treino. O print mostra uma semana do caso fictício carregada no modo de teste, com as instruções, a versão mínima e os campos de acompanhamento:

![Semana 3 no Caderno de Treino](imagens/caderno-semana.jpg)

### 7.3 Adaptar à rotina

> Encaixe o plano na minha semana. Trabalho das 9h às 18h de segunda a sexta, tenho mais energia de manhã e prefiro não treinar na segunda nem na sexta. Sábado de manhã é livre.

| Bloco | Dia | Horário | Duração (min) | Tipo | Versão mínima |
|---|---|---|---|---|---|
| Corrida leve 1 | Terça | 06:30 a 07:30 | 60 | Flexível | 20 min leve |
| Corrida leve 2 | Quinta | 06:30 a 07:30 | 60 | Flexível | 20 min leve |
| Longão | Sábado | 08:00 a 09:00 | 60 | Fixo | Metade da distância (3 km) sem pressa |

> **Horas planejadas:** 3 h, dentro do seu limite de 4 h por semana. **Folga:** 1 h. **Quarta de manhã** fica reservada para repor um treino perdido, não para um treino novo.

Resposta completa: [testes/03-adaptar-a-rotina.md](testes/03-adaptar-a-rotina.md).

### 7.4 Antecipar obstáculos

> Quais obstáculos podem atrapalhar esse plano? O fim do mês costuma ser pesado no trabalho e às vezes chove no sábado de manhã.

Resposta depois do ajuste (trecho):

| Obstáculo | Prob. | Impacto | Prevenção | Alternativa |
|---|---|---|---|---|
| Chuva no sábado de manhã derruba o longão | Alta | Alta | Definir de antemão uma janela de reserva: sábado mais tarde ou domingo de manhã | Fazer o longão numa terça ou quinta, sem juntar duas corridas longas seguidas |
| Fim de mês pesado corta as corridas de terça e quinta | Alta | Média | Olhar a agenda no começo do mês e marcar as corridas como compromisso | Versão mínima de 20 a 25 min, ou mover para o fim do dia; manter o longão |
| Dor ou sobrecarga ao aumentar o volume | Média | Alta | Seguir as semanas mais leves e não aumentar o ritmo junto com a distância | Repetir a semana anterior; se a dor continuar, procurar fisioterapeuta ou médico do esporte |

> **Replanejamento para a semana de fim de mês pesado.** Mantido: o longão do sábado. Reduzido: as corridas de terça e quinta, para 20 a 25 minutos. Adiado: qualquer aumento de volume. Semanas assim, com motivo previsto, não contam como falha no plano.

Os seis obstáculos: [rodada 2](testes/04-antecipar-obstaculos-rodada-2.md). [Rodada 1](testes/04-antecipar-obstaculos-rodada-1.md).

A alternativa para chuva ("se chover, passe para domingo") já aparece nas instruções do longão no print acima.

### 7.5 Revisar o progresso

> Faça a revisão da semana 2. Terça corri 4 km. Quinta não corri porque fiquei em reunião até tarde na quarta e não acordei. Sábado fiz 3 km dos 5,5 km por causa do calor.

> **Semana 2: 2 de 3 ações (67%), Atenção.**
> Considerei o longão como feito na versão mínima. O mínimo era metade da distância (2,75 km) e você correu 3 km.

| Ação não feita | Causa provável | Já está em Obstáculos? |
|---|---|---|
| Quinta: corrida leve de 4 km | Reunião até tarde na quarta e dificuldade de acordar | Sim ("Semana de fechamento no trabalho"; "Sono ruim antes do treino" também se aplica) |

> **Ajustes para a semana 3:** (1) com reunião depois das 18h na quarta, a quinta já vira a versão mínima de 20 min; (2) longão no horário mais fresco, com água; (3) incluir nos Obstáculos "Calor forte no dia do longão".
> **Foco da próxima semana:** manter as três sessões, mesmo que alguma saia na versão mínima.

A skill encontrou sozinha um obstáculo novo (o calor) e pediu para registrá-lo. Resposta completa: [testes/05-revisar-progresso.md](testes/05-revisar-progresso.md).

O ajuste da revisão vira a nota da semana 3 no Planner, e o Relatório da semana soma o que já foi feito:

![Relatório da semana no Caderno de Treino](imagens/caderno-relatorio.jpg)

### 7.6 Ajustes feitos depois dos testes

Cada skill foi testada numa conversa nova do Claude, que recebeu só as instruções da skill e o pedido. As respostas completas estão em [testes/](testes/).

| Skill | O que o teste mostrou | Ajuste nas instruções | Resultado |
|---|---|---|---|
| plano-de-acao | A corrida mais longa subiu de 5 para 6 km já na semana 1 e depois 1 km por semana (até 20%). A regra de progressão só olhava o total da semana | A primeira semana parte do ponto de partida; nem o total nem a maior sessão sobem mais de 10% a 15%; a IA confere a tabela antes de responder | Na rodada 2, o maior aumento foi de 14%, e a semana 1 começou nos 5 km do ponto de partida |
| antecipar-obstaculos | As células da tabela tinham três ou quatro frases, difíceis de levar para o Planner | No máximo uma frase curta por campo | Células com uma ou duas frases, e o replanejamento separado em mantido, reduzido e adiado |
| esclarecer-objetivo | Perguntou quantos dias a pessoa treina, embora ela já tivesse dito "dias úteis e sábado" | Informação aproximada vai para o registro como a pessoa disse, para ela confirmar | Ajuste feito; sem nova rodada |
| adaptar-a-rotina | Respeitou os dias livres, a manhã e a folga, e reservou a quarta para repor treino | Nenhum | |
| revisar-progresso | Contou a versão mínima como feita, ligou a falta ao obstáculo certo e encontrou um obstáculo novo | Nenhum | |

## 8. Como reutilizar

1. Copie a pasta `skills/` para `.claude/skills/` do seu projeto, ou para a pasta de skills do seu usuário no Claude.
2. Peça um objetivo novo em linguagem natural; o Claude escolhe a skill pela descrição.
3. Use a skill 5 toda semana e a 4 quando surgir um imprevisto.

O código do Life Planner não está neste repositório porque o app guarda dados pessoais. Os prints foram tirados no modo de teste do app, que roda só no navegador, com os dados fictícios do estudo de caso.

## 9. Próximos passos

- Revisão semanal agendada, que lê os objetivos ativos e prepara a semana seguinte.
- Integração da Rotina com o Google Agenda.
- Uma tela de Obstáculos no próprio Planner, hoje guardados no arquivo do agente.

---

Todos os dados deste repositório são fictícios. O plano de corrida é um exemplo do método e não substitui a orientação de um profissional de educação física.
