---
layout: MainLayout
fonts:
    provider: none
title: "Code Review Assistant — Under the Hood"
mdc: true
---

# Code Review Assistant <br> <span style="color: var(--text-3); font-size: 1.5rem; font-family: 'Neue Haas Unica', sans-serif; font-weight: 400">Under the Hood</span>

<div class="absolute bottom-14 left-14" style="color: var(--text-3); font-size: 0.85rem">
Thomas Boileau — Yousign
</div>

---
layout: MainLayout
---

<div class="flex items-center justify-center h-full">
<div class="text-center">

<h1 class="!text-5xl !mb-8">Sommaire</h1>

<div class="grid grid-cols-3 gap-4 text-left max-w-4xl mx-auto">

<div class="card" style="padding: 0.85rem; border-left: 3px solid var(--purple)">
<div style="color: var(--purple); font-weight: 600; margin-bottom: 0.2rem">Rappel de la conférence</div>
<div style="color: var(--text-3); font-size: 0.8rem; line-height: 1.4">Pourquoi, standards, workflow, V1→V2</div>
</div>

<div class="card" style="padding: 0.85rem">
<div style="color: var(--blue); font-weight: 600; margin-bottom: 0.2rem">Architecture</div>
<div style="color: var(--text-3); font-size: 0.8rem; line-height: 1.4">DDD + Hexagonal + CQRS</div>
</div>

<div class="card" style="padding: 0.85rem">
<div style="color: var(--blue); font-weight: 600; margin-bottom: 0.2rem">MCP & Sécurité</div>
<div style="color: var(--text-3); font-size: 0.8rem; line-height: 1.4">Agent = utilisateur Symfony</div>
</div>

<div class="card" style="padding: 0.85rem">
<div style="color: var(--blue); font-weight: 600; margin-bottom: 0.2rem">Agents IA</div>
<div style="color: var(--text-3); font-size: 0.8rem; line-height: 1.4">3 itérations → autonomie via MCP</div>
</div>

<div class="card" style="padding: 0.85rem">
<div style="color: var(--blue); font-weight: 600; margin-bottom: 0.2rem">Pipeline async</div>
<div style="color: var(--text-3); font-size: 0.8rem; line-height: 1.4">Event-driven, retry, dégradation</div>
</div>

<div class="card" style="padding: 0.85rem">
<div style="color: var(--blue); font-weight: 600; margin-bottom: 0.2rem">Context engineering</div>
<div style="color: var(--text-3); font-size: 0.8rem; line-height: 1.4">Twig + triage + embeddings</div>
</div>

<div class="card" style="padding: 0.85rem">
<div style="color: var(--blue); font-weight: 600; margin-bottom: 0.2rem">Feedback & apprentissage</div>
<div style="color: var(--text-3); font-size: 0.8rem; line-height: 1.4">Emojis → rating → curation</div>
</div>

<div class="card" style="padding: 0.85rem">
<div style="color: var(--blue); font-weight: 600; margin-bottom: 0.2rem">Cost tracking</div>
<div style="color: var(--text-3); font-size: 0.8rem; line-height: 1.4">Token par token, modèle par standard</div>
</div>

<div class="card" style="padding: 0.85rem">
<div style="color: var(--blue); font-weight: 600; margin-bottom: 0.2rem">Tests</div>
<div style="color: var(--text-3); font-size: 0.8rem; line-height: 1.4">TestTransport, fake agents, post-conditions</div>
</div>

</div>

</div>
</div>

---
layout: MainLayout
---

<div class="flex items-center justify-center h-full">
<div class="text-center">
<div class="section-num">00</div>
<h1 class="!text-5xl !mb-3">Rappel de la conférence</h1>
<p class="section-sub">Le pourquoi, le comment, l'épreuve du réel</p>
</div>
</div>

---
layout: MainLayout
---

# Pourquoi un assistant de code review ?

<div class="grid grid-cols-2 gap-8 mt-4">

<div>

### C'est quoi un Standard ?

<div class="mt-3 flex flex-col gap-1">
<div class="card-sm" style="color: var(--text)">Un rituel <span style="color: var(--blue); font-weight: 600">déjà existant</span> — pas de nouveau process à imposer</div>
<div class="card-sm" style="color: var(--text)">Un impact <span style="color: var(--blue); font-weight: 600">collectif</span> — qualité, bonnes pratiques, collaboration</div>
<div class="card-sm" style="color: var(--text)">Une adoption <span style="color: var(--blue); font-weight: 600">transparente</span> — intégré dans GitLab, pas un outil de plus</div>
<div class="card-sm" style="color: var(--text)">Des effets <span style="color: var(--blue); font-weight: 600">rapides</span> — on peut mesurer vite</div>
</div>

</div>

<div>

### Et les Coding Agents ?

<div class="mt-3 flex flex-col gap-1">
<div class="card-sm" style="color: var(--text)">Adoption <span style="color: var(--orange); font-weight: 600">inégale</span> — dépend de la maturité de chacun</div>
<div class="card-sm" style="color: var(--text)">Vrai <span style="color: var(--orange); font-weight: 600">apprentissage</span> nécessaire — pas plug & play</div>
<div class="card-sm" style="color: var(--text)">Valeur d'abord <span style="color: var(--orange); font-weight: 600">individuelle</span> — impact orga plus lent</div>
</div>

<div class="highlight-box mt-3" style="padding: 0.5rem 0.85rem">
<span style="color: var(--text); font-size: 0.9rem">La code review = levier plus <strong style="color: var(--blue)">collectif et transparent</strong>.</span>
</div>

</div>

</div>

---
layout: MainLayout
---

# Les Standards — le vrai actif

<div style="color: var(--text-2); font-size: 0.95rem; margin-top: 0.5rem">
Pas juste "une IA qui lit du code". Des bonnes pratiques formalisées, activables dans le workflow, et enrichies avec le temps.
</div>

<div class="grid grid-cols-4 gap-4 mt-6">

<div class="card" style="text-align: center; padding: 1rem">
<div style="color: var(--blue); font-weight: 700; font-size: 1.1rem; margin-bottom: 0.35rem">QUOI</div>
<div style="color: var(--text-2); font-size: 0.85rem">Le contenu — ce qu'on veut faire appliquer</div>
</div>

<div class="card" style="text-align: center; padding: 1rem">
<div style="color: var(--blue); font-weight: 700; font-size: 1.1rem; margin-bottom: 0.35rem">POURQUOI</div>
<div style="color: var(--text-2); font-size: 0.85rem">La raison — pourquoi cette pratique existe</div>
</div>

<div class="card" style="text-align: center; padding: 1rem">
<div style="color: var(--blue); font-weight: 700; font-size: 1.1rem; margin-bottom: 0.35rem">PÉRIMÈTRE</div>
<div style="color: var(--text-2); font-size: 0.85rem">Les filtres — où elle s'applique</div>
</div>

<div class="card" style="text-align: center; padding: 1rem">
<div style="color: var(--blue); font-weight: 700; font-size: 1.1rem; margin-bottom: 0.35rem">COMMENT</div>
<div style="color: var(--text-2); font-size: 0.85rem">Les instructions pour l'IA</div>
</div>

</div>

<div class="highlight-box mt-8" style="padding: 0.75rem 1.25rem; text-align: center">
<span style="color: var(--text); font-size: 1rem">Transformer une bonne pratique en quelque chose de compris par une machine, mais <strong style="color: var(--blue)">maintenable par des humains</strong>.</span>
</div>

---
layout: MainLayout
---

# Le workflow de review

<div class="flex items-center justify-center gap-2 mt-8">
  <div class="flow-node" style="border-color: var(--purple); color: var(--purple)">Webhook<br/><span style="font-size: 0.6rem; color: var(--text-3)">MR prête</span></div>
  <div class="flow-arrow">→</div>
  <div class="flow-node" style="border-color: var(--blue); color: var(--blue)">Triage<br/><span style="font-size: 0.6rem; color: var(--text-3)">Assigne les standards</span></div>
  <div class="flow-arrow">→</div>
  <div style="display: flex; flex-direction: column; align-items: center; gap: 0.2rem">
    <div class="flow-node" style="border-color: var(--green); color: var(--green); font-size: 0.75rem; padding: 0.3rem 0.65rem">Reviewer 1</div>
    <div class="flow-node" style="border-color: var(--green); color: var(--green); font-size: 0.75rem; padding: 0.3rem 0.65rem">Reviewer 2</div>
    <div class="flow-node" style="border-color: var(--green); color: var(--green); font-size: 0.75rem; padding: 0.3rem 0.65rem">Reviewer N</div>
  </div>
  <div class="flow-arrow">→</div>
  <div class="flow-node" style="border-color: var(--orange); color: var(--orange)">Auditor<br/><span style="font-size: 0.6rem; color: var(--text-3)">Filtre les faux positifs</span></div>
  <div class="flow-arrow">→</div>
  <div class="flow-node" style="border-color: var(--red); color: var(--red)">Rapport<br/><span style="font-size: 0.6rem; color: var(--text-3)">Commentaire MR</span></div>
  <div class="flow-arrow">→</div>
  <div class="flow-node" style="border-color: var(--purple); color: var(--purple)">Feedback<br/><span style="font-size: 0.6rem; color: var(--text-3)">Emojis, annotations</span></div>
