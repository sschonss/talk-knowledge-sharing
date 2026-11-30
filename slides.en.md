---
marp: true
theme: aifa
paginate: true
lang: en
title: Shared Knowledge
description: Why nobody learns alone. Sharing knowledge between teams is engineering work.
author: Luiz Schons
footer: 'Shared Knowledge · luizschons.com'
---

<!-- _class: cover -->

<!-- _paginate: false -->
<!-- _footer: '' -->

# Shared Knowledge

why nobody learns alone

<p class="cue" style="font-size:34px;margin-top:18px">knowledge between teams</p>

<br>

**Luiz Schons**

<!--
Target length ~35 min, slides only. The thread of the talk: knowledge that flows BETWEEN TEAMS in the same tribe (a group of teams working closely together). Open with the question on the next slide; the personal intro comes right after.
-->

---

<!-- _class: statement -->

> How many times have <strong>two teams</strong><br>solved <strong>the same problem</strong>?

<p class="cue">raise your hand</p>

<!--
Hook (1 min). Ask for a show of hands: "Who has found out, after solving something, that another team had already solved the same thing?" Pause. "And who has seen an incident happen on one team and, months later, the same incident on another?" Both hurt: rework on one side, lost learning on the other. Transition: "Today is about knowledge that gets stuck inside one team. But first, who I am."
-->

---

<div class="about">
<div>

# Luiz Schons

<p class="role">Senior Software Engineer @ <b>PicPay</b></p>

<div class="chips">
<span>Guarapuava, Paraná, Brazil</span>
<span>DevParaná</span>
<span>UTFPR</span>
<span>PHP</span>
</div>

<p class="site">luizschons.com</p>

</div>
<img class="photo" src="assets/luiz.jpg" alt="Luiz Schons">
</div>

<!--
Intro (30 s). Software engineer, I work in a tribe with several teams, and I'm Community Manager at DevParaná, where I help organize events and meetups. "This talk comes from what I see every day between teams, and from what I learned organizing a community." The job title and company are on the slide; no need to read them out loud.
[YOUR STORY: a sentence about how you noticed the teams in your tribe needed to share more.]
-->

---

<!-- _class: statement -->

> Sharing between teams<br>is <strong>not a favor</strong>. It is <strong>engineering</strong>.

<p class="cue">less rework · incidents that don't repeat · shared patterns</p>

<!--
The thesis. Say it slowly. "We treat showing a solution to another team, writing a postmortem for the tribe, or agreeing on a standard as extra work, something we do when there's time left. My thesis is that it's as much part of the job as testing and observability: it avoids solving the same thing twice, avoids repeating incidents, and lets the tribe move together."
-->

---

## The path

<div class="cols5row">
<div class="card"><p class="muted small">Part 1</p><h3>Why</h3></div>
<div class="card"><p class="muted small">Part 2</p><h3>Communities</h3></div>
<div class="card"><p class="muted small">Part 3</p><h3>Between teams</h3></div>
<div class="card"><p class="muted small">Part 4</p><h3>Standardize</h3></div>
<div class="card"><p class="muted small">Part 5</p><h3>Beyond the tribe</h3></div>
</div>

<p class="cue">and, at the end, a 30-day plan</p>

<!--
Quick map (20 s): 1) why knowledge stuck in one team is expensive; 2) what communities teach about sharing; 3) practices for learning between teams: incidents, compared solutions, written decisions; 4) standardizing together without boxing people in; 5) a reflection on communities beyond the tribe. At the end, a 30-day plan.
-->

---

<!-- _class: divider -->

<div class="kicker">Part 1 · The problem</div>

# Knowledge stuck<br>in one team

<!--
Part one: the cost of knowledge that never leaves one team.
-->

---

<!-- _class: statement -->

> "We can know more<br>than we can tell."

<p class="cue">Michael Polanyi · The Tacit Dimension (1966)</p>

<!--
Polanyi called this TACIT knowledge: what we know how to do, but that isn't written down anywhere. Every team has its own: which alert you can ignore at night, why that service has that timeout, the shortcut for debugging that integration. In plain words: explicit is what's in the README; tacit is what's in the team's head. And what's in one team's head doesn't reach the team next door. Source: Michael Polanyi, The Tacit Dimension, 1966.
-->

---

## Where knowledge lives

