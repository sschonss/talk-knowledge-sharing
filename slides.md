---
marp: true
theme: aifa
paginate: true
lang: pt-BR
title: Conhecimento Compartilhado
description: Por que ninguém aprende sozinho. Compartilhar conhecimento entre times é trabalho de engenharia.
author: Luiz Schons
footer: 'Conhecimento Compartilhado · luizschons.com'
---

<!-- _class: cover -->

<!-- _paginate: false -->
<!-- _footer: '' -->

# Conhecimento Compartilhado

por que ninguém aprende sozinho

<p class="cue" style="font-size:34px;margin-top:18px">conhecimento entre times</p>

<br>

**Luiz Schons**

<!--
Duração alvo ~35 min, só slides. O fio da palestra: conhecimento que circula ENTRE TIMES de uma mesma tribo (um grupo de times que trabalham perto). Começar direto pela pergunta do próximo slide; a apresentação pessoal vem logo depois.
-->

---

<!-- _class: statement -->

> Quantas vezes <strong>dois times</strong><br>resolveram <strong>o mesmo problema</strong>?

<p class="cue">levanta a mão</p>

<!--
Gancho (1 min). Pedir mão levantada: "Quem já descobriu, depois de resolver algo, que outro time já tinha resolvido a mesma coisa?" Pausa. "E quem já viu um incidente acontecer num time e, meses depois, o mesmo incidente em outro?" Os dois doem: retrabalho de um lado, aprendizado perdido do outro. Transição: "Hoje é sobre o conhecimento que fica preso dentro de um time. Mas antes, quem sou eu."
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
Apresentação (30 s). Engenheiro de software, trabalho numa tribo com vários times, e sou Community Manager da DevParaná, onde ajudo a organizar eventos e meetups. "Esta palestra vem do que eu vejo no dia a dia entre times e do que aprendi organizando comunidade." O cargo e a empresa estão no slide; não precisa ler em voz alta.
[SUA HISTÓRIA: uma frase sobre como você percebeu que os times da sua tribo precisavam trocar mais.]
-->

---

<!-- _class: statement -->

> Compartilhar entre times<br><strong>não é favor</strong>.<br>É <strong>engenharia</strong>.

<p class="cue">menos retrabalho · incidentes que não se repetem · padrões em comum</p>

<!--
A tese. Falar devagar. "A gente trata apresentar uma solução para outro time, escrever um postmortem para a tribo ou combinar um padrão como coisa extra, que faz quando sobra tempo. Minha tese é que isso é tão parte do trabalho quanto teste e observabilidade: evita resolver a mesma coisa duas vezes, evita repetir incidente e deixa a tribo andar junto."
-->

---

## O caminho

<div class="cols5row">
<div class="card"><p class="muted small">Parte 1</p><h3>Por quê</h3></div>
<div class="card"><p class="muted small">Parte 2</p><h3>Comunidades</h3></div>
<div class="card"><p class="muted small">Parte 3</p><h3>Entre times</h3></div>
<div class="card"><p class="muted small">Parte 4</p><h3>Padronizar</h3></div>
<div class="card"><p class="muted small">Parte 5</p><h3>Fora da tribo</h3></div>
</div>

<p class="cue">e, no fim, uma prática para começar</p>

<!--
Mapa rápido (20 s): 1) por que conhecimento preso num time custa caro; 2) o que comunidades ensinam sobre trocar; 3) práticas para aprender entre times: incidentes, soluções comparadas, decisões escritas; 4) padronizar juntos, sem engessar; 5) uma reflexão sobre comunidades fora da tribo. No fim, uma prática para começar esta semana.
-->

---

<!-- _class: divider -->

<div class="kicker">Parte 1 · O problema</div>

# Conhecimento preso<br>num time

<!--
Primeira parte: o custo do conhecimento que não sai de dentro de um time.
-->

---

<!-- _class: statement tight -->

> "The only way to find out how to do something was to <strong>ask your colleague</strong>."

<p class="cue">Golden Paths · Spotify Engineering · 2020</p>