</div>

<div class="mt-10 text-center" style="color: var(--text-2); font-size: 0.95rem">
Pas un prompt unique envoyé à un modèle — un <span style="color: var(--text); font-weight: 600">workflow structuré, multi-agents</span>, avec des rôles distincts.
</div>

---
layout: MainLayout
---

# L'épreuve du réel → V2

<div class="grid grid-cols-3 gap-5 mt-5">

<div class="card" style="border-top: 3px solid var(--red)">
<div style="color: var(--red); font-weight: 600; margin-bottom: 0.5rem">Ce qui coinçait (V1)</div>
<div style="color: var(--text-2); font-size: 0.85rem; line-height: 1.6">
Commentaires trop longs et verbeux. Mal intégrés dans le diff GitLab. Interaction rigide (syntaxe à apprendre). Déclenchement manuel oublié. Trop de concepts exposés aux devs. Architecture over-engineered.
</div>
</div>

<div class="card" style="border-top: 3px solid var(--green)">
<div style="color: var(--green); font-weight: 600; margin-bottom: 0.5rem">Ce qui a changé (V2)</div>
<div style="color: var(--text-2); font-size: 0.85rem; line-height: 1.6">
Déclenchement automatique au Ready For Review. Commentaires concis et bien ancrés dans le diff. Interaction conversationnelle naturelle. MCP = agents autonomes. YAGNI partout — moins d'agents, moins de concepts.
</div>
</div>

<div class="card" style="border-top: 3px solid var(--blue)">
<div style="color: var(--blue); font-weight: 600; margin-bottom: 0.5rem">La leçon</div>
<div style="color: var(--text-2); font-size: 0.85rem; line-height: 1.6">
La V2 n'est pas une V1 plus riche — c'est une V1 à qui on a retiré tout ce qui créait de la friction. Le plus gros progrès n'a pas été de rendre l'outil plus puissant, mais plus simple.
</div>
</div>

</div>

<div class="highlight-box mt-6" style="padding: 0.75rem 1.25rem; text-align: center">
<span style="color: var(--text); font-size: 1rem"><strong style="color: var(--blue)">20% implémentation, 80% adoption</strong> — le problème n'était pas les devs, c'était la friction.</span>
</div>

---
layout: MainLayout
---

# Communiquer autrement

<div style="color: var(--text-2); margin-top: 0.5rem">

Le kick-off V1 était un échec : trop long, trop dense, trop de name dropping technique. Les devs n'ont retenu qu'une chose — c'était compliqué.

</div>

<div class="grid grid-cols-2 gap-6 mt-5">

<div class="card" style="padding: 1rem 1.25rem">
<div style="color: var(--purple); font-weight: 700; font-size: 1.05rem; margin-bottom: 0.35rem">Progressivement</div>
<div style="color: var(--text-2); font-size: 0.85rem; line-height: 1.5">Révéler la valeur étape par étape. Une feature montrée trop tôt est vue puis oubliée. Montrée au bon moment, elle répond à un vrai besoin.</div>
</div>

<div class="card" style="padding: 1rem 1.25rem">
<div style="color: var(--blue); font-weight: 700; font-size: 1.05rem; margin-bottom: 0.35rem">Par les pairs</div>
<div style="color: var(--text-2); font-size: 0.85rem; line-height: 1.5">Un bon retour d'un collègue vaut plus qu'une démo du créateur. Encourager les devs à partager leurs retours eux-mêmes. La valeur circule mieux entre pairs.</div>
</div>

<div class="card" style="padding: 1rem 1.25rem">
<div style="color: var(--green); font-weight: 700; font-size: 1.05rem; margin-bottom: 0.35rem">Collectif</div>
<div style="color: var(--text-2); font-size: 0.85rem; line-height: 1.5">Tant que l'outil reste "mon projet IA", il reste périphérique. À partir du moment où il devient un sujet d'équipe, il commence à vivre.</div>
</div>

<div class="card" style="padding: 1rem 1.25rem">
<div style="color: var(--orange); font-weight: 700; font-size: 1.05rem; margin-bottom: 0.35rem">Simple</div>
<div style="color: var(--text-2); font-size: 0.85rem; line-height: 1.5">Au lieu de tout montrer d'un coup, expliquer une seule chose : comment déclencher une review. Le reste viendra naturellement.</div>
</div>

</div>

---
layout: MainLayout
---

# Ce qu'on a appris

<div class="grid grid-cols-2 gap-6 mt-5">

<div class="card" style="padding: 1.25rem; border-left: 3px solid var(--blue)">
<div style="color: var(--blue); font-weight: 700; font-size: 1.1rem; margin-bottom: 0.35rem">Les Standards sont le vrai actif</div>
<div style="color: var(--text-2); font-size: 0.9rem; line-height: 1.5">Ce ne sont ni les prompts, ni les agents, ni le modèle. Si on ne sait pas formaliser ce qu'on veut faire appliquer, l'outil restera creux. Et ces standards doivent vivre avec les devs, pas reposer sur une seule personne.</div>
</div>

<div class="card" style="padding: 1.25rem; border-left: 3px solid var(--green)">
<div style="color: var(--green); font-weight: 700; font-size: 1.1rem; margin-bottom: 0.35rem">La DX prime sur la feature</div>
<div style="color: var(--text-2); font-size: 0.9rem; line-height: 1.5">Un clic de trop, un concept de trop, une action manuelle — tout s'accumule. Une bonne idée mal intégrée dans le workflow reste une mauvaise expérience.</div>
</div>

<div class="card" style="padding: 1.25rem; border-left: 3px solid var(--orange)">
<div style="color: var(--orange); font-weight: 700; font-size: 1.1rem; margin-bottom: 0.35rem">Faire plus avec moins</div>
<div style="color: var(--text-2); font-size: 0.9rem; line-height: 1.5">La V1 était plus impressionnante sur le papier. La V2 fait moins de choses, mais les fait au bon moment, de manière plus lisible et plus utile. La simplicité gagne toujours.</div>
</div>

<div class="card" style="padding: 1.25rem; border-left: 3px solid var(--purple)">
<div style="color: var(--purple); font-weight: 700; font-size: 1.1rem; margin-bottom: 0.35rem">L'adoption se construit</div>
<div style="color: var(--text-2); font-size: 0.9rem; line-height: 1.5">Elle ne se décrète pas avec une présentation brillante. Elle se révèle progressivement, au bon moment, portée par les pairs. L'outil doit devenir un sujet collectif, pas un projet solo.</div>
</div>

</div>

---
layout: MainLayout
---

<div class="flex items-center justify-center h-full">
<div class="text-center">
<div class="section-num">01</div>
<h1 class="!text-5xl !mb-3">Architecture</h1>
<p class="section-sub">DDD, Hexagonal, CQRS</p>
</div>
</div>

---
layout: MainLayout
---

# Les 4 couches

<div class="flex items-center justify-center mt-6 mb-8 gap-1">
  <div class="flow-node" style="border-color: var(--purple); color: var(--purple)">UserInterface</div>
  <div class="flow-arrow">→</div>
  <div class="flow-node" style="border-color: var(--blue); color: var(--blue)">Application</div>
  <div class="flow-arrow">→</div>
  <div class="flow-node" style="border-color: var(--green); color: var(--green); padding: 0.55rem 1.1rem"><strong>Domain</strong><br/><span style="font-size: 0.65rem; color: var(--text-3)">Aggregate Root</span></div>
  <div class="flow-arrow">←</div>
  <div class="flow-node" style="border-color: var(--orange); color: var(--orange)">Infrastructure</div>
</div>

<div class="grid grid-cols-2 gap-x-6 gap-y-3">

<div class="card" style="border-left: 3px solid var(--purple)">
  <div style="color: var(--purple); font-weight: 600">UserInterface</div>
  <div style="color: var(--text-3); font-size: 0.85rem">Webhooks, Controllers, MCP Toolboxes, Event Listeners, CLI</div>
</div>

<div class="card" style="border-left: 3px solid var(--blue)">
  <div style="color: var(--blue); font-weight: 600">Application</div>
  <div style="color: var(--text-3); font-size: 0.85rem">Cas d'usage — Input → Handler → Output (CQRS)</div>
</div>

