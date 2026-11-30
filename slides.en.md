---
marp: true
theme: aifa
paginate: true
lang: en
title: Shared Knowledge
description: Why nobody learns alone. Sharing knowledge is engineering work.
author: Luiz Schons
footer: 'Shared Knowledge · luizschons.com'
---

<!-- _class: cover -->
<!-- _paginate: false -->
<!-- _footer: '' -->

# Shared Knowledge

why nobody learns alone

<br>

**Luiz Schons**

<!--
Target length: ~35 min, slides only. Open with the question on the next slide; the personal intro comes right after.
-->

---

<!-- _class: statement xtight -->

> Who here has heard:<br>**"only so-and-so knows how to touch that"**?

<p class="cue">raise your hand</p>

<!--
Hook (1 min). Ask for a show of hands. "Almost everyone. And who here HAS BEEN so-and-so?" Pause. "Both sides hurt: the people who depend on them get stuck, and so-and-so can't take a vacation in peace." Transition: "That's what today is about. But first, who I am."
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
Intro (30 s). Software engineer and Community Manager at DevParaná, where I help organize events and meetups. "A lot of what is in this talk I learned by organizing a community, not by reading a book." The job title and company are on the slide; no need to read them out loud.
[YOUR STORY: a sentence about how you started taking part in a community.]
-->

---

<!-- _class: statement -->

> Sharing knowledge is **not a favor**.<br>It is **engineering**.

<p class="cue">cuts risk · speeds delivery · grows people</p>

<!--
The thesis of the talk. Say it slowly. "We treat documentation, mentoring and tech talks as 'extra' work, something we do when there's time left over. My thesis is that they are as much a part of the job as testing and observability: they cut risk, speed up delivery, and grow the next seniors."
-->

---

## The path

<div class="cols5row">
<div class="card"><p class="muted small">Part 1</p><h3>Why</h3></div>
<div class="card"><p class="muted small">Part 2</p><h3>Communities</h3></div>
<div class="card"><p class="muted small">Part 3</p><h3>In the flow</h3></div>
<div class="card"><p class="muted small">Part 4</p><h3>People</h3></div>
<div class="card"><p class="muted small">Part 5</p><h3>Beyond the team</h3></div>
</div>

<p class="cue">and, at the end, a 30-day plan</p>

<!--
Quick map (20 s): 1) why stuck knowledge is a risk; 2) what tech communities teach; 3) practices that fit into the daily work; 4) the role of leadership, and how to level up and measure; 5) what software communities show about learning and growing. At the end, a 30-day plan.
-->

---

<!-- _class: divider -->

<div class="kicker">Part 1 · The problem</div>

# Stuck knowledge

<!--
Part one: the cost of knowledge that doesn't circulate.
-->

---

<!-- _class: statement -->

> "We can know more<br>than we can tell."

<p class="cue">Michael Polanyi · The Tacit Dimension (1966)</p>

<!--
Polanyi called this TACIT knowledge: what you know how to do, but that isn't written down anywhere. Everyday examples: which alert you can ignore in the middle of the night, which table must not get a migration at peak hours, why that service has that timeout. Explain TACIT vs EXPLICIT: explicit is what's in the README; tacit is what's in someone's head. Source: Michael Polanyi, *The Tacit Dimension*, 1966 (the line is in chapter 1).
-->

---

## Where knowledge lives

<div class="cols3">
<div class="card big">In someone's head<div class="small muted">it leaves<br>when they leave</div></div>
<div class="card big">In chat<div class="small muted">it dies in the scroll</div></div>
<div class="card accent big">In the repo<div class="small muted">it stays, versions, gets reviewed</div></div>
</div>

<p class="cue">head · chat · repo</p>

<!--
Three places. Head: fast, but a single point of failure. Chat/DM: helps in the moment, but nobody can find it later. Repo/wiki/ADR: it takes work, but it stays, has history, and goes through review. Bridge to my article "Teach it once" (luizschons.com/pt-br/posts/loom-shared-memory-coding-agents/): today even each developer's AI coding agents learn on their own, each in their own chat. The article's analogy: a kitchen where every cook keeps the recipes in their head.
-->

---

<!-- _class: center -->

<div class="bf">
<p class="label">Bus factor</p>
<p class="big-number">1</p>
<p class="q">how many people have to leave before the project stalls?</p>
<p class="cue">1 = only one person knows</p>
</div>

