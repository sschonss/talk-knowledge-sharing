---
marp: true
theme: aifa
paginate: true
lang: pt-BR
title: Conhecimento Compartilhado
description: Por que ninguém aprende sozinho. Compartilhar conhecimento é trabalho de engenharia.
author: Luiz Schons
footer: 'Conhecimento Compartilhado · luizschons.com'
---

<!-- _class: cover -->
<!-- _paginate: false -->
<!-- _footer: '' -->

# Conhecimento Compartilhado

por que ninguém aprende sozinho

<br>

**Luiz Schons**

<!--
Duração alvo ~35 min, só slides. Começar direto pela pergunta do próximo slide; a apresentação pessoal vem logo depois.
-->

---

<!-- _class: statement -->

> Quem aqui já ouviu:<br>**"só fulano sabe mexer nisso"**?

<p class="cue">levanta a mão</p>

<!--
Gancho (1 min). Pedir mão levantada. "Quase todo mundo. E quem aqui JÁ FOI o fulano?" Pausa. "Os dois lados doem: quem depende fica travado, e quem é o fulano não consegue tirar férias em paz." Transição: "Hoje é sobre isso. Mas antes, quem sou eu."
-->

---

<div class="about">
<div>

# Luiz Schons

<p class="role">Senior Software Engineer @ <b>PicPay</b></p>

<div class="chips">
<span>Guarapuava, Paraná, Brasil</span>
<span>DevParaná</span>
<span>UTFPR</span>
<span>PHP</span>
</div>

<p class="site">luizschons.com</p>

</div>
<img class="photo" src="assets/luiz.jpg" alt="Luiz Schons">
</div>

<!--
Apresentação (30 s). Engenheiro de software e Community Manager da DevParaná, onde ajudo a organizar eventos e meetups. "Muita coisa desta palestra eu aprendi organizando comunidade, não lendo livro." O cargo e a empresa estão no slide; não precisa ler em voz alta.
[SUA HISTÓRIA: uma frase sobre como você começou a participar de comunidade.]
-->

---

<!-- _class: statement -->

> Compartilhar conhecimento<br>**não é favor**. É **engenharia**.

<p class="cue">reduz risco · acelera entrega · forma gente</p>

<!--
A tese da palestra. Falar devagar. "A gente trata documentação, mentoria e tech talk como coisa 'extra', que faz quando sobra tempo. Minha tese é que é tão parte do trabalho quanto teste e observabilidade: reduz risco, acelera entrega e forma as próximas pessoas sêniores."
-->

---

## O caminho

<div class="cols5row">
<div class="card"><p class="muted small">Parte 1</p><h3>Por quê</h3></div>
<div class="card"><p class="muted small">Parte 2</p><h3>Comunidades</h3></div>
<div class="card"><p class="muted small">Parte 3</p><h3>No fluxo</h3></div>
<div class="card"><p class="muted small">Parte 4</p><h3>Pessoas</h3></div>
<div class="card"><p class="muted small">Parte 5</p><h3>Fora do time</h3></div>
</div>

<p class="cue">e, no fim, um plano de 30 dias</p>

<!--
Mapa rápido (20 s): 1) por que conhecimento parado é risco; 2) o que comunidades de tecnologia ensinam; 3) práticas que cabem no dia a dia; 4) o papel da liderança e como nivelar e medir; 5) o que comunidades de software mostram sobre aprender e crescer. No fim, um plano de 30 dias.
-->

---

<!-- _class: divider -->

<div class="kicker">Parte 1 · O problema</div>

# Conhecimento parado

<!--
Primeira parte: o custo de conhecimento que não circula.
-->

---

<!-- _class: statement -->

> "We can know more<br>than we can tell."

<p class="cue">Michael Polanyi · The Tacit Dimension (1966)</p>

