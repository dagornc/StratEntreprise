# StratEntreprise : Système de Conseil Stratégique IA (BREIZH-AI)

![n8n](https://img.shields.io/badge/Workflow-n8n-FF6D5A.svg)
![AI](https://img.shields.io/badge/AI-Multi--Agent-blue.svg)
![Framework](https://img.shields.io/badge/Strategy-MBB--Standard-gold.svg)

**StratEntreprise** est un outil d'orchestration multi-agent (BREIZH-AI) conçu pour générer des stratégies de croissance digitale et d'adoption de l'IA de classe mondiale. Le système simule un panel de consultants experts issus des plus grands cabinets (McKinsey, BCG, Bain, EY) pour produire des analyses exhaustives et actionnables.

## 🤖 Système BREIZH-AI (Multi-Agent)
Le cœur du projet repose sur un workflow **n8n** sophistiqué coordonnant plusieurs agents spécialisés :

- **Senior Partner McKinsey** : Vision stratégique et création de valeur business.
- **Principal BCG** : Architecture de l'innovation et roadmap technologique.
- **Partner Bain** : Transformation opérationnelle et efficacité "Zero-Based".
- **Director EY** : Gouvernance, éthique et conformité (AI Act).
- **Expert Secteur** : Benchmarking concurrentiel et intelligence marché.

## 🚀 Fonctionnalités Clés
- **Recherche Temps Réel (Perplexity)** : Intégration de données de marché fraîches et de benchmarks sectoriels.
- **Graph-of-Thoughts (GoT)** : Orchestration non-linéaire permettant des boucles de rétroaction entre modules.
- **Analyse 360°** : Diagnostic de maturité digitale (DQ, DAI, DMA) et gap analysis.
- **Business Case Financier** : Modélisation du ROI sur 5 ans avec analyse de sensibilité.
- **Génération HTML Premium** : Rapport final élégant, structuré et prêt pour une présentation C-level.

## 🛠 Architecture du Workflow
Le fichier `BREIZH_STRAT.json` contient la configuration complète du workflow n8n :

1. **Webhook Trigger** : Point d'entrée pour les paramètres de l'entreprise (nom, secteur, taille, etc.).
2. **Phase de Recherche** : 5 requêtes Perplexity ciblées (Tendances, Concurrence, Tech, Réglementation, Méthodes).
3. **Agent Orchestrateur** : Coordination du panel de consultants virtuels.
4. **Agent de Synthèse** : Agrégation des insights dans un format narratif cohérent.
5. **Agent de Formatage** : Génération du livrable HTML stylisé.
6. **Notification** : Envoi automatique de la stratégie par email.

## 📋 Prérequis
- Une instance **n8n** (version 1.0+).
- Clés API :
  - **OpenRouter** (pour les modèles Gemini/GPT).
  - **Perplexity** (pour la recherche web).
  - **OpenAI** (optionnel pour certains nœuds).
  - **SMTP** (pour l'envoi des rapports).

## 📦 Installation
1. Importez le fichier `BREIZH_STRAT.json` dans votre interface n8n.
2. Configurez vos "Credentials" pour chaque nœud (OpenRouter, Perplexity, SMTP).
3. Activez le workflow.
4. Appelez le Webhook avec un payload JSON structuré.

## 📊 Exemple de Payload Webhook
```json
{
  "nom_entreprise": "MaSuperCompagnie",
  "secteur_activite": "Logistique et Transport",
  "taille_organisation": "500-1000 employés",
  "geographie": "Europe",
  "horizon_temporel": "5 ans",
  "contexte_complementaire": "Focus sur la décarbonation et l'automatisation des entrepôts."
}
```
