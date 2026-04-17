---
name: build-vs-buy-decision
description: A multicriteria decision model for technology governance (Build vs Buy vs Rent vs Partner), structuring strategic decisions using variables, scores, and clear hypotheses.
version: "1.0.0"
last_updated: "2026-04-18T00:32:00+02:00"
author: Yannick Huchard
website: "https://yannickhuchard.com"
linkedin: "https://linkedin.com/in/yhuchard"
---

Voici une version structurée, exploitable dans un cadre de recherche, avec une logique de **constructs**, **mesures**, **hypothèses**, et **formules**.

Je te propose de le présenter comme un **modèle multicritère de décision de gouvernance technologique**. Les alternatives évaluées sont :

* **Build**
* **Buy**
* **Rent**
* **Partner**

Et les stratégies d’implémentation restent des modificateurs transverses :

* **Reuse**
* **Compose**
* **Generate**

---

# 1. Structure générale du modèle

## 1.1 Alternatives

[
A = {Build, Buy, Rent, Partner}
]

## 1.2 Dimensions principales

[
D = {SVS, ICS, PECS, TMAS, EAS, CCSS, RES, FRS, OVS}
]

où :

* **SVS** = Strategic Value Score
* **ICS** = Internal Capability Score
* **PECS** = Procurement & Externalization Capability Score
* **TMAS** = Technology Maturity & Accessibility Score
* **EAS** = Economic Attractiveness Score
* **CCSS** = Control, Compliance & Sovereignty Score
* **RES** = Risk Exposure Score
* **FRS** = Flexibility & Reversibility Score
* **OVS** = Option Value Score

---

# 2. Tableau complet des variables, définitions, échelles, hypothèses et formules

## 2.1 Strategic Value Score (SVS)

| Code | Variable                        | Définition                                                                         | Échelle    | Sens                                          | Hypothèse principale                                                         |
| ---- | ------------------------------- | ---------------------------------------------------------------------------------- | ---------- | --------------------------------------------- | ---------------------------------------------------------------------------- |
| SV1  | Core Strategic Relevance        | Mesure à quel point la capacité est au cœur du modèle d’affaires                   | Likert 1–7 | Plus élevé = plus stratégique                 | Plus la capacité est stratégique, plus **Build** ou **Partner** est favorisé |
| SV2  | Differentiation Contribution    | Mesure la contribution à la différenciation concurrentielle                        | Likert 1–7 | Plus élevé = plus différenciant               | Plus la différenciation est forte, moins **Buy standard** est approprié      |
| SV3  | Innovation/Disruption Potential | Mesure le potentiel de création de nouveaux usages, marchés ou ruptures            | Likert 1–7 | Plus élevé = plus innovant                    | Plus ce score est élevé, plus **Build** est probable                         |
| SV4  | Knowledge Accumulation Value    | Mesure l’intérêt stratégique d’apprendre en construisant ou en opérant la capacité | Likert 1–7 | Plus élevé = plus d’apprentissage stratégique | Plus ce score est élevé, plus l’internalisation crée de la valeur            |

### Formule

[
SVS = \frac{SV1_n + SV2_n + SV3_n + SV4_n}{4}
]

où (x_n) est la variable normalisée sur 100.

### Normalisation

Pour une échelle 1–7 :

[
x_n = \frac{x-1}{6} \times 100
]

---

## 2.2 Internal Capability Score (ICS)