<!--
Polanyi chamou isso de conhecimento TÁCITO: o que você sabe fazer, mas não está escrito em lugar nenhum. Exemplo do dia a dia: qual alerta pode ignorar de madrugada, qual tabela não pode receber migration em horário de pico, por que aquele serviço tem aquele timeout. Explicar TÁCITO x EXPLÍCITO: explícito é o que está no README; tácito é o que está na cabeça. Fonte: Michael Polanyi, *The Tacit Dimension*, 1966 (a frase está no cap. 1).
-->

---

## Onde o conhecimento mora

<div class="cols3">
<div class="card big">Na cabeça<div class="small muted">some quando<br>a pessoa sai</div></div>
<div class="card big">No chat<div class="small muted">some no scroll</div></div>
<div class="card accent big">No repositório<div class="small muted">fica, versiona, revisa</div></div>
</div>

<p class="cue">cabeça · chat · repo</p>

<!--
Três lugares. Cabeça: rápido, mas é ponto único de falha. Chat/DM: ajuda na hora, mas ninguém acha depois. Repositório/wiki/ADR: dá trabalho, mas fica, tem histórico e passa por revisão. Ponte com meu artigo "Ensinar uma vez só" (luizschons.com/pt-br/posts/loom-shared-memory-coding-agents/): hoje até os agentes de IA de cada dev aprendem sozinhos, cada um no seu chat. Analogia do artigo: a cozinha onde cada cozinheiro guarda as receitas de cabeça.
-->

---

<!-- _class: center -->

<div class="bf">
<p class="label">Bus factor</p>
<p class="big-number">1</p>
<p class="q">quantas pessoas precisam sair para o projeto travar?</p>
<p class="cue">1 = só uma pessoa sabe</p>
</div>

