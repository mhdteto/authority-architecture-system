# AI answer audit dataset | Données d’audit des réponses IA

**Version 1.0.0 · Observations du 30 novembre 2026 · Mohammed Teto**

## Français

Deux études descriptives réunissent **12 réponses observées** sur ChatGPT, Gemini et Perplexity. Le comparatif contient six observations sur une question factuelle concernant Wikipédia. L’auto-audit contient six observations sur une question nominative concernant le profil professionnel de Mohammed Teto. Dans chaque étude, la question en français a été posée deux fois par assistant.

| Fichier | Contenu |
|---|---|
| [runs.csv](runs.csv) | 12 lignes. Une par réponse, avec moteur, répétition, horaire UTC, mode et empreinte. |
| [checks.csv](checks.csv) | 60 lignes. 36 contrôles principaux et 24 observations diagnostiques. |
| [criteria.csv](criteria.csv) | 10 critères avec libellés EN/FR et URL de référence. |
| [provenance.json](provenance.json) | Rapports, protocoles, tables sources et empreintes des tables originales. |
| [SHA256SUMS.txt](SHA256SUMS.txt) | Empreintes du paquet publié. |

**Méthode.** Relier `runs.csv` et `checks.csv` sur `run_id`, puis relier `checks.csv` et `criteria.csv` sur `study_id` + `criterion_id`. `repeat` indique l’ordre des essais par moteur dans chaque étude. L’heure est celle de la soumission constatée. `unknown` indique une donnée non vérifiée. `answer_sha256` identifie la réponse intégrale conservée dans l’archive de travail.

**Codes.** `accurate` désigne un fait exact de l’étude Wikipédia. `matches_reference` désigne une concordance avec le profil professionnel de première main. `yes` et `no` indiquent si le critère a été observé dans la réponse. Pour les diagnostics, `yes` signale la présence d’une formulation à examiner. Les diagnostics ne sont pas des scores de précision. Garder les deux études séparées lors de l’analyse. Le jour, la langue et les interfaces documentent la collecte, avec localisation et versions précises inconnues.

[Comparatif EN](https://mohammedteto.com/research/ai-answer-comparison/) · [Comparatif FR](https://mohammedteto.com/fr/analyses/comparatif-fiabilite-reponses-ia/) · [Audit nominatif EN](https://mohammedteto.com/research/executive-ai-reputation-audit/) · [Audit nominatif FR](https://mohammedteto.com/fr/analyses/audit-reputation-ia-mohammed-teto/)

## English

Two descriptive studies capture **12 observed answers** from ChatGPT, Gemini and Perplexity. Six answers address one factual question about Wikipedia. Six address one named question about Mohammed Teto’s professional profile. In each study, every assistant received the French-language question twice.

- Join `runs.csv` to `checks.csv` on `run_id`. Join `checks.csv` to `criteria.csv` on both `study_id` and `criterion_id`.
- `accurate` marks factual accuracy for the Wikipedia question. `matches_reference` marks agreement with the first-party professional profile. `yes` and `no` indicate observation of the named criterion. For diagnostic flags, `yes` marks wording that merits examination.
- The sample contains two repetitions per assistant and study. It describes observations at the recorded time. Exact model versions and location are unknown. Analyse the two studies separately and use a separate denominator for each criterion.

## Réutilisation et citation | Reuse and citation

Le paquet contient les tableaux de codage et leurs métadonnées. Les transcriptions intégrales restent dans les archives de travail. Voir [la licence des données](LICENSE-data.md) et [la référence de citation](CITATION.cff).

> Teto, Mohammed. (2026). *AI answer audit dataset: factual accuracy and executive reputation*, version 1.0.0. The Authority Architecture System.