<!--
A Spotify conta que, com muitos times autônomos, cada um fazendo do seu jeito, o único jeito de descobrir como fazer algo era perguntar para um colega. Eles chamaram isso, com humor, de "rumour-driven development" (desenvolvimento movido a boato) e viram que isso não escalava. É o retrato do conhecimento que mora dentro dos times: funciona enquanto você conhece a pessoa certa. Traduzir a frase em voz alta: "o único jeito de descobrir como fazer algo era perguntar para um colega". Fonte: "How We Use Golden Paths to Solve Fragmentation in Our Software Ecosystem", Spotify Engineering, 2020. https://engineering.atspotify.com/2020/08/how-we-use-golden-paths-to-solve-fragmentation-in-our-software-ecosystem
-->

---

## Onde o conhecimento mora

<div class="cols3">
<div class="card big">Na cabeça do time<div class="small muted">some quando o time muda</div></div>
<div class="card big">No chat do time<div class="small muted">ninguém de fora acha</div></div>
<div class="card accent big">Num lugar da tribo<div class="small muted">qualquer time encontra</div></div>
</div>

<p class="cue">time · chat · tribo</p>

<!--
Três lugares. Na cabeça do time: rápido, mas se o time muda de pessoas ou de foco, vai junto. No chat do time: ajuda na hora, mas quem é de outro time nem sabe que a conversa existiu. Num lugar da tribo (repositório, wiki, ADRs, uma base de conhecimento comum): dá trabalho, mas fica, tem histórico e qualquer time encontra. Ponte com meu artigo "Ensinar uma vez só" (luizschons.com/pt-br/posts/loom-shared-memory-coding-agents/): a cozinha onde cada cozinheiro guarda as receitas de cabeça.
-->

---

<!-- _class: statement -->

> Um time resolveu.<br><strong>Os outros sabem?</strong>

<p class="cue">uma solução que mora num time só</p>

<!--
Ideia simples: quando uma solução, um aprendizado ou um jeito de fazer mora num time só, a tribo inteira depende daquele time, ou resolve tudo de novo. Não é culpa de ninguém: cada time está ocupado com as suas entregas. Pergunta para a plateia: "Qual foi a última coisa que o seu time resolveu que outro time também poderia usar? Eles sabem?"
-->

---

## O custo invisível

<div class="cols3">
<div class="card bad big">Resolvido duas vezes<div class="small muted">cada time do seu jeito</div></div>
<div class="card bad big">Incidente repetido<div class="small muted">o mesmo erro, outro time</div></div>
<div class="card bad big">Time-gargalo<div class="small muted">todos dependem de um time</div></div>
</div>

<p class="cue">ninguém coloca isso no Jira</p>

<!--
Ninguém coloca isso no Jira, mas custa. Resolvido duas vezes: dois times gastam semanas na mesma coisa e terminam com duas soluções para manter. Incidente repetido: o aprendizado de um postmortem ficou no time que sofreu. Time-gargalo: um time vira "o time que sabe" e passa o dia respondendo os outros, sem tempo para o próprio trabalho.
[SUA HISTÓRIA: um caso em que você descobriu que outro time já tinha resolvido o mesmo problema, ou um incidente que se repetiu em outro time.]
-->

---

<!-- _class: statement -->

> Quem ensina <strong>aprende mais</strong>.

<p class="cue">Learn In Public · swyx.io · 2018</p>

<!--
Compartilhar não é só caridade para o outro time. No texto "Learn In Public", muito citado entre devs, swyx defende aprender em público (escrever, apresentar, resumir o que aprendeu) e lembra que ensinar é o melhor jeito de aprender. Na prática: o time que prepara uma apresentação sobre como resolveu algo entende melhor a própria solução, e às vezes acha o que melhorar. Fonte: "Learn In Public", swyx.io, 2018. https://www.swyx.io/learn-in-public Transição: "E onde eu aprendi a compartilhar? Fora do trabalho, em comunidade."
-->

---

<!-- _class: divider -->

<div class="kicker">Parte 2 · Comunidades</div>

# O que o meetup me ensinou

<!--
Lições de organizar comunidade que valem para times de uma tribo.
-->

---