<div class="card" style="border-left: 3px solid var(--green)">
  <div style="color: var(--green); font-weight: 600">Domain</div>
  <div style="color: var(--text-3); font-size: 0.85rem">Aggregates, Events, Value Objects, Interfaces (ports)</div>
</div>

<div class="card" style="border-left: 3px solid var(--orange)">
  <div style="color: var(--orange); font-weight: 600">Infrastructure</div>
  <div style="color: var(--text-3); font-size: 0.85rem">Doctrine, OpenAI, GitLab, Linear — interchangeables</div>
</div>

</div>

<div class="mt-5 text-center" style="color: var(--text-3); font-size: 0.85rem">
Le Domain ne dépend de <span style="color: var(--green); font-weight: 700">rien</span>. Chaque couche ne dépend que des couches internes.
</div>

---
layout: MainLayout
---

# Domain — le coeur métier

<div class="grid grid-cols-2 gap-8 mt-4">

<div>

<div style="color: var(--text-3); margin-bottom: 0.75rem">Aggregate Roots</div>

<div class="grid grid-cols-2 gap-2">
<div class="chip">`Review` <span style="color: var(--text-3); font-size: 0.7rem; margin-left: 0.25rem">orchestre la review</span></div>
<div class="chip">`Reviewer` <span style="color: var(--text-3); font-size: 0.7rem; margin-left: 0.25rem">un agent / standard</span></div>
<div class="chip">`Finding` <span style="color: var(--text-3); font-size: 0.7rem; margin-left: 0.25rem">constat sur le code</span></div>
<div class="chip">`Audit` <span style="color: var(--text-3); font-size: 0.7rem; margin-left: 0.25rem">valide les findings</span></div>
<div class="chip">`SupportRequest` <span style="color: var(--text-3); font-size: 0.7rem; margin-left: 0.25rem">support dev</span></div>
</div>

<div class="code-card mt-4">

**SharedKernel** — briques transverses

<span style="color: var(--text-3)">Bus commandes/requêtes, bus événements, `AggregateRoot`, `DomainEventMiddleware`</span>

</div>

</div>

<div>

<div class="code-card">

**Factory methods** — jamais de `new`

```php
$review = Review::request($version, $project, $mr);
$reviewer = Reviewer::assign($review, $standard);
```

</div>

<div class="code-card mt-3">

**Domain Events** — faits enregistrés

```php
$this->recordEvent(new ReviewerAssigned(
    reviewId: $this->review->getId(),
    reviewerId: $this->getId(),
));
```

</div>

</div>

</div>

---
layout: MainLayout
---

# Application — CQRS

<div class="text-center mb-8" style="color: var(--text-3)">Un dossier = un cas d'usage. Commandes (écriture) et Requêtes (lecture) séparées.</div>

<div class="grid grid-cols-3 gap-6">

<div class="card" style="text-align: center">
<div style="font-size: 0.7rem; text-transform: uppercase; letter-spacing: 0.1em; color: var(--text-3); margin-bottom: 0.5rem">Input</div>
<div style="font-family: monospace; color: var(--blue); font-size: 0.85rem">RequestReview\Input</div>
<div style="font-size: 0.8rem; color: var(--text-3); margin-top: 0.5rem">DTO immutable — ce qu'on veut faire</div>
</div>

<div class="card" style="text-align: center">
<div style="font-size: 0.7rem; text-transform: uppercase; letter-spacing: 0.1em; color: var(--text-3); margin-bottom: 0.5rem">Handler</div>
<div style="font-family: monospace; color: var(--blue); font-size: 0.85rem">RequestReview\Handler</div>
<div style="font-size: 0.8rem; color: var(--text-3); margin-top: 0.5rem">Un seul `__invoke()` — la logique</div>
</div>

<div class="card" style="text-align: center">
<div style="font-size: 0.7rem; text-transform: uppercase; letter-spacing: 0.1em; color: var(--text-3); margin-bottom: 0.5rem">Output</div>
<div style="font-family: monospace; color: var(--blue); font-size: 0.85rem">RequestReview\Output</div>
<div style="font-size: 0.8rem; color: var(--text-3); margin-top: 0.5rem">Le résultat (optionnel)</div>
</div>

</div>

<div class="mt-8">

```
Application/
├── Review/          RequestReview, StartTriage, PollTriage, CompleteReview...
├── Reviewer/        StartReviewer, PollReviewer, SubmitFinding...
├── Audit/           StartAudit, PollAudit...
├── Finding/         PostFinding, EvaluateFinding, ComputeFindingRating...
├── Support/         RequestSupport, StartSupport, PostSupportAnswer...
└── ...
```

</div>

---
layout: MainLayout
---

<div class="flex items-center justify-center h-full">
<div class="text-center">
<div class="section-num">02</div>
<h1 class="!text-5xl !mb-3">MCP & Sécurité</h1>
<p class="section-sub">Comment les agents accèdent à leurs outils</p>
</div>
</div>

---
layout: MainLayout
---

# MCP — Model Context Protocol

<div class="mt-6">

<div class="step-card">
<span class="step-num">1</span>
<span style="color: var(--text)">L'agent IA raisonne et décide qu'il a besoin d'une information</span>
</div>

<div class="step-card">
<span class="step-num">2</span>
<span style="color: var(--text)">Il appelle un outil via MCP — ex: <code>get_file_content</code></span>
</div>

<div class="step-card">
<span class="step-num">3</span>
<span style="color: var(--text)">Le serveur MCP <span style="color: var(--text-3)">(notre app Symfony)</span> exécute la requête</span>
</div>

<div class="step-card">
<span class="step-num">4</span>
<span style="color: var(--text)">L'agent continue son raisonnement avec le résultat</span>
</div>

</div>

<div class="mt-8 text-center">
<div class="highlight-box" style="display: inline-block">
<span style="font-size: 1.05rem; color: var(--text)">L'agent va chercher le contexte <span style="color: var(--blue); font-weight: 700">à la demande</span>, pas tout d'un coup</span>
</div>
</div>

---
layout: MainLayout
---

# Toolboxes — des outils par rôle

<div class="grid grid-cols-2 gap-5 mt-5">

<div class="card" style="border-left: 3px solid var(--blue)">
<div style="color: var(--blue); font-weight: 600; font-size: 1.1rem">Triage</div>
<div style="color: var(--text-3); font-size: 0.8rem; margin-bottom: 0.5rem">Analyse le diff, assigne les reviewers</div>
<div class="flex flex-wrap gap-1">
<span class="tool-tag">get_diff</span> <span class="tool-tag">assign_reviewer</span>
</div>
</div>

<div class="card" style="border-left: 3px solid var(--green)">
<div style="color: var(--green); font-weight: 600; font-size: 1.1rem">Reviewer</div>
<div style="color: var(--text-3); font-size: 0.8rem; margin-bottom: 0.5rem">Évalue le code par standard</div>
<div class="flex flex-wrap gap-1">
<span class="tool-tag">get_file_content</span> <span class="tool-tag">search_files</span> <span class="tool-tag">get_relevant_findings</span> <span class="tool-tag">get_similar_findings</span> <span class="tool-tag">test_evidence</span> <span class="tool-tag">submit_finding</span>
</div>
</div>

<div class="card" style="border-left: 3px solid var(--orange)">
<div style="color: var(--orange); font-weight: 600; font-size: 1.1rem">Auditor</div>
<div style="color: var(--text-3); font-size: 0.8rem; margin-bottom: 0.5rem">Valide les findings, filtre les faux positifs</div>
<div class="flex flex-wrap gap-1">
<span class="tool-tag">get_annotated_diff</span> <span class="tool-tag">search_files</span> <span class="tool-tag">get_similar_findings</span> <span class="tool-tag">test_evidence</span> <span class="tool-tag">submit_finding</span> <span class="tool-tag">suggest_standard</span>
</div>
</div>

<div class="card" style="border-left: 3px solid var(--purple)">
<div style="color: var(--purple); font-weight: 600; font-size: 1.1rem">Support & Doctor</div>
<div style="color: var(--text-3); font-size: 0.8rem; margin-bottom: 0.5rem">Support : répond sur un finding. Doctor : mêmes outils, mais sur un thread GitLab humain</div>
<div class="flex flex-wrap gap-1">
<span class="tool-tag">get_file_content</span> <span class="tool-tag">search_files</span> <span class="tool-tag">change_locale</span> <span class="tool-tag">submit_annotation</span> <span class="tool-tag">create_issue</span> <span class="tool-tag">suggest_standard</span>
</div>
</div>

</div>

---
layout: MainLayout
---

# Sécurité — un agent = un utilisateur

<div class="mt-4">