<!--
Explain BUS FACTOR (or truck factor): the smallest number of people who, if they left the team, would stall the project. A grim name, a simple idea. It doesn't have to be a bus: vacation, leave, a promotion, another team. There is even research that measures this in popular open-source projects: Avelino, Passos, Hora and Valente, "A Novel Approach for Estimating Truck Factors", ICPC 2016 (https://arxiv.org/abs/1604.06766). Don't quote numbers from the paper without checking them; the point is "this is measurable." Question for the room: "what's the bus factor of the service you work on the most?"
-->

---

## The invisible cost

<div class="cols3">
<div class="card bad big">The repeated question<div class="small muted">the same doubt, every week</div></div>
<div class="card bad big">Slow onboarding<div class="small muted">weeks spent discovering the obvious</div></div>
<div class="card bad big">The tired hero<div class="small muted">one person becomes the bottleneck and can't take vacation</div></div>
</div>

<p class="cue">nobody puts this in Jira</p>

<!--
Nobody puts this in Jira, but it still costs. The hero looks efficient in the short term and becomes a bottleneck in the long term. And the hero loses too: they don't learn anything new because they keep putting out the same fire.
[YOUR STORY: a case where you were "so-and-so," or depended on one.]
-->

---

<!-- _class: statement -->

> People who teach **learn more**.

<p class="cue">Nestojko et al. · Memory & Cognition (2014)</p>

<!--
Sharing is not just charity for the person on the receiving end. In an experiment, people who studied a text EXPECTING to have to teach it remembered more and organized the information better than people who studied expecting a test. Source: Nestojko, Bui, Kornell & Bjork, "Expecting to teach enhances learning and organization of knowledge in free recall of text passages", *Memory & Cognition*, 2014 (doi:10.3758/s13421-014-0416-z). Tie it to personal experience: preparing a talk or an article is when I learn the most. Transition: "And where did I learn to share? Outside work, in a community."
-->

---

<!-- _class: divider -->

<div class="kicker">Part 2 · Communities</div>

# What the meetup taught me

<!--
Lessons from DevParaná that apply to any team.
-->

---

## Community of practice

<div class="cols3">
<div class="card big">Domain<div class="small muted">a shared subject</div></div>
<div class="card big">Community<div class="small muted">people who help each other</div></div>
<div class="card big">Practice<div class="small muted">a shared repertoire</div></div>
</div>

<p class="cue">Lave & Wenger</p>

<!--
The term "community of practice" comes from Jean Lave and Etienne Wenger (*Situated Learning*, 1991) and was developed by Wenger (*Communities of Practice*, 1998). Three elements: a domain (e.g. PHP, observability, mobile), a community (people who interact and help each other) and a practice (the way of doing things, the tools, the stories). A meetup is that. A guild inside a company can be that too. Supporting source: wenger-trayner.com/introduction-to-communities-of-practice/
-->

---

## The life cycle of a participant

<div class="flow tight">
<div>Watches</div><span>→</span>
<div>Asks</div><span>→</span>
<div>Contributes</div><span>→</span>
<div>Speaks</div><span>→</span>
<div>Organizes</div><span>→</span>
<div class="wait">Steps back</div>
</div>

<p class="cue">Beyond Meetups</p>

<!--
This comes from my talk "Beyond Meetups" (the life cycle of a community). Nobody shows up already organizing: they start by watching from the back of the room. Each step needs an invitation: "want to do a lightning talk?", "can you help with check-in?". And stepping back is normal; the community survives if the knowledge and the work are distributed. On a team it's the same: the new person watches, asks, contributes, teaches, leads.
[YOUR STORY: someone at DevParaná who went from audience to speaker — no name if you prefer.]
-->

---

## What community teaches about work

<div class="cols4">
<div class="card big">Invite<div class="small muted">nobody volunteers out of the blue</div></div>
<div class="card big">Distribute<div class="small muted">a one-person event doesn't last</div></div>
<div class="card big">Facilitate<div class="small muted">give others the stage</div></div>
<div class="card big">Care<div class="small muted">resolve conflict early</div></div>
</div>

<p class="cue">leadership without a title</p>