| Code | Variable               | Définition                                                   | Échelle    | Sens                                       | Hypothèse principale                                     |
| ---- | ---------------------- | ------------------------------------------------------------ | ---------- | ------------------------------------------ | -------------------------------------------------------- |
| IC1  | Engineering Expertise  | Niveau réel de compétence technique de construction          | Likert 1–7 | Plus élevé = plus de capacité interne      | Plus élevé, plus **Build** est faisable                  |
| IC2  | Domain Expertise       | Compréhension métier nécessaire pour concevoir la solution   | Likert 1–7 | Plus élevé = meilleure maîtrise du domaine | Plus élevé, plus le build sur mesure est crédible        |
| IC3  | Delivery Maturity      | Capacité à livrer dans le temps, avec qualité et gouvernance | Likert 1–7 | Plus élevé = meilleure exécution           | Favorise **Build**                                       |
| IC4  | Human Bandwidth        | Disponibilité concrète des équipes                           | Likert 1–7 | Plus élevé = plus de bande passante        | Faible score pénalise **Build**                          |
| IC5  | Run/Operate Capability | Capacité à exploiter la solution en production               | Likert 1–7 | Plus élevé = exploitation maîtrisée        | Plus élevé, plus **Build** ou **Partner** est soutenable |

### Formule

[
ICS = \frac{IC1_n + IC2_n + IC3_n + IC4_n + IC5_n}{5}
]

---

## 2.3 Procurement & Externalization Capability Score (PECS)

| Code | Variable                   | Définition                                                | Échelle    | Sens                                            | Hypothèse principale                    |
| ---- | -------------------------- | --------------------------------------------------------- | ---------- | ----------------------------------------------- | --------------------------------------- |
| PE1  | RFP Maturity               | Capacité à spécifier, consulter et comparer le marché     | Likert 1–7 | Plus élevé = meilleur achat                     | Favorise **Buy**, **Rent**, **Partner** |
| PE2  | Contracting Capability     | Capacité à structurer des contrats robustes               | Likert 1–7 | Plus élevé = meilleure protection contractuelle | Favorise externalisation                |
| PE3  | Vendor Governance          | Capacité à piloter le fournisseur                         | Likert 1–7 | Plus élevé = meilleure gouvernance              | Favorise externalisation                |
| PE4  | SLA Management             | Capacité à piloter la qualité de service                  | Likert 1–7 | Plus élevé = maîtrise opérationnelle externe    | Favorise **Rent**                       |
| PE5  | Integration Maturity       | Capacité à intégrer proprement une solution achetée/louée | Likert 1–7 | Plus élevé = meilleure intégration              | Favorise **Buy/Rent**                   |
| PE6  | Exit Management Capability | Capacité à préparer et exécuter une sortie fournisseur    | Likert 1–7 | Plus élevé = meilleure réversibilité            | Réduit le risque de lock-in             |

### Formule

[
PECS = \frac{PE1_n + PE2_n + PE3_n + PE4_n + PE5_n + PE6_n}{6}
]

---

## 2.4 Technology Maturity & Accessibility Score (TMAS)

| Code | Variable                 | Définition                                           | Échelle    | Sens                                     | Hypothèse principale                               |
| ---- | ------------------------ | ---------------------------------------------------- | ---------- | ---------------------------------------- | -------------------------------------------------- |
| TM1  | Standards Maturity       | Existence de standards stables et répandus           | Likert 1–7 | Plus élevé = plus mature                 | Plus élevé, plus **Buy/Rent** devient viable       |
| TM2  | Tooling Maturity         | Qualité et maturité de l’outillage                   | Likert 1–7 | Plus élevé = meilleure industrialisation | Favorise externalisation ou build efficace         |
| TM3  | Talent Availability      | Disponibilité des compétences sur le marché          | Likert 1–7 | Plus élevé = accès plus simple           | Favorise toutes les options, surtout **Build**     |
| TM4  | Ecosystem Maturity       | Maturité des fournisseurs, intégrateurs, communautés | Likert 1–7 | Plus élevé = écosystème plus stable      | Favorise **Buy/Rent/Partner**                      |
| TM5  | Technology Accessibility | Facilité réelle d’accès à la technologie             | Likert 1–7 | Plus élevé = techno accessible           | Plus élevé, moins le build exploratoire est risqué |

### Formule