## Comunidade de prática

<div class="cols3">
<div class="card big">Domínio<div class="small muted">um assunto em comum</div></div>
<div class="card big">Comunidade<div class="small muted">gente que se ajuda</div></div>
<div class="card big">Prática<div class="small muted">um jeito de fazer em comum</div></div>
</div>

<p class="cue">Communities of Practice · Esri Engineering · 2026</p>

<!--
Comunidade de prática, em palavras simples: gente com um assunto em comum (domínio), que se ajuda (comunidade) e que compartilha um jeito de fazer (prática). Um meetup é isso; um grupo de pessoas de times diferentes da tribo também. A Esri conta no seu blog de engenharia que times espalhados "resolviam os mesmos desafios isolados" e recriavam soluções parecidas; comunidades de prática entre times, com encontros mensais, canal e wiki, mudaram isso. Fonte: "How Esri's Technical Communities of Practice Scale Craft and Connection", Esri Software Engineering Blog, 2026. https://www.esri.com/en-us/software-engineering/blog/articles/technical-communities-of-practice
-->

---

## O ciclo de quem participa

<div class="flow nowrap">
<div>Assiste</div><span>→</span>
<div>Pergunta</div><span>→</span>
<div>Contribui</div><span>→</span>
<div>Apresenta</div><span>→</span>
<div>Organiza</div>
</div>

<p class="cue">cada etapa precisa de um convite</p>

<!--
Em comunidade, ninguém chega organizando: chega assistindo. Cada etapa precisa de um convite: "quer apresentar cinco minutos?", "me ajuda a organizar?". Entre times é igual: um time novo na tribo primeiro assiste, depois pergunta, depois contribui, e um dia é ele que mostra para os outros como resolveu algo.
[SUA HISTÓRIA: alguém que passou de plateia a palestrante, ou um time que passou de ouvir a apresentar, sem nomes se preferir.]
-->

---

## O que comunidade ensina

<div class="cols4">
<div class="card big">Convidar<div class="small muted">ninguém se oferece do nada</div></div>
<div class="card big">Distribuir<div class="small muted">não depender de um só</div></div>
<div class="card big">Facilitar<div class="small muted">dar palco para outros</div></div>
<div class="card big">Cuidar<div class="small muted">resolver conflito cedo</div></div>
</div>

<p class="cue">vale para times também</p>

<!--
As habilidades de organizar comunidade servem entre times: convidar outros times a participar (a maioria não se oferece, mas aceita convite), distribuir responsabilidade para não depender de um time só, facilitar a conversa em vez de dominar, e tratar conflito cedo (por exemplo, quando dois times defendem soluções diferentes). Comunidade é voluntária: se não for um bom lugar, as pessoas não voltam.
-->

---

## Guildas e chapters

<div class="cols">
<div class="card big">Chapter<div class="small muted">mesma especialidade,<br>times diferentes da tribo</div></div>
<div class="card accent big">Guild<div class="small muted">interesse em comum,<br>aberta a qualquer time</div></div>
</div>

<p class="cue">The Spotify model · Atlassian</p>

<!--
O jeito mais conhecido de criar ponte entre times. O guia da Atlassian sobre o "modelo Spotify" explica: times (squads) se agrupam em tribos; o chapter reúne pessoas da mesma especialidade espalhadas pelos times e ajuda a manter padrões de engenharia; a guild é uma comunidade de interesse aberta a quem quiser, para trocar conhecimento. É onde nascem padrões em comum. O próprio guia recomenda adaptar o modelo, não copiar: pegue a ideia, não o organograma. Fonte: "The Spotify model", Atlassian. https://www.atlassian.com/agile/agile-at-scale/spotify
-->

---

<!-- _class: statement -->

> Nenhum time compartilha<br>onde <strong>errar é punido</strong>.

<p class="cue">Psychological safety · Atlassian · 2024</p>

