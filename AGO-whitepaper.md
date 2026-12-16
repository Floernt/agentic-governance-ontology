# Agentic Governance Ontology (AGO)

**Une ontologie du pouvoir d'agir confié aux agents d'IA dans une organisation**

Version 1.0 · 16 décembre 2026 · Florian Ernotte

© Florian Ernotte. Ce texte est sous licence [Creative Commons Attribution - Pas d'Utilisation Commerciale - Partage dans les Mêmes Conditions 4.0 International (CC BY-NC-SA 4.0)](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.fr).

> Les définitions sont neutres. Les prises de position sont à la première personne.

---

## Résumé

Un agent d'IA peut envoyer un courriel, modifier un dossier, engager une dépense ou confier une tâche à un autre agent. Les outils qui contrôlent ces actions progressent vite. Ils renseignent moins bien sur l'origine du pouvoir exercé : qui l'a confié, à quel titre, et qui peut le reprendre.

L'Agentic Governance Ontology (AGO) décrit ce pouvoir. Elle définit 19 notions et 30 relations, réparties en cinq strates, de la constitution d'une organisation jusqu'à l'exécution d'une action. Son objet central est le mandat agentique : l'acte par lequel une personne ou un organe habilité confie à un agent une mission, des pouvoirs bornés et une durée. Son principe de départ tient en une phrase : la capacité technique d'agir ne donne pas la légitimité d'agir.

AGO insiste sur deux éléments. Elle remonte au-delà du responsable désigné, jusqu'à l'organe qui institue son autorité et au fondement de cet organe. Elle demande aussi si l'organisation garde les connaissances et la capacité nécessaires pour contester ses agents, les arrêter et travailler sans eux. D'autres travaux abordent l'un ou l'autre de ces points ; la section 12 les présente brièvement.

AGO s'adresse aux organisations et à ceux qui les conseillent. Le but est d'obtenir une conformité opérationnelle, au droit et à la constitution que l'organisation s'est donnée. AGO est un moyen d'y parvenir : des concepts communs pour définir les contours de chaque mandat, et pour construire une gouvernance adaptée à chaque organisation.

L'ontologie est conceptuelle. Elle s'appuie sur un kit documentaire (v0.3), qui n'est pas publié. Elle n'a pas (encore) de version formelle lisible par une machine.

---

## 1 Introduction

### 1.1 Des modèles qui répondent aux agents qui agissent

Par agent, j'entends ici un grand modèle de langage auquel on a donné des outils. Ces outils lui permettent d'agir hors de la conversation : lire une boîte de courriels, écrire dans une base de données, appeler un service, lancer un autre agent.

Deux propriétés se combinent. L'agent choisit lui-même une partie des étapes qui mènent à l'objectif. Ses sorties ne sont pas déterministes : la même demande peut produire des actions différentes. Une intégration informatique classique exécute une suite d'opérations fixée d'avance ; un agent compose la sienne.

Les erreurs peuvent alors changer de nature. Un modèle qui se trompe produit un mauvais texte, que quelqu'un peut lire avant de l'utiliser. Un agent qui se trompe peut travailler sur le mauvais dossier, envoyer un document à la mauvaise personne ou consulter des pièces auxquelles sa tâche ne lui donnait pas accès.

La gouvernance de l'IA s'est construite autour des modèles et de leurs usages : quels outils sont permis, avec quelles données, pour quoi faire. Ces questions sont pertinentes pour beaucoup de systèmes d'IA. Les agents en ajoutent beaucoup d'autres, qui sont l'objet de ce texte : **comment une organisation confie-t-elle un pouvoir d'agir à un système informatique, et comment le garde-t-elle sous son contrôle ?**

| Gouvernance de l'IA | Gouvernance agentique |
|---|---|
| Gouverner des modèles | Gouverner des agents computationnels |
| Contrôler des sorties | Contrôler des actions et leurs conséquences |
| Encadrer des usages | Encadrer des délégations  |
| Gérer des utilisateurs | Gérer des identités humaines et non humaines |
| Autoriser un déploiement | Encadrer chaque action, au moment où elle est proposée |
| Documenter la conformité | Montrer d'où vient le pouvoir d'agir |

### 1.2 Pourquoi une ontologie plutôt qu'un glossaire

Une ontologie, selon la définition de Gruber (1993), est la spécification explicite d'une conceptualisation, c'est-à-dire d'une vue simplifiée du monde adoptée dans un but donné. Un glossaire définit des mots. Une ontologie nomme les choses d'un domaine et les relations qui les unissent. Ceux qui l'adoptent s'engagent à employer ses termes de façon cohérente. Gruber précise la portée de cet engagement : il garantit la cohérence, pas la complétude. AGO ne promet donc pas de répondre à toute question sur le pouvoir des agents.

Gruber attend aussi d'une ontologie des axiomes formels, en plus des définitions en langage courant. AGO n'en a pas encore (section 13).

J'y vois deux raisons dans le cas des agents.

**La première tient à ce que les organisations n'écrivaient pas.** Une organisation peuplée d'humains peut laisser beaucoup de règles implicites. Ses membres arrivent avec des règles apprises ailleurs, dans leur famille, à l'école, et la loi encadre leur vie commune. Prenons un cas banal : dans un service, chacun sait quel responsable approuve un remboursement au-delà d'un certain montant, et cette règle n'est pas toujours consignée. Un agent raccordé aux outils du service ne la connaît pas. Il faut la lui écrire, et prévoir ce qui se passe s'il ne la respecte pas.

Les organisations n'ont pas attendu les agents pour formaliser leurs pouvoirs : statuts, délégations de signature et procédures de contrôle interne le font depuis longtemps. Le besoin est donc ancien. Ce qui est nouveau, à mon sens, c'est l'obligation de descendre jusqu'à l'action. Entre la règle et l'acte, il y avait une personne qui comprenait, adaptait ou refusait. Quand le texte oubliait un cas, un collègue comblait le trou. Et une délégation visait une fonction, alors qu'un agent demande l'action, la ressource et le moment. Un logiciel de paie applique lui aussi des règles sans interprète, mais il suit des étapes fixées d'avance ; un agent choisit une partie des siennes.

Tout ce savoir tacite peut-il être mis par écrit ? Michael Polanyi a résumé la difficulté en une phrase : nous pouvons savoir plus que nous ne pouvons dire (*The Tacit Dimension*, 1966). Je tiens la formalisation complète pour un idéal, difficile à atteindre, qu'il faut pourtant poursuivre. La raison en est le contrôle : on ne peut vérifier le respect d'une règle que si elle est formulée. Ce qui n'a pas été écrit ne vaut pas permission : quand une information manque, les règles du kit prévoient un refus ou un renvoi à une personne, jamais une autorisation implicite.

**La seconde tient aux étiquettes.** Une entreprise nomme un « Chief AI Officer », crée un comité, adopte une charte. Ces titres ne disent pas qui peut mettre un agent en service, qui peut l'arrêter, ni qui répond de ses actes. Une ontologie oblige à qualifier la fonction derrière le titre : ses pouvoirs, ses limites, ses liens avec les autres.

### 1.3 Définition et objectifs

> La gouvernance agentique désigne l'ensemble des structures institutionnelles, normatives, organisationnelles, techniques et cognitives par lesquelles une organisation constitue, distribue, encadre, supervise et révise le pouvoir d'agir confié à des agents computationnels, individuellement et collectivement, dans la poursuite de finalités déterminées.

Trois fonctions en découlent :

- **constituer** : définir les acteurs, les institutions, les rôles et les pouvoirs ;
- **orienter** : déterminer les finalités, les normes et les comportements attendus ;
- **contrôler** : vérifier, limiter, corriger et retirer les pouvoirs accordés.

La gouvernance précède l'orchestration. Répartir des tâches entre des agents suppose que quelqu'un ait décidé quels pouvoirs peuvent être répartis.

**Le but est une conformité opérationnelle.** J'entends par là la conformité au droit et à la constitution que l'organisation s'est donnée. La seconde compte autant que la première, parce que le droit laisse ici beaucoup de place. Les règles propres à l'IA interdisent ou encadrent certains usages (section 12.8). Peu de règles contraignantes visent l'agentique en tant que telle. Pour le reste s'appliquent le droit commun et les textes généraux, dont le RGPD. L'organisation doit donc écrire elle-même une bonne partie de ses règles.

L'IA agentique prend la forme d'une relation de mandat entre une personne et un agent, au sens fonctionnel précisé à la section 5.2. Il faut en définir les contours. L'ontologie y trouve son utilité : elle donne une vue d'ensemble des concepts à intégrer dans la définition de ce mandat.

AGO vise à :

- donner aux juristes, aux équipes techniques et aux directions un vocabulaire commun du pouvoir confié aux agents ;
- rattacher chaque action d'un agent à un mandat, à une finalité et à une autorité humaine ;
- rendre visibles les pouvoirs que personne n'a formellement accordés ;
- permettre à une organisation, et à ceux qui l'accompagnent, de construire une gouvernance qui lui est propre ;
- proportionner l'effort de gouvernance aux conséquences possibles ;
- préserver la capacité des personnes à comprendre, contester, arrêter et reprendre l'activité.

### 1.4 Ce qu'AGO ne fait pas

AGO décrit le pouvoir d'agir. Elle laisse hors de son champ :

- **la construction des agents.** Les modèles, les consignes et les outils de développement relèvent de la mise en œuvre.
- **la description du travail.** Objectifs, plans, tâches et résultats sont modélisés en détail par l'Agentic Ontology of Work (section 12.1).
- **l'exécution des contrôles.** Une ontologie n'empêche aucun agent d'agir. Le blocage revient à un moteur de politiques et à une passerelle.
- **la qualification juridique.** Le mandat agentique est un objet fonctionnel. Il ne préjuge ni de l'existence d'un mandat au sens du droit civil, ni de l'imputation des actes. **L'agent n'est pas traité comme une personne**.
- **la conformité.** Appliquer AGO ne garantit le respect d'aucun texte.

### 1.5 État de cette version

| Élément | État au 16 décembre 2026 |
|---|---|
| Noyau conceptuel (19 notions, 5 strates, 12 dimensions) | Proposé, sans relecture extérieure |
| Relations | 30  |
| Invariants | 14 proposés, couverture partielle par les règles du kit |
| Niveaux d'autonomie | Cinq niveaux par capacité, de A0 à A4, non éprouvés |
| Kit documentaire | v0.3, non publié ; modèles à adapter et à faire adopter |
| Version formelle (OWL, SHACL) | Inexistante |
| Mise à l'épreuve dans une organisation | À faire |

La gouvernance agentique est elle-même un domaine en construction. Les méthodes se publient vite et restent, selon moi, exploratoires, surtout pour ce qui touche à l'origine du pouvoir confié. Ce texte ne déroge pas à cette phase exploratoire.

---

## 2 Principes de conception

AGO repose sur huit principes. Les six premiers prolongent les articles 3 à 7 et 14 du modèle de constitution du kit. Ce kit, qui n'est pas publié, traduit l'ontologie en modèles de documents. Ses éléments sont cités par leur code : `RULE` pour une règle, `POL` pour une politique, `DEP` pour une étape de déploiement, `TPL` pour un modèle de fiche, et trois lettres suivies d'un numéro pour un concept (`AUT-02`). Le texte se comprend sans les consulter.

**Principe 1 : la capacité ne vaut pas autorisation.** Qu'un agent sache accomplir une action et dispose des accès nécessaires ne dit rien de son droit de l'accomplir (article 4).

**Principe 2 : tout pouvoir a une source humaine.** Chaque pouvoir exercé par un agent remonte, par une chaîne vérifiable, à une autorité humaine habilitée (article 3), puis à l'organe qui a institué cette autorité. La chaîne s'arrête sur un fondement extérieur à AGO, la loi ou les statuts (section 3.4).

**Principe 3 : un pouvoir confié est borné et révocable.** Il a un objet, un périmètre, une durée et une manière de prendre fin (article 5).

**Principe 4 : déléguer n'ajoute aucun pouvoir.** Un agent ne transmet pas plus que ce qu'il a reçu (article 6), et ne peut déléguer que si son mandat l'y autorise.

**Principe 5 : celui qui agit ne décide pas de ses propres limites.** L'exécution et le contrôle sont séparés. Un agent opérationnel ne modifie pas seul les règles qui fixent ses pouvoirs (article 7).

**Principe 6 : les personnes gardent la main.** La gouvernance se juge aussi à ce que les humains restent capables de comprendre, de décider et de reprendre (article 14).

**Principe 7 : l'effort est proportionné.** Les mêmes questions se posent à toute organisation. Le volume des documents et l'intensité des contrôles varient selon les décisions prises et/ou les conséquences possibles.

**Principe 8 : l'ontologie est indépendante des fournisseurs et des textes.** Elle ne reprend le modèle d'aucune plateforme. Le droit applicable y entre comme une source de normes, à qualifier au cas par cas, et prime sur toute règle interne (article 1).

---

## 3 Les cinq strates et les douze dimensions

### 3.1 Les strates

AGO range ses notions en cinq strates, de l'origine du pouvoir à son exercice.

| Strate | Ce qui s'y décide | Notions |
|---|---|---|
| **N5 Constitutionnel** | Les principes que les agents ne peuvent pas modifier et les finalités de l'organisation | Constitution, Organe constituant, Institution, Finalité |
| **N4 Institutionnel** | Dans le cadre fixé par N5 : qui adopte les politiques, accepte les risques, autorise, arbitre et répond | Autorité, Politique, Règle, Humain responsable |
| **N3 Organisationnel** | Qui fait quoi, avec quel mandat | Mandat, Agent, Rôle |
| **N2 Orchestration et contrôle** | Si telle action est permise, maintenant, et comment on le prouve | Décision, Contrôle, Preuve |
| **N1 Exécution** | Ce qui se passe réellement | Capacité, Outil, Action, Ressource, Effet |

Deux flux les traversent. Les pouvoirs et les contraintes descendent. Les résultats, les preuves, les incidents et les demandes de révision remontent.

```
   pouvoirs                                                   preuves
   et contraintes                                             et incidents
        │                                                          ▲
        │    N5  Constitutionnel    principes, finalités           │
        │    N4  Institutionnel     autorités, politiques, règles  │
        │    N3  Organisationnel    mandats, agents, rôles         │
        │    N2  Orchestration      décisions, contrôles, preuves  │
        │        et contrôle                                       │
        │    N1  Exécution          actions, ressources, effets    │
        ▼                                                          │
```

L'ordre des strates est celui des règles : ce qui est décidé à un niveau s'impose aux niveaux inférieurs. Il ne classe pas les personnes et ne reproduit pas l'organigramme. Une même personne peut intervenir à plusieurs niveaux, à condition de dire en quelle qualité. Dans une petite entreprise, le dirigeant peut adopter la constitution, délivrer les mandats, répondre des agents et valider leurs actions. Les niveaux intermédiaires prennent tout leur sens dans une grande organisation. Dans une petite, ils peuvent se réunir : une charte courte tient lieu de constitution et de politique, et la même personne édicte la règle, mandate et répond de l'agent. Les strates ne décrivent pas non plus une architecture logicielle.

### 3.2 Les dimensions

Les douze dimensions sont les questions à poser à toute organisation qui déploie des agents. Le kit les décline en concepts numérotés (GOV-01, AUT-02, etc.).

| Code | Dimension | Question |
|---|---|---|
| GOV | Constitutionnelle | Qui établit et révise les règles ? |
| TEL | Téléologique | Pourquoi agit-on ? |
| ACT | Actorielle | Qui agit, et qui en répond ? |
| AUT | Autorité | Au nom de qui, en vertu de quel pouvoir ? |
| NOR | Normative | Selon quelles règles ? |
| CAP | Capacitaire | Avec quels moyens ? |
| EXE | Opérationnelle | Comment l'action est-elle exécutée ? |
| ORG | Organisationnelle | Comment les agents sont-ils organisés ? |
| EPI | Épistémique | À partir de quelles connaissances ? |
| RSK | Risque et résilience | Que peut-il arriver ? |
| ASS | Assurance | Comment vérifier et démontrer ? |
| HUM | Agentivité humaine | Quel pouvoir réel les personnes conservent-elles ? |

Les strates situent, les dimensions interrogent. Trois dimensions n'ont pas de notion propre parmi les dix-neuf : ORG, EPI et RSK. La dimension épistémique appelle une suite, car un agent qui enregistre une information fausse dans une mémoire partagée peut la transformer en référence pour les autres.

### 3.3 Pourquoi partir du haut

D'après les documentations d'éditeurs consultées en décembre 2026, les outils disponibles couvrent surtout les strates N2 et N1 : registres, identités d'agents, passerelles, politiques d'exécution, journaux. Les politiques d'usage et les cadres de conformité traitent plutôt les strates N4 et N3, par des documents. Deux choses manquent le plus souvent : la strate N5, et le lien entre la règle appliquée en bas et l'acte qui l'a adoptée en haut. C'est sur ce lien que porte AGO. Ce constat vient de lectures, pas d'un relevé systématique du marché, et des travaux comme TAME (section 12.2) ont déjà une couche constitutionnelle.

Une strate haute mal pensée se paie plus bas. Une passerelle qui applique parfaitement une politique ne dit pas si la personne qui l'a écrite avait le pouvoir de le faire. Si deux services ont configuré des règles contraires, le moteur en appliquera une, sans que personne ait arbitré. Le contrôle technique fonctionne et la gouvernance est déséquilibrée.

L'inverse est vrai aussi. Une constitution sans contrôle à l'exécution reste une (simple) déclaration.

### 3.4 Qui institue l'autorité

Les strates vont du haut vers le bas, et cette présentation cache une difficulté. La constitution (N5) habilite les autorités (N4). Or il faut bien que quelqu'un adopte la constitution. Si c'est une autorité de la strate N4, elle écrit le texte dont elle tire son propre pouvoir. Si c'est une entité placée au-dessus, il faut dire qui a institué cette entité, et la question se répète sans fin.

Quatre réponses sont possibles.

| Réponse | Ce qu'elle donne | Difficulté |
|---|---|---|
| L'autorité N4 adopte la constitution | Un modèle simple | Un cercle : chacune fonde l'autre |
| Un comité supérieur l'adopte | Un auteur distinct | Une régression : qui a institué le comité ? |
| Les personnes concernées la reconnaissent | Une base dans l'adhésion | Elle aide à faire accepter un texte, mais ne désigne pas qui peut l'adopter |
| Un organe qui tient son pouvoir d'une source extérieure l'adopte | Un auteur distinct et un point d'arrêt | Il faut identifier cette source et la vérifier |

AGO retient la quatrième. Elle combine une distinction et un point d'arrêt.

**La distinction : pouvoir constituant et pouvoirs constitués.** Elle vient du droit constitutionnel. Sieyès écrivait en 1789 que « la constitution n'est pas l'ouvrage du pouvoir constitué, mais du pouvoir constituant », et ajoutait : « Aucune sorte de pouvoir délégué ne peut rien changer aux conditions de sa délégation » (*Qu'est-ce que le Tiers-État ?*, chapitre V). L'organe constituant, en N5, adopte et révise la constitution. Les autorités, en N4, exercent les pouvoirs qu'elle leur attribue et ne la modifient pas. La seconde phrase de Sieyès vaut à chaque étage d'AGO : pour l'autorité face à la constitution, pour l'agent face à son mandat.

**Le point d'arrêt : un fondement extérieur.** L'organe constituant n'est pas créé par la constitution agentique. Il existe avant elle, et tient son pouvoir du droit et des statuts de l'organisation. Prenons une société belge. Selon l'article 2:49 du Code des sociétés et des associations, « les personnes morales agissent par leurs organes dont les pouvoirs sont déterminés par le présent code, l'objet et les statuts ». Dans une SRL, chaque administrateur a le pouvoir d'accomplir « tous les actes nécessaires ou utiles à la réalisation de l'objet de la société, à l'exception de ceux que la loi réserve à l'assemblée générale » (article 5:73, § 1er), et les statuts peuvent organiser un organe collégial. Des règles comparables valent pour le conseil d'administration d'une SA (article 7:93, § 1er) et pour l'organe d'administration d'une ASBL (article 9:7, § 1er). L'organe constituant sera donc, en principe, l'organe d'administration : la gouvernance agentique porte pour l'essentiel sur l'opérationnel. Si une disposition exigeait de modifier les statuts d'une société, cette modification reviendrait à l'assemblée générale (articles 5:100 pour la SRL et 7:153 pour la SA). Cette hypothèse me paraît marginale. Une autorité publique cherchera le sien dans les textes qui l'organisent.

```
   Hors d'AGO    Droit applicable, statuts, acte fondateur
                            │ fondent
                            ▼
   N5            Organe constituant ── adopte et révise ───▶ Constitution
                                                                  │ habilite
                                                                  ▼
   N4                                                         Autorité ── délivre ──▶ Mandat (N3)
```

La boucle est rompue parce que la chaîne sort du modèle. La constitution agentique est la norme la plus haute de la gouvernance des agents. Elle n'est pas la norme la plus haute de l'organisation : elle reste soumise au droit et aux statuts. L'article premier de la constitution modèle pose déjà la « primauté du droit applicable et des engagements légitimes ».

**Et le fondement du droit lui-même ?** La question de la régression se pose aussi pour un ordre juridique, et la théorie du droit l'a longuement discutée. Kelsen arrête la chaîne à une norme fondamentale, supposée valide sans être posée par une autre. Hart l'arrête à une règle de reconnaissance, qui tient parce que les autorités du système l'acceptent. AGO n'a pas à trancher ce débat. Il lui suffit que le pouvoir de l'organe soit établi par une source qu'un tiers peut consulter.

**Trois règles en découlent.**

1. *Le fondement est cité.* La décision d'adoption mentionne la disposition légale ou statutaire dont l'organe tient son pouvoir.
2. *La qualité est déclarée.* Les strates distinguent des fonctions, pas des personnes. Dans une petite société, l'administrateur unique adopte la constitution, puis délivre des mandats. Il agit alors en deux qualités, et chaque acte dit laquelle. Comme autorité, il est tenu par la constitution tant qu'il ne l'a pas révisée selon la procédure prévue.
3. *Nul ne s'habilite lui-même.* Une autorité qui a besoin d'un pouvoir nouveau le demande à l'organe constituant, comme un agent le demande à une autorité.

**Ce que cette solution ne règle pas.** Elle établit que l'organe a le pouvoir d'adopter la constitution. Elle ne dit pas si ceux qui devront la suivre la tiendront pour juste, ni s'ils ont eu leur mot à dire. La validité et la légitimité sont deux questions, et AGO ne traite que la première. La seconde relève d'une discussion politique, au sens premier du terme, que les membres de l'organisation mènent entre eux. Une ontologie de la gouvernance agentique n'a pas à la trancher.

---

## 4 Les dix-neuf notions

Cette section définit chaque notion : ce qu'elle est, pourquoi elle existe, ses attributs principaux et les relations qui en partent. Les attributs reprennent, entre parenthèses, le nom du champ dans les modèles du kit v0.3. Les relations portent le numéro du tableau de la section 6.2.

### 4.1 Constitution
*Strate N5 · dimension GOV · GOV-01*

**Définition.** Norme interne supérieure qui fixe les principes, les autorités et la procédure de révision.

**Raison d'être.** Placer certaines règles hors de portée des agents et de ceux qui les exploitent au quotidien.

| Attribut | Description |
|---|---|
| Version (`version`) | Version datée du texte adopté |
| Adoption (`approved_by`, `approved_at`) | Organe constituant et date |
| Politiques (`policies`) | Politiques qui en découlent |

**Relations.** R21 habilite : Autorité. R25 encadre : Finalité.

**Notes.** Le kit propose un modèle en quinze articles. Il n'a aucune valeur avant son adoption par l'organe constituant de l'organisation. Le mot a un homonyme : des fournisseurs de modèles appellent « constitution » le texte qui décrit les valeurs et le comportement attendus de leur modèle. Ce texte émane du fournisseur et façonne le modèle. Celui dont il est question ici émane de l'organisation et fixe qui peut confier un pouvoir.

### 4.2 Organe constituant
*Strate N5 · dimension GOV · GOV-03, GOV-05*

**Définition.** Organe ou personne qui adopte et révise la constitution, en vertu d'un pouvoir que celle-ci ne lui donne pas.

**Raison d'être.** Donner à la constitution un auteur distinct des autorités qu'elle habilite, et arrêter la chaîne des habilitations sur un fondement vérifiable.

| Attribut | Description |
|---|---|
| Titulaire | Organe ou personne identifiés |
| Fondement externe | Disposition légale, statuts ou acte fondateur dont il tient son pouvoir |
| Domaine réservé | Ce que lui seul décide : adopter et réviser la constitution, créer ou supprimer une autorité |
| Préparation | Personne ou comité chargé de rédiger et de proposer |
| Procédure de révision | Qui propose, qui décide, avec quelle trace |

**Relations.** R32 adopte et révise : Constitution. R33 relève de : Institution.

**Notes.** Le fondement externe est obligatoire. Un renvoi à la constitution agentique elle-même n'est pas recevable. La préparation peut être confiée à un comité, l'adoption non. Le kit n'a pas de modèle pour cette notion : GOV-03 définit un organe de gouvernance au sens large, GOV-05 la procédure d'amendement. La section 3.4 explique pourquoi elle a été ajoutée.

### 4.3 Institution
*Strate N5 · dimension GOV · GOV-02*

**Définition.** Organisation dans laquelle les pouvoirs sont constitués et exercés.

**Raison d'être.** Désigner l'entité au nom de laquelle les agents agissent.

| Attribut | Description |
|---|---|
| Dénomination (`legal_name`) | Entité juridique concernée |
| Juridiction (`jurisdiction`) | Droit applicable à l'entité |
| Périmètre (`scope`) | Partie de l'organisation couverte |
| Appétence au risque (`risk_appetite`) | Risque que l'organisation accepte |

**Relations.** R1 est gouvernée par : Constitution.

### 4.4 Finalité
*Strate N5 · dimension TEL · TEL-02*

**Définition.** Raison d'être d'une activité.

**Raison d'être.** Permettre de juger une action autrement que par son succès technique.

**Attributs.** La finalité n'a pas de modèle propre dans le kit. Elle est un champ du mandat et du cas d'usage (`purpose`), complété par des critères de réussite (`success_criteria`).

**Relations.** Aucune relation n'en part.

**Notes.** Définir la réussite est un acte de gouvernance. L'exemple de la section 11 en montre l'effet.

### 4.5 Autorité
*Strate N4 · dimension AUT · AUT-01*

**Définition.** Pouvoir institutionnel de décider ou de conférer des pouvoirs, exercé par une personne ou un organe identifié.

**Raison d'être.** Donner à chaque mandat un auteur habilité. L'autorité est un pouvoir constitué : elle tient sa compétence de la constitution et ne la modifie pas.

| Attribut | Description |
|---|---|
| Fonction humaine (`human_role`) | Personne ou organe |
| Compétence institutionnelle (`competence`) | Domaine de décision |
| Limites (`delegation_limits`) | Ce qu'elle ne peut pas déléguer |
| Suppléance (`alternate`) | Qui la remplace |

**Relations.** R2 édicte : Politique. R3 délivre : Mandat. R22 agit au nom de : Institution. R24 désigne comme responsable : Humain responsable.

**Notes.** L'autorité qui délivre un mandat n'est pas toujours celle qui édicte la politique. Un membre de l'organisation peut mandater un agent dans la limite des pouvoirs de sa fonction, si la politique le permet. Il agit alors comme autorité pour cet acte, et pour lui seul (section 5.3).

### 4.6 Politique
*Strate N4 · dimension NOR · NOR-02*

**Définition.** Ensemble de prescriptions approuvées pour un périmètre.

**Raison d'être.** Traduire la constitution en choix applicables à un thème : données, délégation, supervision.

| Attribut | Description |
|---|---|
| Responsable (`owner`) | Qui la tient à jour |
| Fondement (`governed_by`) | Texte supérieur |
| Approbation (`approved_by`, `approved_at`) | Autorité et date |
| Règles (`rules`) | Règles qui l'appliquent |

**Relations.** R23 est subordonnée à : Constitution.

### 4.7 Règle
*Strate N4 · dimension NOR · NOR-03*

**Définition.** Prescription atomique assortie de conditions et d'effets.

**Raison d'être.** Rendre une politique vérifiable au moment d'une action.

| Attribut | Description |
|---|---|
| Condition (`condition`) | Situation visée |
| Effet (`effect`) | Refus ou mise en revue |
| Priorité (`priority`) | Ordre en cas de conflit |
| État d'application (`enforcement_status`) | La règle est-elle réellement appliquée ? |

**Relations.** R27 découle de : Politique.

**Notes.** Les douze règles du kit sont écrites en pseudo-expressions. Aucune n'est exécutable telle quelle.

### 4.8 Humain responsable
*Strate N4 · dimension HUM · ACT-07, HUM-02*

**Définition.** Personne chargée de rendre compte d'une activité et capable d'intervenir sur elle.

**Raison d'être.** Faire en sorte qu'aucun agent n'agisse sans que quelqu'un en réponde.

**Attributs.** Le responsable apparaît dans le champ `owner` des fiches du kit. Ses pouvoirs se lisent dans la fiche d'autorité correspondante, ses savoir-faire dans la fiche de rôle (`required_competencies`).

**Relations.** R19 peut suspendre : Agent. R20 rend compte de : Action.

**Notes.** Le responsable devrait être une personne nommée. Une équipe, un titre ou un compte technique ne peut pas rendre compte, et l'AAF l'exclut expressément (contrôle 2.1). Son départ doit entraîner un remplacement ou la suspension de l'agent, alors que le kit prévoit un suppléant sans régler le départ.

Le responsable est désigné par une autorité, directement ou par une politique qu'elle édicte. Comme il rend compte de l'action (R20), il doit en superviser le contrôle : cette tâche découle de sa responsabilité et n'a pas de relation propre.

Cette notion réunit le responsable désigné et le superviseur. Les séparer peut devenir nécessaire dans une grande organisation. Le mandant répond de la décision de confier le pouvoir, le responsable répond de son usage : ce peut être la même personne.

### 4.9 Mandat
*Strate N3 · dimension AUT · AUT-02*

**Définition.** Attribution contextualisée d'une mission et de pouvoirs à un agent, par une personne ou un organe habilité, le mandant.

**Raison d'être.** Relier l'intention humaine à l'action informatique. C'est l'objet central d'AGO.

**Attributs.** Ils sont détaillés à la section 5.2.

**Relations.** R4 est attribué à : Agent. R5 poursuit : Finalité. R6 autorise : Action. R7 est contraint par : Politique.

### 4.10 Agent
*Strate N3 · dimension ACT · ACT-03, ACT-04*

**Définition.** Système qui exécute des opérations avec une autonomie variable.

**Raison d'être.** Distinguer l'acteur informatique de la personne qui l'emploie et du logiciel qui le fait fonctionner.

| Attribut | Description |
|---|---|
| Identité technique (`technical_identity`) | Identifiant vérifiable, propre à l'agent |
| Responsable (`owner`) | Humain qui en répond |
| Rôles (`roles`) | Fonctions occupées |
| Version du modèle (`model_version`) | Version en service |
| Outils (`tools`) | Outils raccordés |
| Autonomie (`autonomy`) | Niveau par capacité (section 7) |
| Cycle de vie (`lifecycle`) | État de l'agent, de la proposition au retrait |

**Relations.** R8 occupe : Rôle. R9 possède : Capacité. R10 propose : Action. R11 sous-délègue à : Agent.

**Notes.** L'agent propose une action. Le mandat et la décision déterminent si elle peut avoir lieu.

### 4.11 Rôle
*Strate N3 · dimension ACT · ACT-06*

**Définition.** Fonction organisationnelle indépendante de celui qui l'occupe.

**Raison d'être.** Attacher une mission à une fonction, pour pouvoir remplacer un agent sans réécrire l'organisation.

| Attribut | Description |
|---|---|
| Mission (`mission`) | Ce que le rôle doit accomplir |
| Actions permises et interdites (`allowed_actions`, `prohibited_actions`) | Cadre commun à ses occupants |
| Savoir-faire requis (`required_competencies`) | Conditions pour l'occuper |

**Relations.** R29 relève de : Institution.

**Notes.** Occuper un rôle ne vaut pas mandat. Le rôle décrit une fonction, le mandat confie un pouvoir.

### 4.12 Décision
*Strate N2 · dimension EXE · EXE-04*

**Définition.** Résultat, indépendant de l'agent, de l'évaluation d'une action proposée.

**Raison d'être.** Séparer ce que l'agent veut faire de ce qu'il est autorisé à faire.

| Attribut | Description |
|---|---|
| Résultat (`decision`) | Autorisée, refusée, en attente |
| Mandat invoqué (`mandate`) | Fondement du pouvoir |
| Action visée (`action_reference`) | Action exacte |
| Empreinte (`artifact_digest`) | Version exacte du contenu approuvé |
| Validité (`decided_at`, `valid_until`) | Moment et durée |

**Relations.** R15 autorise l'exécution de : Action. R16 applique : Règle.

**Notes.** L'autorisation n'est pas une notion distincte : elle est le contenu d'une décision favorable, qui désigne déjà l'action exacte, la version du contenu et une durée de validité. L'action est l'exécution de cette décision. Une décision vise une action, et une seule : recommencer le même envoi demande une nouvelle décision.

Le modèle du kit consigne les décisions humaines (EXE-08). Les décisions automatiques relèvent du moteur de politiques et de ses journaux.

### 4.13 Contrôle
*Strate N2 · dimension ASS · ASS-01*

**Définition.** Mesure préventive, détective ou corrective.

**Raison d'être.** Vérifier une action par une voie que l'agent ne maîtrise pas.

| Attribut | Description |
|---|---|
| Type (`control_type`) | Préventif, détectif ou correctif |
| Règles et risques visés (`rules`, `risks`) | Ce qu'il applique et ce qu'il réduit |
| Mise en œuvre (`implementation_status`) | Réelle ou déclarée |
| Test (`test_status`, `test_date`) | Résultat et date |

**Relations.** R17 évalue : Action. R30 est étayé par : Preuve.

**Notes.** Une consigne donnée à l'agent dans son texte d'instructions n'est pas un contrôle indépendant. Un agent gardien (ORG-04) peut contribuer au contrôle sans le remplacer.

### 4.14 Preuve
*Strate N2 · dimension ASS · ASS-05*

**Définition.** Élément qui étaye une affirmation de maîtrise, avec ses limites.

**Raison d'être.** Permettre à un tiers de vérifier ce qui s'est passé.

| Attribut | Description |
|---|---|
| Origine (`source_reference`) | Système ou personne qui l'a produite |
| Empreinte (`digest`) | Moyen de vérifier son intégrité |
| Date (`collected_at`) | Moment du recueil |
| Conservation (`retention`) | Durée et fondement |

**Relations.** R18 atteste : Action.

**Notes.** Une preuve suffit pour une affirmation précise, jamais en général. Quatre conditions doivent être réunies :

1. le critère est écrit avant le résultat, et la réponse est oui ou non ;
2. ni l'agent ni son responsable ne peuvent modifier la pièce ;
3. elle constate l'effet réel, et pas seulement l'envoi de l'ordre ;
4. elle est datée, et elle perd sa valeur au premier changement important.

L'explication que l'agent donne de son choix est une déclaration, pas une preuve. Dans une petite structure où une seule personne administre tout, la deuxième condition demande l'aide d'un tiers.

### 4.15 Capacité
*Strate N1 · dimension CAP · CAP-01*

**Définition.** Aptitude technique à effectuer une opération.

**Raison d'être.** Nommer ce que l'agent sait faire, pour ne pas le confondre avec ce qu'il a le droit de faire.

**Attributs.** Le kit n'a pas de modèle propre. Les capacités se lisent dans les outils et les accès de l'agent.

**Relations.** Aucune relation n'en part.

**Notes.** Aucune relation ne lie directement Capacité et Action. On peut y lire le premier principe : savoir faire ne mène à l'action qu'en passant par le mandat et la décision.

### 4.16 Outil
*Strate N1 · dimension CAP · CAP-03*

**Définition.** Interface permettant une opération déterminée : une API, un serveur MCP, un connecteur.

**Raison d'être.** Identifier le moyen par lequel un agent atteint le monde extérieur.

**Attributs.** Le kit le décrit par la fiche de ressource et la fiche de fournisseur. La version approuvée compte : un outil peut changer sans changer de nom.

**Relations.** Aucune relation n'en part.

### 4.17 Action
*Strate N1 · dimension EXE · EXE-03, EXE-05*

**Définition.** Opération qu'un agent propose, puis accomplit si elle est autorisée.

**Raison d'être.** Fournir l'unité à laquelle se rattachent le mandat, la décision, l'effet et la preuve.

**Attributs.** Agent, opération, ressource visée, finalité invoquée, mandat invoqué, date. Ces données vivent dans les journaux d'exécution, hors du kit.

**Relations.** R12 mobilise : Outil. R13 affecte : Ressource. R14 produit : Effet.

**Notes.** Le kit distingue la proposition (EXE-03) de l'action exécutée (EXE-05). Le noyau les réunit pour rester lisible.

### 4.18 Ressource
*Strate N1 · dimension CAP · CAP-05*

**Définition.** Objet ou service qui peut être consulté ou modifié.

**Raison d'être.** Dire sur quoi porte un pouvoir.

| Attribut | Description |
|---|---|
| Classification (`classification`) | Sensibilité |
| Destinations approuvées (`approved_destinations`) | Où les données peuvent aller |
| Accès (`access_scope`) | Étendue de l'accès |
| Fournisseur (`provider`) | Tiers concerné |

**Relations.** Aucune relation n'en part.

### 4.19 Effet
*Strate N1 · dimension EXE · EXE-07*

**Définition.** Modification effective ou conséquence d'une activité.

**Raison d'être.** Distinguer ce que l'agent a fait de ce qui en a résulté. Un courriel envoyé est une action. Le contrat que son destinataire croit conclu est un effet.

**Attributs.** Nature, personnes ou ressources touchées, caractère réversible, réparation prévue (EXE-09).

**Relations.** Aucune relation n'en part.

---

## 5 Le pouvoir agentique

### 5.1 Cinq notions à ne pas confondre

| Notion | Ce qu'elle dit | Exemple |
|---|---|---|
| **Capacité** | Ce que l'agent sait techniquement faire | Il sait envoyer un courriel |
| **Compétence institutionnelle** | Le domaine où un acteur est habilité à intervenir | La direction commerciale décide des offres |
| **Autorité** | Le pouvoir de décider ou de conférer un pouvoir | La direction commerciale confie les relances à un agent |
| **Mandat** | La mission confiée et ses pouvoirs | Relancer les offres restées sans réponse, jusqu'au 31 mars |
| **Décision** | Ce qui autorise, ou non, cette action-ci | L'envoi de ce courriel à ce destinataire, maintenant, est autorisé |

Illustrons. Un agent peut savoir envoyer un courriel et disposer des identifiants nécessaires, sans être autorisé à envoyer celui-là dans le cadre de sa mission. Une installation peut se contenter d'une question : l'agent a-t-il accès à la messagerie ? AGO en pose quatre de plus.

Un mot demande une précaution. « Compétence » désigne à la fois un domaine de décision et un savoir-faire humain. Ce texte écrit « compétence institutionnelle » pour le premier sens et « savoir-faire » pour le second.

### 5.2 Le mandat agentique

| Attribut | Description | Champ du kit |
|---|---|---|
| Mandant | Personne ou organe qui délivre le mandat | `issuer` |
| Délégataire | Agent qui le reçoit | `delegate` |
| Finalité | Pourquoi ce pouvoir est confié | `purpose` |
| Objectif | Résultat attendu | absent |
| Actions permises | Liste positive | `allowed_actions` |
| Actions interdites | Exclusions expresses | `prohibited_actions` |
| Ressources | Ce sur quoi il porte | `resources` |
| Conditions | Faits qui doivent être réunis au moment d'agir | absent |
| Budget | Dépense et nombre d'actions | `budget_eur`, `max_actions` |
| Validation humaine | Cas où une personne doit approuver | `approval_conditions` |
| Sous-délégation | Permise ou non, et jusqu'à quel niveau | `delegation_allowed`, `max_delegation_depth` |
| Mandat parent | Mandat dont celui-ci dérive | `parent_mandate` |
| Durée | Début et fin | `valid_from`, `valid_until` |
| Révocation | Qui y met fin, et comment | `revocable` (oui ou non seulement) |
| Preuves | Ce qu'il faut conserver | absent |
| Cessation | Événements qui y mettent fin | absent |

Un mandat précis dit aussi quand agir. « Relancer les clients en retard » laisse l'agent juger du retard. « Relancer une fois le client dont la facture est impayée depuis plus de 30 jours » fixe un fait vérifiable. La condition se vérifie au moment de l'exécution : si le client a payé entre l'accord et l'envoi, la relance ne part pas.

**Une exécution défaillante se lit en remontant.** Elle trouve généralement sa cause dans un mandat défaillant, qui peut lui-même tenir à une règle défaillante, voire à une politique défaillante. Un agent reste un système dont les sorties varient, et une erreur peut survenir sous un mandat bien écrit. Mais la première question est de savoir ce que le mandat disait. C'est pourquoi toute la chaîne, de la constitution à l'action vers l'extérieur, doit être rédigée avec précision.

Le mandat en est le point central : c'est là que les textes deviennent un pouvoir d'agir. Ses contours demandent donc une définition extrêmement précise. Un critère permet de la vérifier : une personne qui n'a pas rédigé le mandat doit pouvoir dire, à sa seule lecture, si une action donnée est couverte ou non.

Ce qui n'est pas écrit dans le mandat n'est pas permis. Le silence vaut refus, y compris pour la sous-délégation : sans clause expresse, l'agent exécute lui-même ou s'arrête. La *common law* part d'une règle voisine pour les mandataires humains. Le mandataire ne peut en principe pas se substituer quelqu'un (*delegatus non potest delegare*), sauf consentement du mandant ou circonstances imprévues (Kolt, 2026).

Le droit belge du mandat retiendra la présomption inverse. Le livre 7 du Code civil, inséré par la loi du 22 juillet 2026, dispose que « la substitution est présumée autorisée, sauf preuve contraire » (article 7.4.35, § 2). La loi entre en vigueur le premier jour du douzième mois qui suit celui de sa publication (article 50), soit le 1er septembre 2027. AGO s'en écarte : la règle du silence est ici un choix de gouvernance, qui vaut dans l'organisation et pour des agents, et non la transposition d'une règle de droit. Une organisation belge a donc intérêt à écrire l'interdiction de sous-déléguer dans chaque mandat, sans compter sur le silence du texte.

Le mot est emprunté au droit, et l'emprunt a ses limites. Le mandat agentique est un objet de gouvernance interne : il dit ce que l'organisation a voulu confier. Il ne dit pas si l'organisation est engagée envers un tiers quand l'agent en sort. Les cadres techniques répondent à cette situation par un refus en amont. Un juriste demandera ce qui se passe quand le refus n'a pas fonctionné et que l'acte existe.

**L'acte hors mandat relève du droit de la responsabilité.** Supposons un mandat bien rédigé, qui limite les remises à 10 %. L'agent en accorde 20 % à un client, qui accepte. AGO n'invente pas de régime pour ce cas, parce que le droit en a déjà un.

Entre le mandant et l'organisation, la réponse dépend de leur relation, contractuelle ou extracontractuelle. Prenons un travailleur salarié en Belgique. S'il cause un dommage à l'employeur ou à des tiers dans l'exécution de son contrat, il « ne répond que de son dol et de sa faute lourde ». Il ne répond de sa faute légère « que si celle-ci présente dans son chef un caractère habituel plutôt qu'accidentel » (article 18 de la loi du 3 juillet 1978 relative aux contrats de travail). Le mandant qui n'est pas salarié relève d'autres règles. Le dépassement commis par l'agent ne prouve pas, à lui seul, une faute du mandant.

Envers le client, la question est de savoir si l'organisation est engagée. Elle relève du droit des contrats et de la représentation, qu'AGO ne tranche pas. Kolt (2026) a mené un examen comparable à partir du droit américain de l'*agency*, comme grille d'analyse et sans soutenir que ce droit s'applique tel quel aux agents d'IA. AGO apporte les pièces de la discussion : ce que le mandat permettait, qui l'avait donné, ce que l'agent a fait et quand l'organisation a réagi.

### 5.3 L'atténuation des pouvoirs

**Le premier maillon : de la personne à l'agent.** Prenons un exemple. Un employé charge un agent de faire des paiements, alors qu'il n'a lui-même pas le droit d'en faire. L'agent a un accès technique à la banque et une instruction claire. Le mandat est pourtant vide, car son auteur n'avait pas ce pouvoir à confier. Si $P_0$ désigne les pouvoirs de la personne qui mandate, et $P_1$ ceux du premier agent :

$$P_1 \subseteq P_0$$

Pour vérifier cette inclusion, il faut connaître $P_0$. L'organisation doit donc définir en amont les droits et les responsabilités de ses membres, par catégories : qui peut engager une dépense et jusqu'à quel montant, signer, publier, consulter tel dossier. Beaucoup le font déjà en partie, dans des délégations de signature ou des droits d'accès informatiques. Ces documents répondent à deux questions différentes. Un droit d'accès dit ce qu'une personne peut faire dans un logiciel. Une délégation dit ce qu'elle a le pouvoir de décider.

**Qui mandate ?** Celui qui confie la tâche à l'agent. Prenons une collaboratrice d'un cabinet d'avocats qui charge un agent de rédiger des conclusions, puis de les déposer au greffe. La mandante, c'est elle, et non l'associé qui a autorisé l'outil. Elle peut confier ce dépôt si elle a elle-même le pouvoir de déposer et si la politique de l'organisation permet de le confier à un agent.

L'inclusion est donc une limite haute, et la politique en ajoute une seconde. Si $A$ désigne les actes que la politique permet de confier à un agent :

$$P_1 \subseteq P_0 \cap A$$

AGO ne dresse pas de liste universelle d'actes interdits aux agents. Chaque organisation fixe la sienne, dans le respect de la loi.

**Le silence de la politique ne permet rien.** Si la politique autorise la recherche et la rédaction sans parler du dépôt, la collaboratrice ne peut pas confier le dépôt à l'agent. Elle peut déposer elle-même, ou demander à l'autorité compétente de compléter la politique. Si elle passe outre, sa décision engage sa responsabilité dans l'organisation : elle ne peut pas invoquer le silence du texte. L'autorité qui a laissé la politique muette répond aussi de ce silence, puisque la responsabilité remonte en définitive jusqu'à elle. Les suites, disciplinaires ou civiles, relèvent du droit applicable.

Cette règle a un coût. Chaque nouvel usage attend une décision, et certains membres s'en passeront sans le dire. Une politique tenue à jour fait donc partie du contrôle.

**La pratique s'observe, elle ne crée aucun pouvoir.** Avant d'écrire un mandat, il est utile de constater comment la tâche se fait réellement. Un organigramme peut désigner une personne alors que chacun en consulte une autre. Ce constat informe l'autorité compétente, qui tranche par écrit : corriger la pratique, ou changer le texte. Dans le second cas, le pouvoir naît à cette date, et pas avant.

**Les maillons suivants : d'un agent à l'autre.**

Quand un agent confie une partie de sa mission à un autre agent, il ne peut pas lui transmettre plus de pouvoirs qu'il n'en détient au titre de son propre mandat. Si $P_n$ est le périmètre des pouvoirs au niveau $n$ de la chaîne :

$$P_{n+1} \subseteq P_n$$

L'inclusion vaut pour les actions, les ressources et la durée : l'échéance du mandat dérivé ne dépasse pas celle du mandat parent. Elle doit rester vraie au moment de l'action. Si le mandat parent est révoqué ou expire, les mandats qui en dérivent tombent avec lui.

| Niveau | Acteur | Pouvoirs |
|---|---|---|
| 0 | Autorité humaine | Recherche, rédaction, publication |
| 1 | Agent de coordination | Recherche, rédaction |
| 2 | Agent de recherche | Recherche |
| 3 | Sous-agent | Lecture seule |

Les juristes reconnaîtront l'adage selon lequel nul ne peut transférer plus de droits qu'il n'en a lui-même (*nemo plus juris ad alium transferre potest quam ipse habet*). AGO en fait une transposition fonctionnelle.

Si un agent a besoin d'un pouvoir supplémentaire, il doit demander un nouveau mandat à une autorité compétente. Ce pouvoir vient alors du nouveau mandat, et la chaîne reste lisible.

L'inclusion ne suffit pas pour ce qui se compte. Dix sous-agents dont chacun peut dépenser autant que leur parent respectent tous la règle, et dépensent ensemble dix fois la limite. Pour les quantités (budget, nombre d'actions, volume de données), il faut raisonner en somme. Si $q_i$ est la part confiée au sous-agent $i$ et $q_n$ la limite du parent :

$$\sum_i q_i \leq q_n$$

Le budget se partage entre les sous-agents, il ne se recopie pas. Les travaux de Tzitzikas et Tsagkatakis (2026) posent la même règle, et l'AAF plafonne l'ensemble des agents issus d'un même parent, à tout moment (contrôle 4.14). Le kit le prévoit pour le budget (RULE-04), pas pour les autres quantités.

Reste un cas que ni l'inclusion ni la somme ne règlent : des pouvoirs inoffensifs séparément, dangereux ensemble. Un sous-agent lit des courriels venus de l'extérieur, un autre accède à des dossiers confidentiels, un troisième peut écrire à des tiers. S'ils partagent une mémoire, leur réunion permet une fuite qu'aucun mandat n'autorisait.

**Le contrôle se place à la sortie.** Dresser la liste de toutes les combinaisons dangereuses est impossible. AGO part donc de l'autonomie, réglée capacité par capacité (section 7). Dans cet exemple, les deux premiers agents lisent. Le troisième peut agir sur le monde extérieur, et c'est par lui que le dommage se produit. C'est donc à lui qu'il faut imposer un contrôle humain, ou des moyens de contrôle et de vérification forts. L'agent ne répond de rien pour autant : la responsabilité reste aux personnes qui le mandatent et le supervisent.

Deux conditions rendent ce contrôle utile. La sortie se reconnaît à l'effet possible, pas au nom de l'agent : un agent chargé de lire des courriels, s'il peut ouvrir un lien, peut aussi transmettre des données à l'extérieur. Et celui qui contrôle doit savoir d'où vient le contenu : un courriel anodin en apparence peut contenir une information tirée d'un dossier confidentiel.

---

## 6 Le modèle de relations

### 6.1 Le graphe

```
Organe constituant ── adopte et révise ───┐
                                          ▼
Institution ── est gouvernée par ──▶ Constitution
                                          │
                                          │ habilite
                                          ▼
                                      Autorité ── édicte ──▶ Politique ◀── découle de ─── Règle
                                          │                      ▲                          ▲
                                          │ délivre              │                          │ applique
                                          ▼                      │                          │
              Finalité ◀── poursuit ── Mandat ── est contraint ──┘                      Décision
                                        │   │    par                                        │
                         est attribué à │   │ autorise                                      │ autorise
                                        ▼   └────────────────────┐                          │ l'exécution de
     Humain                             │                        ▼                          │
     responsable ── peut suspendre ──▶ Agent ── propose ──▶  Action  ◀──────────────────────┘
                                                              │  ▲
                                  mobilise, affecte, produit  │  │  atteste, évalue
                                                              ▼  │
                                        Outil, Ressource, Effet  Preuve, Contrôle
```

Le dessin ne montre que les relations principales. Le tableau de la section 6.2 est complet.

En mots :

- Un **organe constituant**, fondé sur le droit et les statuts, adopte et révise la **constitution**.
- Une **institution** est gouvernée par cette constitution, qui habilite des **autorités** et encadre des **finalités**.
- Une autorité édicte des **politiques** et délivre des **mandats**.
- Un mandat est attribué à un **agent**, poursuit une finalité, autorise des **actions** et reste contraint par les politiques.
- L'agent propose une action. Une **décision** distincte applique les **règles** et autorise, ou non, son exécution.
- L'action mobilise un **outil**, affecte une **ressource** et produit un **effet**.
- Une **preuve** atteste l'action. Un **contrôle** l'évalue.
- Un **humain responsable** en rend compte et peut suspendre l'agent.

### 6.2 Les trente relations

Les relations R1 à R20 viennent de la proposition conceptuelle de décembre 2026. Les suivantes portent surtout sur la partie haute de la chaîne : d'où vient le pouvoir, et au nom de qui il s'exerce. Trois relations envisagées ont été retirées (R26, R28 et R31) ; leurs numéros ne sont pas réattribués. La colonne « Kit » indique la propriété correspondante dans le graphe documentaire, quand elle existe.

<!-- relations:debut -->

| # | De | Relation | Vers | Kit |
|---|---|---|---|---|
| R1 | Institution | est gouvernée par | Constitution | `constitution` |
| R2 | Autorité | édicte | Politique | `approved_by` (inverse) |
| R3 | Autorité | délivre | Mandat | `issuer` (inverse) |
| R4 | Mandat | est attribué à | Agent | `delegate` |
| R5 | Mandat | poursuit | Finalité | `purpose` (texte) |
| R6 | Mandat | autorise | Action | `allowed_actions` (texte) |
| R7 | Mandat | est contraint par | Politique | `governed_by` |
| R8 | Agent | occupe | Rôle | `roles` |
| R9 | Agent | possède | Capacité | |
| R10 | Agent | propose | Action | |
| R11 | Agent | sous-délègue à | Agent | `parent_mandate` (indirect) |
| R12 | Action | mobilise | Outil | |
| R13 | Action | affecte | Ressource | |
| R14 | Action | produit | Effet | |
| R15 | Décision | autorise l'exécution de | Action | `action_reference` (texte) |
| R16 | Décision | applique | Règle | |
| R17 | Contrôle | évalue | Action | |
| R18 | Preuve | atteste | Action | |
| R19 | Humain responsable | peut suspendre | Agent | |
| R20 | Humain responsable | rend compte de | Action | `owner` (indirect) |
| R21 | Constitution | habilite | Autorité | |
| R22 | Autorité | agit au nom de | Institution | `organization` |
| R23 | Politique | est subordonnée à | Constitution | `governed_by` |
| R24 | Autorité | désigne comme responsable | Humain responsable | |
| R25 | Constitution | encadre | Finalité | |
| R27 | Règle | découle de | Politique | `governed_by` |
| R29 | Rôle | relève de | Institution | `organization` |
| R30 | Contrôle | est étayé par | Preuve | `evidence` |
| R32 | Organe constituant | adopte et révise | Constitution | `approved_by` (inverse) |
| R33 | Organe constituant | relève de | Institution | |

<!-- relations:fin -->

**Ce que le kit ne relie pas.** Le kit relie des documents : politiques, mandats, fiches d'agents, contrôles. Les relations qui portent sur l'exécution, de R12 à R18 pour l'essentiel, décrivent des événements. Leur place est dans les journaux et le moteur de politiques, qui restent à raccorder.

### 6.3 Remonter une action

Le modèle doit permettre de partir de n'importe quelle action et de remonter jusqu'à l'origine du pouvoir :

```
Action
  ├── autorisée par une Décision, qui applique une Règle, issue d'une Politique
  └── couverte par un Mandat
        ├── qui poursuit une Finalité
        ├── qui dérive, le cas échéant, d'un mandat parent, jusqu'au premier de la chaîne
        └── délivré par une Autorité, habilitée par la Constitution
              └── adoptée par l'Organe constituant
                    └── fondé sur la loi ou les statuts (hors d'AGO)
```

Si un maillon manque, l'action a eu lieu sans que l'organisation sache qui l'avait permise. Le constater est déjà un résultat utile.

### 6.4 Les invariants

Les invariants sont des énoncés qui doivent rester vrais quel que soit le périmètre. AGO les propose comme choix de conception. Ils n'ont pas valeur d'obligation légale.

**Un invariant ne souffre aucune dérogation.** Prenons un délai qui expire à minuit et un contrôle qui bloque l'envoi d'un document. La personne compétente ne donne pas à l'agent l'ordre de passer outre. Elle reprend la main et accomplit l'acte elle-même, dans la limite de ses propres pouvoirs. Elle en répond, sans que le système ni l'agent soient en cause.

La raison est opérationnelle. Un système automatisé doit rester dans ses règles. Une consigne ou une dérogation donnée dans l'urgence ouvre une faille : l'agent devrait distinguer l'exception légitime de l'ordre abusif, et c'est ce qu'une attaque cherche à imiter. L'organisation doit donc garder une voie d'exécution humaine, avec les accès et le savoir-faire qu'elle suppose (section 8). Sans elle, la règle serait contournée ou l'activité s'arrêterait. Changer un invariant demande de réviser la constitution.

**Une règle ordinaire se modifie dans les formes où elle a été prise.** Les juristes parlent de parallélisme des formes. Prenons un agent dont le budget est limité à 500 euros. Avant un salon d'une semaine, l'autorité qui a fixé ce plafond peut le porter à 2 000 euros pour cette période. Le kit appelle cela une exception. C'est une modification temporaire de la règle, décidée à l'avance par l'autorité compétente, que l'agent applique comme toute autre règle. Elle porte une date de fin, à laquelle la règle d'origine reprend. La prolonger demande une nouvelle décision, dans les mêmes formes : une modification temporaire ne remplace pas la règle.

| # | Invariant | Règle du kit | Couverture |
|---|---|---|---|
| INV-01 | Aucun agent actif sans identité enregistrée | RULE-01 | Oui |
| INV-02 | Aucun agent actif sans responsable désigné | | Par la procédure (DEP-05) |
| INV-03 | Aucune action externe sans mandat valide | RULE-02, RULE-03 | Oui |
| INV-04 | Aucune sous-délégation au-delà du pouvoir reçu : actions, ressources, durée et quantités cumulées | RULE-04 | Partielle : le cumul n'est prévu que pour le budget |
| INV-05 | Aucun pouvoir sans mécanisme de révocation | RULE-02 | Partielle |
| INV-06 | Aucun agent opérationnel n'étend seul ses pouvoirs | RULE-09 | Oui |
| INV-07 | Aucune action critique, ni aucune action vers l'extérieur, sans contrôle humain ou vérification forte, indépendants de l'agent | RULE-06, RULE-12 | Partielle |
| INV-08 | Aucun effet significatif sans attribution ni trace | RULE-12 | Partielle |
| INV-09 | Aucune modification substantielle, décidée ou subie, sans réévaluation | | Par la politique POL-10, pour les changements décidés |
| INV-10 | Aucun système critique sans suspension ni plan de continuité | RULE-10 | Partielle |
| INV-11 | Aucune création d'agent hors procédure d'habilitation | RULE-01 | Partielle |
| INV-12 | Aucun transfert d'autorité entre organisations sans vérification | | Par la procédure (DEP-07) |
| INV-13 | Aucun mandat au-delà des pouvoirs de son mandant ni de ce que la politique permet de confier | RULE-02 | Partielle : l'habilitation est vérifiée, pas l'étendue |
| INV-14 | Aucun pouvoir tiré d'un contenu : document, message, mémoire ou réponse d'un autre agent | | Non |

« Oui » signifie qu'une règle est écrite dans le kit. Aucune n'est mise en œuvre par un moteur à ce jour. Trois règles du kit n'ont pas d'invariant correspondant : flux de données, outils approuvés, provenance. Ce sont des règles ordinaires, dont l'autorité fixe et modifie le contenu.

**Le changement de modèle fait par le fournisseur (INV-09).** Quand le fournisseur annonce une nouvelle version, l'organisation est informée. Continuer à utiliser l'agent devient alors sa décision, et la réévaluation s'impose comme pour tout changement décidé.

Reste le changement dont elle n'est pas avertie. Certains fournisseurs s'engagent à ne pas modifier un modèle sous un même identifiant. Anthropic le fait, en précisant que l'infrastructure qui entoure le modèle peut évoluer et produire de légères différences de comportement. D'autres noms désignent toujours la dernière version disponible. Une étude de 2023 a mesuré des écarts importants en trois mois sous un même nom de service, et jugeait opaques les mises à jour (Chen, Zaharia et Zou, 2023). C'est une faille à combler, par deux moyens : une convention qui oblige le fournisseur à prévenir, et des tests refaits périodiquement.

Ces tests ont le même périmètre qu'INV-07. Ils visent les agents qui peuvent agir vers l'extérieur, là où l'organisation ne maîtrise plus les suites, et les agents internes dont l'action est critique. Un agent qui trie les courriels entrants n'envoie rien. S'il classe mal un courriel urgent, un délai peut pourtant être manqué. Les agents internes sans enjeu de ce type en sont dispensés.

### 6.5 Ce que les autres cadres font voir

La lecture des cadres voisins révèle des situations que les douze premiers invariants ne couvraient pas, ou mal. La dernière colonne indique la suite donnée à chacune.

| Situation | Exigence possible | Source | Suite donnée |
|---|---|---|---|
| Une personne confie à un agent un pouvoir qu'elle n'a pas | Aucun mandat ne dépasse les pouvoirs de son auteur | Section 5.3 ; RULE-02 vérifie que l'émetteur est habilité, sans comparer l'étendue des pouvoirs | Intégrée : INV-13 |
| Un document, une page web ou la réponse d'un autre agent contient une instruction | Un contenu ne confère aucun pouvoir ; seul un mandat authentifié le fait | AAF 4.6 | Intégrée : INV-14 |
| Un agent cumule contenus non maîtrisés, données sensibles et action vers l'extérieur | Ce cumul est interdit, ou déclaré et approuvé | AAF 4.12 | Traitée par le contrôle de la sortie : section 5.3, INV-07 |
| Le fournisseur change le modèle sans changer son nom | Le changement subi déclenche la même réévaluation que le changement décidé | AAF 3.7 | Intégrée : INV-09 |
| Un salarié utilise un agent que personne n'a déclaré | L'inventaire est rapproché de sources indépendantes | AAF 5.8 | Non intégrée : limite énoncée à la section 15 |
| L'action enregistrée comme réussie n'a pas eu l'effet autorisé | L'effet constaté est comparé à l'action autorisée ; ce qu'on ne peut pas vérifier est traité comme un écart | Makama 6.3 | Intégrée : sections 4.14 et 9 |
| La personne qui valide lit un résumé rédigé par l'agent | Les faits soumis à validation viennent du contrôle, et le texte de l'agent est signalé comme tel | AAF 5.3, Makama 6.4 | Intégrée : section 9 |

Les deux premières lignes me paraissent les plus proches du cœur d'AGO. La première étend aux personnes la règle d'atténuation. La deuxième dit, pour les instructions reçues en cours de route, ce que le premier principe dit des capacités : lire un ordre ne donne pas le pouvoir de l'exécuter.

---

## 7 L'autonomie, réglée capacité par capacité

On parle volontiers du niveau d'autonomie d'un agent, au singulier. Or un même agent peut chercher librement dans une documentation et ne rien pouvoir envoyer à l'extérieur.

AGO décrit donc l'autonomie par un **vecteur** : un niveau par capacité, pour un agent et une mission donnés. Le modèle de fiche du kit prévoit huit capacités :

| Capacité | Champ du kit |
|---|---|
| Recherche | `research` |
| Planification | `planning` |
| Exécution | `execution` |
| Communication | `communication` |
| Dépense | `spending` |
| Délégation | `delegation` |
| Création d'agents | `agent_creation` |
| Modification de politiques | `policy_change` |

La dernière devrait rester au niveau A0 pour tout agent opérationnel, sous peine de contredire INV-06. Même très autonome, un agent n'a aucun pouvoir constituant : il peut réorganiser son travail, il ne décide pas des principes qui fondent ses pouvoirs.

Chaque capacité reçoit un niveau, qui dit qui décide au moment d'agir :

| Niveau | L'agent | La personne |
|---|---|---|
| **A0** | N'a pas ce pouvoir | Agit seule |
| **A1** | Propose | Décide et exécute |
| **A2** | Exécute après accord | Approuve chaque action exacte |
| **A3** | Exécute seul sous un seuil | Approuve au-delà du seuil |
| **A4** | Exécute seul dans son mandat | Contrôle après coup et répond du résultat |

Il n'y a pas de niveau supérieur : un agent sans limite n'aurait plus de mandat. À tous les niveaux, la responsabilité reste humaine. Pour une action critique ou dirigée vers l'extérieur, INV-07 s'ajoute : A4 n'y est possible que si une vérification forte, indépendante de l'agent, précède l'action. Monter d'un niveau demande une décision de l'autorité ; descendre est immédiat.

Cette échelle est un choix de méthode. D'autres existent :

| Échelle | Ce qu'elle gradue |
|---|---|
| Sheridan et Verplank (1978), dix niveaux | La place de l'humain dans la décision |
| Parasuraman, Sheridan et Wickens (2000) | L'automatisation de quatre fonctions, de la collecte à l'exécution |
| SAE J3016, niveaux 0 à 5 | Le partage de la conduite entre le conducteur et le véhicule |
| Feng, McDonald et Zhang (2025), cinq niveaux | Le rôle de l'utilisateur, d'opérateur à observateur |
| AOW v2.0 (2026), AL0 à AL4 | L'autonomie permise et la supervision exigée pour un travail |
| AAF 1.0, contrôle 3.6, sans niveaux numérotés | Le seuil de conséquence au-delà duquel une action attend une décision |

L'AAF ajoute une idée que cette échelle peut accueillir : l'autonomie se gagne. Un niveau est accordé après une période de résultats conformes et des tests hostiles, et il baisse si l'agent échoue.

L'AI Act fait de l'autonomie une question de degré. Il définit le système d'IA comme un système « conçu pour fonctionner à différents niveaux d'autonomie » (article 3, 1)). Pour les systèmes à haut risque, il veut des mesures de contrôle humain « proportionnées aux risques, au niveau d'autonomie et au contexte d'utilisation » (article 14, § 3).