<div class="cols3">
<div class="card big">In the team's head<div class="small muted">gone when the team changes</div></div>
<div class="card big">In the team's chat<div class="small muted">nobody outside finds it</div></div>
<div class="card accent big">In a tribe-wide place<div class="small muted">any team can find it</div></div>
</div>

<p class="cue">team · chat · tribe</p>

<!--
Three places. In the team's head: fast, but if the team changes people or focus, it goes with them. In the team's chat: helps in the moment, but someone on another team doesn't even know the conversation happened. In a tribe-wide place (repo, wiki, ADRs, a shared knowledge base): it takes work, but it stays, has history, and any team can find it. Bridge to my article "Teach it once" (luizschons.com/pt-br/posts/loom-shared-memory-coding-agents/): the kitchen where every cook keeps the recipes in their head.
-->

---

<!-- _class: statement -->

> One team solved it.<br><strong>Do the others know?</strong>

<p class="cue">a solution that lives in one team only</p>

<!--
A simple idea: when a solution, a lesson or a way of doing things lives in one team only, the whole tribe depends on that team, or solves it all over again. It's nobody's fault: every team is busy with its own deliveries. Question for the room: "What was the last thing your team solved that another team could also use? Do they know?"
-->

---

## The invisible cost

<div class="cols3">
<div class="card bad big">Solved twice<div class="small muted">each team its own way</div></div>
<div class="card bad big">Repeated incident<div class="small muted">same mistake, another team</div></div>
<div class="card bad big">Bottleneck team<div class="small muted">everyone depends on one team</div></div>
</div>

<p class="cue">nobody puts this in Jira</p>

<!--
Nobody puts this in Jira, but it costs. Solved twice: two teams spend weeks on the same thing and end up with two solutions to maintain. Repeated incident: the lessons from a postmortem stayed with the team that went through it. Bottleneck team: one team becomes "the team that knows" and spends the day answering others, with no time for its own work.
[YOUR STORY: a time you found out another team had already solved the same problem, or an incident that repeated on another team.]
-->

---

<!-- _class: statement -->

> People who teach <strong>learn more</strong>.

<p class="cue">Nestojko et al. · Memory & Cognition (2014)</p>

<!--
Sharing is not just charity for the other team. In an experiment, people who studied a text EXPECTING to teach it remembered more and organized the information better than people who expected a test. Source: Nestojko, Bui, Kornell & Bjork, Memory & Cognition, 2014. In practice: the team that prepares a presentation on how it solved something understands its own solution better, and sometimes finds what to improve. Transition: "And where did I learn to share? Outside work, in a community."
-->

---

<!-- _class: divider -->

<div class="kicker">Part 2 · Communities</div>

# What the meetup taught me

<!--
Lessons from organizing a community that apply to teams in a tribe.
-->

---

## Community of practice

<div class="cols3">
<div class="card big">Domain<div class="small muted">a shared subject</div></div>
<div class="card big">Community<div class="small muted">people who help each other</div></div>
<div class="card big">Practice<div class="small muted">a shared way of doing things</div></div>
</div>

<p class="cue">Lave & Wenger</p>

<!--
The term "community of practice" comes from Jean Lave and Etienne Wenger (Situated Learning, 1991), developed by Wenger (Communities of Practice, 1998). Three elements: a domain (e.g. observability, mobile, payments), a community (people who help each other) and a practice (the way of doing things, the tools, the stories). A meetup is that. A group of people from different teams in the tribe meeting around one subject is that too.
-->

---

## The participant's cycle

<div class="flow nowrap">
<div>Watches</div><span>→</span>
<div>Asks</div><span>→</span>
<div>Contributes</div><span>→</span>
<div>Presents</div><span>→</span>
<div>Organizes</div>
</div>

<p class="cue">every step needs an invitation</p>

<!--
In a community, nobody shows up organizing: they start by watching. Every step needs an invitation: "want to present for five minutes?", "can you help me organize?". Between teams it's the same: a team new to the tribe first watches, then asks, then contributes, and one day it's the one showing others how it solved something.
[YOUR STORY: someone who went from audience to speaker, or a team that went from listening to presenting, no names if you prefer.]
-->

---

## What community teaches

<div class="cols4">
<div class="card big">Invite<div class="small muted">nobody volunteers out of the blue</div></div>
<div class="card big">Distribute<div class="small muted">don't depend on just one</div></div>
<div class="card big">Facilitate<div class="small muted">give others the stage</div></div>
<div class="card big">Care<div class="small muted">resolve conflict early</div></div>
</div>