<!--
SEGURANÇA PSICOLÓGICA, em palavras simples: sentir que dá para perguntar, pedir ajuda, admitir erro e dar más notícias sem medo de julgamento. O artigo da Atlassian explica o conceito de forma direta e lista esses comportamentos. Entre times, isso pesa ainda mais: nenhum time vai abrir um incidente para a tribo se o resultado for virar o "time que errou". Fonte: "What does psychological safety mean, anyway?", Atlassian, 2024. https://www.atlassian.com/blog/teamwork/what-does-psychological-safety-mean-anyway Transição: "Com isso no lugar, como fazer o conhecimento circular entre times?"
-->

---

<!-- _class: divider -->

<div class="kicker">Parte 3 · Prática</div>

# Aprender entre times

<!--
A ideia central: o conhecimento circula entre times quando isso faz parte do trabalho, não quando sobra tempo.
-->

---

## Não é evento, é hábito

<div class="cols">
<div class="card bad big">Apresentação anual<div class="small muted">esquece em semanas</div></div>
<div class="card accent big">Trocas pequenas e frequentes<div class="small muted">vira cultura da tribo</div></div>
</div>

<p class="cue">já está na agenda</p>

<!--
Um grande evento por ano ajuda, mas o que muda a tribo são trocas pequenas e frequentes, encaixadas no trabalho. As próximas práticas são baratas e cabem no sprint. A pergunta não é "temos tempo para isso?", é "onde os times já se encontram e a gente não aproveita?".
-->

---

<!-- _class: statement tight -->

> Code review <strong>transfere conhecimento</strong>,<br>não só acha bug.

<p class="cue">Code review guide · Google Engineering Practices</p>

<!--
O guia público de code review do Google diz que o review tem uma função importante de ensinar algo novo sobre uma linguagem, um framework ou princípios de design. Ou seja: review não é só caçar bug. Entre times: em mudanças que afetam outros times (uma biblioteca comum, um contrato de API), peça review de alguém do outro time. E escreva o porquê no comentário, não só "muda isso". Fonte: "The Standard of Code Review", Google Engineering Practices. https://google.github.io/eng-practices/review/reviewer/standard.html
-->

---

## Trabalhar junto com outro time

<div class="cols">
<div class="card big">Em dupla<div class="small muted">uma pessoa de cada time,<br>um problema</div></div>
<div class="card big">Todos juntos<div class="small muted">os times envolvidos,<br>uma sessão</div></div>
</div>

<p class="cue">On Pair Programming · martinfowler.com · 2020</p>

<!--
Em dupla (pair programming): duas pessoas no mesmo problema, uma digita e outra guia, trocando de papel. Aqui, uma de cada time. O artigo "On Pair Programming" (Birgitta Böckeler e Nina Siessegger, no site do Martin Fowler) lista o compartilhamento de conhecimento como benefício e diz que trocar os pares ajuda a evitar silos de conhecimento. Todos juntos (às vezes chamado de mob programming): as pessoas dos times envolvidos resolvendo o mesmo problema numa sessão, com rodízio de quem digita. Use quando um time precisa aprender algo que outro domina, numa integração entre os dois ou depois de um incidente que envolveu ambos. Fonte: https://martinfowler.com/articles/on-pair-programming.html
-->

---

## Um time mostra para os outros

<div class="cols3">
<div class="card big">Apresentação curta<div class="small muted">15 min: como resolvemos</div></div>
<div class="card big">Almoço com tema<div class="small muted">informal, um assunto</div></div>
<div class="card big">Hora de prática<div class="small muted">times praticando juntos</div></div>
</div>

<p class="cue">comece pequeno</p>

<!--
Formatos de baixo custo. Apresentação curta: um time mostra como resolveu um problema, o que tentou e o que não funcionou; grave e deixe num lugar da tribo. Almoço com tema: conversa informal na hora do almoço sobre um assunto. Hora de prática: uma hora para praticar algo juntos. Dica de comunidade: apresentações de 5 a 10 minutos baixam a barreira para quem nunca apresentou.
[SUA HISTÓRIA: a primeira vez que um time mostrou para outro como resolveu algo e isso evitou retrabalho.]
-->

---

## Mesmo problema, soluções diferentes