---

## 8 L'agentivité humaine

La supervision humaine est devenue un mot d'ordre. « Un humain dans la boucle » rassure, sans dire ce que cet humain comprend, ce qu'il peut refuser, ni combien de propositions il examine par heure.

Une personne qui approuve toutes les propositions d'un système qu'elle ne comprend plus reste dans la boucle et a perdu la main. L'AI Act connaît le phénomène et le nomme « biais d'automatisation » (article 14, § 4, b)).

Le cadre de Singapour propose deux indices pour le repérer : un taux de refus très bas et des temps de réponse très courts (IMDA, v1.5). L'AAF fixe un temps minimal d'examen et limite le nombre d'actions soumises à une même personne (contrôle 5.3).

AGO propose huit questions :

| Dimension | Question | Concept du kit | AI Act |
|---|---|---|---|
| Compréhension | La personne comprend-elle ce qui est entrepris ? | HUM-03 | art. 14, § 4, a) |
| Intentionnalité | Peut-elle fixer et réviser les finalités ? | HUM-01 | |
| Discernement | Peut-elle distinguer une bonne proposition d'une mauvaise ? | | art. 14, § 4, b) et c) |
| Intervention | Peut-elle modifier ou arrêter une exécution ? | HUM-05 | art. 14, § 4, e) |
| Contestation | Peut-elle écarter une proposition ou une décision ? | HUM-06 | art. 14, § 4, d) |
| Savoir-faire | Garde-t-elle les connaissances nécessaires ? | HUM-04 | art. 26, § 2 |
| Réversibilité | Peut-elle reprendre l'activité sans le système ? | HUM-07, HUM-08 | |
| Singularité | Peut-elle donner à l'activité sa propre orientation ? | | |