<div class="flex items-center justify-center gap-2 mb-4">
  <div class="flow-node" style="border-color: var(--blue); color: var(--blue)">Agent OpenAI</div>
  <div class="flow-arrow">→</div>
  <div class="flow-node" style="border-color: var(--purple); color: var(--purple)">Serveur MCP</div>
  <div class="flow-arrow">→</div>
  <div class="flow-node" style="border-color: var(--red); color: var(--red)">Auth</div>
  <div class="flow-arrow">→</div>
  <div class="flow-node" style="border-color: var(--yellow); color: var(--yellow)">Rôle ?</div>
  <div class="flow-arrow">→</div>
  <div class="flow-node" style="border-color: var(--green); color: var(--green)">Use Case</div>
  <div class="flow-arrow">→</div>
  <div class="flow-node" style="border-color: var(--blue); color: var(--blue)">Réponse</div>
</div>

<div class="text-center mb-2" style="color: var(--text-3); font-size: 0.85rem">
Chaque appel MCP passe par le firewall Symfony — le même que pour un utilisateur humain
</div>

<div class="text-center mb-6" style="color: var(--text-3); font-size: 0.8rem">
L'identité de l'agent porte son <span style="color: var(--blue)">rôle</span> (reviewer, auditor...) et son <span style="color: var(--blue)">contexte de session</span> (quelle review, quel reviewer)
</div>

</div>

<div class="grid grid-cols-3 gap-5">

<div class="card">
<div style="color: var(--red); font-weight: 600; margin-bottom: 0.35rem">Moindre privilège</div>
<div style="color: var(--text-3); font-size: 0.85rem">Un reviewer ne peut pas assigner d'autres reviewers. Chaque agent ne voit que les outils de sa mission.</div>
</div>

<div class="card">
<div style="color: var(--yellow); font-weight: 600; margin-bottom: 0.35rem">Isolation</div>
<div style="color: var(--text-3); font-size: 0.85rem">Le contexte de session isole chaque agent. Review A ≠ Review B.</div>
</div>

<div class="card">
<div style="color: var(--green); font-weight: 600; margin-bottom: 0.35rem">Réutilisation</div>
<div style="color: var(--text-3); font-size: 0.85rem">Firewalls et rôles Symfony standards. Les agents passent par les mêmes mécanismes qu'un humain.</div>
</div>

</div>

---
layout: MainLayout
---

<div class="flex items-center justify-center h-full">
<div class="text-center">
<div class="section-num">03</div>
<h1 class="!text-5xl !mb-3">Évolution des agents</h1>
<p class="section-sub">3 approches, 3 leçons</p>
</div>
</div>

---
layout: MainLayout
---

# Phase 1 — Function Calling <span style="color: var(--text-3); font-size: 0.9rem; margin-left: 0.5rem">symfony/ai-bundle</span>

<div class="mt-5">

<div class="flex items-center justify-center gap-1 mb-2 flex-wrap">
  <div class="flow-node" style="border-color: var(--purple); color: var(--purple); font-size: 0.75rem">App</div>
  <span style="color: var(--text-3); font-size: 0.6rem">requête</span>
  <div class="flow-arrow" style="font-size: 1rem">→</div>
  <div class="flow-node" style="border-color: var(--blue); color: var(--blue); font-size: 0.75rem">OpenAI</div>
  <div class="flow-arrow" style="font-size: 1rem">→</div>
  <div class="flow-node" style="border-color: var(--purple); color: var(--purple); font-size: 0.75rem">App</div>
  <span style="color: var(--text-3); font-size: 0.6rem">"appeler get_file"</span>
  <div class="flow-arrow" style="font-size: 1rem">→</div>
  <div class="flow-node" style="border-color: var(--green); color: var(--green); font-size: 0.75rem">Tool</div>
  <div class="flow-arrow" style="font-size: 1rem">→</div>
  <div class="flow-node" style="border-color: var(--purple); color: var(--purple); font-size: 0.75rem">App</div>
  <span style="color: var(--text-3); font-size: 0.6rem">résultat</span>
  <div class="flow-arrow" style="font-size: 1rem">→</div>
  <div class="flow-node" style="border-color: var(--blue); color: var(--blue); font-size: 0.75rem">OpenAI</div>
  <div class="flow-arrow" style="font-size: 1rem">→</div>
  <span style="color: var(--text-3); font-size: 0.75rem">...</span>
</div>

<div class="text-center mb-6" style="color: var(--text-3); font-size: 0.85rem">
Chaque tool call = un aller-retour HTTP complet. L'app orchestre la boucle.
</div>

</div>

<div class="grid grid-cols-2 gap-5">

<div class="problem-card">
<div style="color: var(--red); font-weight: 600; font-size: 0.9rem">Couplage au cycle HTTP</div>
<div style="color: var(--text-3); font-size: 0.85rem; margin-top: 0.35rem">C'est l'application qui pilote la boucle requête → tool call → exécution → renvoi. Tout est lié au cycle de vie des requêtes HTTP.</div>
</div>

<div class="problem-card">
<div style="color: var(--red); font-weight: 600; font-size: 0.9rem">Instabilité du framework</div>
<div style="color: var(--text-3); font-size: 0.85rem; margin-top: 0.35rem">Le `symfony/ai-bundle` était très expérimental. Breaking changes fréquents qui cassaient l'intégration.</div>
</div>

</div>

---
layout: MainLayout
---

# Phase 2 — Structured Output <span style="color: var(--text-3); font-size: 0.9rem; margin-left: 0.5rem">openai-php direct</span>

<div class="grid grid-cols-2 gap-8 mt-5">

<div>

### Agent = entité en BDD

```php
class Agent // Doctrine Entity
{
    public AgentName $id;   // enum
    public string $model;
    public Prompt $systemPrompt;
    public Prompt $userPrompt;
    public AgentOptions $options;
}
```

### Output structuré

Réponse JSON validée par schéma. Plus de texte libre.

</div>

<div>

<div class="problem-card">
<div style="color: var(--red); font-weight: 600">Contexte surchargé</div>
<div style="color: var(--text-3); font-size: 0.85rem; margin-top: 0.35rem">Pas d'exécution réelle des tools. Tout le contexte dans le prompt : diff, fichiers, findings... Plus c'est gros, plus le LLM perd de l'info.</div>
</div>

<div class="problem-card mt-4">
<div style="color: var(--red); font-weight: 600">Délai de publication</div>
<div style="color: var(--text-3); font-size: 0.85rem; margin-top: 0.35rem">Attendre la fin complète du traitement pour récupérer les findings. Impact direct sur le *time to first publish*.</div>
</div>

</div>

</div>

---
layout: MainLayout
---

# Phase 3 — MCP Server + Tools <span style="color: var(--green); font-size: 0.9rem; margin-left: 0.5rem">aujourd'hui</span>

<div class="grid grid-cols-3 gap-3 mt-3 mb-3">
  <div class="card" style="padding: 0.65rem 0.85rem">
    <div style="color: var(--purple); font-weight: 600; text-align: center; margin-bottom: 0.35rem; font-size: 0.85rem">Application</div>
    <div class="card-sm" style="margin-bottom: 0.15rem; color: var(--text); padding: 0.25rem 0.5rem">Lance l'agent <span style="color: var(--text-3)">(background)</span></div>
    <div class="card-sm" style="margin-bottom: 0.15rem; color: var(--text-3); padding: 0.25rem 0.5rem">Continue son travail...</div>
    <div class="card-sm" style="color: var(--text); padding: 0.25rem 0.5rem">Poll → Terminé !</div>
  </div>
  <div class="card" style="padding: 0.65rem 0.85rem">
    <div style="color: var(--blue); font-weight: 600; text-align: center; margin-bottom: 0.35rem; font-size: 0.85rem">Agent OpenAI</div>
    <div class="card-sm" style="margin-bottom: 0.15rem; color: var(--text); padding: 0.25rem 0.5rem">Raisonne</div>
    <div class="card-sm" style="margin-bottom: 0.15rem; color: var(--blue); padding: 0.25rem 0.5rem">→ `get_file_content`</div>
    <div class="card-sm" style="margin-bottom: 0.15rem; color: var(--blue); padding: 0.25rem 0.5rem">→ `submit_finding`</div>
    <div class="card-sm" style="color: var(--text); padding: 0.25rem 0.5rem">Résultat structuré</div>
  </div>
  <div class="card" style="padding: 0.65rem 0.85rem">
    <div style="color: var(--green); font-weight: 600; text-align: center; margin-bottom: 0.35rem; font-size: 0.85rem">Serveur MCP</div>
    <div class="card-sm" style="margin-bottom: 0.15rem; color: var(--text-3); padding: 0.25rem 0.5rem">...</div>
    <div class="card-sm" style="margin-bottom: 0.15rem; color: var(--text); padding: 0.25rem 0.5rem">Exécute + répond</div>
    <div class="card-sm" style="margin-bottom: 0.15rem; color: var(--text); padding: 0.25rem 0.5rem">Exécute + répond</div>
    <div class="card-sm" style="color: var(--text-3); padding: 0.25rem 0.5rem">...</div>
  </div>
