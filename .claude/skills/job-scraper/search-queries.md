# Search Queries for Job Scraper

## Installed portal CLIs (primary for `/scrape`)

`/scrape` discovers every portal skill under `.agents/skills/*/SKILL.md` and runs its CLI first. Shipped country-agnostic CLIs include `linkedin-search` and `freehire-search`. Market-specific CLIs added via `/add-portal` (HelloWork, Welcome to the Jungle, APEC - in progress) are included the same way. You do **not** need a matching `site:` line below for those CLIs to run.

The `site:` query templates in this file are the **WebSearch fallback** - for portals without a CLI, company career pages, or when a CLI fails.

## Search Sites

Primary (French market job boards):
- **francetravail.fr** - France Travail (service public de l'emploi), le plus gros volume d'offres en France. Recherche via l'API officielle (nécessite un compte développeur sur francetravail.io) ou WebSearch en fallback.
- **hellowork.com** - généraliste, très grosse couverture tous secteurs en France (CLI à venir via `/add-portal`)
- **welcometothejungle.com** - plutôt tech/startups, fiches entreprises détaillées (CLI à venir via `/add-portal`)
- **apec.fr** - spécialisé postes cadres/ingénieurs/managers (CLI à venir via `/add-portal`)
- **linkedin.com/jobs** - LinkedIn job listings (filtre : France / Marseille) ; couvert par le CLI `linkedin-search`

Secondary (company career pages via Google):
- Direct Google searches with `site:` filters for known target companies (banques, institutions financières)

## Query Categories

Queries are grouped by priority. Each query should be combined with location terms (Marseille / région Sud) where the site supports it.

### Priority 1: Analyste risque de crédit

Correspond directement à l'expérience acquise chez Bpifrance et à la priorité n°1 de Pierre-Samuel.

```
site:francetravail.fr "analyste risque de crédit" Marseille
site:francetravail.fr "analyste crédit" Marseille
site:hellowork.com "analyste risque de crédit" Marseille
site:apec.fr "analyste crédit" Marseille
site:linkedin.com/jobs "analyste risque de crédit" France
```

### Priority 2: Analyse financière & restructuration de dette

Correspond à l'expertise domaine (analyse financière, suivi de portefeuille, restructuration).

```
site:francetravail.fr "analyse financière" Marseille OR "Aix-Marseille-Provence"
site:hellowork.com "restructuration de dette" Marseille
site:apec.fr "analyste financier" Marseille
site:linkedin.com/jobs "analyse financière" Marseille France
```

### Priority 3: Chargé d'affaires entreprises

Rôle adjacent, plus relationnel/commercial - priorité n°2 de Pierre-Samuel.

```
site:francetravail.fr "chargé d'affaires entreprises" Marseille
site:hellowork.com "chargé de clientèle professionnels" Marseille
site:apec.fr "chargé d'affaires entreprises" Marseille
```

### Priority 4: Analyste financier généraliste (filet large)

Filet plus large pour capter les postes d'analyste financier tous secteurs (pas uniquement bancaire).

```
site:francetravail.fr "analyste financier" Marseille
site:hellowork.com "analyste financier" Marseille
site:welcometothejungle.com "analyste financier" Marseille
site:apec.fr "analyste financier" "Aix-Marseille-Provence"
```

## Location Filter

Pierre-Samuel est basé à Marseille et ne souhaite pas déménager. Zones à évaluer lors du filtrage des résultats :
- Marseille intra-muros (idéal)
- Aix-en-Provence, Aubagne, Vitrolles, Marignane, Aix-Marseille-Provence (acceptable, ~30 min)
- Toulon, Salon-de-Provence, Istres (limite, ~45-60 min - à discuter avec l'utilisateur au cas par cas)
- Paris, Lyon, ou toute offre hors région PACA nécessitant un déménagement (trop loin - à exclure sauf mention explicite contraire)

## Date Filter

Only include jobs posted within the last 14 days, or with an application deadline that has not yet passed. If a posting date cannot be determined, include it but flag as "date unknown".

## Adapting Queries

If the user specifies a focus area, select queries from the matching category and also generate 2-3 custom queries for that focus. For example:
- "/scrape banque" -> Priority 1 + 2 queries, restreintes aux banques traditionnelles
- "/scrape hors banque" -> Priority 4 queries, élargies à l'assurance/fintech/entreprises non bancaires