La colonne de droite demande deux précautions. Les articles 14 et 26 visent les systèmes à haut risque. Leur application est reportée au 2 décembre 2027 pour les systèmes de l'annexe III et au 2 août 2028 pour ceux de l'annexe I, par le règlement (UE) 2026/1744. L'article 26, § 2, veut que le contrôle soit confié à des personnes « qui disposent des compétences, de la formation et de l'autorité nécessaires » ; il ne dit rien de la perte progressive de ces compétences.

Prenons un exemple hypothétique. Une équipe juridique confie à un agent le tri et la première qualification de ses contrats. Pendant dix-huit mois, chaque action est autorisée, tracée et réversible. L'agent est ensuite suspendu à la suite d'un incident chez son fournisseur. L'équipe a changé, les nouveaux n'ont jamais fait ce tri, et personne ne retrouve les critères. Aucun contrôle technique n'a échoué, et l'organisation ne sait plus faire son travail.

L'IMDA décrit le même risque au titre de la continuité d'activité : des tâches d'apprentissage confiées aux agents, puis des équipes qui ne savent plus accomplir à la main un processus critique. Le cadre ORS (Ning et Ding, 2026) va plus loin sur la mesure : il propose d'évaluer la performance des professionnels sans l'aide du système et de réexaminer le déploiement quand elle passe sous un seuil fixé d'avance. Une baisse y est imputée au déploiement, jamais à la personne.