</div>

<div class="text-center mb-3">
<div class="highlight-box green" style="display: inline-block; padding: 0.6rem 1.25rem">
<span style="font-size: 0.95rem; color: var(--text)">L'application ne pilote plus les tools — <strong style="color: var(--green)">l'agent est autonome</strong></span>
</div>
</div>

<div class="grid grid-cols-4 gap-2">
<div class="card-sm" style="text-align: center; padding: 0.35rem 0.5rem"><strong style="color: var(--green); font-size: 0.8rem">Contexte à la demande</strong><br/><span style="font-size: 0.65rem; color: var(--text-3)">L'agent demande ce dont il a besoin</span></div>
<div class="card-sm" style="text-align: center; padding: 0.35rem 0.5rem"><strong style="color: var(--green); font-size: 0.8rem">Findings temps réel</strong><br/><span style="font-size: 0.65rem; color: var(--text-3)">submit_finding exécuté immédiatement</span></div>
<div class="card-sm" style="text-align: center; padding: 0.35rem 0.5rem"><strong style="color: var(--green); font-size: 0.8rem">Extensibilité</strong><br/><span style="font-size: 0.65rem; color: var(--text-3)">1 outil = 1 méthode #[McpTool]</span></div>
<div class="card-sm" style="text-align: center; padding: 0.35rem 0.5rem"><strong style="color: var(--green); font-size: 0.8rem">Fire & forget</strong><br/><span style="font-size: 0.65rem; color: var(--text-3)">On lance et on passe à autre chose</span></div>
</div>

---
layout: MainLayout
---

# Comparatif des 3 phases

<div class="mt-6">

|                          | <span style="color: var(--text-3)">Function Calling</span> | <span style="color: var(--text-3)">Structured Output</span> | <span style="color: var(--green)">MCP Tools</span> |
|--------------------------|:---:|:---:|:---:|
| **Librairie** | <span style="font-size: 0.85rem">symfony/ai-bundle</span> | <span style="font-size: 0.85rem">openai-php direct</span> | <span style="font-size: 0.85rem; color: var(--green)">openai-php + mcp-bundle</span> |
| **Config agent** | <span style="font-size: 0.85rem">Framework</span> | <span style="font-size: 0.85rem">Entité Doctrine</span> | <span style="font-size: 0.85rem; color: var(--green)">Interface Agent&lt;T&gt;</span> |
| **Exécution tools** | <span style="font-size: 0.85rem">Boucle HTTP sync</span> | <span style="font-size: 0.85rem">Pas d'exécution</span> | <span style="font-size: 0.85rem; color: var(--green)">Autonome via MCP</span> |
| **Contexte** | <span style="font-size: 0.85rem">Géré par framework</span> | <span style="font-size: 0.85rem">Tout dans le prompt</span> | <span style="font-size: 0.85rem; color: var(--green)">À la demande</span> |
| **Autonomie** | <span style="font-size: 0.85rem">Faible</span> | <span style="font-size: 0.85rem">Moyenne</span> | <span style="font-size: 0.85rem; color: var(--green)">Forte</span> |
| **Time to publish** | <span style="font-size: 0.85rem">Lent</span> | <span style="font-size: 0.85rem">Lent</span> | <span style="font-size: 0.85rem; color: var(--green)">Rapide</span> |

</div>

---
layout: MainLayout
---

<div class="flex items-center justify-center h-full">
<div class="text-center">
<div class="section-num">04</div>
<h1 class="!text-5xl !mb-3">Pipeline asynchrone</h1>
<p class="section-sub">Symfony Messenger & RabbitMQ</p>
</div>
</div>

---
layout: MainLayout
---

# Le pipeline de review

<div class="flex items-center justify-center gap-2 mt-6">
  <div class="flow-node" style="border-color: var(--purple); color: var(--purple)">Webhook<br/><span style="font-size: 0.6rem; color: var(--text-3)">GitLab</span></div>
  <div class="flow-arrow">→</div>
  <div class="flow-node" style="border-color: var(--blue); color: var(--blue)">Triage<br/><span style="font-size: 0.6rem; color: var(--text-3)">Standards</span></div>
  <div class="flow-arrow">→</div>
  <div style="display: flex; flex-direction: column; align-items: center; gap: 0.2rem">
    <div class="flow-node" style="border-color: var(--green); color: var(--green); font-size: 0.7rem; padding: 0.25rem 0.65rem">Reviewer 1</div>
    <div class="flow-node" style="border-color: var(--green); color: var(--green); font-size: 0.7rem; padding: 0.25rem 0.65rem">Reviewer 2</div>
    <div class="flow-node" style="border-color: var(--green); color: var(--green); font-size: 0.7rem; padding: 0.25rem 0.65rem">Reviewer N</div>
    <span style="font-size: 0.6rem; color: var(--text-3)">En parallèle</span>
  </div>
  <div class="flow-arrow">→</div>
  <div class="flow-node" style="border-color: var(--orange); color: var(--orange)">Audit<br/><span style="font-size: 0.6rem; color: var(--text-3)">Faux positifs</span></div>
  <div class="flow-arrow">→</div>
  <div class="flow-node" style="border-color: var(--red); color: var(--red)">Rapport<br/><span style="font-size: 0.6rem; color: var(--text-3)">MR comment</span></div>
</div>

<div class="mt-8 text-center" style="color: var(--text-3)">
Chaque transition = un <strong style="color: var(--blue)">domain event</strong>. Aucune étape ne connaît la suivante.
</div>

<div class="grid grid-cols-2 gap-6 mt-6">

<div>

### Domain Events

Un aggregate enregistre un événement → le `DomainEventMiddleware` le capture **après** le commit → le listener dispatch des **commandes async**

</div>

<div>

### Exemple

```
ReviewerAssigned (événement)
  → PublishReviewReport  (transport: async)
  → StartReviewer        (transport: review)
```

Le listener ne contient aucune logique métier.

</div>

</div>

---
layout: MainLayout
---

# Les 3 transports RabbitMQ

<div class="grid grid-cols-3 gap-5 mt-7">

<div class="card" style="border-top: 3px solid var(--purple)">
<div style="color: var(--purple); font-weight: 700; font-size: 1.15rem; margin-bottom: 0.25rem">events</div>
<div style="color: var(--text-2); font-size: 0.85rem; margin-bottom: 0.5rem">Distribution des domain events</div>
<div style="color: var(--text-3); font-size: 0.8rem; line-height: 1.5">Les événements sont wrappés et envoyés après le commit. Garantit le découplage entre la logique métier et les réactions.</div>
</div>

<div class="card" style="border-top: 3px solid var(--blue)">
<div style="color: var(--blue); font-weight: 700; font-size: 1.15rem; margin-bottom: 0.25rem">review</div>
<div style="color: var(--text-2); font-size: 0.85rem; margin-bottom: 0.5rem">Orchestration des agents IA</div>
<div style="color: var(--text-3); font-size: 0.8rem; line-height: 1.5">Le pipeline critique : `StartTriage`, `StartReviewer`, `StartAudit`. Isolé pour ne jamais être bloqué.</div>
</div>

<div class="card" style="border-top: 3px solid var(--orange)">
<div style="color: var(--orange); font-weight: 700; font-size: 1.15rem; margin-bottom: 0.25rem">async</div>
<div style="color: var(--text-2); font-size: 0.85rem; margin-bottom: 0.5rem">Travail général</div>
<div style="color: var(--text-3); font-size: 0.8rem; line-height: 1.5">Rapports, findings, commentaires, synchronisations. Peut être saturé sans impacter les agents.</div>
</div>

</div>

<div class="mt-7 text-center">
<div class="highlight-box" style="display: inline-block; text-align: left">
<span style="color: var(--text)">Séparation = <strong style="color: var(--blue)">pas de blocage mutuel</strong></span><br/>
<span style="color: var(--text-3); font-size: 0.85rem">Queues engorgées ? K8s scale horizontalement les workers. Côté web (MCP + webhooks), scaling vertical du pod.</span>
</div>
</div>

---
layout: MainLayout
---

# Le pattern de polling

<div class="mt-4">