<p class="cue">it works for teams too</p>

<!--
Community-organizing skills work between teams: invite other teams to take part (most won't offer, but they accept an invitation), distribute responsibility so you don't depend on one team, facilitate the conversation instead of dominating it, and deal with conflict early (for example, when two teams defend different solutions). A community is voluntary: if it isn't a good place, people don't come back.
-->

---

## Guilds and chapters

<div class="cols">
<div class="card big">Chapter<div class="small muted">same specialty,<br>different teams in the tribe</div></div>
<div class="card accent big">Guild<div class="small muted">shared interest,<br>open to any team</div></div>
</div>

<p class="cue">Kniberg & Ivarsson · Spotify (2012)</p>

<!--
The best-known way of building bridges between teams. In "Scaling Agile @ Spotify with Tribes, Squads, Chapters & Guilds" (Henrik Kniberg and Anders Ivarsson, 2012): a chapter is people with the same specialty spread across the teams of a tribe; a guild is a community of interest open to anyone. That's where shared standards are born. An honest caveat: Kniberg himself says it was a snapshot of a moment, not a model to copy. Take the idea, not the org chart. Source: https://blog.crisp.se/wp-content/uploads/2012/11/SpotifyScaling.pdf
-->

---

<!-- _class: statement -->

> No team shares<br>where <strong>being wrong is punished</strong>.

<p class="cue">Amy Edmondson · psychological safety</p>

<!--
PSYCHOLOGICAL SAFETY, in plain words: feeling you can ask, admit a mistake and disagree without being punished. Amy Edmondson, "Psychological Safety and Learning Behavior in Work Teams", Administrative Science Quarterly, 1999; Google's Project Aristotle also pointed to it as a central factor in the teams it studied. Between teams it matters even more: no team will open an incident up to the tribe if the result is becoming "the team that messed up". Transition: "With that in place, how do we get knowledge flowing between teams?"
-->

---

<!-- _class: divider -->

<div class="kicker">Part 3 · Practice</div>

# Learning between teams

<!--
The core idea: knowledge flows between teams when it's part of the work, not when there's time left.
-->

---

## Not an event, a habit

<div class="cols">
<div class="card bad big">Yearly showcase<div class="small muted">forgotten in weeks</div></div>
<div class="card accent big">Small, frequent exchanges<div class="small muted">becomes tribe culture</div></div>
</div>

<p class="cue">it's already on the calendar</p>

<!--
One big event a year helps, but what changes a tribe is small, frequent exchanges that fit into the work. The next practices are cheap and fit into a sprint. The question isn't "do we have time for this?", it's "where do teams already meet, and we're not making use of it?"
-->

---

<!-- _class: statement tight -->

> Code review <strong>transfers knowledge</strong>,<br>it doesn't just find bugs.

<p class="cue">Bacchelli & Bird · ICSE 2013</p>

<!--
A Microsoft study on code review: developers expected to find defects, but much of the value was knowledge transfer and learning alternative solutions. Source: Bacchelli and Bird, "Expectations, Outcomes, and Challenges of Modern Code Review", ICSE 2013. Between teams: for changes that affect other teams (a shared library, an API contract), ask someone from the other team to review. And write the why in the comment, not just "change this".
-->

---

## Working alongside another team

<div class="cols">
<div class="card big">In pairs<div class="small muted">one person from each team,<br>one problem</div></div>
<div class="card big">All together<div class="small muted">the teams involved,<br>one session</div></div>
</div>

<p class="cue">swap seats</p>

<!--
In pairs (pair programming): two people on the same problem, one types and the other guides, swapping roles. Here, one from each team. All together (what's called mob or ensemble programming, popularized by Woody Zuill): people from the teams involved solving the same problem in one session, rotating who types. Use it when one team needs to learn something another knows well, on an integration between the two, or after an incident that involved both.
-->

---

## One team shows the others

<div class="cols3">
<div class="card big">Short presentation<div class="small muted">15 min: how we solved it</div></div>
<div class="card big">Lunch and learn<div class="small muted">informal, one topic</div></div>
<div class="card big">Practice hour<div class="small muted">teams practicing together</div></div>
</div>

<p class="cue">start small</p>

<!--
Low-cost formats. Short presentation: a team shows how it solved a problem, what it tried and what didn't work; record it and keep it in a tribe-wide place. Lunch and learn: an informal lunchtime conversation on one topic. Practice hour: an hour to practice something together, a format shared by Emily Bache as "learning hour" (samman-coaching.com). A community tip: 5-to-10-minute talks lower the barrier for people who have never presented.
[YOUR STORY: the first time one team showed another how it solved something, and it saved rework.]
-->

---

## Same problem, different solutions

<div class="cols3">
<div class="card big">Team A<div class="small muted">solved it one way</div></div>
<div class="card big">Team B<div class="small muted">solved it another way</div></div>
<div class="card accent big">Together<div class="small muted">compare and pick<br>the best path</div></div>
</div>

<p class="cue">compare, don't compete</p>

<!--
It happens in every tribe: two teams solve the same problem in different ways without knowing about each other. Instead of arguing about who is right, put the solutions side by side: what each one does well, what it costs to maintain, in which context each makes sense. Sometimes one becomes the standard; sometimes both make sense in different contexts, and that is also a lesson worth writing down. The goal is the best path for the tribe, not winning the argument.
-->

---

## Write down the decision, not just the code

<div class="cols4">
<div class="card big">Context</div>
<div class="card accent big">Decision</div>
<div class="card big">Status</div>
<div class="card big">Consequences</div>
</div>

<p class="cue">ADR · decision record</p>

<!--
The code shows WHAT was done; it almost never shows WHY. An ADR (Architecture Decision Record) is a short text, kept in the repository, with context, decision, status and consequences. Format proposed by Michael Nygard in "Documenting Architecture Decisions" (2011). Between teams, it's what lets another team understand why you chose that path, and reuse it or disagree with arguments. A practical rule: if you explained the same decision twice to other teams, it becomes a record.
-->

---

## A shared incident

<div class="flow nowrap">
<div>Incident</div><span>→</span>
<div>Timeline</div><span>→</span>
<div>Causes</div><span>→</span>
<div>Actions</div><span>→</span>
<div class="hl">Other teams</div>
</div>

<p class="cue">no blame · the most expensive lesson</p>

<!--
An incident is the most expensive lesson the company pays for; don't waste it inside one team. A blameless postmortem (the review after an incident) looks at how the system and the process allowed the mistake, not at who made it. The practice is described in Google's Site Reliability Engineering book, chapter "Postmortem Culture: Learning from Failure". The step most often missing is the last one: taking the lesson to the other teams, which often have the same risk and don't know it yet.
[YOUR STORY: an incident where one team's lesson helped another, or could have.]
-->

---

## A menu of practices

<div class="cols3">
<div class="card good"><h3>Low cost</h3><ul class="tight"><li>cross-team review</li><li>docs for FAQs</li><li>short talks</li></ul></div>
<div class="card accent"><h3>Medium cost</h3><ul class="tight"><li>cross-team pairing</li><li>incident for the tribe</li><li>ADRs</li></ul></div>
<div class="card warn"><h3>High cost</h3><ul class="tight"><li>a guild</li><li>tribe standards</li><li>a knowledge base</li></ul></div>
</div>

<p class="cue">start with one low-cost practice</p>

<!--
A recap of part 3 as a menu. Nobody has to do everything. Pick one low-cost practice and start tomorrow. Transition: "So far these were practices for sharing. The next step is agreeing on things together: standardizing."
-->

---

<!-- _class: divider -->

<div class="kicker">Part 4 · Together</div>

# Standardizing together

<!--
How teams agree on standards and help each other, without one team deciding for the rest.
-->

---

## From hero team to multiplier team

<div class="cols">
<div class="card bad big">Hero team<div class="small muted">solves everything alone</div></div>
<div class="card accent big">Multiplier team<div class="small muted">helps others solve it</div></div>
</div>

<p class="cue">what gets recognized is what happens</p>

<!--
The hero team is recognized for putting out fires, including other teams' fires. The multiplier team is measured by how much the other teams can do without depending on it: it documents, presents, helps standardize. For leaders: recognize it and give explicit time for it; if only "your own team's delivery" counts, no team will stop to help another.
-->

---

<!-- _class: statement tight -->

> Standardizing is <strong>raising the floor</strong>,<br>not cutting the ceiling.

<p class="cue">a shared minimum</p>

<!--
A common fear: standardizing sounding like boxing people in, or one team imposing its way on others. That's not it. It's agreeing on a shared minimum across teams (how to deploy, how to monitor, how to respond to incidents) and leaving each team free to go further where it makes sense. And the standard comes from comparing teams, not from the top down.
-->

---

## What's worth standardizing

<div class="cols4">
<div class="card big">Deploy<div class="small muted">the same path</div></div>
<div class="card big">Monitoring<div class="small muted">the same signals</div></div>
<div class="card big">Incidents<div class="small muted">the same response</div></div>
<div class="card big">Decisions<div class="small muted">the same record</div></div>
</div>

<p class="cue">the rest, each team decides</p>

<!--
Examples of where a cross-team standard usually helps: the deploy path, what gets monitored and how, how to respond to an incident, and how to record decisions. When these are the same, someone from one team can help another team without relearning everything. The rest (internal libraries, style, everyday tools) can vary. The question to decide: "if this is different on every team, who pays the cost?"
-->

---

## The tribe's knowledge map

<p class="table-cap">Fictional example · 0 = we don't know → 3 = we can teach it</p>

<table>
<thead>
<tr><th></th><th>Deploy</th><th>Incidents</th><th>Database</th><th>Service X</th></tr>
</thead>
<tbody>
<tr><td>Team A</td><td class="ok">3</td><td>2</td><td>1</td><td class="ok">3</td></tr>
<tr><td>Team B</td><td>2</td><td class="ok">3</td><td>2</td><td class="risk">0</td></tr>
<tr><td>Team C</td><td>1</td><td>1</td><td class="ok">3</td><td>1</td></tr>
<tr><td>Team D</td><td>2</td><td class="risk">0</td><td>1</td><td class="risk">0</td></tr>
</tbody>
</table>

<p class="cue">a column with only one "3" = only one team knows</p>

<!--
A simple tool: the tribe's important topics in the columns and the teams in the rows; each team rates itself from 0 (we don't know) to 3 (we can teach other teams). A column with only one "3" = a topic that lives in one team only. It's not an evaluation; it's a map for deciding who presents to whom and where to pair across teams. Revisit it every quarter. The data on the slide is fictional; say so clearly.
-->

---

## Visiting another team

<div class="cols">
<div class="card big">A buddy from another team<div class="small muted">a go-to person in the first weeks</div></div>
<div class="card big">Rotation<div class="small muted">someone spends some time<br>on another team</div></div>
</div>

<p class="cue">see up close how others do it</p>

<!--
A buddy: when someone joins the tribe, besides a go-to person on their own team, having someone from another team helps them see the whole tribe from the start. Rotation: someone spends a few days or weeks working with another team. They come back with a different way of doing things and leave a bit of theirs. It's uncomfortable, and that's exactly why it works.
-->

---

## A tribe-wide knowledge base

<div class="cols3">
<div class="card big">One place<div class="small muted">easy to find</div></div>
<div class="card big">With an owner<div class="small muted">someone looks after it</div></div>
<div class="card accent big">Alive<div class="small muted">always being reviewed</div></div>
</div>

<p class="cue">every team reads and writes</p>

<!--
Where the recorded presentations, postmortems, ADRs, solution comparisons and agreed standards live. Three things to watch: one place (if every team uses a different tool, nobody finds anything), an owner (someone responsible for keeping it organized, which can rotate), and alive (revise what has gone stale; ask newcomers to fix what didn't work for them).
-->

---

## How to know if it's working

<div class="cols4">
<div class="card big">Less rework<div class="small muted">solved once</div></div>
<div class="card big">Incidents don't repeat<div class="small muted">on another team</div></div>
<div class="card big">More teams know<div class="small muted">columns with more than one "3"</div></div>
<div class="card big">Docs get read<div class="small muted">not just written</div></div>
</div>

<p class="cue">the tribe against itself over time</p>

<!--
Measure without bureaucracy. Signals: fewer problems solved twice; incidents that don't repeat on another team; more topics on the map with more than one capable team; documents other teams actually read and use. Qualitative signals: more questions in the tribe's open channels, more different teams presenting. Watch out for vanity metrics: "number of docs written" that nobody reads tells you nothing. Compare the tribe with itself over time, never one team with another.
-->

---

<!-- _class: divider -->

<div class="kicker">Part 5 · In community</div>

# Learning beyond the tribe

<!--
A short, reflective part. It is not an invitation to join anything; it's a look at what software communities show about learning and growing. Transition: "So far it's been between teams in the tribe. But a lot of what we know came from outside it."
-->

---

## Where the exchange happens

<div class="cols4">
<div class="card big">Learning in public<div class="small muted">one question answers many</div></div>
<div class="card big">Meetups and events<div class="small muted">people from different places</div></div>
<div class="card big">Open source<div class="small muted">code and decisions in the open</div></div>
<div class="card big">Helping each other<div class="small muted">forums, issues, conversations</div></div>
</div>

<p class="cue">what's already open</p>

<!--
Four places where the exchange happens outside the tribe. Learning in public: when someone writes up what they learned or asks in public, the answer serves whoever comes next. Meetups and events: contact with people solving similar problems in different contexts; the hallway conversation teaches as much as the talk. Open source: real code, decisions discussed in issues and pull requests in plain sight. Helping each other: forums, issues, groups; a lot of people learned because a stranger stopped to answer. Tone: an observation, not an invitation.
-->

---

<!-- _class: statement -->

> Almost everything we use is<br><strong>someone explaining</strong> to someone.

<p class="cue">docs · answers · open code</p>

<!--
The language, the framework, the answer that unblocked that bug: it almost always reached us because someone took the trouble to explain, document or open up the code. It's not about giving back out of obligation. It's noticing that knowledge in our field circulates this way, and that a tribe is a small version of the same thing.
-->

---

## Growing by teaching

<div class="flow">
<div>Ask</div><span>→</span>
<div>Learn</div><span>→</span>
<div>Help someone</div><span>→</span>
<div class="hl">Understand better</div>
</div>

<p class="cue">the cycle comes back to the tribe</p>

<!--
The cycle of growing in a community: you ask, you learn, you help someone, and by explaining you understand better (back to Part 1). And what you learn outside comes back inside: a practice seen at an event, a solution read in an open project. Close the part with no ask at all: "Everyone decides how much to take part. But growth is almost never solitary."
[YOUR STORY: optional, a moment when a community helped you, or when teaching made you understand something.]
-->

---

## Anti-patterns

<div class="cols3">
<div class="card bad big">"It's in Confluence"<div class="small muted">a doc nobody can find</div></div>
<div class="card bad big">The zombie guild<div class="small muted">a meeting with no owner</div></div>
<div class="card bad big">Imposed standard<div class="small muted">one team decides for all</div></div>
</div>

<p class="cue">better small and alive</p>

<!--
Three ways to kill the initiative: documentation with no owner that goes stale and nobody finds; a guild with no one responsible and no agenda (every gathering needs an owner); and a standard imposed by one team on the others without conversation, which creates resistance instead of adoption. Better small and alive than big and dead.
-->

---

## A 30-day plan

<ul class="weeks">
<li><b>Week 1</b> the tribe's knowledge map</li>
<li><b>Week 2</b> one team shows how it solved something</li>
<li><b>Week 3</b> an incident shared with the tribe</li>
<li><b>Week 4</b> compare solutions and pick a standard</li>
</ul>

<p class="cue">one action a week</p>

<!--
Something concrete for Monday. Four weeks, one action a week, all low-cost. At the end of the month, look at the map again and see whether any column gained a second team.
-->

---

<!-- _class: statement xtight -->

> What stays in one team <strong>gets lost</strong>.<br>What circulates <strong>belongs to the tribe</strong>.

<p class="cue">solve it once, for everyone</p>

<!--
Pause. Tie back to the hook: "Remember the two teams solving the same problem? The goal isn't for any team to know less. It's for the tribe to solve things once, learn from every incident, and agree together on the best path."
-->

---

<p class="kicker-dark">Take this with you</p>

# Pick one practice<br>and start this week

<p class="site">luizschons.com</p>

<p class="cue">just one</p>

<!--
A concrete ask: each team picks ONE practice from the menu (slide 26) and does it this week, ideally with another team.
-->

---

<!-- _class: center -->

<!-- _paginate: false -->
<!-- _footer: '' -->
<div class="thanks">

<p class="kicker-dark">Thank you!</p>

# Questions?

<div class="contacts">
<div><span class="contact-label">Site</span><span class="contact-value">luizschons.com</span></div>
<div><span class="contact-label">LinkedIn</span><span class="contact-value">linkedin.com/in/luiz-schons</span></div>
<div><span class="contact-label">GitHub</span><span class="contact-value">github.com/sschonss</span></div>
</div>

</div>

<!--
Leave this slide up during Q&A. A question to start the conversation if nobody begins: "What's the last thing your team solved that another team should know about?"
-->