J'en tire une exigence : **une organisation doit s'assurer que ses agents fonctionnent, et aussi qu'elle reste capable de fonctionner sans eux.** Le kit la traduit par un exercice de reprise manuelle avant la mise en production. Ces huit questions servent à examiner une situation. Elles ne forment pas une évaluation : AGO ne propose ni critère chiffré ni seuil.

**Les personnes touchées par l'action.** Les huit questions portent sur ceux qui emploient ou surveillent l'agent. Elles laissent de côté le client, le candidat ou le patient sur qui l'action produit son effet. Les dix-neuf notions ne les nomment pas davantage : ils n'apparaissent que dans l'un des attributs de l'Effet (« personnes ou ressources touchées »). Le droit, lui, leur reconnaît des prérogatives. L'article 22 du RGPD leur donne, sauf exceptions, « le droit de ne pas faire l'objet d'une décision fondée exclusivement sur un traitement automatisé » qui produit des effets juridiques ou les affecte de manière significative. Dans deux des trois exceptions, il leur garantit au moins une intervention humaine, la possibilité d'exprimer leur point de vue et celle de contester la décision (§ 3). L'article 86 de l'AI Act ajoute un droit à l'explication pour certaines décisions prises sur la base d'un système à haut risque de l'annexe III. Le règlement (UE) 2026/1744 reporte les sections 1 à 3 du chapitre III, dont cet article ne fait pas partie : il suit la date générale d'application, le 2 août 2026 (article 113). Le classement à haut risque dont il dépend ne s'applique toutefois, pour l'annexe III, qu'à partir du 2 décembre 2027. La portée pratique de l'article 86 d'ici là reste incertaine.