[
TMAS = \frac{TM1_n + TM2_n + TM3_n + TM4_n + TM5_n}{5}
]

---

## 2.5 Economic Attractiveness Score (EAS)

| Code | Variable                         | Définition                                    | Échelle                    | Sens                                                 | Hypothèse principale                               |
| ---- | -------------------------------- | --------------------------------------------- | -------------------------- | ---------------------------------------------------- | -------------------------------------------------- |
| EA1  | Initial Cost Attractiveness      | Attractivité du coût initial                  | Quantitative ou Likert 1–7 | Plus élevé = plus attractif                          | Favorise l’option la plus accessible à court terme |
| EA2  | 3-Year TCO Attractiveness        | Attractivité du coût total sur 3 ans          | Quantitative ou Likert 1–7 | Plus élevé = meilleur profil économique              | Variable structurante                              |
| EA3  | Cost of Evolution Attractiveness | Coût attendu des évolutions futures           | Likert 1–7                 | Plus élevé = solution plus évolutive à coût maîtrisé | Essentiel pour arbitrer build vs buy               |
| EA4  | Time-to-Value Attractiveness     | Rapidité avec laquelle la valeur est capturée | Likert 1–7                 | Plus élevé = retour plus rapide                      | Favorise **Buy/Rent** en général                   |

### Formule

[
EAS = \frac{EA1_n + EA2_n + EA3_n + EA4_n}{4}
]

---

## 2.6 Control, Compliance & Sovereignty Score (CCSS)

| Code | Variable                 | Définition                                     | Échelle    | Sens                                  | Hypothèse principale                       |
| ---- | ------------------------ | ---------------------------------------------- | ---------- | ------------------------------------- | ------------------------------------------ |
| CC1  | Data Sensitivity         | Sensibilité des données manipulées             | Likert 1–7 | Plus élevé = besoin de contrôle accru | Favorise **Build** ou **Buy contrôlé**     |
| CC2  | Regulatory Burden        | Niveau de contrainte réglementaire             | Likert 1–7 | Plus élevé = forte contrainte         | Réduit la latitude du **Rent** public      |
| CC3  | Roadmap Control Need     | Besoin de maîtriser les évolutions produit     | Likert 1–7 | Plus élevé = besoin de contrôle       | Favorise **Build**                         |
| CC4  | Operational Control Need | Besoin de contrôle sur les opérations          | Likert 1–7 | Plus élevé = plus d’internalisation   | Favorise **Build**                         |
| CC5  | Sovereignty Requirement  | Besoin de souveraineté technologique/juridique | Likert 1–7 | Plus élevé = forte exigence           | Défavorable à certaines formes de **Rent** |

### Formule

[
CCSS = \frac{CC1_n + CC2_n + CC3_n + CC4_n + CC5_n}{5}
]

---

## 2.7 Risk Exposure Score (RES)

| Code | Variable              | Définition                                                   | Échelle    | Sens                     | Hypothèse principale                   |
| ---- | --------------------- | ------------------------------------------------------------ | ---------- | ------------------------ | -------------------------------------- |
| RE1  | Vendor Fragility Risk | Risque de fragilité financière/opérationnelle du fournisseur | Likert 1–7 | Plus élevé = plus risqué | Pénalise **Buy/Rent**                  |
| RE2  | Geopolitical Risk     | Exposition géopolitique/juridictionnelle                     | Likert 1–7 | Plus élevé = plus risqué | Pénalise externalisation               |
| RE3  | Security Risk         | Risque cyber/sécurité inhérent                               | Likert 1–7 | Plus élevé = plus risqué | Pénalise l’option concernée            |
| RE4  | Legal/Compliance Risk | Risque juridique et de non-conformité                        | Likert 1–7 | Plus élevé = plus risqué | Pénalise externalisation non maîtrisée |
| RE5  | Dependency Risk       | Risque de dépendance excessive                               | Likert 1–7 | Plus élevé = plus risqué | Pénalise **Buy/Rent**                  |
| RE6  | Immaturity/Beta Risk  | Risque lié à la jeunesse de la technologie                   | Likert 1–7 | Plus élevé = plus risqué | Pénalise option immature               |