<div class="cols3">
<div class="card big">Time A<div class="small muted">resolveu de um jeito</div></div>
<div class="card big">Time B<div class="small muted">resolveu de outro</div></div>
<div class="card accent big">Juntos<div class="small muted">comparam e escolhem<br>o melhor caminho</div></div>
</div>

<p class="cue">comparar sem competir</p>

<!--
Acontece em toda tribo: dois times resolvem o mesmo problema de jeitos diferentes, sem saber um do outro. Em vez de discutir quem está certo, coloque as soluções lado a lado: o que cada uma resolve bem, o que custa manter, em que contexto cada uma faz sentido. Às vezes uma vira o padrão; às vezes as duas fazem sentido em contextos diferentes, e isso também é um aprendizado que vale escrever. O objetivo é o melhor caminho para a tribo, não vencer a discussão.
-->

---

## Escreva a decisão, não só o código

<div class="cols4">
<div class="card big">Contexto</div>
<div class="card accent big">Decisão</div>
<div class="card big">Status</div>
<div class="card big">Consequências</div>
</div>

<p class="cue">Architecture Decision Record · martinfowler.com · 2026</p>

<!--
O código mostra O QUE foi feito; quase nunca mostra POR QUÊ. Um ADR (Architecture Decision Record, ou registro de decisão) é um texto curto com a decisão, o contexto e as consequências. Martin Fowler resume os dois ganhos: registra decisões para que, meses ou anos depois, as pessoas entendam por que o sistema é como é, e o próprio ato de escrever ajuda a clarear o pensamento do grupo. Entre times, é o que permite que outro time entenda por que vocês escolheram aquele caminho, e reaproveite ou discorde com argumento. Regra prática: se você explicou a mesma decisão duas vezes para outros times, vira registro. Fonte: "Architecture Decision Record", martinfowler.com, 2026. https://martinfowler.com/bliki/ArchitectureDecisionRecord.html Modelos: https://adr.github.io/
-->

---

## Incidente compartilhado

<div class="flow nowrap">
<div>Incidente</div><span>→</span>
<div>Linha do tempo</div><span>→</span>
<div>Causas</div><span>→</span>
<div>Ações</div><span>→</span>
<div class="hl">Outros times</div>
</div>

<p class="cue">Postmortem Culture · Google SRE Book · sre.google</p>

<!--
Incidente é a aula mais cara que a empresa paga; não desperdice dentro de um time só. O postmortem (a análise depois do incidente) "sem culpados" olha para como o sistema e o processo permitiram o erro, não para quem errou. O capítulo "Postmortem Culture: Learning from Failure", do livro de SRE do Google (aberto em sre.google), explica isso e trata o postmortem como chance de deixar a empresa toda mais resiliente, não só o time. https://sre.google/sre-book/postmortem-culture/ O passo que mais falta é o último: levar o aprendizado para os outros times, que muitas vezes têm o mesmo risco e ainda não sabem.
[SUA HISTÓRIA: um incidente em que o aprendizado de um time ajudou outro, ou poderia ter ajudado.]
-->

---

## Menu de práticas

<div class="cols3">
<div class="card good"><h3>Custo baixo</h3><ul class="tight"><li>review de outro time</li><li>doc da dúvida comum</li><li>apresentação curta</li></ul></div>
<div class="card accent"><h3>Custo médio</h3><ul class="tight"><li>dupla entre times</li><li>incidente para a tribo</li><li>ADRs</li></ul></div>
<div class="card warn"><h3>Custo alto</h3><ul class="tight"><li>guilda</li><li>padrões da tribo</li><li>base de conhecimento</li></ul></div>
</div>

<p class="cue">comece por uma de custo baixo</p>

<!--
Resumo da parte 3 como cardápio. Ninguém precisa fazer tudo. Escolha uma de custo baixo para começar amanhã. Transição: "Até aqui foram práticas de troca. O próximo passo é combinar coisas juntos: padronizar."
-->

---

<!-- _class: divider -->

<div class="kicker">Parte 4 · Juntos</div>

# Padronizar juntos

<!--
Como os times combinam padrões e se ajudam, sem que um time decida pelos outros.
-->

---

## Do time herói ao time multiplicador