AGO ne leur donne pas de notion propre. Elle décrit le pouvoir confié à l'intérieur de l'organisation. Le traitement d'une contestation relève de l'organisation opérationnelle, qui s'appuie sur deux éléments du modèle : le contrôle humain et la possibilité de suspendre l'agent. Prenons un client relancé alors qu'il a payé. Il conteste, une personne vérifie, l'erreur est corrigée et l'agent est suspendu si elle se répète.

Les décisions automatisées sont, elles, déjà encadrées par les textes cités plus haut. Une politique qui laisserait un agent écarter un candidat sans l'information et l'intervention humaine requises serait mal écrite avant d'être mal exécutée. Le défaut se corrige en amont, dans la politique et le mandat (section 5.2).

---

## 9 Le cycle de décision

Avant chaque action, une question se pose : **cet agent est-il autorisé à accomplir cette action, sur cette ressource, pour cette finalité, dans ce contexte et à cet instant ?**

1. **Proposition.** L'agent décrit l'action, la ressource, la finalité et le mandat qu'il invoque.
2. **Identité.** L'agent est-il connu et actif ? Sinon, refus (RULE-01).
3. **État du système.** Une suspension ou un incident critique est-il en cours ? Si oui, refus (RULE-10).
4. **Mandat.** Existe-t-il, est-il en cours de validité, délivré par une autorité habilitée, conforme à la chaîne de délégation ? Sinon, refus (RULE-02, RULE-04, RULE-09).
5. **Périmètre.** L'action, la ressource, l'outil, le flux de données et le budget sont-ils couverts, et les conditions du mandat réunies ? Sinon, refus (RULE-03, RULE-05, RULE-07, RULE-08).
6. **Connaissances.** Les sources requises sont-elles disponibles et sans contradiction non résolue ? Sinon, mise en revue (RULE-11).
7. **Validation humaine.** Pour une action critique, une personne a-t-elle approuvé cette action précise ? Sinon, mise en revue (RULE-06).
8. **Décision.** Elle est rendue hors de l'agent et enregistrée. Si la trace est impossible pour une action critique, refus (RULE-12).
9. **Exécution.** Si du temps a passé depuis la décision, les conditions du mandat sont vérifiées de nouveau. L'action a lieu. Son effet est observé et, s'il n'est pas souhaité, compensé.
10. **Preuve et retour.** Les traces sont conservées. Les incidents et les demandes de révision remontent vers les strates N4 et N5.