<!--
The same skills you use to organize a community work on a team: invite people to take part (most people won't offer, but they will accept an invitation), distribute responsibility (or you get burnout), facilitate discussions instead of dominating them, and deal with conflict early, with clear rules. A community is voluntary: if it isn't a good place, people simply don't come back. That's excellent training for leadership without a job title.
-->

---

## Guilds and chapters

<div class="cols">
<div class="card big">Chapter<div class="small muted">same specialty,<br>same team or area</div></div>
<div class="card accent big">Guild<div class="small muted">a shared interest,<br>any team, voluntary</div></div>
</div>

<p class="cue">Kniberg & Ivarsson · Spotify (2012)</p>

<!--
The best-known way of bringing a community of practice inside a company. In the paper "Scaling Agile @ Spotify with Tribes, Squads, Chapters & Guilds" (Henrik Kniberg and Anders Ivarsson, 2012): a chapter is people with the same specialty inside one area; a guild is a community of interest that cuts across the company, open to anyone who wants to join. An honest caveat: Kniberg himself says that was a snapshot of a moment, not a model to copy. Take the idea (people from different teams talking about the same subject), not the org chart. Source: https://blog.crisp.se/wp-content/uploads/2012/11/SpotifyScaling.pdf
-->

---

<!-- _class: statement -->

> Nobody shares where<br>**being wrong is punished**.

<p class="cue">Amy Edmondson · psychological safety</p>

<!--
Explain PSYCHOLOGICAL SAFETY: the shared belief that the team is a safe place to take interpersonal risks: to ask, to admit a mistake, to disagree. Amy Edmondson, "Psychological Safety and Learning Behavior in Work Teams", *Administrative Science Quarterly*, 1999. Google's Project Aristotle pointed to psychological safety as the most important factor among the effective teams they studied (re:Work: https://rework.withgoogle.com/guides/understanding-team-effectiveness/). Without it, none of the practices in the next part work: nobody asks in the public channel, nobody admits they didn't understand the code. Transition: "With that in place, how do we put learning into the daily work?"
-->

---

<!-- _class: divider -->

<div class="kicker">Part 3 · Practice</div>

# Learning in the flow of work

<!--
The central idea: continuous learning is not a course once a year; it is a way of working.
-->

---

## Not an event, a habit

<div class="cols">
<div class="card bad big">The yearly training<div class="small muted">forgotten in weeks</div></div>
<div class="card accent big">Small weekly exchanges<div class="small muted">they become culture</div></div>
</div>

<p class="cue">it's already on the calendar</p>

<!--
Courses and conferences help, but most learning happens in the everyday work, if that work is designed for it. The next practices are all cheap and fit inside a sprint. The question is not "do we have time for this?"; it is "where is this already happening, and I'm not making use of it?"
-->

---

<!-- _class: statement tight -->

> Code review **transfers knowledge**,<br>it doesn't just find bugs.

<p class="cue">Bacchelli & Bird · ICSE 2013</p>

<!--
A study at Microsoft on modern code review: developers expected review to find defects, but a large part of the value that showed up was knowledge transfer, team awareness of the code, and alternative solutions. Source: Alberto Bacchelli and Christian Bird, "Expectations, Outcomes, and Challenges of Modern Code Review", ICSE 2013. Practical tips: a comment that explains the WHY, not just "change this"; ask for a review from someone outside the "usual pair"; juniors also review seniors' code (a question is a contribution).
-->

---

## Pair and mob programming

<div class="cols">
<div class="card big">Pair<div class="small muted">two people, one keyboard, roles swap</div></div>
<div class="card big">Mob / ensemble<div class="small muted">the whole team, one problem</div></div>
</div>

<p class="cue">it breaks the bus factor</p>

<!--
PAIR: two people, one types (driver) and the other guides (navigator), swapping roles. MOB (or ensemble) programming: the whole team on the same problem, at the same computer, rotating who types; popularized by Woody Zuill (the book *Software Teaming*, Zuill & Meadows). It doesn't have to be all the time: use it when knowledge is concentrated (a legacy system, an incident, someone's first week). Best cost-benefit for breaking the bus factor.
[YOUR STORY: a pairing session that taught you something no doc would have.]
-->

---

## Tech talks, brown bags and learning hour

<div class="cols3">
<div class="card big">Internal tech talk<div class="small muted">30 min, someone from the team</div></div>
<div class="card big">Brown bag<div class="small muted">lunch + one topic</div></div>
<div class="card big">Learning hour<div class="small muted">1 hour a week of practice</div></div>
</div>

<p class="cue">start with lightning talks</p>