<div class="cols">
<div class="card bad big">Time herói<div class="small muted">resolve tudo sozinho</div></div>
<div class="card accent big">Time multiplicador<div class="small muted">ajuda os outros a resolver</div></div>
</div>

<p class="cue">o que é reconhecido é o que acontece</p>

<!--
O time herói é reconhecido por apagar incêndio, inclusive dos outros. O time multiplicador é medido por quanto os outros times conseguem fazer sem depender dele: documenta, apresenta, ajuda a padronizar. Para lideranças: reconheça e dê tempo explícito para isso; se só "entrega do próprio time" conta, nenhum time vai parar para ajudar o outro.
-->

---

<!-- _class: statement -->

> Padronizar é <strong>subir o piso</strong>,<br>não cortar o teto.

<p class="cue">um mínimo comum</p>

<!--
Medo comum: padronizar soar como engessar, ou um time impondo o seu jeito aos outros. Não é isso. É combinar um mínimo comum entre os times (como fazer deploy, como monitorar, como responder a incidente) e deixar cada time livre para ir além onde fizer sentido. E o padrão nasce da comparação entre times, não de cima para baixo.
-->

---

## O que vale padronizar

<div class="cols4">
<div class="card big">Deploy<div class="small muted">o mesmo caminho</div></div>
<div class="card big">Monitoramento<div class="small muted">os mesmos sinais</div></div>
<div class="card big">Incidentes<div class="small muted">a mesma resposta</div></div>
<div class="card big">Decisões<div class="small muted">o mesmo registro</div></div>
</div>

<p class="cue">Golden Paths · Spotify Engineering · 2020</p>

<!--
Exemplos de onde um padrão entre times costuma ajudar: o caminho de deploy, o que se monitora e como, como responder a um incidente e como registrar decisões. Quando isso é igual, uma pessoa de um time consegue ajudar outro time sem reaprender tudo. O resto (bibliotecas internas, estilo, ferramentas do dia a dia) pode variar. A Spotify conta que resolveu a fragmentação entre times criando "golden paths": um caminho recomendado e bem documentado para as tarefas mais comuns, que os times podem seguir sem ser obrigados. Fonte: https://engineering.atspotify.com/2020/08/how-we-use-golden-paths-to-solve-fragmentation-in-our-software-ecosystem A pergunta para decidir: "se isso for diferente em cada time, quem paga o custo?"
-->

---

## Mapa de conhecimento da tribo

<p class="table-cap">Exemplo fictício · 0 = não sabemos → 3 = podemos ensinar</p>

<table>
<thead>
<tr><th></th><th>Deploy</th><th>Incidentes</th><th>Banco</th><th>Serviço X</th></tr>
</thead>
<tbody>
<tr><td>Time A</td><td class="ok">3</td><td>2</td><td>1</td><td class="ok">3</td></tr>
<tr><td>Time B</td><td>2</td><td class="ok">3</td><td>2</td><td class="risk">0</td></tr>
<tr><td>Time C</td><td>1</td><td>1</td><td class="ok">3</td><td>1</td></tr>
<tr><td>Time D</td><td>2</td><td class="risk">0</td><td>1</td><td class="risk">0</td></tr>
</tbody>
</table>

<p class="cue">coluna com um só "3" = só um time sabe</p>

<!--
Ferramenta simples: os temas importantes da tribo nas colunas e os times nas linhas; cada time se autoavalia de 0 (não sabemos) a 3 (podemos ensinar outros times). Coluna com um só "3" = um tema que mora num time só. Não é avaliação; é um mapa para decidir quem apresenta para quem e onde fazer dupla entre times. Revisar a cada trimestre. Os dados do slide são fictícios; deixar isso claro.
-->

---

## Visitar outro time

<div class="cols">
<div class="card big">Padrinho de outro time<div class="small muted">referência nas primeiras semanas</div></div>
<div class="card big">Rodízio<div class="small muted">alguém passa um tempo<br>em outro time</div></div>
</div>

<p class="cue">ver de perto como o outro faz</p>