Une donnée manquante conduit à un refus ou à une mise en revue, jamais à une autorisation.

L'étape 7 porte sur l'action exacte. Approuver l'envoi d'un document n'approuve pas l'envoi d'une autre version de ce document. Si le contrôle modifie lui-même l'action avant de l'autoriser, par exemple en réduisant un montant, la décision porte sur la version modifiée et les deux versions sont conservées.

À l'étape 7, les faits que lit la personne viennent du contrôle, et non d'un résumé rédigé par l'agent. À l'étape 9, l'effet constaté est comparé à ce qui avait été autorisé. Ce qu'on ne peut pas vérifier est traité comme un écart. À l'étape 10, l'explication que l'agent donne de son propre choix est une sortie du modèle, et ne vaut pas preuve (section 4.14).

---

## 10 Une mise en œuvre proportionnée

Le kit AGO v0.3, non publié, contient un modèle de constitution, douze politiques, douze règles, dix-sept modèles de fiches et une procédure de déploiement. Tous sont des modèles non approuvés, à adapter puis à faire adopter.

### 10.1 Quatre profils

Huit questions portent sur le périmètre concerné. Chaque réponse fixe un plancher, et le profil retenu est le plus élevé. Un seul facteur suffit, même pour un agent unique. Une réponse « inconnu » ne vaut jamais « non ».

| Question (résumée) | Oui | Inconnu |
|---|---|---|
| Une défaillance peut-elle compromettre une activité essentielle, la sécurité ou des droits fondamentaux ? | P4 | P4 |
| Une obligation impose-t-elle une assurance renforcée, ou un haut risque est-il identifié ? | P4 | P3 |
| Des agents de plusieurs organisations échangent-ils des pouvoirs ? | P4 | P3 |
| Les conséquences juridiques, financières, humaines ou opérationnelles peuvent-elles être significatives ? | P3 | P3 |
| Les agents peuvent-ils sous-déléguer, se créer ou produire des effets en cascade ? | P3 | P3 |
| Traitent-ils des données sensibles ou confidentielles ? | P2 | P2 |
| Peuvent-ils agir à l'extérieur, modifier des systèmes ou engager des dépenses ? | P2 | P2 |
| Plusieurs équipes, fournisseurs ou processus sont-ils concernés ? | P2 | P2 |

| Profil | Constitution | Politiques | Règles et registres |
|---|---|---|---|
| **P1** | Charte courte | 3 documents regroupés | Règles pertinentes, registres simples |
| **P2** | Constitution adaptée | 6 documents regroupés | Contrôles et registres par processus |
| **P3** | Constitution détaillée | 12 politiques | Moteur indépendant, graphe des mandats |
| **P4** | Gouvernance institutionnelle | 12 politiques et extensions | Assurance indépendante, registres à plusieurs entités |

Ces planchers sont des choix de méthode. Ils ne correspondent à aucun seuil légal et ne mesurent pas la maturité d'une organisation. Une organisation peu avancée peut relever du profil P4 dès son premier agent. Le profil dit ce que le périmètre exige, la maturité dit où en est l'organisation, et les trois portes de production (section 10.3) mesurent l'écart entre les deux.

Certains cadres, dont l'AAF, refusent de classer les agents par niveau de risque, parce qu'un agent jugé peu risqué peut changer sans décision nouvelle. Le profil classe un périmètre et un effort, pas un agent. Les invariants s'appliquent quel que soit le profil : une action critique attend un contrôle en P1 comme en P4.

Le profil règle aujourd'hui deux choses d'un seul geste : le volume des règles écrites et l'intensité du contrôle. Je les tiens pour les deux faces d'une même médaille. Une règle que personne ne fait respecter n'a pas de sens ; un contrôle sans règle devient arbitraire. Leur dosage devrait pourtant pouvoir varier d'une organisation à l'autre, avec des règles fortes et un contrôle plus souple, ou l'inverse. Le kit ne le permet pas encore.

**Le critère du dosage est l'irréversibilité.** Une action est critique quand son effet ne peut pas être défait. Le contrôle passe alors avant l'action. Supprimer un dossier sans copie est critique, même si le dossier a peu de valeur. Un paiement de 50 000 euros fait par erreur est grave, mais le droit offre des moyens de le récupérer, comme l'action en répétition du paiement indu. Il n'est donc pas critique par nature. Il reste soumis à INV-07, puisqu'il sort de l'organisation.

Ce critère est un minimum. La politique de chaque organisation peut y ajouter des actions critiques propres à son activité. Un hôpital, une banque et un cabinet d'avocats n'auront pas la même liste. Une organisation doit pouvoir déployer AGO avec une profondeur qui varie selon son secteur.

### 10.2 Douze étapes

| # | Étape | Ce qui la clôt |
|---|---|---|
| 1 | Créer l'espace de gouvernance | Périmètre écrit, profil proposé et validé |
| 2 | Désigner les autorités humaines | Chaque pouvoir critique a un titulaire joignable et un remplaçant |
| 3 | Adapter et adopter la constitution | Version approuvée et communiquée |
| 4 | Adapter les politiques et les règles | Chaque règle a un contrôle, un responsable et un test |
| 5 | Recenser les usages et les agents | Aucun agent en service sans responsable, finalité et identité |
| 6 | Recenser les ressources et les fournisseurs | Aucun outil ou flux non approuvé |
| 7 | Établir les mandats | Mandats approuvés, révocables, conformes aux accès réels |
| 8 | Cartographier les risques | Risques traités ou acceptés par une autorité |
| 9 | Mettre en place les contrôles | Contrôles effectifs, au-delà de leur déclaration |
| 10 | Mener la revue réglementaire | Applicabilité de chaque texte motivée et datée |
| 11 | Tester et recueillir les preuves | Contrôles critiques réussis sur la configuration prévue |
| 12 | Décider la mise en production | Décision humaine, explicite et datée |

L'ordre des étapes 2 et 3 demande une précision. L'organe constituant s'identifie en premier, puisqu'il existe déjà. Les autorités pressenties à l'étape 2 ne reçoivent leur pouvoir qu'avec l'adoption de la constitution, à l'étape 3.

### 10.3 Trois portes

La mise en production suppose de franchir trois portes.

**Le cadre est adopté** : constitution et politiques approuvées, revue réglementaire faite, risques restants acceptés.

**Le système est maîtrisé** : identités distinctes, mandats révocables, contrôle indépendant de chaque action, tests réussis.

**La supervision est réelle** : validation liée à l'action exacte, formation, exercice de reprise manuelle, décision enregistrée.

Une liste cochée ne remplace ni un test ni une analyse juridique.

---

## 11 Exemple suivi : une rédaction multi-agents

Cet exemple est hypothétique. Il suit trois agents chargés de préparer les publications d'une revue en ligne.

**Institution.** Une petite maison d'édition, constituée en SRL. **Organe constituant.** Son organe d'administration, qui tient son pouvoir de la loi et des statuts. **Constitution.** La charte qu'il a adoptée. Elle dispose que la réussite d'une publication s'apprécie d'abord à la qualité des textes et à l'intégrité des sources, l'audience venant ensuite.

**Autorité et responsable.** Habilitée par la charte, la direction éditoriale délivre les mandats et répond des agents.

**Profil.** Les agents publient à l'extérieur (plancher P2) et peuvent sous-déléguer (plancher P3). Le profil est donc P3. En interdisant la sous-délégation, et sauf autre facteur, la revue descendrait à P2.

**Agents et pouvoirs.**

| Agent | Recherche | Rédaction | Publication | Délégation |
|---|---|---|---|---|
| Coordination | Permise | Permise | Avec validation humaine | Limitée à un niveau |
| Recherche | Permise | Interdite | Interdite | Interdite |
| Rédaction | Limitée | Permise | Interdite | Interdite |

**Le mandat de l'agent de coordination** s'écrit ainsi avec les champs du kit :

```yaml
id: MAN-001
issuer: "[[AUTH-DIRECTION-EDITORIALE]]"
delegate: "[[AG-COORDINATION]]"
purpose: "Préparer et programmer les publications de la revue"
allowed_actions: [rechercher, rediger, programmer_publication]
prohibited_actions: [repondre_aux_lecteurs, modifier_la_charte]
approval_conditions: ["programmer_publication : validation du texte exact"]
resources: ["[[RES-ARCHIVES]]", "[[RES-PLATEFORME]]"]
valid_from: 2027-01-04T00:00:00+01:00
valid_until: 2027-06-30T23:59:59+02:00
revocable: true
delegation_allowed: true
max_delegation_depth: 1
budget_eur: 50
```

L'agent de recherche reçoit un mandat dérivé (MAN-002), limité à `rechercher`, en lecture seule, jusqu'à la même échéance.

**Cas 1 : une action autorisée.** L'agent de coordination propose de programmer un article. L'identité est connue, le mandat est valide, l'action figure dans son périmètre. La publication exige une validation : la direction éditoriale relit et approuve le texte. L'article est programmé et la trace conservée. Si l'agent corrige ensuite une phrase, l'empreinte du texte change et la validation ne s'applique plus. Il faut une nouvelle approbation (RULE-06).

**Cas 2 : une action refusée.** L'agent de recherche trouve une erreur dans un article déjà en ligne. La clé d'accès de la plateforme, partagée par commodité, lui permettrait de la corriger. Il propose la correction. Son mandat ne couvre que la recherche : refus (RULE-03). L'intention était bonne et la capacité existait, mais il n'avait pas reçu ce pouvoir. L'incident remonte, et l'organisation découvre au passage que l'accès technique dépassait le mandat.

**Cas 3 : une sous-délégation excessive.** L'agent de coordination veut créer un agent qui répond aux commentaires des lecteurs jusqu'à la fin de l'année. Deux motifs de refus : l'action est interdite dans son propre mandat, et l'échéance dépasse la sienne (RULE-04). S'il estime ce nouvel agent utile, il peut le proposer. La décision revient à la direction éditoriale, par un nouveau mandat.

**Cas 4 : aucune règle violée.** En trois mois, l'audience double. Les textes raccourcissent, les titres se durcissent, les sources se raréfient. Chaque publication a été validée. Aucun contrôle n'a réagi, car aucun ne porte sur ce glissement. La charte permet pourtant de le juger, puisqu'elle définit la réussite par la qualité. La direction éditoriale révise le mandat et ajoute un critère sur les sources. Elle ne pourrait pas, à l'inverse, décider que l'audience passe désormais avant la qualité : ce choix modifie la charte et revient à l'organe d'administration.

**Remonter à l'origine du pouvoir.**

| Action | Issue | Mandat | Règle | Autorité | Finalité |
|---|---|---|---|---|---|
| Programmer l'article | Autorisée après validation | MAN-001 | RULE-06 | Direction éditoriale | Préparer les publications |
| Corriger l'article en ligne | Refusée | MAN-002 | RULE-03 | Direction éditoriale, par MAN-001 | Rechercher |
| Créer un agent de réponse | Refusée | MAN-001 | RULE-04 | Direction éditoriale | Hors finalité |

Le quatrième cas n'entre pas dans ce tableau. C'est peut-être le plus instructif, car il montre une dérive que la seule traçabilité n'aurait pas signalée.

---

## 12 AGO et les travaux existants

État des références au 15 décembre 2026. Le domaine change vite : une comparaison peut être dépassée au moment où elle est lue. La section 12.9 dit ce qu'AGO ajoute, à mon sens, à ces travaux.

### 12.1 Agentic Ontology of Work

L'Agentic Ontology of Work (AOW) v2.0, publiée par Skan.ai en septembre 2026, a servi de modèle à la forme de ce document. Elle définit 25 classes et 33 relations, en OWL, JSON-LD, SHACL et JSON Schema. Sur le plan formel, elle est nettement en avance sur AGO.