<!--
Low-cost formats. Internal tech talk: someone shows something they learned or built; record it and publish it. Brown bag: an informal session at lunch (the name comes from the paper bag the lunch comes in). Learning hour: one hour a week of deliberate practice (a kata, a refactor), a format shared by Emily Bache (samman-coaching.com). A tip from community work: 5–10 minute lightning talks lower the barrier for a first presentation. That's how we grow speakers at the meetup.
-->

---

## Write down the decision, not just the code

<div class="cols4">
<div class="card big">Context</div>
<div class="card accent big">Decision</div>
<div class="card big">Status</div>
<div class="card big">Consequences</div>
</div>

<p class="cue">ADR · Architecture Decision Record</p>

<!--
The code shows WHAT was done; it almost never shows WHY. An ADR is a short text, versioned in the repository, that records an architecture decision: context, decision, status, consequences. Format proposed by Michael Nygard in "Documenting Architecture Decisions" (2011): https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions. Together with a real README and runbooks, this is what turns tacit knowledge into explicit knowledge. A practical rule: if you explained the same thing twice in chat, it becomes a doc.
-->

---

## A blameless postmortem

<div class="flow nowrap">
<div>Incident</div><span>→</span>
<div>Timeline</div><span>→</span>
<div>Causes</div><span>→</span>
<div>Actions</div><span>→</span>
<div class="hl">share it</div>
</div>

<p class="cue">blameless · the most expensive lesson</p>

<!--
An incident is the most expensive lesson the company pays for; don't waste it. A blameless postmortem focuses on how the system and the process allowed the error, not on who made it. The practice is described in Google's *Site Reliability Engineering* book, the chapter "Postmortem Culture: Learning from Failure" (sre.google/sre-book/postmortem-culture/). Tie it back to psychological safety: if someone is going to be blamed, people hide information. And publish the postmortem for other teams, don't just file it away.
-->

---

## A menu of practices

<div class="cols3">
<div class="card good"><h3>Low cost</h3><ul class="tight"><li>reviews that explain</li><li>a doc per repeat question</li><li>lightning talks</li></ul></div>
<div class="card accent"><h3>Medium cost</h3><ul class="tight"><li>a weekly pair</li><li>learning hour</li><li>ADRs</li></ul></div>
<div class="card warn"><h3>High cost</h3><ul class="tight"><li>a guild</li><li>mob</li><li>mentoring</li></ul></div>
</div>

<p class="cue">start with one low-cost practice</p>

<!--
A recap of part 3 as a menu. Nobody has to do everything. Pick one low-cost practice and start tomorrow. Transition: "So far I've talked about practices. But who makes sure they actually happen? Leadership."
-->

---

<!-- _class: divider -->

<div class="kicker">Part 4 · People</div>

# Leading means multiplying

<!--
People management and technical leveling. This is for managers and for people who lead without a title.
-->

---

## From hero to multiplier

<div class="cols">
<div class="card bad big">Hero<div class="small muted">solves everything alone</div></div>
<div class="card accent big">Multiplier<div class="small muted">gets the team to solve it</div></div>
</div>

<p class="cue">what gets recognized is what happens</p>

<!--
The hero senior is rewarded for putting out fires. The multiplier senior is measured by how much the team can do without them. For managers: recognize and give explicit time for mentoring, docs and talks; if only "shipping features" counts in the review, nobody will share. What gets measured and recognized is what happens.
-->

---

<!-- _class: statement -->

> Leveling means **raising the floor**,<br>not cutting the ceiling.

<p class="cue">T-shaped</p>

<!--
A common fear: "technical leveling" sounding like making everyone the same, or pulling seniors down. That's not it. It means guaranteeing a shared minimum (everyone can deploy, read the dashboard, take an on-call shift, understand the overall architecture) and letting each person go deep where they want (a "T" shape: a broad base, one deep area).
-->

---

## Everyone is at a different stage

<div class="flow nowrap">
<div>Novice</div><span>→</span>
<div>Advanced beginner</div><span>→</span>
<div>Competent</div><span>→</span>
<div>Proficient</div><span>→</span>
<div>Expert</div>
</div>

<p class="cue">the Dreyfus model</p>

<!--
The Dreyfus model of skill acquisition (Stuart and Hubert Dreyfus, 1980). A novice needs rules and a step-by-step; an expert acts on intuition and gets irritated by too many rules. The practical implication: the same way of teaching doesn't work for everyone. For someone just arriving: a checklist, a runbook, an example. For someone more advanced: an open-ended problem, a trade-off discussion. And the expert can't always explain (back to Polanyi), which is why pairing helps more than "just write down how you do it."
-->

