# Pappers BFR

Outil d'analyse rapide du BFR pour les entreprises françaises. Il s'alimente sur le registre public Pappers via son MCP, et sert au screening en amont d'une opération M&A.

## Pourquoi

Avant de creuser sur une cible, un analyste M&A fait un screening rapide. Il regarde le BFR sur trois ans pour voir si l'entreprise mérite qu'on s'y attarde. C'est une tâche mécanique : aller chercher la liasse fiscale sur Pappers ou Infogreffe, recopier les agrégats dans Excel, appliquer les formules. Une demi-journée perdue avant même d'avoir commencé l'analyse.

Pappers BFR fait ça automatiquement. À partir d'un SIREN, l'outil récupère les comptes via le MCP Pappers, normalise les postes, calcule les agrégats sur trois exercices et sort un Excel structuré avec formules vivantes.

C'est un outil de pré-qualification, pas de due diligence. La liasse publique n'a pas la granularité nécessaire pour aller plus loin.

## Comment ça marche

L'utilisateur saisit un SIREN dans l'interface Streamlit. En arrière-plan :

1. Appel au **MCP Pappers** → récupération des trois derniers exercices déposés
2. Normalisation comptable → mapping des postes vers un plan unifié
3. Calcul : BFR exploitation, hors exploitation, total, variations annuelles, KPI en jours de CA
4. Claude rédige une synthèse à partir des chiffres
5. Export Excel avec **formules vivantes** (les cellules sont calculées par Excel, pas figées en valeurs Python)

## Choix techniques

**Formules vivantes plutôt que valeurs figées.** Le générateur écrit des `=SOMME(...)`, `=B5/B12`, etc. Un analyste qui ouvre le fichier peut modifier une cellule source et voir les agrégats se recalculer. Plus coûteux à coder, mais c'est comme ça que les analystes utilisent vraiment Excel.

**Cache local des appels Pappers.** Une SQLite locale stocke les réponses pour éviter les appels répétés sur un même SIREN.

**Séparation `core` / `ui` stricte.** La logique métier (calculs, normalisation, génération Excel) ne dépend pas de Streamlit. Tout dans `core/` et `modules/` est testable sans lancer l'app.

**Tests.** 240 tests pytest couvrant la chaîne de calcul, les retraitements et les exports.

## Stack

| Couche | Outil |
|---|---|
| Interface | Streamlit |
| Orchestration | Claude (Anthropic) |
| Données | MCP Pappers |
| Cache | SQLite |
| Calcul | NumPy / Pandas |
| Export | OpenPyXL (formules vivantes) |
| Tests | Pytest |

## Pas de démo en ligne ni de code public

Chaque appel au MCP Pappers est facturé sur mon abonnement. Le MCP route vers l'API REST Pappers qui est payante, et une analyse complète d'une cible coûte plusieurs euros. Maintenir une instance publique exposerait mon compte à des coûts imprévisibles, donc je préfère ne pas héberger de démo accessible.

Le code reste également privé. C'est un outil personnel calibré sur mon usage, pas pensé pour être distribué. Le présent dépôt documente l'approche, l'architecture et les choix techniques.