<!--
Explicar BUS FACTOR (ou truck factor): o número mínimo de pessoas que, se saíssem do time, travariam o projeto. Nome mórbido, ideia simples. Não precisa ser ônibus: férias, licença, promoção, outro time. Existe até pesquisa medindo isso em projetos open source populares: Avelino, Passos, Hora e Valente, "A Novel Approach for Estimating Truck Factors", ICPC 2016 (https://arxiv.org/abs/1604.06766). Não citar números do paper sem conferir; a mensagem é "isso é mensurável". Pergunta para a plateia: "qual o bus factor do serviço que vocês mais mexem?"
-->

---

## O custo invisível

<div class="cols3">
<div class="card bad big">Pergunta repetida<div class="small muted">a mesma dúvida, toda semana</div></div>
<div class="card bad big">Onboarding lento<div class="small muted">semanas descobrindo o óbvio</div></div>
<div class="card bad big">Herói cansado<div class="small muted">uma pessoa vira gargalo e não sai de férias</div></div>
</div>

<p class="cue">ninguém coloca isso no Jira</p>

<!--
Ninguém coloca isso no Jira, mas custa. O herói parece eficiente no curto prazo e vira gargalo no longo. E o herói também perde: não aprende coisa nova porque vive apagando o mesmo incêndio.
[SUA HISTÓRIA: um caso em que você foi o "fulano" ou dependeu de um.]
-->

---

<!-- _class: statement -->

> Quem ensina **aprende mais**.

<p class="cue">Nestojko et al. · Memory & Cognition (2014)</p>

<!--
Compartilhar não é só caridade para quem recebe. Num experimento, pessoas que estudaram um texto ESPERANDO ter que ensiná-lo lembraram mais e organizaram melhor a informação do que quem estudou esperando uma prova. Fonte: Nestojko, Bui, Kornell & Bjork, "Expecting to teach enhances learning and organization of knowledge in free recall of text passages", *Memory & Cognition*, 2014 (doi:10.3758/s13421-014-0416-z). Ligar com a experiência pessoal: preparar palestra/artigo é quando eu mais aprendo. Transição: "E onde eu aprendi a compartilhar? Fora do trabalho, em comunidade."
-->

---

<!-- _class: divider -->

<div class="kicker">Parte 2 · Comunidades</div>

# O que o meetup me ensinou

<!--
Lições da DevParaná que valem para qualquer time.
-->

---

## Comunidade de prática

<div class="cols3">
<div class="card big">Domínio<div class="small muted">um assunto em comum</div></div>
<div class="card big">Comunidade<div class="small muted">gente que se ajuda</div></div>
<div class="card big">Prática<div class="small muted">um repertório compartilhado</div></div>
</div>

<p class="cue">Lave & Wenger</p>

<!--
O termo "comunidade de prática" vem de Jean Lave e Etienne Wenger (*Situated Learning*, 1991) e foi desenvolvido por Wenger (*Communities of Practice*, 1998). Três elementos: um domínio (ex.: PHP, observabilidade, mobile), uma comunidade (pessoas que interagem e se ajudam) e uma prática (o jeito de fazer, as ferramentas, as histórias). Um meetup é isso. Uma guilda dentro da empresa também pode ser. Fonte de apoio: wenger-trayner.com/introduction-to-communities-of-practice/
-->

---

## O ciclo de vida de quem participa

<div class="flow tight">
<div>Assiste</div><span>→</span>
<div>Pergunta</div><span>→</span>
<div>Contribui</div><span>→</span>
<div>Palestra</div><span>→</span>
<div>Organiza</div><span>→</span>
<div class="wait">Se afasta</div>
</div>

<p class="cue">Beyond Meetups</p>

<!--
Vem da minha palestra "Beyond Meetups" (ciclo de vida de uma comunidade). Ninguém chega organizando: chega assistindo do fundão. Cada etapa precisa de um convite: "quer fazer uma lightning talk?", "me ajuda no check-in?". E se afastar é normal; a comunidade sobrevive se o conhecimento e as tarefas estão distribuídos. No time é igual: a pessoa nova assiste, pergunta, contribui, ensina, lidera.
[SUA HISTÓRIA: alguém da DevParaná que passou de plateia a palestrante, sem nome se preferir.]
-->

---

## O que comunidade ensina sobre trabalho

<div class="cols4">
<div class="card big">Convidar<div class="small muted">ninguém se oferece do nada</div></div>
<div class="card big">Distribuir<div class="small muted">evento de uma pessoa só não dura</div></div>
<div class="card big">Facilitar<div class="small muted">dar palco para outros</div></div>
<div class="card big">Cuidar<div class="small muted">conflito resolvido cedo</div></div>
</div>

<p class="cue">liderança sem cargo</p>

<!--
As mesmas habilidades de organizar comunidade servem no time: convidar pessoas a participar (a maioria não se oferece, mas aceita convite), distribuir responsabilidade (senão burnout), facilitar discussões em vez de dominar, e tratar conflito cedo, com regras claras. Comunidade é voluntária: se não for um bom lugar, as pessoas simplesmente não voltam. Isso treina muito a liderança sem cargo.
-->

---

## Guildas e chapters

<div class="cols">
<div class="card big">Chapter<div class="small muted">mesma especialidade,<br>mesmo time ou área</div></div>
<div class="card accent big">Guild<div class="small muted">interesse em comum,<br>qualquer time, voluntária</div></div>
</div>

<p class="cue">Kniberg & Ivarsson · Spotify (2012)</p>

<!--
O jeito mais conhecido de levar comunidade de prática para dentro de uma empresa. No paper "Scaling Agile @ Spotify with Tribes, Squads, Chapters & Guilds" (Henrik Kniberg e Anders Ivarsson, 2012): chapter = pessoas da mesma especialidade dentro de uma área; guild = comunidade de interesse que atravessa a empresa, aberta a quem quiser. Aviso honesto: o próprio Kniberg diz que aquilo era um retrato de um momento, não um modelo para copiar. Pegue a ideia (gente de times diferentes trocando sobre um mesmo assunto), não o organograma. Fonte: https://blog.crisp.se/wp-content/uploads/2012/11/SpotifyScaling.pdf
-->

---

<!-- _class: statement -->

> Ninguém compartilha<br>onde **errar é punido**.

<p class="cue">Amy Edmondson · segurança psicológica</p>

<!--
Explicar SEGURANÇA PSICOLÓGICA: a crença compartilhada de que o time é um lugar seguro para assumir riscos interpessoais: perguntar, admitir erro, discordar. Amy Edmondson, "Psychological Safety and Learning Behavior in Work Teams", *Administrative Science Quarterly*, 1999. O Project Aristotle, do Google, apontou segurança psicológica como o fator mais importante entre os times eficazes que estudaram (re:Work: https://rework.withgoogle.com/guides/understanding-team-effectiveness/). Sem isso, nenhuma prática da próxima parte funciona: ninguém pergunta no canal público, ninguém admite que não entendeu o código. Transição: "Com isso no lugar, como colocar aprendizado no dia a dia?"
-->

---

<!-- _class: divider -->

<div class="kicker">Parte 3 · Prática</div>

# Aprender no fluxo do trabalho

<!--
A ideia central: aprendizado contínuo não é curso uma vez por ano; é jeito de trabalhar.
-->

---

## Não é evento, é hábito

<div class="cols">
<div class="card bad big">Treinamento anual<div class="small muted">esquece em semanas</div></div>
<div class="card accent big">Pequenas trocas semanais<div class="small muted">vira cultura</div></div>
</div>

<p class="cue">já está na agenda</p>

<!--
Curso e conferência ajudam, mas o grosso do aprendizado acontece no trabalho de todo dia, se o trabalho for desenhado para isso. As próximas práticas são todas baratas e cabem no sprint. A pergunta não é "temos tempo para isso?", é "onde isso já acontece e eu não estou aproveitando?".
-->

---

<!-- _class: statement tight -->

> Code review **transfere conhecimento**,<br>não só acha bug.

<p class="cue">Bacchelli & Bird · ICSE 2013</p>

<!--
Estudo na Microsoft sobre code review moderno: os devs esperavam que review achasse defeitos, mas boa parte do valor que apareceu foi transferência de conhecimento, consciência do time sobre o código e soluções alternativas. Fonte: Alberto Bacchelli e Christian Bird, "Expectations, Outcomes, and Challenges of Modern Code Review", ICSE 2013. Dicas práticas: comentário que explica o PORQUÊ, não só "muda isso"; pedir review de alguém fora do "par de sempre"; júnior também revisa código de sênior (pergunta é contribuição).
-->

---

## Pair e mob programming

<div class="cols">
<div class="card big">Pair<div class="small muted">dois, um teclado, troca de papel</div></div>
<div class="card big">Mob / ensemble<div class="small muted">o time todo, um problema</div></div>
</div>

<p class="cue">quebra o bus factor</p>

<!--
PAIR: duas pessoas, uma digita (driver) e outra guia (navigator), trocando de papel. MOB (ou ensemble) programming: o time inteiro no mesmo problema, no mesmo computador, com rodízio de quem digita; popularizado por Woody Zuill (livro *Software Teaming*, Zuill & Meadows). Não precisa ser o tempo todo: use quando tem conhecimento concentrado (sistema legado, incidente, primeira semana de alguém). Melhor custo-benefício para quebrar bus factor.
[SUA HISTÓRIA: um pair que te ensinou algo que nenhuma doc ensinaria.]
-->

---

## Tech talks, brown bags e learning hour

<div class="cols3">
<div class="card big">Tech talk interna<div class="small muted">30 min, alguém do time</div></div>
<div class="card big">Brown bag<div class="small muted">almoço + um assunto</div></div>
<div class="card big">Learning hour<div class="small muted">1h semanal de prática</div></div>
</div>

<p class="cue">comece com lightning talks</p>

<!--
Formatos de baixo custo. Tech talk interna: alguém mostra algo que aprendeu ou construiu; grave e publique. Brown bag: sessão informal na hora do almoço (o nome vem do saquinho de papel do lanche). Learning hour: uma hora por semana de prática deliberada (kata, refatoração), formato divulgado pela Emily Bache (samman-coaching.com). Dica de comunidade: lightning talks de 5–10 min diminuem a barreira para a primeira apresentação. É assim que a gente forma palestrante no meetup.
-->

---

## Escreva a decisão, não só o código

<div class="cols4">
<div class="card big">Contexto</div>
<div class="card accent big">Decisão</div>
<div class="card big">Status</div>
<div class="card big">Consequências</div>
</div>

<p class="cue">ADR · Architecture Decision Record</p>

<!--
O código mostra O QUE foi feito; quase nunca mostra POR QUÊ. ADR é um texto curto, versionado no repositório, que registra uma decisão de arquitetura: contexto, decisão, status, consequências. Formato proposto por Michael Nygard em "Documenting Architecture Decisions" (2011): https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions. Junto com README de verdade e runbooks, é o que transforma conhecimento tácito em explícito. Regra prática: se você explicou a mesma coisa duas vezes no chat, vira doc.
-->

---

## Postmortem sem culpados

<div class="flow nowrap">
<div>Incidente</div><span>→</span>
<div>Linha do tempo</div><span>→</span>
<div>Causas</div><span>→</span>
<div>Ações</div><span>→</span>
<div class="hl">compartilhar</div>
</div>

<p class="cue">blameless · a aula mais cara</p>

<!--
Incidente é a aula mais cara que a empresa paga; não desperdice. Postmortem "blameless" (sem culpados): foca em como o sistema e o processo permitiram o erro, não em quem errou. Prática descrita no livro *Site Reliability Engineering* do Google, cap. "Postmortem Culture: Learning from Failure" (sre.google/sre-book/postmortem-culture/). Ligar com segurança psicológica: se tem culpado, as pessoas escondem informação. E publicar o postmortem para outros times, não só arquivar.
-->

---

## Menu de práticas

<div class="cols3">
<div class="card good"><h3>Custo baixo</h3><ul class="tight"><li>review explicativo</li><li>doc após dúvida repetida</li><li>lightning talk</li></ul></div>
<div class="card accent"><h3>Custo médio</h3><ul class="tight"><li>pair semanal</li><li>learning hour</li><li>ADRs</li></ul></div>
<div class="card warn"><h3>Custo alto</h3><ul class="tight"><li>guilda</li><li>mob</li><li>mentoria</li></ul></div>
</div>

<p class="cue">comece por uma de custo baixo</p>

<!--
Resumo da parte 3 como cardápio. Ninguém precisa fazer tudo. Escolha uma do custo baixo para começar amanhã. Transição: "Até aqui falei de práticas. Mas quem garante que elas aconteçam? Liderança."
-->

---

<!-- _class: divider -->

<div class="kicker">Parte 4 · Pessoas</div>

# Liderar é multiplicar

<!--
Gestão de pessoas e nivelamento técnico. Vale para gestores e para quem lidera sem cargo.
-->

---

## Do herói ao multiplicador

<div class="cols">
<div class="card bad big">Herói<div class="small muted">resolve tudo sozinho</div></div>
<div class="card accent big">Multiplicador<div class="small muted">faz o time resolver</div></div>
</div>

<p class="cue">o que é reconhecido é o que acontece</p>

<!--
O sênior herói é recompensado por apagar incêndio. O sênior multiplicador é medido por quanto o time consegue fazer sem ele. Para gestão: reconheça e dê tempo explícito para mentoria, docs e talks; se só "entrega de feature" conta na avaliação, ninguém vai compartilhar. O que é medido e reconhecido é o que acontece.
-->

---

<!-- _class: statement -->

> Nivelar é **subir o piso**,<br>não cortar o teto.

<p class="cue">perfil T</p>

<!--
Medo comum: "nivelamento técnico" soar como deixar todo mundo igual, ou puxar os sêniores para baixo. Não é isso. É garantir um mínimo comum (todo mundo sabe fazer deploy, ler o dashboard, atender o plantão, entender a arquitetura geral) e deixar cada pessoa se aprofundar onde quiser (perfil "T": base larga, uma área profunda).
-->

---

## Cada pessoa num estágio

<div class="flow nowrap">
<div>Novato</div><span>→</span>
<div>Iniciante avançado</div><span>→</span>
<div>Competente</div><span>→</span>
<div>Proficiente</div><span>→</span>
<div>Especialista</div>
</div>

<p class="cue">modelo Dreyfus</p>

<!--
Modelo Dreyfus de aquisição de habilidades (Stuart e Hubert Dreyfus, 1980). Novato precisa de regras e passo a passo; especialista age por intuição e se irrita com regra demais. Implicação prática: a mesma forma de ensinar não serve para todo mundo. Para quem está chegando: checklist, runbook, exemplo. Para quem é avançado: problema aberto, discussão de trade-off. E o especialista nem sempre sabe explicar (volta o Polanyi), por isso pair ajuda mais do que "escreve aí como você faz".
-->

---

## Mapa de habilidades

<p class="table-cap">Exemplo fictício · 0 = não sei → 3 = consigo ensinar</p>

<table>
<thead>
<tr><th></th><th>Deploy</th><th>Plantão</th><th>Banco</th><th>Serviço X</th></tr>
</thead>
<tbody>
<tr><td>Ana</td><td class="ok">3</td><td>2</td><td>1</td><td class="ok">3</td></tr>
<tr><td>Bruno</td><td>2</td><td class="ok">3</td><td>2</td><td class="risk">0</td></tr>
<tr><td>Carla</td><td>1</td><td>1</td><td class="ok">3</td><td>1</td></tr>
<tr><td>Diego</td><td>2</td><td class="risk">0</td><td>1</td><td class="risk">0</td></tr>
</tbody>
</table>

<p class="cue">coluna com um só "3" = risco</p>

<!--
Ferramenta simples para enxergar bus factor: uma tabela com os temas importantes do time nas colunas e as pessoas nas linhas, cada um se autoavalia de 0 (não sei) a 3 (consigo ensinar). Coluna com só um "3" = risco. Não é avaliação de desempenho; é mapa para decidir quem pareia com quem. Revisar a cada trimestre. (Exemplo no slide com dados fictícios, deixar claro que são fictícios.)
-->

---

## Onboarding buddy e rodízio de ownership

<div class="cols">
<div class="card big">Buddy<div class="small muted">uma pessoa de referência nas primeiras semanas</div></div>
<div class="card big">Rodízio<div class="small muted">quem sempre mexe, agora revisa; quem nunca mexe, agora faz</div></div>
</div>

<p class="cue">tempo até o 1º PR</p>

<!--
BUDDY: alguém (não o gestor) que é a referência de quem chegou para as perguntas "bobas". Uma boa métrica de onboarding: tempo até o primeiro PR em produção. A pessoa nova também é ótima para achar doc desatualizada: peça que ela corrija o que não funcionou. RODÍZIO DE OWNERSHIP: alternar quem cuida de cada parte (plantão, releases, um serviço). Quem sempre faz passa a revisar; quem nunca fez passa a fazer, com apoio. Dá frio na barriga e é exatamente por isso que funciona.
-->

---

## Mentoria e trilha de carreira

<div class="cols3">
<div class="card big">Mentoria<div class="small muted">conversa recorrente, objetivo claro</div></div>
<div class="card big">Trilha<div class="small muted">o que se espera em cada nível</div></div>
<div class="card accent big">Palco<div class="small muted">oportunidade de ensinar</div></div>
</div>

<p class="cue">compartilhar é senioridade</p>

<!--
Mentoria funciona melhor com cadência (ex.: quinzenal) e um objetivo concreto. Trilha de carreira (career ladder): deixe explícito que compartilhar conhecimento é critério de senioridade. Muitas trilhas públicas de empresas de tecnologia incluem mentoria e impacto além do próprio time (exemplos públicos em progression.fyi). E dê palco: convidar alguém para apresentar a próxima tech talk é mentoria também.
[SUA HISTÓRIA: alguém que te deu palco pela primeira vez.]
-->

---

## Como saber se está funcionando

<div class="cols4">
<div class="card big">Bus factor<div class="small muted">por serviço</div></div>
<div class="card big">1º PR<div class="small muted">de quem chega</div></div>
<div class="card big">Rodízio no plantão<div class="small muted">quantos conseguem atender</div></div>
<div class="card big">Mapa de habilidades<div class="small muted">colunas com mais de um "3"</div></div>
</div>

<p class="cue">o time contra ele mesmo</p>

<!--
Medir nivelamento sem burocracia. Sinais objetivos: bus factor por serviço subindo; tempo até o primeiro PR de quem chega caindo; mais gente apta a atender plantão ou fazer release; mapa de habilidades com menos colunas de uma pessoa só. Sinais qualitativos: mais perguntas em canal público, mais gente diferente revisando PRs, mais gente apresentando. Cuidado com métrica de vaidade: "número de docs escritas" sem ninguém ler não diz nada. Não comparar pessoas com isso; comparar o time com ele mesmo ao longo do tempo.
-->

---

<!-- _class: divider -->

<div class="kicker">Parte 5 · Em comunidade</div>

# Aprender fora do time

<!--
Uma parte curta, de reflexão. Não é convite para entrar em nada; é olhar para o que comunidades de software mostram sobre aprender e crescer.
Transição de saída da Parte 4: "Até aqui foi dentro do time. Mas boa parte do que a gente sabe veio de fora dele."
-->

---

## Onde a troca acontece

<div class="cols4">
<div class="card big">Aprender em público<div class="small muted">dúvida vira resposta para muitos</div></div>
<div class="card big">Meetups e eventos<div class="small muted">gente de lugares diferentes</div></div>
<div class="card big">Open source<div class="small muted">código e decisões à vista</div></div>
<div class="card big">Ajuda mútua<div class="small muted">fóruns, issues, conversas</div></div>
</div>

<p class="cue">o que já está aberto</p>

<!--
Quatro lugares onde a troca acontece fora do time.
- Aprender em público: quando alguém escreve o que aprendeu, ou faz a pergunta em público, a resposta serve para quem vier depois. É o mesmo princípio do "doc após pergunta repetida", só que numa escala maior.
- Meetups e eventos: contato com quem resolve problemas parecidos em contextos diferentes. Muitas vezes a conversa no intervalo ensina tanto quanto a palestra.
- Open source: dá para ler código real, ver como as decisões são discutidas em issues e pull requests e como as pessoas revisam o trabalho umas das outras.
- Ajuda mútua: fóruns, issues, grupos. Muita gente aprendeu porque um desconhecido parou para responder.
Tom: constatação, não convite. Cada um escolhe se e como participa.
-->

---

<!-- _class: statement -->

> Quase tudo que a gente usa foi **alguém explicando** para alguém.

<p class="cue">docs · respostas · código aberto</p>

<!--
Uma reflexão: a linguagem, o framework, a biblioteca, a resposta que destravou aquele bug... quase sempre chegou até nós porque alguém, em algum lugar, se deu ao trabalho de explicar, documentar ou abrir o código.
Não é sobre retribuir por obrigação. É perceber que o conhecimento da nossa área circula assim, e que o time é uma versão pequena da mesma coisa.
-->

---

## Crescer ensinando

<div class="flow">
<div>Pergunta</div><span>→</span>
<div>Aprende</div><span>→</span>
<div>Ajuda alguém</div><span>→</span>
<div class="hl">Entende melhor</div>
</div>

<p class="cue">o ciclo volta para o time</p>

<!--
O ciclo de quem cresce em comunidade: pergunta, aprende, ajuda alguém, e ao explicar entende melhor (volta a ideia da Parte 1: quem ensina aprende mais).
E o que se aprende fora volta para dentro: uma prática vista num evento, uma solução lida num projeto aberto, um jeito de revisar código.
Fechar a parte sem pedido nenhum: "Cada um decide o quanto participa. Mas vale perceber que o crescimento quase nunca é solitário."
[SUA HISTÓRIA: opcional, um momento em que uma comunidade te ajudou ou em que ensinar te fez entender algo.]
-->

---

## Anti-padrões

<div class="cols3">
<div class="card bad big">"Tá no Confluence"<div class="small muted">doc que ninguém acha</div></div>
<div class="card bad big">Guilda zumbi<div class="small muted">reunião sem dono</div></div>
<div class="card bad big">Talk obrigatória<div class="small muted">presença sem interesse</div></div>
</div>

<p class="cue">melhor pequeno e vivo</p>

<!--
Três jeitos de matar a iniciativa: documentação sem dono que envelhece e ninguém encontra; guilda/comunidade sem pessoa responsável e sem pauta (na comunidade aprendi: todo encontro precisa de um dono); e obrigar presença, que transforma troca em burocracia. Melhor pequeno e vivo do que grande e morto.
-->

---

## Plano de 30 dias

<ul class="weeks">
<li><b>Semana 1</b> mapa de habilidades do time</li>
<li><b>Semana 2</b> um pair na coluna de risco</li>
<li><b>Semana 3</b> uma pergunta repetida vira doc ou ADR</li>
<li><b>Semana 4</b> uma lightning talk de quem nunca apresentou</li>
</ul>

<p class="cue">uma ação por semana</p>

<!--
Algo concreto para segunda-feira. Quatro semanas, uma ação por semana, todas de custo baixo. No fim do mês, olhar o mapa de novo.
-->

---

<!-- _class: statement xtight -->

> O conhecimento que você guarda **some com você**.<br>O que você compartilha **fica com o time**.

<p class="cue">o fulano também tira férias</p>

<!--
Pausa. Ligar com o gancho: "Lembram do 'só fulano sabe'? O objetivo não é que o fulano saiba menos. É que ele possa tirar férias. E que a próxima pessoa que chegar vire o próximo fulano mais rápido, e ensine também."
-->

---

<p class="kicker-dark">Para levar</p>

# Escolha uma prática<br>e comece esta semana

<p class="site">luizschons.com</p>

<p class="cue">uma só</p>

<!--
Pedido concreto: cada pessoa escolhe UMA prática do menu (slide 25) e faz nesta semana. Convite: "Se quiser começar a palestrar, comece num meetup; a DevParaná e as comunidades da sua cidade adoram primeira palestra."
-->

---

<!-- _paginate: false -->
<!-- _footer: '' -->

<div class="qr-slide">
<div>

<p class="kicker-dark">Obrigado!</p>

# Perguntas?

<div class="contacts">
<div><span class="contact-label">Site</span><span class="contact-value">luizschons.com</span></div>
<div><span class="contact-label">LinkedIn</span><span class="contact-value">linkedin.com/in/luiz-schons</span></div>
<div><span class="contact-label">GitHub</span><span class="contact-value">github.com/sschonss</span></div>
</div>

</div>
<figure class="qr">
<div class="ph-grey">QR de feedback<span class="small">em breve</span></div>
<figcaption>Deixe seu feedback</figcaption>
</figure>
</div>

<!--
Deixar na tela durante as perguntas. Pergunta para puxar conversa se ninguém começar: "Qual é o 'só fulano sabe' do time de vocês?"

TODO (antes do evento): o QR de feedback ainda é placeholder. Quando houver ids:
1. Gerar o QR para https://luizschons.com/pt-br/feedback/?t=<TALK_ID>&e=<EVENT_ID>
2. Trocar o <div class="ph-grey"> por <img src="assets/qr-feedback.svg" alt="QR code para o formulário de feedback">.
-->