### Formule

[
RES = \frac{RE1_n + RE2_n + RE3_n + RE4_n + RE5_n + RE6_n}{6}
]

---

## 2.8 Flexibility & Reversibility Score (FRS)

| Code | Variable                      | Définition                                | Échelle    | Sens                                         | Hypothèse principale                                   |
| ---- | ----------------------------- | ----------------------------------------- | ---------- | -------------------------------------------- | ------------------------------------------------------ |
| FR1  | Ease of Exit                  | Facilité de sortie de la solution         | Likert 1–7 | Plus élevé = meilleure réversibilité         | Favorise **Rent/Partner** bien conçus                  |
| FR2  | Portability                   | Portabilité technique/donnée/process      | Likert 1–7 | Plus élevé = plus portable                   | Réduit lock-in                                         |
| FR3  | Modularity                    | Degré de modularité de la solution        | Likert 1–7 | Plus élevé = plus flexible                   | Favorise **Compose**, **Partner**, **Build modulaire** |
| FR4  | Switching Cost Attractiveness | Faible coût de changement                 | Likert 1–7 | Plus élevé = coût de changement faible       | Favorise options réversibles                           |
| FR5  | Scalability Elasticity        | Capacité d’élasticité                     | Likert 1–7 | Plus élevé = meilleure flexibilité de charge | Favorise **Rent**                                      |
| FR6  | Update Velocity               | Capacité à bénéficier vite des évolutions | Likert 1–7 | Plus élevé = innovation rapide               | Favorise **Rent**                                      |

### Formule

[
FRS = \frac{FR1_n + FR2_n + FR3_n + FR4_n + FR5_n + FR6_n}{6}
]

---

## 2.9 Option Value Score (OVS)

| Code | Variable               | Définition                                 | Échelle    | Sens                               | Hypothèse principale                |
| ---- | ---------------------- | ------------------------------------------ | ---------- | ---------------------------------- | ----------------------------------- |
| OV1  | Technology Uncertainty | Incertitude sur l’évolution technologique  | Likert 1–7 | Plus élevé = plus d’incertitude    | Accroît la valeur de la flexibilité |
| OV2  | Demand Uncertainty     | Incertitude sur le volume ou l’usage futur | Likert 1–7 | Plus élevé = plus d’incertitude    | Favorise **Rent**                   |
| OV3  | Innovation Velocity    | Vitesse d’évolution du marché/produit      | Likert 1–7 | Plus élevé = mouvement rapide      | Favorise **Rent**                   |
| OV4  | Exit/Change Value      | Valeur stratégique de pouvoir changer vite | Likert 1–7 | Plus élevé = forte valeur d’option | Favorise **Rent/Partner**           |

### Formule

[
OVS = \frac{OV1_n + OV2_n + OV3_n + OV4_n}{4}
]

---

# 3. Variables de contexte complémentaires

Elles ne rentrent pas forcément toutes dans le score principal, mais elles servent pour les règles éliminatoires et l’interprétation.

| Code | Variable                         | Définition                                      | Type         |
| ---- | -------------------------------- | ----------------------------------------------- | ------------ |
| CX1  | Capability Type                  | Commodity / Differentiating / Core / Disruptive | Catégorielle |
| CX2  | Lifecycle Type                   | Disposable / Transitional / Enduring            | Catégorielle |
| CX3  | Time Criticality                 | Urgence business                                | 0–100        |
| CX4  | Mandatory Sovereignty Constraint | Exigence absolue de souveraineté                | Booléenne    |
| CX5  | Reuse Availability               | Existence de briques réutilisables              | 0–100        |
| CX6  | Brand Leverage Potential         | Valeur potentielle de signal / réputation       | 0–100        |
| CX7  | Review Interval Target           | Horizon de révision de la décision              | Mois         |
| CX8  | Trigger Exposure                 | Exposition aux événements de rupture            | 0–100        |