---

## A skills map

<p class="table-cap">Fictional example · 0 = I can't → 3 = I can teach it</p>

<table>
<thead>
<tr><th></th><th>Deploy</th><th>On-call</th><th>Database</th><th>Service X</th></tr>
</thead>
<tbody>
<tr><td>Ana</td><td class="ok">3</td><td>2</td><td>1</td><td class="ok">3</td></tr>
<tr><td>Bruno</td><td>2</td><td class="ok">3</td><td>2</td><td class="risk">0</td></tr>
<tr><td>Carla</td><td>1</td><td>1</td><td class="ok">3</td><td>1</td></tr>
<tr><td>Diego</td><td>2</td><td class="risk">0</td><td>1</td><td class="risk">0</td></tr>
</tbody>
</table>

<p class="cue">a column with only one "3" = risk</p>

<!--
A simple tool for seeing the bus factor: a table with the team's important topics in the columns and the people in the rows, each person self-scoring from 0 (I don't know how) to 3 (I can teach it). A column with only one "3" is a risk. This is not a performance review; it's a map for deciding who should pair with whom. Revisit it every quarter. (The example on the slide uses fictional data; say that clearly.)
-->

---

## Onboarding buddy and ownership rotation

<div class="cols">
<div class="card big">Buddy<div class="small muted">a go-to person in the first weeks</div></div>
<div class="card big">Rotation<div class="small muted">whoever always does it now reviews; whoever never does it now does it</div></div>
</div>

<p class="cue">time to first PR</p>

<!--
BUDDY: someone (not the manager) who is the go-to person for the newcomer’s "silly" questions. A good onboarding metric: time to the first PR in production. The new person is also great at finding outdated docs: ask them to fix what didn't work. OWNERSHIP ROTATION: rotate who looks after each part (on-call, releases, a service). Whoever always does it starts reviewing; whoever never did it starts doing it, with support. It feels uncomfortable, and that's exactly why it works.
-->

---

## Mentoring and a career path

<div class="cols3">
<div class="card big">Mentoring<div class="small muted">a recurring conversation, a clear goal</div></div>
<div class="card big">Career path<div class="small muted">what is expected at each level</div></div>
<div class="card accent big">The stage<div class="small muted">a chance to teach</div></div>
</div>

<p class="cue">sharing is seniority</p>

<!--
Mentoring works better with a cadence (e.g. every two weeks) and a concrete goal. Career path (career ladder): make it explicit that sharing knowledge is a criterion for seniority. Many public career ladders at tech companies include mentoring and impact beyond your own team (public examples at progression.fyi). And give people the stage: inviting someone to give the next tech talk is mentoring too.
[YOUR STORY: someone who gave you the stage for the first time.]
-->

---

## How to know if it's working

<div class="cols4">
<div class="card big">Bus factor<div class="small muted">per service</div></div>
<div class="card big">First PR<div class="small muted">for newcomers</div></div>
<div class="card big">On-call rotation<div class="small muted">how many people can take a shift</div></div>
<div class="card big">Skills map<div class="small muted">columns with more than one "3"</div></div>
</div>

<p class="cue">the team against itself over time</p>

<!--
Measure leveling without the bureaucracy. Objective signals: bus factor per service going up; time to a newcomer's first PR going down; more people able to take on-call or do a release; a skills map with fewer single-person columns. Qualitative signals: more questions in the public channel, more different people reviewing PRs, more people presenting. Watch out for vanity metrics: "number of docs written" that nobody reads tells you nothing. Don't use this to compare people; compare the team with itself over time.
-->

---

<!-- _class: divider -->

<div class="kicker">Part 5 · In community</div>

# Learning beyond the team

<!--
A short, reflective part. It is not an invitation to join anything; it's a look at what software communities show us about learning and growing.
Transition out of Part 4: "So far it's all been inside the team. But a lot of what we know came from outside it."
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
Four places where the exchange happens outside the team.
- Learning in public: when someone writes up what they learned, or asks a question in public, the answer serves whoever comes next. It's the same principle as "a doc after a repeated question," just at a bigger scale.
- Meetups and events: contact with people solving similar problems in different contexts. Often the hallway conversation teaches as much as the talk.
- Open source: you can read real code, see how decisions are discussed in issues and pull requests, and how people review each other's work.
- Helping each other: forums, issues, groups. A lot of people learned because a stranger stopped to answer.
Tone: an observation, not an invitation. Everyone chooses whether and how to take part.
-->