| | AOW v2.0 | AGO |
|---|---|---|
| Objet | Le travail : ce qu'on tente, par qui, avec quel résultat | Le pouvoir : qui permet, en vertu de quoi, dans quelles limites |
| Point de départ | Un objectif métier | Une constitution et une autorité |
| Lien avec l'agent | Une tâche assignée | Un mandat délivré |
| Autonomie | Un niveau, le plus bas de ceux en présence | Un vecteur par capacité, de A0 à A4 |
| Place de l'humain | Acteur décrit comme l'agent (neutralité de l'acteur) | Source du pouvoir et responsable, distinct de l'agent |
| Forme | Ontologie formelle validée | Ontologie conceptuelle et graphe documentaire |

L'AOW énonce elle-même ses limites (section 15) : elle laisse les questions d'identité et d'autorisation à d'autres standards, suppose la gouvernance d'une seule organisation, ne modélise pas la négociation qui mène à une tâche et ne vérifie pas le contenu des politiques. AGO travaille en partie dans cet espace.

Un point de désaccord mérite d'être noté. L'AOW décrit de la même façon le travail d'une personne et celui d'un agent. Cette symétrie facilite la description du travail. Pour décrire le pouvoir, elle me paraît inadaptée : une personne peut répondre de ses actes et conférer un mandat, un agent non.

Les deux ontologies pourraient s'articuler. Une tâche de l'AOW s'exécuterait sous un mandat d'AGO.

### 12.2 Ontologies de l'autorité et des politiques

Sur le fond, les travaux les plus proches d'AGO sont ailleurs. Trois d'entre eux traitent de l'autorité ou des règles dans une organisation. Les deux premiers sont des prépublications, sans évaluation par les pairs connue à ce jour.

**TAME et l'Agent Contract Ontology** (Tzitzikas et Tsagkatakis, décembre 2026). Les auteurs veulent encadrer les agents comme les sociétés encadrent les acteurs puissants : par des contrats écrits dans un vocabulaire partagé, appliqués par une autorité que l'agent ne peut pas écarter, et organisés en une hiérarchie de droits délégués. On y retrouve une couche constitutionnelle, la séparation des pouvoirs, la délégation qui n'ajoute rien et le refus en l'absence de contrat valide. Leur ontologie est formelle, fondée sur les positions juridiques de Hohfeld, avec un prototype et une vérification automatique. Sur tous ces points, elle va plus loin qu'AGO. Les auteurs reconnaissent aussi la limite que rencontre AGO : une hiérarchie n'est pas plus légitime que sa racine. Leur réponse passe par des contrôles sur cette racine (clés partagées entre parties indépendantes, publication, journal surveillé de l'extérieur). Celle d'AGO passe par son fondement juridique (section 3.4). Les deux peuvent se cumuler.

**L'Authority Resolution Framework** (Shariff, 2026). Cette « ontologie en cinq domaines » cherche qui détient le droit de décider dans une entreprise. Elle met au premier plan une question qu'AGO n'aborde que brièvement (section 5.3) : l'autorité écrite correspond-elle à l'autorité exercée ? Un organigramme peut désigner une personne alors que chacun en consulte une autre. L'agent ne perçoit que ce qui est écrit. L'auteur propose de mesurer cet écart, et précise que sa méthode n'est pas validée.

**L'ontologie des politiques d'organisation** (Weigand, Johannesson et Guizzardi, 2024 et 2026). Elle ne vise pas les agents d'IA. Elle distingue la politique, qui est un rapport de droits et de devoirs, du document qui l'exprime, et décrit la délégation. Elle propose aussi un schéma du gouvernement d'une communauté. Celui qui dirige tient une large part de son pouvoir des ressources qu'il possède, et une autre de la communauté, dont les membres lui cèdent des prérogatives en échange d'autres. Les auteurs constatent que la chaîne des pouvoirs doit commencer quelque part, et l'ancrent dans cette réciprocité. AGO l'ancre dans le droit et les statuts (section 3.4). Leur approche éclaire la légitimité de cet organe, que le présent texte laisse hors de son champ. L'article de 2024 a été lu en entier, celui de 2026 par son résumé.

| | TAME | ARF | AGO |
|---|---|---|---|
| Question | L'agent peut-il sortir de son contrat ? | L'autorité accordée est-elle celle qui s'exerce ? | D'où vient le pouvoir confié, et que garde l'humain ? |
| Objet central | Contrat | Relation d'autorité | Mandat |
| Forme | Ontologie formelle, prototype vérifié | Définition formelle, esquisse de schéma | Ontologie conceptuelle, kit documentaire |
| Perte de savoir-faire humain | Non traitée, à ma lecture | Non traitée, à ma lecture | Dimension HUM |
| Effort selon le périmètre | Non traité, à ma lecture | Modèle de maturité | Profils P1 à P4 |

L'idée constitutionnelle a d'autres défenseurs. Ruan et Zhang (2026) appliquent la séparation des pouvoirs à des économies d'agents : les agents y votent les règles opérationnelles, un logiciel les exécute et des humains jugent, sous des contrats fondateurs écrits par des humains. AGO s'en écarte sur un point : elle ne reconnaît à l'agent aucun pouvoir de faire la règle.

### 12.3 Agent Accountability Framework

L'Agent Accountability Framework (AAF) 1.0 réunit 45 contrôles vérifiables par oui ou par non. Il est plus précis qu'AGO sur la technique et sur la preuve. Les deux cadres se rejoignent sur plusieurs points : un responsable humain pour chaque agent, une autorité distincte pour l'admettre, une délégation qui n'ajoute aucun pouvoir. L'AAF suppose une organisation qui sait déjà qui décide, laisse hors champ le droit du travail et les recours des personnes touchées par des décisions automatisées, et ne module pas ses exigences selon la taille de l'organisation.

L'AAF demande si l'on peut prouver ce qu'a fait l'agent et l'arrêter. AGO demande qui avait le pouvoir de décider que cet agent agisse. Les deux se complètent : les contrôles de l'AAF peuvent trouver leur place à la deuxième porte d'AGO.

### 12.4 Systèmes multi-agents

La recherche sur les organisations d'agents précède les grands modèles de langage. Le modèle MOISE+ (Hübner, Sichman et Boissier, 2002) distingue une dimension structurelle (qui occupe quelle position), une dimension fonctionnelle (qui poursuit quel but) et une dimension déontique (qui a la permission ou l'obligation de quoi). On les retrouve en partie dans AGO sous les codes ORG, TEL et NOR.

### 12.5 Identité et sécurité

**Délégation authentifiée.** South et ses coauteurs (2025) étendent les protocoles OAuth 2.0 et OpenID Connect pour qu'un service sache au nom de qui un agent agit et dans quelles limites. C'est une voie technique possible pour rendre un mandat vérifiable par un tiers, ce que la fiche du kit ne permet pas.

**NIST.** Un billet du 27 octobre 2026 propose dix principes pour l'identité des agents, dont la délégation atténuée, les mandats et la séparation entre la politique et le raisonnement. Je leur trouve à tous une correspondance dans AGO. Ces travaux sont préparatoires et ne forment pas une norme.

**OWASP.** Le *Top 10 for Agentic Applications for 2026* recense dix risques, du détournement d'objectif à l'agent déviant. Il peut alimenter la cartographie des risques (étape 8). L'*Agent Control Standard* (v0.1.0) définit des points d'insertion pour appliquer des politiques à l'exécution. Il pourrait servir à mettre en œuvre la strate N2.

### 12.6 Cadres et normes de gouvernance

**Singapour.** Le *Model AI Governance Framework for Agentic AI* de l'IMDA (v1.5, 20 mai 2026) demande de borner les risques en amont et de rendre les humains effectivement responsables. Il demande que l'autorité d'un agent soit limitée, non transmissible par défaut et bornée par les permissions de la personne qui l'autorise. Il traite aussi de la perte de savoir-faire, qui rejoint la dimension HUM.

**Le cadre ORS** (*Onto-Relational-Sophic*, Ning et Ding, 2026) classe un système selon son autonomie, la dépendance qu'il crée et l'importance morale de ses effets, puis le reclasse quand la dépendance augmente. Il traite donc, comme l'IMDA, de la perte de savoir-faire : ce sujet n'est pas propre à AGO. Ses auteurs le présentent comme un cadre conceptuel, non validé. Dans les sections que j'ai lues, il ne dit pas d'où vient le pouvoir confié au système.

**ISO/IEC 42001:2023** définit un système de management de l'IA. Son chapitre 5 porte sur l'engagement de la direction, la politique d'IA, puis les rôles, responsabilités et autorités. Elle couvre donc une partie des strates N5 et N4. AGO s'en distingue par son objet, le pouvoir confié à chaque agent. La comparaison clause par clause n'a pas été faite.

**NIST AI RMF 1.0** organise la gestion des risques en quatre fonctions : gouverner, cartographier, mesurer, gérer. Sa révision, renommée *Super Intelligence Risk Management Framework* (SI RMF 2.0), est un projet en consultation jusqu'au 8 février 2027.

### 12.7 Standards du W3C

| Standard | Usage envisagé |
|---|---|
| PROV-O | Action, Preuve et attribution |
| ODRL | Permissions et interdictions du mandat |
| ORG | Institution et Rôle |
| OWL 2, SHACL | Version formelle du noyau |

Aucun alignement n'est réalisé à ce jour.

### 12.8 Droit de l'Union

**AI Act.** Le règlement (UE) 2024/1689, modifié par le règlement (UE) 2026/1744, ne définit pas l'agent. Selon les cas, un agent sera un système d'IA ou un composant d'un tel système. La qualification, le rôle de l'organisation (fournisseur ou déployeur) et le calendrier se vérifient pour chaque usage.

| Disposition | Lien avec AGO | Portée |
|---|---|---|
| Article 4, maîtrise de l'IA | Agentivité humaine | Fournisseurs et déployeurs, applicable |
| Article 12, journaux | Preuve | Haut risque, application différée |
| Article 14, contrôle humain | Agentivité humaine, Décision | Haut risque, application différée |
| Article 26, obligations des déployeurs | Autorité, Humain responsable, suspension (§ 5), conservation des journaux pendant au moins six mois (§ 6), information des travailleurs (§ 7) | Haut risque, application différée |

**RGPD.** Il s'applique dès qu'un agent traite des données à caractère personnel, quel que soit le niveau de risque au sens de l'AI Act. La finalité du mandat est alors à confronter à celle du traitement (article 5, § 1, b)), la preuve à la responsabilité du responsable du traitement (article 5, § 2), et toute décision automatisée à l'article 22. Le mandat agentique ne remplace pas le contrat de sous-traitance de l'article 28, qui lie deux organisations.

Des organisations emploieront des agents qui ne relèvent pas du haut risque. Leur gouvernance dépendra alors surtout de leurs propres choix, du RGPD, de leurs contrats et de leurs règles professionnelles.

### 12.9 Ce qu'AGO ajoute

L'une des grandes difficultés actuelles est de rendre la conformité opérationnelle. Une organisation peut connaître ses obligations, adopter une charte, et ne pas savoir ce que cela change pour l'agent.

AGO propose pour cela une méthode d'adoption fondée sur une ontologie. Les concepts et leurs relations sont les mêmes d'une organisation à l'autre, ce qui rend la méthode transposable. Le contenu, lui, est propre à chacune. Prenons deux organisations hypothétiques, une maison d'édition et un bureau comptable. Toutes deux ont un organe constituant, des autorités, des mandats et des contrôles. Leurs mandats n'ont rien en commun. Celui qui a compris les concepts et leurs liens sait quelles questions poser dans les deux cas, et dans quel ordre.

AGO est donc un outil pour les organisations et pour ceux qui les accompagnent et les conseillent. Elle sert à construire une gouvernance personnalisée. J'en attends une gouvernance plus fluide au quotidien, parce que chacun sait à quelle règle, à quel mandat et à quelle autorité se rattache une action.

Cet apport a des limites. L'ontologie ne suffit pas à distinguer AGO, puisque d'autres en ont construit de plus formelles (sections 12.1 et 12.2). L'AAF et la norme ISO/IEC 42001 visent aussi la mise en pratique. Enfin, la transposition et la fluidité sont des objectifs : aucune organisation ne les a encore éprouvées. AGO peut aider à rendre la conformité opérationnelle, sans la garantir (section 1.4).

---

## 13 Représentation

Cette version est conceptuelle. Voici ce qui existe et ce qui manque.

| Élément | État |
|---|---|
| Graphe documentaire du kit | Existe : 171 notes et 624 relations, en Markdown et YAML |
| Validation du graphe | Existe : un script contrôle les identifiants et les liens |
| Schéma interactif | Existe pour 18 des 19 notions ; l'organe constituant et les dernières corrections de relations n'y figurent pas encore |
| Ontologie OWL | N'existe pas |
| Contraintes SHACL ou schémas JSON | N'existent pas |
| Règles exécutables | N'existent pas |
| Axiomes formels, au sens de Gruber | N'existent pas |
| Espace de noms et identifiants pérennes | N'existent pas |

Quatre niveaux sont à distinguer. L'ontologie définit le sens. Les contraintes vérifient la forme des données. Le moteur de politiques décide. La passerelle bloque ou laisse passer. AGO occupe le premier, et le script du kit une partie du deuxième.

AGO est donc une ontologie conceptuelle, destinée à des lecteurs. Une version lisible par une machine pourra suivre, quand le modèle sera stable et qu'un cas réel la demandera. Elle ne dirait pas tout : OWL traite une information absente comme inconnue, alors qu'AGO traite le silence comme un refus. Ce refus resterait au moteur de politiques.

Ce texte peut être partagé et adapté à trois conditions, fixées par la licence CC BY-NC-SA 4.0 : citer l'auteur et signaler les modifications, ne pas en faire un usage commercial, diffuser les adaptations sous la même licence. La licence couvre le texte seul. Elle ne s'étend ni au kit ni au schéma interactif.

---

## 14 Critères de validation

Une ontologie se juge à ce qu'elle permet de décrire et de vérifier. Voici les critères retenus, avec leur état réel.

| Critère | Ce qu'il demande | État |
|---|---|---|
| **Complétude** | Chaque notion a une définition, une raison d'être et une place dans une strate | Atteint pour les 19 notions |
| **Non-redondance** | Deux notions ne disent pas la même chose | À éprouver : Contrôle et Décision, Humain responsable et Autorité, Autorité et Organe constituant |
| **Traçabilité** | Toute action remonte à une autorité, puis à un fondement extérieur | Possible dans le modèle, sans données réelles ; le sommet dépend de R21, R32 et R33 |
| **Vérifiabilité** | Chaque invariant peut être testé | Non atteint, aucune règle n'est exécutable |
| **Neutralité** | Aucune dépendance à un fournisseur | Atteint |
| **Proportionnalité** | Une petite structure peut l'appliquer | Prévu par les profils, non testé |
| **Utilité** | L'ontologie révèle un problème qu'on ne voyait pas | Non testé dans une organisation réelle |

Le dernier critère me paraît le plus exigeant. Une façon de l'éprouver serait de soumettre à AGO des questions concrètes, et de noter celles auxquelles elle ne sait pas répondre :

1. Qui a donné à cet agent le pouvoir d'accomplir cette action ?
2. Quels agents agissent aujourd'hui sans mandat valide ?
3. Que deviennent les mandats délivrés par une personne qui quitte l'organisation ?
4. Quels agents dépendent de ce fournisseur, et que faire s'il s'arrête demain ?
5. Deux politiques se contredisent : laquelle l'emporte, et qui en décide ?
6. Quelles activités l'organisation ne saurait-elle plus mener sans ses agents ?

Les 30 relations actuelles répondent aux deux premières. Les quatre autres demanderaient des notions ou des relations supplémentaires, dont le kit contient une partie (fournisseur, dépendance, résolution des conflits, capacité de reprise).

---

## 15 Limites

- **Un seul auteur.** Le texte n'a reçu aucune relecture extérieure.
- **Pas d'épreuve du réel.** L'exemple de la section 11 est construit. Il faut des cas d'organisations existantes, y compris ceux qu'AGO décrit mal.
- **Pas de forme lisible par une machine.** Un graphe de documents ne prouve pas qu'un contrôle fonctionne.
- **Le sommet de la chaîne.** AGO dit de quelle source l'organe constituant tient son pouvoir. La légitimité de la constitution aux yeux de ceux qui doivent la suivre est hors de son champ (section 3.4). Elle suppose aussi une organisation dotée d'organes : un groupe de fait ou un projet commun sans personnalité juridique devra désigner le sien par contrat.
- **Le collectif.** Des actions permises une par une peuvent produire ensemble un résultat que personne n'a voulu. AGO borne les quantités confiées par un même parent et place un contrôle sur les actions vers l'extérieur. Elle ne voit pas le cumul d'agents sans parent commun qui visent la même cible, ni les combinaisons dont l'effet reste interne.
- **L'écrit et la pratique.** AGO décrit le pouvoir tel qu'il est écrit. Elle demande d'observer la pratique avant d'écrire, mais n'offre pas de méthode pour mesurer l'écart, ni pour repérer un agent que personne n'a déclaré.
- **L'agentivité humaine.** Les huit questions de la section 8 n'ont ni critère ni seuil, et aucune n'a été éprouvée.
- **Les personnes touchées.** Celles qui subissent l'effet d'une action n'ont pas de notion propre. C'est un choix : leur contestation relève de l'organisation opérationnelle et du droit (section 8).
- **Plusieurs organisations.** Les pouvoirs échangés entre entités ne sont couverts que par une procédure.
- **Les connaissances.** Le statut d'une information (observée, déduite, contestée, périmée) n'apparaît pas dans les dix-neuf notions.
- **Le risque de tout écrire.** La formalisation complète est un idéal (section 1.2). Poursuivie sans mesure, elle peut devenir un obstacle, ou une fiction que personne ne lit. Le texte ne dit pas encore où s'arrêter, ni ce qu'une organisation perd en écrivant tout.

---

## 16 Glossaire

| Terme | Définition |
|---|---|
| Action | Opération qu'un agent propose, puis accomplit si elle est autorisée. |
| Action critique | Action dont l'effet ne peut pas être défait, ou que la politique de l'organisation désigne comme telle. |
| Agent | Système qui exécute des opérations avec une autonomie variable. |
| Agentivité humaine | Capacité des personnes à comprendre, décider, contester et reprendre une activité. |
| Atténuation | Règle selon laquelle une sous-délégation ne transmet jamais plus de pouvoir que celui reçu. |
| Autorité | Pouvoir institutionnel de décider ou de conférer des pouvoirs. |
| Capacité | Aptitude technique à effectuer une opération. |
| Compétence institutionnelle | Domaine de décision attribué à une autorité. À distinguer du savoir-faire, que l'article 26, § 2, de l'AI Act nomme « compétences ». |
| Constitution | Norme interne supérieure qui fixe les principes, les autorités et la procédure de révision. |
| Contrôle | Mesure préventive, détective ou corrective. |
| Décision | Résultat, indépendant de l'agent, de l'évaluation d'une action proposée. Favorable, elle vaut autorisation pour cette action. |
| Effet | Modification effective ou conséquence d'une activité. |
| Finalité | Raison d'être d'une activité. |
| Humain responsable | Personne chargée de rendre compte d'une activité et capable d'intervenir sur elle. |
| Institution | Organisation dans laquelle les pouvoirs sont constitués et exercés. |
| Invariant | Énoncé qui doit rester vrai quel que soit le périmètre. |
| Mandant | Personne ou organe qui confie un mandat à un agent, dans la limite de ses propres pouvoirs et de la politique. |
| Mandat (agentique) | Attribution contextualisée d'une mission et de pouvoirs à un agent, par un mandant habilité. |
| Organe constituant | Organe ou personne qui adopte et révise la constitution, en vertu d'un pouvoir que celle-ci ne lui donne pas. |
| Outil | Interface permettant une opération déterminée. |
| Politique | Ensemble de prescriptions approuvées pour un périmètre. |
| Preuve | Élément qui étaye une affirmation de maîtrise, avec ses limites. |
| Profil | Intensité de gouvernance retenue pour un périmètre, de P1 à P4. |
| Règle | Prescription atomique assortie de conditions et d'effets. |
| Ressource | Objet ou service qui peut être consulté ou modifié. |
| Rôle | Fonction organisationnelle indépendante de celui qui l'occupe. |
| Strate | Niveau de gouvernance, de N5 (constitutionnel) à N1 (exécution). |

---

## 17 Perspective

L'histoire des institutions est en partie celle des moyens inventés pour répartir le pouvoir, le limiter et éviter qu'il se concentre. Les organisations qui emploient des agents rencontrent un problème comparable dans sa fonction, sans que les agents deviennent pour autant des personnes. J'appelle « constitutionnalisme agentique » la recherche de ces moyens pour des organisations où agissent ensemble des humains et des systèmes informatiques. L'expression voisine *AI constitutionalism* désigne autre chose : l'étude et la conception des processus qui donnent une autorité légitime aux valeurs régissant les systèmes d'IA (Frazier, 2026).

La prochaine étape est de confronter le modèle à une organisation réelle, puis de l'adapter à des secteurs différents, avec une profondeur qui varie selon l'activité.

---

## Annexe A : matrice des relations

Pour chaque notion, les notions vers lesquelles elle pointe et celles qui pointent vers elle.

<!-- matrice:debut -->

| Notion | Pointe vers | Est visée par |
|---|---|---|
| Constitution | Autorité, Finalité | Institution, Organe constituant, Politique |
| Organe constituant | Constitution, Institution |  |
| Institution | Constitution | Autorité, Organe constituant, Rôle |
| Finalité |  | Constitution, Mandat |
| Autorité | Humain responsable, Institution, Mandat, Politique | Constitution |
| Politique | Constitution | Autorité, Mandat, Règle |
| Règle | Politique | Décision |
| Humain responsable | Action, Agent | Autorité |
| Mandat | Action, Agent, Finalité, Politique | Autorité |
| Agent | Action, Agent, Capacité, Rôle | Agent, Humain responsable, Mandat |
| Rôle | Institution | Agent |
| Décision | Action, Règle |  |
| Contrôle | Action, Preuve |  |
| Preuve | Action | Contrôle |
| Capacité |  | Agent |
| Outil |  | Action |
| Action | Effet, Outil, Ressource | Agent, Contrôle, Décision, Humain responsable, Mandat, Preuve |
| Ressource |  | Action |
| Effet |  | Action |

<!-- matrice:fin -->

## Références

- Agent Accountability Framework, version 1.0, état du dépôt au 15 novembre 2026, CC BY-SA 4.0.
- Anthropic, « Model IDs and versions », documentation de la plateforme Claude, https://platform.claude.com/docs/en/about-claude/models/model-ids-and-versions, consultée le 16 décembre 2026.
- Chen, L., Zaharia, M. et Zou, J. (2023), « How Is ChatGPT's Behavior Changing over Time? », arXiv:2307.09009, lu par son résumé.
- Feng, K. J. K., McDonald, D. W. et Zhang, A. X. (2025), « Levels of Autonomy for AI Agents », arXiv:2506.12469.
- Frazier, K. (2026), « A New Research Agenda for AI Constitutionalism », *Lawfare*, 6 août 2026, https://www.lawfaremedia.org/article/a-new-research-agenda-for-ai-constitutionalism.
- Garg, M. (2026), *Agentic Ontology of Work*, version 2.0, Skan.ai, CC BY 4.0, https://github.com/Skandotai/agentic-ontology-of-work. L'organisation du présent document s'inspire de la sienne.
- Gruber, T. R. (1993), « A Translation Approach to Portable Ontology Specifications », *Knowledge Acquisition*, 5(2), p. 199-220.
- Hübner, J. F., Sichman, J. S. et Boissier, O. (2002), « A Model for the Structural, Functional, and Deontic Specification of Organizations in Multiagent Systems », *Advances in Artificial Intelligence (SBIA 2002)*, LNCS 2507, p. 118-128, https://doi.org/10.1007/3-540-36127-8_12.
- IMDA (Singapour), *Model AI Governance Framework for Agentic AI*, version 1.5, 20 mai 2026.
- ISO/IEC 42001:2023, système de management de l'intelligence artificielle.
- Code des sociétés et des associations (Belgique), loi du 23 mars 2019, articles 2:49, 5:73, 5:100, 7:93, 7:153 et 9:7, texte consolidé consulté sur Justel les 15 et 16 décembre 2026.
- Hart, H. L. A. (1961), *The Concept of Law*, Oxford, Clarendon Press.
- Loi du 3 juillet 1978 relative aux contrats de travail (Belgique), article 18, texte consolidé consulté sur Justel le 16 décembre 2026.
- Code civil (Belgique), livre 7 « Les contrats spéciaux », article 7.4.35, inséré par la loi du 22 juillet 2026, *Moniteur belge* du 23 septembre 2026, numac 2026005775, https://www.ejustice.just.fgov.be/eli/loi/2026/07/22/2026005775/justel.
- Kelsen, H., *Théorie pure du droit*, 2e éd. (1960) ; les deux auteurs sont cités d'après les notices « The Pure Theory of Law » et « The Nature of Law » de la *Stanford Encyclopedia of Philosophy*.
- Kolt, N. (2026), « Governing AI Agents », *Notre Dame Law Review*, 101, p. 335, https://arxiv.org/abs/2501.07913.
- Makama, S. (2026), *AI Agent Decision Accountability Framework*, version 2.0, 2 décembre 2026, projet soumis à discussion.
- Ning, H. et Ding, J. (2026), « Governing Agentic AI: An Onto-Relational-Sophic (ORS) Framework for Deployment-Sensitive Governance », *AI and Ethics*, 6:675, https://doi.org/10.1007/s43681-026-01546-w ; lu dans la version arXiv révisée (2603.18633v3).
- NIST (2023), *AI Risk Management Framework* (AI RMF 1.0).
- NIST (2026), Booth, Fisher, Galluzzo et Clancy, « Design Tenets for Agent Identity Management Systems », 27 octobre 2026, https://nist.gov/blogs/cybersecurity-insights/design-tenets-agent-identity-management-systems.
- OWASP GenAI Security Project, *Top 10 for Agentic Applications for 2026*, 9 décembre 2025 ; *Agent Control Standard*, spécification v0.1.0, 2026.
- Parasuraman, R., Sheridan, T. B. et Wickens, C. D. (2000), « A Model for Types and Levels of Human Interaction with Automation », *IEEE Transactions on Systems, Man, and Cybernetics*, Part A, 30(3), p. 286-297.
- Polanyi, M. (1966), *The Tacit Dimension*, p. 4 (« we can know more than we can tell »), page relevée dans des sources secondaires.
- Règlement (UE) 2016/679 du 27 avril 2016 (RGPD).
- Règlement (UE) 2024/1689 du 13 juin 2024 (AI Act), JO L du 12 juillet 2024, modifié par le règlement (UE) 2026/1744 du 8 juillet 2026, JO L du 24 juillet 2026.
- Ruan, A. et Zhang, X. (2026), « AgentCity: Constitutional Governance for Autonomous Agent Economies via Separation of Power », prépublication, arXiv:2604.07007.
- SAE International, J3016, *Taxonomy and Definitions for Terms Related to Driving Automation Systems*.
- Sheridan, T. B. et Verplank, W. L. (1978), *Human and Computer Control of Undersea Teleoperators*, MIT.
- Shariff, P. (2026), « The Authority Resolution Framework: A Five-Domain Ontology for Governing Who and What Decides, at Scale », prépublication, arXiv:2608.15832.
- Sieyès, E.-J. (1789), *Qu'est-ce que le Tiers-État ?*, chapitre V.
- South, T. *et al.* (2025), « Authenticated Delegation and Authorized AI Agents », arXiv:2501.09674.
- Tzitzikas, Y. et Tsagkatakis, G. (2026), « How Humans Could Tame AI Agents: Contract-Based, Ontology-Grounded and Verifiable Governance of LLM Agents », prépublication, 11 décembre 2026, arXiv:2612.18321.
- W3C, *PROV-O*, *ODRL Information Model 2.2*, *The Organization Ontology*, *OWL 2*, *SHACL*.
- Weigand, H., Johannesson, P. et Guizzardi, G. (2024), « The Dual Nature of Organizational Policies », *The Practice of Enterprise Modeling*, LNBIP, p. 279-294, https://doi.org/10.1007/978-3-031-77908-4_17.
- Weigand, H., Johannesson, P. et Guizzardi, G. (2026), « A core ontology of organizational policies », *Software and Systems Modeling*, 25(5), p. 1649-1666, https://doi.org/10.1007/s10270-025-01356-4.