<div class="flex items-center gap-4 justify-center mb-2">
  <div class="card-sm" style="text-align: center; min-width: 110px"><div style="width: 10px; height: 10px; border-radius: 50%; background: var(--green); margin: 0 auto 0.3rem"></div><span style="color: var(--text); font-size: 0.75rem">Lance l'agent</span><br/><span style="color: var(--text-3); font-size: 0.65rem">(background)</span></div>
  <span style="color: var(--text-3); font-size: 0.6rem">5s →</span>
  <div class="card-sm" style="text-align: center; min-width: 85px"><div style="width: 10px; height: 10px; border-radius: 50%; background: var(--blue); margin: 0 auto 0.3rem"></div><span style="color: var(--text); font-size: 0.75rem">Poll</span><br/><span style="color: var(--text-3); font-size: 0.65rem">En cours...</span></div>
  <span style="color: var(--text-3); font-size: 0.6rem">5s →</span>
  <div class="card-sm" style="text-align: center; min-width: 85px"><div style="width: 10px; height: 10px; border-radius: 50%; background: var(--blue); margin: 0 auto 0.3rem"></div><span style="color: var(--text); font-size: 0.75rem">Poll</span><br/><span style="color: var(--text-3); font-size: 0.65rem">En cours...</span></div>
  <span style="color: var(--text-3); font-size: 0.6rem">5s →</span>
  <div class="card-sm" style="text-align: center; min-width: 85px"><div style="width: 10px; height: 10px; border-radius: 50%; background: var(--green); margin: 0 auto 0.3rem"></div><span style="color: var(--green); font-size: 0.75rem; font-weight: 600">Terminé !</span></div>
  <span style="color: var(--text-3); font-size: 0.6rem">→</span>
  <div class="card-sm" style="text-align: center; min-width: 110px"><div style="width: 10px; height: 10px; border-radius: 50%; background: var(--purple); margin: 0 auto 0.3rem"></div><span style="color: var(--text); font-size: 0.75rem">ReviewerDone</span><br/><span style="color: var(--text-3); font-size: 0.65rem">→ étape suivante</span></div>
</div>

</div>

<div class="mt-8 text-center">
<div class="highlight-box" style="display: inline-block; text-align: left">
<strong style="color: var(--blue)">Le polling a peu d'intérêt en soi</strong><span style="color: var(--text)"> — avec MCP, toutes les actions importantes (submit_finding, etc.) sont exécutées en temps réel par le serveur.</span><br/>
<span style="color: var(--text-3); font-size: 0.85rem">Le poll final ne sert qu'à mettre à jour l'état de l'aggregate (terminé, annulé, échoué).</span>
</div>
</div>

---
layout: MainLayout
---

# Error handling & retry

<div class="grid grid-cols-2 gap-8 mt-5">

<div>

### Retry au niveau domaine

<div class="flex flex-col items-center gap-1 mt-3">
  <div class="card-sm" style="text-align: center; color: var(--text)">Agent échoue <span style="color: var(--text-3)">(timeout, erreur, incomplet)</span></div>
  <span style="color: var(--text-3)">↓</span>
  <div class="card-sm" style="text-align: center; color: var(--text)">Tentatives &lt; 3 ?</div>
  <div class="flex gap-3 mt-1">
    <div class="card-sm" style="text-align: center; flex: 1"><strong style="color: var(--green); font-size: 0.8rem">OUI</strong><br/><span style="font-size: 0.75rem; color: var(--text-3)">restart() → nouveau cycle</span></div>
    <div class="card-sm" style="text-align: center; flex: 1"><strong style="color: var(--red); font-size: 0.8rem">NON</strong><br/><span style="font-size: 0.75rem; color: var(--text-3)">Cancelled → pipeline continue</span></div>
  </div>
</div>

<div class="mt-3" style="font-size: 0.75rem; color: var(--text-3)">
Compteur porté par l'historique de chat OpenAI — résistant aux redéploiements.
</div>

</div>

<div>

### Retry au niveau Messenger

<div class="mt-3" style="color: var(--text-3); font-size: 0.85rem">

Si une exception remonte au-delà du handler :

<div class="grid grid-cols-2 gap-2 mt-3">
  <div class="card-sm" style="text-align: center"><span style="font-size: 0.7rem; color: var(--text-3)">1ère retry</span><br/><span style="font-family: monospace; color: var(--blue)">30s</span></div>
  <div class="card-sm" style="text-align: center"><span style="font-size: 0.7rem; color: var(--text-3)">2ème retry</span><br/><span style="font-family: monospace; color: var(--blue)">5 min</span></div>
  <div class="card-sm" style="text-align: center"><span style="font-size: 0.7rem; color: var(--text-3)">3ème retry</span><br/><span style="font-family: monospace; color: var(--blue)">5 min</span></div>
  <div class="card-sm" style="text-align: center"><span style="font-size: 0.7rem; color: var(--text-3)">Échec final</span><br/><span style="font-family: monospace; color: var(--red)">failed</span></div>
</div>

<div style="font-size: 0.75rem; color: var(--text-3); margin-top: 0.5rem">Backoff exponentiel : 30s × 10, plafonné à 5 min</div>

</div>

### Timeout

Chaque agent a une **durée limite de 10 min**. Dépassement = annulation forcée côté OpenAI.

</div>

</div>

---
layout: MainLayout
---

# Dégradation gracieuse

<div style="color: var(--text-3); text-align: center; margin-bottom: 2rem">Le pipeline ne s'arrête jamais complètement</div>

<div class="grid grid-cols-3 gap-6">

<div class="card" style="text-align: center">
<div style="color: var(--green); font-weight: 700; font-size: 1.2rem">Reviewer</div>
<div style="color: var(--red); font-size: 0.8rem; margin-bottom: 0.6rem">échoue</div>
<div style="color: var(--text-3); font-size: 0.85rem; line-height: 1.5">Les autres reviewers continuent. L'audit se lance avec les findings disponibles.</div>
</div>

<div class="card" style="text-align: center">
<div style="color: var(--blue); font-weight: 700; font-size: 1.2rem">Triage</div>
<div style="color: var(--red); font-size: 0.8rem; margin-bottom: 0.6rem">échoue</div>
<div style="color: var(--text-3); font-size: 0.85rem; line-height: 1.5">La review passe directement en phase d'audit, sans assignation de reviewers.</div>
</div>

<div class="card" style="text-align: center">
<div style="color: var(--orange); font-weight: 700; font-size: 1.2rem">Audit</div>
<div style="color: var(--red); font-size: 0.8rem; margin-bottom: 0.6rem">échoue</div>
<div style="color: var(--text-3); font-size: 0.85rem; line-height: 1.5">La review est marquée auditée. Le rapport est publié avec les findings existants.</div>
</div>

</div>

<div class="mt-8 text-center">
<div class="highlight-box green" style="display: inline-block">
<span style="font-size: 1.05rem; color: var(--text)"><strong style="color: var(--green)">Mieux vaut une review partielle — voire aucune review —</strong><br/>qu'une review qui coûte 50$ à cause d'un retry incontrôlé</span>
</div>
</div>

---
layout: MainLayout
---

<div class="flex items-center justify-center h-full">
<div class="text-center">
<div class="section-num">05</div>
<h1 class="!text-5xl !mb-3">Context engineering</h1>
<p class="section-sub">Prompts, triage, recherche sémantique</p>
</div>
</div>

---
layout: MainLayout
---

# Prompts Twig & triage

<div class="grid grid-cols-2 gap-6 mt-4">

<div>

### Templates dynamiques

<div style="color: var(--text-2); font-size: 0.9rem; margin-top: 0.5rem">

Chaque agent a ses propres templates Twig :

- `system.md.twig` — rôle, règles, contraintes
- `user.md.twig` — contexte spécifique de la tâche

Le rendu injecte : standard, findings passés, métadonnées MR, etc.

</div>

<div class="highlight-box mt-4" style="padding: 0.65rem 1rem">
<span style="color: var(--text)">Le prompt + MCP = les deux sont complémentaires. Le prompt donne le cadre, MCP donne l'accès au contexte à la demande.</span>
</div>

</div>

<div>

### Heuristiques du triage

<div class="card mt-2" style="padding: 0.6rem 0.85rem">
<div style="color: var(--blue); font-weight: 600; font-size: 0.85rem">Manifest-first</div>
<div style="color: var(--text-2); font-size: 0.8rem">Regarde la liste des fichiers + tailles avant de lire le diff</div>
</div>

<div class="card mt-2" style="padding: 0.6rem 0.85rem">
<div style="color: var(--blue); font-weight: 600; font-size: 0.85rem">Cap 6 reviewers</div>
<div style="color: var(--text-2); font-size: 0.8rem">Si &gt; 6 standards matchent, priorise les généralistes</div>
</div>

<div class="card mt-2" style="padding: 0.6rem 0.85rem">
<div style="color: var(--blue); font-weight: 600; font-size: 0.85rem">Seuil de matérialité</div>
<div style="color: var(--text-2); font-size: 0.8rem">Ignore les changements triviaux (≤5 lignes)</div>
</div>