---

<!-- _class: statement -->

> Almost everything we use is **someone explaining** to someone.

<p class="cue">docs · answers · open code</p>

<!--
A reflection: the language, the framework, the library, the answer that unblocked that bug... it almost always reached us because someone, somewhere, took the trouble to explain, document, or open up the code.
It's not about giving back out of obligation. It's noticing that knowledge in our field circulates this way, and that a team is a small version of the same thing.
-->

---

## Growing by teaching

<div class="flow">
<div>Ask</div><span>→</span>
<div>Learn</div><span>→</span>
<div>Help someone</div><span>→</span>
<div class="hl">Understand better</div>
</div>

<p class="cue">the cycle comes back to the team</p>

<!--
The cycle of growing in a community: you ask, you learn, you help someone, and by explaining you understand better (back to Part 1: people who teach learn more).
And what you learn outside comes back inside: a practice seen at an event, a solution read in an open project, a way of reviewing code.
Close the part with no ask at all: "Everyone decides how much to take part. But it's worth noticing that growth is almost never solitary."
[YOUR STORY: optional, a moment when a community helped you, or when teaching made you understand something.]
-->

---

## Anti-patterns

<div class="cols3">
<div class="card bad big">"It's in Confluence"<div class="small muted">a doc nobody can find</div></div>
<div class="card bad big">The zombie guild<div class="small muted">a meeting with no owner</div></div>
<div class="card bad big">The mandatory talk<div class="small muted">attendance without interest</div></div>
</div>

<p class="cue">better small and alive</p>

<!--
Three ways to kill the initiative: documentation with no owner that goes stale and nobody can find; a guild or community with no one responsible and no agenda (something I learned in community work: every gathering needs an owner); and forcing attendance, which turns an exchange into bureaucracy. Better small and alive than large and dead.
-->

---

## A 30-day plan

<ul class="weeks">
<li><b>Week 1</b> the team's skills map</li>
<li><b>Week 2</b> one pairing session on a risk column</li>
<li><b>Week 3</b> a repeated question becomes a doc or an ADR</li>
<li><b>Week 4</b> a lightning talk by a first-time speaker</li>
</ul>

<p class="cue">one action a week</p>

<!--
Something concrete for Monday. Four weeks, one action a week, all low-cost. At the end of the month, look at the map again.
-->

---

<!-- _class: statement xtight -->

> The knowledge you keep **leaves with you**.<br>The knowledge you share **stays with the team**.

<p class="cue">so-and-so can take a vacation too</p>

<!--
Pause. Tie it back to the hook: "Remember 'only so-and-so knows'? The goal is not for so-and-so to know less. It's for them to be able to take a vacation. And for the next person who arrives to become the next so-and-so faster — and to teach as well."
-->

---

<p class="kicker-dark">Take this with you</p>

# Pick one practice<br>and start this week

<p class="site">luizschons.com</p>

<p class="cue">just one</p>

<!--
A concrete ask: each person picks ONE practice from the menu (slide 25) and does it this week. An invitation: "If you want to start speaking, start at a meetup; DevParaná and the communities in your city love a first talk."
-->

---

<!-- _paginate: false -->
<!-- _footer: '' -->

<div class="qr-slide">
<div>

<p class="kicker-dark">Thank you!</p>

# Questions?

<div class="contacts">
<div><span class="contact-label">Site</span><span class="contact-value">luizschons.com</span></div>
<div><span class="contact-label">LinkedIn</span><span class="contact-value">linkedin.com/in/luiz-schons</span></div>
<div><span class="contact-label">GitHub</span><span class="contact-value">github.com/sschonss</span></div>
</div>

</div>
<figure class="qr">
<div class="ph-grey">Feedback QR<span class="small">coming soon</span></div>
<figcaption>Leave your feedback</figcaption>
</figure>
</div>

<!--
Leave this slide up during Q&A. A question to start the conversation if nobody begins: "What's the 'only so-and-so knows' on your team?"

TODO (before the event): the feedback QR is still a placeholder. When the ids exist:
1. Generate the QR for https://luizschons.com/pt-br/feedback/?t=<TALK_ID>&e=<EVENT_ID>
2. Replace the <div class="ph-grey"> with <img src="assets/qr-feedback.svg" alt="QR code for the feedback form">.
-->