---

# 4. Hypothèses de recherche

Voici une base propre, formulable dans une thèse.

## Hypothèses principales

**H1.** Plus le **Strategic Value Score** est élevé, plus la probabilité d’une décision **Build** ou **Partner** augmente.

**H2.** Plus l’**Internal Capability Score** est élevé, plus l’attractivité relative du **Build** augmente.

**H3.** Plus le **Procurement & Externalization Capability Score** est élevé, plus l’attractivité relative de **Buy**, **Rent** et **Partner** augmente.

**H4.** Plus le **Technology Maturity & Accessibility Score** est élevé, plus **Buy** et **Rent** deviennent attractifs.

**H5.** Plus le **Control, Compliance & Sovereignty Score** est élevé, plus **Build** devient attractif, et plus certaines formes de **Rent** deviennent moins attractives.

**H6.** Plus le **Risk Exposure Score** externe est élevé, plus **Buy** et **Rent** perdent en attractivité relative.

**H7.** Plus le **Flexibility & Reversibility Score** est élevé, plus **Rent** et **Partner** gagnent en attractivité.

**H8.** Plus le **Option Value Score** est élevé, plus **Rent** est favorable, toutes choses égales par ailleurs.

**H9.** La disponibilité de **Reuse** réduit le besoin de Build from scratch, indépendamment de l’alternative de gouvernance retenue.

**H10.** La relation entre criticité stratégique et décision de gouvernance est modérée par la maturité technologique et la capacité interne.

---

# 5. Poids du modèle

## 5.1 Poids des dimensions

À calibrer ensuite empiriquement, mais voici une base initiale cohérente :

[
w_{SVS}=0.18
]
[
w_{ICS}=0.12
]
[
w_{PECS}=0.10
]
[
w_{TMAS}=0.10
]
[
w_{EAS}=0.15
]
[
w_{CCSS}=0.15
]
[
w_{RES}=0.10
]
[
w_{FRS}=0.10
]

L’OVS peut être traité à part comme correcteur spécifique du **Rent**, ou intégré dans FRS si tu veux un modèle plus compact.

---

# 6. Formules d’utilité par alternative

## 6.1 Score Build

[
U_{Build} =
0.24 \cdot SVS +
0.22 \cdot ICS +
0.16 \cdot CCSS +
0.10 \cdot TMAS +
0.08 \cdot FRS +
0.10 \cdot (100-PECS) +
0.10 \cdot (100-EAS_{ext})
]

Interprétation :

* plus stratégique,
* plus contrôlé,
* plus maîtrisable en interne,
* moins l’option externe est économiquement irrésistible,
  alors plus Build devient attractif.

## 6.2 Score Buy

[
U_{Buy} =
0.18 \cdot (100-SVS) +
0.18 \cdot PECS +
0.15 \cdot TMAS +
0.20 \cdot EAS +
0.10 \cdot (100-CCSS) +
0.10 \cdot (100-RES) +
0.09 \cdot FRS
]

Interprétation :

* peu différenciant,
* marché mature,
* bon achat,
* économie favorable,
* risque fournisseur faible,
  alors Buy est favorisé.

## 6.3 Score Rent

[
U_{Rent} =
0.14 \cdot PECS +
0.14 \cdot TMAS +
0.16 \cdot EAS +
0.18 \cdot FRS +
0.18 \cdot OVS +
0.10 \cdot (100-CCSS) +
0.10 \cdot (100-RES)
]

Interprétation :

* haute flexibilité,
* forte valeur d’option,
* innovation rapide,
* externalisation maîtrisée,
  alors Rent devient très attractif.

## 6.4 Score Partner