<!--
Padrinho (buddy): quando alguém chega à tribo, além da referência no próprio time, ter alguém de outro time ajuda a enxergar a tribo inteira desde o começo. Rodízio: uma pessoa passa alguns dias ou semanas trabalhando com outro time. Volta com outro jeito de fazer e deixa um pouco do seu. Dá frio na barriga, e é exatamente por isso que funciona.
-->

---

## Uma base de conhecimento da tribo

<div class="cols3">
<div class="card big">Um lugar só<div class="small muted">fácil de achar</div></div>
<div class="card big">Com dono<div class="small muted">alguém cuida</div></div>
<div class="card accent big">Viva<div class="small muted">revisada sempre</div></div>
</div>

<p class="cue">todos os times leem e escrevem</p>

<!--
Onde ficam as apresentações gravadas, os postmortems, os ADRs, as comparações de soluções e os padrões combinados. Três cuidados: um lugar só (se cada time usa uma ferramenta, ninguém acha nada), com dono (alguém responsável por organizar, que pode ser rotativo) e viva (revisar o que envelheceu; pedir para quem acabou de chegar corrigir o que não funcionou).
-->

---

## Como saber se está funcionando

<div class="cols4">
<div class="card big">Menos retrabalho<div class="small muted">resolvido uma vez</div></div>
<div class="card big">Incidente não se repete<div class="small muted">em outro time</div></div>
<div class="card big">Mais times sabem<div class="small muted">colunas com mais de um "3"</div></div>
<div class="card big">Docs lidas<div class="small muted">não só escrita</div></div>
</div>

<p class="cue">a tribo contra ela mesma</p>

<!--
Medir sem burocracia. Sinais: menos problemas resolvidos duas vezes; incidentes que não se repetem em outro time; mais temas no mapa com mais de um time apto; documentos que outros times de fato leem e usam. Sinais qualitativos: mais perguntas em canais abertos da tribo, mais times diferentes apresentando. Cuidado com métrica de vaidade: "número de docs escritos" sem ninguém ler não diz nada. Comparar a tribo com ela mesma ao longo do tempo, nunca um time com outro.
-->

---

<!-- _class: divider -->

<div class="kicker">Parte 5 · Em comunidade</div>

# Aprender fora da tribo

<!--
Uma parte curta, de reflexão. Não é convite para entrar em nada; é olhar para o que comunidades de software mostram sobre aprender e crescer. Transição: "Até aqui foi entre times da tribo. Mas boa parte do que a gente sabe veio de fora dela."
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
Quatro lugares onde a troca acontece fora da tribo. Aprender em público: quando alguém escreve o que aprendeu ou pergunta em público, a resposta serve para quem vier depois. Meetups e eventos: contato com quem resolve problemas parecidos em contextos diferentes; a conversa no intervalo ensina tanto quanto a palestra. Open source: código real, decisões discutidas em issues e pull requests à vista de todos. Ajuda mútua: fóruns, issues, grupos; muita gente aprendeu porque um desconhecido parou para responder. Tom: constatação, não convite.
-->

---

<!-- _class: statement -->

> Quase tudo que a gente usa foi<br><strong>alguém explicando</strong> para alguém.

<p class="cue">docs · respostas · código aberto</p>

<!--
A linguagem, o framework, a resposta que destravou aquele bug: quase sempre chegou até nós porque alguém se deu ao trabalho de explicar, documentar ou abrir o código. Não é sobre retribuir por obrigação. É perceber que o conhecimento da nossa área circula assim, e que uma tribo é uma versão pequena da mesma coisa.
-->

---

## Crescer ensinando

<div class="flow">
<div>Pergunta</div><span>→</span>
<div>Aprende</div><span>→</span>
<div>Ajuda alguém</div><span>→</span>
<div class="hl">Entende melhor</div>
</div>

<p class="cue">o ciclo volta para a tribo</p>

<!--
O ciclo de quem cresce em comunidade: pergunta, aprende, ajuda alguém, e ao explicar entende melhor (volta a ideia da Parte 1). E o que se aprende fora volta para dentro: uma prática vista num evento, uma solução lida num projeto aberto. Fechar a parte sem pedido nenhum: "Cada um decide o quanto participa. Mas o crescimento quase nunca é solitário."
[SUA HISTÓRIA: opcional, um momento em que uma comunidade te ajudou ou em que ensinar te fez entender algo.]
-->