<div class="card mt-2" style="padding: 0.6rem 0.85rem">
<div style="color: var(--blue); font-weight: 600; font-size: 0.85rem">Budget tool calls</div>
<div style="color: var(--text-2); font-size: 0.8rem">0 appels get_diff par défaut, max 5 si ambiguïté</div>
</div>

</div>

</div>

---
layout: MainLayout
---

# Matching par globs + recherche sémantique

<div class="grid grid-cols-2 gap-8 mt-4">

<div>

### Globs : matching déterministe

<div style="color: var(--text-2); font-size: 0.9rem; margin-top: 0.5rem">

Chaque standard définit des patterns de fichiers :

</div>

<div class="card mt-3" style="padding: 0.6rem 0.85rem">
<div style="color: var(--green); font-weight: 600; font-size: 0.85rem">globs</div>
<div style="color: var(--text-2); font-size: 0.8rem"><code>src/**/*.php</code>, <code>*.yaml</code> — inclusion</div>
</div>

<div class="card mt-2" style="padding: 0.6rem 0.85rem">
<div style="color: var(--red); font-weight: 600; font-size: 0.85rem">excludeGlobs</div>
<div style="color: var(--text-2); font-size: 0.8rem"><code>tests/**</code>, <code>migrations/**</code> — exclusion</div>
</div>

<div style="color: var(--text-3); font-size: 0.85rem; margin-top: 0.75rem">
Rapide et déterministe — élimine les standards non pertinents. L'agent triage affine avec le jugement.
</div>

</div>

<div>

### Embeddings : recherche par sens

<div style="color: var(--text-2); font-size: 0.9rem; margin-top: 0.5rem">

Chaque finding est converti en **texte canonique** :

</div>

<div class="code-card mt-3" style="padding: 0.5rem 0.75rem">

```
[StandardName] issue | impact | fix | fichier
```

</div>

<div class="mt-3">

| Usage | Modèle | Dimensions |
|-------|--------|------------|
| Findings | text-embedding-3-large | 256 |
| Fichiers | text-embedding-3-small | 512 |

</div>

<div style="color: var(--text-2); font-size: 0.85rem; margin-top: 0.5rem">
Similarité cosine via <strong style="color: var(--text)">pgvector</strong> (SQL natif). Seuil : <strong style="color: var(--text)">0.78</strong>.
</div>

</div>

</div>

---
layout: MainLayout
---

<div class="flex items-center justify-center h-full">
<div class="text-center">
<div class="section-num">06</div>
<h1 class="!text-5xl !mb-3">Feedback & apprentissage</h1>
<p class="section-sub">Emojis, rating, curation</p>
</div>
</div>

---
layout: MainLayout
---

# Évaluation & qualité

<div class="grid grid-cols-2 gap-8 mt-3">

<div>

### Le dev réagit, le système apprend

<div class="flex items-center justify-center gap-2 mt-3 mb-3">
  <div class="flow-node" style="border-color: var(--purple); color: var(--purple); font-size: 0.75rem">Finding posté</div>
  <div class="flow-arrow">→</div>
  <div class="flow-node" style="border-color: var(--blue); color: var(--blue); font-size: 0.75rem">Emoji</div>
  <div class="flow-arrow">→</div>
  <div class="flow-node" style="border-color: var(--orange); color: var(--orange); font-size: 0.75rem">Rating</div>
  <div class="flow-arrow">→</div>
  <div class="flow-node" style="border-color: var(--green); color: var(--green); font-size: 0.75rem">Qualité</div>
</div>

<div class="grid grid-cols-4 gap-2">
  <div class="card-sm" style="text-align: center">❤️<br/><strong style="color: var(--green)">10</strong></div>
  <div class="card-sm" style="text-align: center">👍<br/><strong style="color: var(--blue)">7</strong></div>
  <div class="card-sm" style="text-align: center">👎<br/><strong style="color: var(--orange)">3</strong></div>
  <div class="card-sm" style="text-align: center">🗑️<br/><strong style="color: var(--red)">0</strong></div>
</div>

<div style="color: var(--text-2); font-size: 0.85rem; margin-top: 0.75rem">

Le score d'un finding (0-100) démarre **neutre à 50**. Un seul vote ne suffit pas — il faut un **consensus**. Les réactions fortes (❤️ ou 🗑️) pèsent **3x plus**.

</div>

</div>

<div>

### Score de qualité (dashboard)

<div style="color: var(--text-2); font-size: 0.85rem; margin-top: 0.5rem">

Le dashboard agrège 3 signaux en un score quotidien :

</div>

<div class="card mt-3" style="padding: 0.55rem 0.85rem">
<div style="color: var(--blue); font-weight: 600; font-size: 0.85rem">Note moyenne des findings</div>
<div style="color: var(--text-2); font-size: 0.8rem">Score principal (0-100), basé sur les évaluations emoji</div>
</div>

<div class="card mt-2" style="padding: 0.55rem 0.85rem">
<div style="color: var(--green); font-weight: 600; font-size: 0.85rem">Bonus d'engagement</div>
<div style="color: var(--text-2); font-size: 0.8rem">+15 pts max — plus les devs évaluent, plus on est confiant</div>
</div>

<div class="card mt-2" style="padding: 0.55rem 0.85rem">
<div style="color: var(--orange); font-weight: 600; font-size: 0.85rem">Bonus d'annotations</div>
<div style="color: var(--text-2); font-size: 0.8rem">±20 pts — confirmations (+), faux positifs (-), feedbacks (+)</div>
</div>

<div class="highlight-box mt-3" style="padding: 0.5rem 0.85rem">
<span style="color: var(--text); font-size: 0.85rem">Le tout est lissé par une <strong style="color: var(--blue)">moyenne mobile</strong> pondérée par le volume de findings — pour éviter la volatilité.</span>
</div>

</div>

</div>

---
layout: MainLayout
---

# Les annotations

<div style="color: var(--text-2); margin-top: 0.35rem">
Au-delà des emojis, les devs (ou l'agent support) peuvent annoter un finding pour enrichir le standard.
</div>

<div class="grid grid-cols-2 gap-8 mt-4">

<div>

### 9 types d'annotations

<div class="grid grid-cols-3 gap-2 mt-3">
  <div class="card-sm" style="text-align: center"><span style="color: var(--green); font-weight: 600">Confirmation</span><br/><span style="color: var(--text-3); font-size: 0.65rem">Le finding est pertinent</span></div>
  <div class="card-sm" style="text-align: center"><span style="color: var(--red); font-weight: 600">Faux positif</span><br/><span style="color: var(--text-3); font-size: 0.65rem">Mauvaise détection</span></div>
  <div class="card-sm" style="text-align: center"><span style="color: var(--blue); font-weight: 600">Clarification</span><br/><span style="color: var(--text-3); font-size: 0.65rem">Contexte manquant</span></div>
  <div class="card-sm" style="text-align: center"><span style="color: var(--orange); font-weight: 600">Disagreement</span><br/><span style="color: var(--text-3); font-size: 0.65rem">Conteste la sévérité</span></div>
  <div class="card-sm" style="text-align: center"><span style="color: var(--purple); font-weight: 600">Feedback</span><br/><span style="color: var(--text-3); font-size: 0.65rem">Améliore l'agent</span></div>
  <div class="card-sm" style="text-align: center"><span style="color: var(--purple); font-weight: 600">Learning</span><br/><span style="color: var(--text-3); font-size: 0.65rem">Enrichit le standard</span></div>
  <div class="card-sm" style="text-align: center"><span style="color: var(--text-3); font-weight: 600">Mitigation</span><br/><span style="color: var(--text-3); font-size: 0.65rem">Déjà compensé</span></div>
  <div class="card-sm" style="text-align: center"><span style="color: var(--text-3); font-weight: 600">Won't fix</span><br/><span style="color: var(--text-3); font-size: 0.65rem">Pas d'action</span></div>
  <div class="card-sm" style="text-align: center"><span style="color: var(--text-3); font-weight: 600">Deferred</span><br/><span style="color: var(--text-3); font-size: 0.65rem">Traité plus tard</span></div>
</div>

</div>

<div>

### Deux sources de création

<div class="card mt-3" style="padding: 0.65rem 0.85rem; border-left: 3px solid var(--blue)">
<div style="color: var(--blue); font-weight: 600; font-size: 0.9rem">Agent Support / Doctor</div>
<div style="color: var(--text-2); font-size: 0.8rem; margin-top: 0.25rem">Pendant une conversation sur un thread GitLab, l'agent crée l'annotation automatiquement via l'outil MCP <code>submit_annotation</code>.</div>
</div>

<div class="card mt-2" style="padding: 0.65rem 0.85rem; border-left: 3px solid var(--orange)">
<div style="color: var(--orange); font-weight: 600; font-size: 0.9rem">Dashboard (manuel)</div>
<div style="color: var(--text-2); font-size: 0.8rem; margin-top: 0.25rem">Un humain annote directement un standard depuis le back-office, avec ou sans finding associé.</div>
</div>

<div class="highlight-box mt-4" style="padding: 0.5rem 0.85rem">
<span style="color: var(--text); font-size: 0.85rem">Chaque type a un <strong style="color: var(--blue)">poids</strong> (de -10 à +10) qui influence le score de qualité du dashboard. Les annotations alimentent ensuite la <strong style="color: var(--blue)">curation</strong>.</span>
</div>

</div>

</div>

---
layout: MainLayout
---

# Curation des standards

<div class="grid grid-cols-2 gap-8 mt-4">

<div>

### Cycle de vie

<div class="flex items-center gap-2 mt-4 flex-wrap">
  <div class="card-sm" style="color: var(--text-3)">Draft</div>
  <span class="flow-arrow" style="font-size: 1rem">→</span>
  <div class="card-sm" style="color: var(--green); border-color: var(--green)">Published</div>
  <span class="flow-arrow" style="font-size: 1rem">→</span>
  <div class="card-sm" style="color: var(--text-3)">Archived</div>
</div>

<div class="flex items-center gap-2 mt-2 flex-wrap">
  <div class="card-sm" style="color: var(--orange); border-color: var(--orange)">Suggested</div>
  <span style="color: var(--text-3); font-size: 0.8rem">← proposé par l'auditeur ou le support</span>
</div>

<div style="color: var(--text-2); font-size: 0.85rem; margin-top: 1rem">

Chaque modification crée un **snapshot versionné** (nom, contenu, globs, modèle, effort de raisonnement) — pour savoir exactement quelles règles ont produit un finding.

</div>

<div style="color: var(--text-2); font-size: 0.85rem; margin-top: 0.75rem">

Un standard peut spécifier son propre **modèle + effort de raisonnement** — GPT-4o-mini pour le simple, o3 pour la sécurité.

</div>

</div>

<div>

### Le process de curation

<div class="mt-3 flex flex-col gap-1">

<div class="step-card" style="padding: 0.5rem 0.85rem">
<span class="step-num" style="width: 1.5rem; height: 1.5rem; font-size: 0.7rem">1</span>
<span style="color: var(--text); font-size: 0.85rem">Démarrer une session de curation pour un standard</span>
</div>

<div class="step-card" style="padding: 0.5rem 0.85rem">
<span class="step-num" style="width: 1.5rem; height: 1.5rem; font-size: 0.7rem">2</span>
<span style="color: var(--text); font-size: 0.85rem">Collecter les findings : top-rated, low-rated, annotés</span>
</div>

<div class="step-card" style="padding: 0.5rem 0.85rem">
<span class="step-num" style="width: 1.5rem; height: 1.5rem; font-size: 0.7rem">3</span>
<span style="color: var(--text); font-size: 0.85rem">Analyser : qu'est-ce qui marche ? qu'est-ce qui rate ?</span>
</div>

<div class="step-card" style="padding: 0.5rem 0.85rem">
<span class="step-num" style="width: 1.5rem; height: 1.5rem; font-size: 0.7rem">4</span>
<span style="color: var(--text); font-size: 0.85rem">Mettre à jour le standard, archiver les annotations</span>
</div>

</div>

<div class="highlight-box green mt-4" style="padding: 0.5rem 0.85rem">
<span style="color: var(--text); font-size: 0.85rem">Les findings bien notés deviennent des <strong style="color: var(--green)">few-shot examples</strong> dans le prompt du reviewer — le standard s'améliore avec l'usage.</span>
</div>

</div>

</div>

---
layout: MainLayout
---

<div class="flex items-center justify-center h-full">
<div class="text-center">
<div class="section-num">07</div>
<h1 class="!text-5xl !mb-3">Ops</h1>
<p class="section-sub">Coûts, tests, observabilité</p>
</div>
</div>

---
layout: MainLayout
---

# Cost tracking

<div class="grid grid-cols-2 gap-8 mt-4">

<div>

### Tracking par token

<div class="mt-3">

| Catégorie | Description |
|-----------|-------------|
| **inputTokens** | Prompt + contexte envoyé |
| **cachedTokens** | Servis depuis le cache (moins chers) |
| **outputTokens** | Générés par l'agent |
| **reasoningTokens** | Raisonnement interne |

</div>

<div style="color: var(--text-2); font-size: 0.85rem; margin-top: 0.75rem">
Chaque catégorie a son tarif. Chaque modèle a sa grille. Le coût est calculé par Chat et agrégé sur toute la review.
</div>

</div>

<div>

### Ce que ça permet

<div class="card mt-3" style="padding: 0.6rem 0.85rem">
<div style="color: var(--green); font-weight: 600; font-size: 0.85rem">Budget par review</div>
<div style="color: var(--text-2); font-size: 0.8rem">Combien coûte triage + N reviewers + audit ?</div>
</div>

<div class="card mt-2" style="padding: 0.6rem 0.85rem">
<div style="color: var(--blue); font-weight: 600; font-size: 0.85rem">Optimisation cache</div>
<div style="color: var(--text-2); font-size: 0.8rem">Ratio cached/input = efficacité du prompt cache</div>
</div>

<div class="card mt-2" style="padding: 0.6rem 0.85rem">
<div style="color: var(--orange); font-weight: 600; font-size: 0.85rem">Détection d'anomalies</div>
<div style="color: var(--text-2); font-size: 0.8rem">150K tokens d'input = problème de contexte</div>
</div>

<div class="card mt-2" style="padding: 0.6rem 0.85rem">
<div style="color: var(--purple); font-weight: 600; font-size: 0.85rem">Choix modèle par standard</div>
<div style="color: var(--text-2); font-size: 0.8rem">GPT-4o-mini pour le simple, o3 pour la sécu</div>
</div>

</div>

</div>

---
layout: MainLayout
---

# Stratégie de test

<div class="grid grid-cols-2 gap-8 mt-3">

<div>

### Pourquoi pas `sync://` ?

<div class="problem-card mt-2" style="padding: 0.6rem 0.85rem">
<div style="color: var(--red); font-weight: 600; font-size: 0.85rem">Le piège du transport sync</div>
<div style="color: var(--text-2); font-size: 0.8rem; margin-top: 0.25rem">Avec <code>sync://</code>, tout s'exécute synchroniquement : events → listeners → commandes → events → ... en cascade. Ce n'est <strong style="color: var(--text)">pas représentatif</strong> de la prod où chaque étape est async et indépendante.</div>
</div>

<div class="highlight-box green mt-3" style="padding: 0.6rem 0.85rem">
<div style="color: var(--green); font-weight: 600; font-size: 0.85rem">TestTransport : le meilleur des deux mondes</div>
<div style="color: var(--text-2); font-size: 0.8rem; margin-top: 0.25rem">
<strong style="color: var(--text)">Commandes</strong> → exécutées synchroniquement (on teste le résultat)<br/>
<strong style="color: var(--text)">Domain events</strong> → empilés, pas dispatchés (on asserte qu'ils ont été émis)<br/><br/>
Chaque handler est testé en isolation. Les events sont vérifiés, pas cascadés.
</div>
</div>

</div>

<div>

### FakeAgentManager + isolation

<div style="color: var(--text-2); font-size: 0.85rem; margin-top: 0.35rem">

- `setNextOutput()` → réponses déterministes
- `throwExceptionOnce()` → simule les erreurs
- Transaction rollback, temps figé, UUIDs séquentiels

</div>

### Post-conditions automatiques

<div class="card mt-2" style="padding: 0.45rem 0.75rem">
<div style="color: var(--red); font-weight: 600; font-size: 0.8rem">N+1 queries</div>
<div style="color: var(--text-2); font-size: 0.75rem">SELECT count &lt; seuil → régression détectée</div>
</div>

<div class="card mt-1" style="padding: 0.45rem 0.75rem">
<div style="color: var(--orange); font-weight: 600; font-size: 0.8rem">Domain events</div>
<div style="color: var(--text-2); font-size: 0.75rem">Tous les events empilés dans le TestTransport ont été assertés</div>
</div>

<div class="card mt-1" style="padding: 0.45rem 0.75rem">
<div style="color: var(--blue); font-weight: 600; font-size: 0.8rem">HTTP mocks</div>
<div style="color: var(--text-2); font-size: 0.75rem">Tous les mocks consommés, aucun oublié</div>
</div>

<div class="card mt-1" style="padding: 0.45rem 0.75rem">
<div style="color: var(--purple); font-weight: 600; font-size: 0.8rem">Logs</div>
<div style="color: var(--text-2); font-size: 0.75rem">Tous les logs attendus émis</div>
</div>

</div>

</div>