[
U_{Partner} =
0.20 \cdot SVS +
0.10 \cdot ICS +
0.18 \cdot PECS +
0.12 \cdot TMAS +
0.10 \cdot EAS +
0.12 \cdot FRS +
0.18 \cdot CollaborationFit
]

avec :

[
CollaborationFit = \frac{CF1_n + CF2_n + CF3_n + CF4_n}{4}
]

où :

* CF1 = volonté de co-développement,
* CF2 = alignement stratégique fournisseur,
* CF3 = gouvernance partagée possible,
* CF4 = partage de propriété intellectuelle acceptable.

---

# 7. Règles éliminatoires

Le modèle ne doit pas être purement additif. Il faut des garde-fous.

## Exemples

### Règle 1

[
\text{Si } MandatorySovereignty = TRUE \text{ et } CCSS > 85,
\text{ alors } Rent_{public} = disqualifié
]

### Règle 2

[
\text{Si } ICS < 30 \text{ et } TimeCriticality > 80,
\text{ alors } Build = disqualifié
]

### Règle 3

[
\text{Si } RES > 80 \text{ pour un fournisseur donné,}
\text{ alors } Buy/Rent = disqualifié \text{ sauf mitigation documentée}
]

### Règle 4

[
\text{Si } LifecycleType = Disposable \text{ et } SVS < 40,
\text{ alors } Build_heavy = déconseillé
]

### Règle 5

[
\text{Si } ReuseAvailability > 70,
\text{ alors } Reuse = obligatoire comme première option étudiée
]

---

# 8. Score final et décision

## 8.1 Décision brute

[
Decision = \arg\max(U_{Build}, U_{Buy}, U_{Rent}, U_{Partner})
]

## 8.2 Score de confiance

Tu peux calculer un score de confiance simple :

[
Confidence = U_{max} - U_{second}
]

Interprétation indicative :

* < 5 : arbitrage serré
* 5 à 15 : préférence modérée
* > 15 : préférence forte

## 8.3 Score de robustesse

Tu peux ensuite faire varier les poids de ±10 % et mesurer si la décision change.

[
Robustness = \frac{\text{nombre de simulations où la décision reste identique}}{\text{nombre total de simulations}}
\times 100
]

---

# 9. Sortie attendue du modèle

Le moteur de décision doit retourner au minimum :

| Élément                  | Description                                   |
| ------------------------ | --------------------------------------------- |
| Primary Recommendation   | Alternative la mieux classée                  |
| Secondary Recommendation | Deuxième meilleure option                     |
| Utility Scores           | Scores Build / Buy / Rent / Partner           |
| Confidence Score         | Écart entre top 1 et top 2                    |
| Dominant Drivers         | Variables ayant le plus influencé la décision |
| Critical Risks           | Variables de risque bloquantes                |
| Reuse Recommendation     | Oui / Non / Partiel                           |
| Review Interval          | Date ou fréquence de réévaluation             |
| Trigger List             | Liste des événements déclencheurs             |

---

# 10. Version programmatique consolidée

```text
INPUT:
  Strategic variables
  Internal capability variables
  Procurement capability variables
  Technology maturity variables
  Economic variables
  Control/compliance/sovereignty variables
  Risk variables
  Flexibility variables
  Option value variables
  Context variables

STEP 1:
  Normalize all variables on a 0–100 scale

STEP 2:
  Compute:
    SVS
    ICS
    PECS
    TMAS
    EAS
    CCSS
    RES
    FRS
    OVS

STEP 3:
  Check mandatory rules:
    Reuse-first
    Sovereignty constraints
    Minimum feasibility constraints
    Excessive risk constraints

STEP 4:
  Compute alternative utilities:
    U_Build
    U_Buy
    U_Rent
    U_Partner

STEP 5:
  Rank alternatives

STEP 6:
  Compute:
    Confidence
    Robustness
    Review interval

STEP 7:
  Output decision package
```