---

## Anti-padrões

<div class="cols3">
<div class="card bad big">"Tá no Confluence"<div class="small muted">doc que ninguém acha</div></div>
<div class="card bad big">Guilda zumbi<div class="small muted">reunião sem dono</div></div>
<div class="card bad big">Padrão imposto<div class="small muted">um time decide por todos</div></div>
</div>

<p class="cue">melhor pequeno e vivo</p>

<!--
Três jeitos de matar a iniciativa: documentação sem dono que envelhece e ninguém encontra; guilda sem responsável e sem pauta (todo encontro precisa de um dono); e padrão imposto por um time aos outros sem conversa, que gera resistência em vez de adoção. Melhor pequeno e vivo do que grande e morto.
-->

---

<!-- _class: statement xtight -->

> O que fica num time <strong>se perde</strong>.<br>O que circula <strong>vira da tribo</strong>.

<p class="cue">resolver uma vez, para todos</p>

<!--
Pausa. Ligar com o gancho: "Lembram dos dois times resolvendo o mesmo problema? O objetivo não é que um time saiba menos. É que a tribo resolva uma vez, aprenda com cada incidente e combine junto o melhor caminho."
-->

---

<p class="kicker-dark">Para levar</p>

# Escolha uma prática<br>e comece esta semana

<p class="site">luizschons.com</p>

<p class="cue">uma só</p>

<!--
Pedido concreto: cada time escolhe UMA prática do menu (slide 26) e faz nesta semana, de preferência com outro time.
-->

---

## Referências

<ul class="refs">
<li><b>Golden Paths to Solve Fragmentation</b> <span>Spotify Engineering · 2020</span></li>
<li><b>Learn In Public</b> <span>swyx.io · 2018</span></li>
<li><b>Technical Communities of Practice</b> <span>Esri Engineering · 2026</span></li>
<li><b>The Spotify model</b> <span>Atlassian</span></li>
<li><b>What does psychological safety mean, anyway?</b> <span>Atlassian · 2024</span></li>
<li><b>The Standard of Code Review</b> <span>Google Engineering Practices</span></li>
<li><b>On Pair Programming</b> <span>martinfowler.com · 2020</span></li>
<li><b>Architecture Decision Record</b> <span>martinfowler.com · 2026</span></li>
<li><b>Postmortem Culture: Learning from Failure</b> <span>Google SRE Book · sre.google</span></li>
</ul>

<!--
Lista das referências citadas, com os links completos nas notas de cada slide:
- https://engineering.atspotify.com/2020/08/how-we-use-golden-paths-to-solve-fragmentation-in-our-software-ecosystem
- https://www.swyx.io/learn-in-public
- https://www.esri.com/en-us/software-engineering/blog/articles/technical-communities-of-practice
- https://www.atlassian.com/agile/agile-at-scale/spotify
- https://www.atlassian.com/blog/teamwork/what-does-psychological-safety-mean-anyway
- https://google.github.io/eng-practices/review/reviewer/standard.html
- https://martinfowler.com/articles/on-pair-programming.html
- https://martinfowler.com/bliki/ArchitectureDecisionRecord.html
- https://sre.google/sre-book/postmortem-culture/
-->

---

<!-- _class: center -->

<!-- _paginate: false -->
<!-- _footer: '' -->
<div class="thanks">

<p class="kicker-dark">Obrigado!</p>

# Perguntas?

<div class="contacts">
<div><span class="contact-label">Site</span><span class="contact-value">luizschons.com</span></div>
<div><span class="contact-label">LinkedIn</span><span class="contact-value">linkedin.com/in/luiz-schons</span></div>
<div><span class="contact-label">GitHub</span><span class="contact-value">github.com/sschonss</span></div>
</div>

</div>

<!--
Deixar na tela durante as perguntas. Pergunta para puxar conversa se ninguém começar: "Qual foi a última coisa que o seu time resolveu e que outro time deveria saber?"
-->
