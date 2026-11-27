# 🤖 Scrouping Alternance — Workflow n8n

> Pipeline automatisé de prospection d'entreprises tech pour la recherche d'alternance en France.

---

## 📸 Vue d'ensemble du workflow

![Vue d'ensemble du workflow Scrouping Alternance](workflow_overview.png)

---

## 💡 Résumé en 20 secondes

Plutôt que de chercher manuellement des entreprises et leurs contacts un par un, ce pipeline automatisé tourne **chaque semaine sur n8n**. Il :

1. Récupère des entreprises tech potentielles via l'API **La Bonne Boîte** (France Travail)
2. Enrichit chaque fiche avec son site web / adresse (**Google Places**)
3. Récupère les dirigeants légaux (**API Recherche Entreprises** de l'État)
4. Génère des liens de recherche ciblés vers des profils **CTO/Tech** et **RH** sur LinkedIn
5. Met à jour un tableau de suivi **Google Sheets** sans doublons grâce au numéro **SIRET**

---

## 🗺️ Les 9 étapes du workflow

```
[Schedule] → [Code] → [HTTP GET] → [Split Out] → [HTTP POST]
                                                       ↓
[Google Sheets] ← [Code] ← [Code] ← [HTTP GET] ← [Code]
```

### 1. `Déclencheur Hebdo (Lundi 9h)` — `Schedule Trigger`
Démarre automatiquement le workflow tous les **lundis à 9h00**, instaurant une routine régulière de prospection sans intervention manuelle.

---

### 2. `Liste Villes Cibles` — `Code (JavaScript)`
Retourne un tableau de villes cibles avec leur code commune INSEE :

| Ville | Code INSEE |
|-------|-----------|
| Bordeaux | `33063` |
| Paris | `75056` |

> Point d'entrée centralisé, facile à modifier pour ajouter d'autres villes.

---

### 3. `API La Bonne Boîte (Entreprises)` — `HTTP Request GET`
Interroge l'API officielle de France Travail (`labonneboite/v2/recherche`) avec :
- Code ROME : **`M1805`** (études et développement informatique)
- `commune_code` de chaque ville de la liste

**Fiabilité :** OAuth2 · timeout 30s · retry ×4 (délai 5s entre chaque essai)

---

### 4. `Séparer Entreprises (Items)` — `Split Out`
« Éclate » la liste d'entreprises renvoyée par l'API en **autant d'items indépendants** qu'il y a d'entreprises, pour que les nœuds suivants puissent traiter chaque entreprise individuellement.

---

### 5. `API Google Places (Site & Adresse)` — `HTTP Request POST`
Pour chaque entreprise, envoie une recherche textuelle (`"nom_entreprise ville"`) à l'API Google Places et récupère, via le header `X-Goog-FieldMask` :
- `places.displayName`
- `places.formattedAddress`
- `places.websiteUri`

> Seuls les champs nécessaires sont demandés — pas de données superflues.

---

### 6. `Fusionner Infos & Google Places` — `Code (JavaScript)`
Recolle les données Google Places (`websiteUri`, `formattedAddress`) aux données d'origine de l'entreprise grâce à `itemMatching(index)`, pour garder toutes les informations précédentes tout en ajoutant les nouvelles.

---

### 7. `API Recherche Entreprises (Dirigeants)` — `HTTP Request GET`
Interroge l'API publique de l'État (`recherche-entreprises.api.gouv.fr`) avec le numéro **SIRET** pour récupérer la liste officielle des dirigeants de la structure juridique.

**Fiabilité :** timeout 15s · retry ×3 (délai 2s) · batching 1 req/500ms · `continueRegularOutput` si erreur

---

### 8. `Extraire Dirigeant & Liens LinkedIn` — `Code (JavaScript)`
Analyse la réponse de l'API officielle pour :

**Identification du dirigeant principal :**
- Filtre les fonctions : `président`, `directeur général`, `gérant`
- Exclut : `commissaire`, `suppléant`
- Préfère une `personne physique` à une holding

**Génération de 3 liens de recherche Google → LinkedIn :**
| Colonne | Cible |
|---------|-------|
| `LinkedIn CTO (To)` | CTO · Tech Lead · Directeur Technique · Engineering Manager |
| `LinkedIn RH (Cc)` | Recruteur · Talent Acquisition · RH · Responsable Recrutement |
| `LinkedIn Entreprise` | Page entreprise LinkedIn |

**Colonnes d'analyse manuelle initialisées à vide :** `stack_technique`, `projets_majeurs`, `usage_ia`

---

### 9. `Enregistrer dans Google Sheets` — `Google Sheets appendOrUpdate`
Écrit ou met à jour les lignes dans le Google Sheet de suivi.

**Anti-doublon :** l'opération `appendOrUpdate` utilise le **SIRET** comme clé de correspondance (`matchingColumns: ["SIRET"]`) → une entreprise déjà présente est **mise à jour**, jamais dupliquée.

| Colonne Sheet | Source |
|---------------|--------|
| Entreprise | `company_name` |
| Ville | `city` |
| SIRET | `siret` |
| Dirigeant | `leader_name` + `leader_role` |
| Stack Technique | *(à compléter manuellement)* |
| Projets / Activité | *(à compléter manuellement)* |
| Usage IA | *(à compléter manuellement)* |
| LinkedIn CTO (To) | lien Google Search ciblé |
| LinkedIn RH (Cc) | lien Google Search ciblé |
| LinkedIn Entreprise | lien Google Search ciblé |

---

## 🛡️ Gestion des erreurs et fiabilité

| Mécanisme | Nœud concerné | Configuration |
|-----------|--------------|---------------|
| Retry automatique | La Bonne Boîte | 4 essais, 5s d'attente |
| Retry automatique | Recherche Entreprises | 3 essais, 2s d'attente |
| Timeout | La Bonne Boîte | 30 secondes |
| Timeout | Recherche Entreprises | 15 secondes |
| Batching anti-surcharge | Recherche Entreprises | 1 req à la fois, 500ms d'intervalle |
| Continuer malgré erreur | Recherche Entreprises | `continueRegularOutput` |
| Valeurs par défaut | Code JS (dirigeants) | `"Non spécifié"` si aucun dirigeant trouvé |

---

## ⚙️ APIs et credentials utilisées

| Service | Type d'auth | Usage |
|---------|------------|-------|
| France Travail (La Bonne Boîte) | OAuth2 | Récupération des entreprises |
| Google Places API | Clé API (Custom Auth) | Site web + adresse postale |
| API Recherche Entreprises (État) | Publique (sans auth) | Dirigeants légaux via SIRET |
| Google Sheets | OAuth2 | Écriture du tableau de suivi |

> **Note :** Les credentials sont gérées dans n8n via le gestionnaire d'identifiants intégré — aucune clé n'est écrite en dur dans le code.

---

## 🚀 Installation & Configuration

### Prérequis
- Instance **n8n** (self-hosted ou cloud)
- Compte **France Travail Partenaire** avec accès à l'API La Bonne Boîte (OAuth2)
- Clé API **Google Places** (Google Cloud Console)
- Compte **Google** avec accès Google Sheets

### Étapes
1. **Importer** le fichier `Scrouping_Alternance_PUBLIC.json` dans n8n (*Workflows → Import from file*)
2. **Configurer les credentials** dans n8n :
   - `France Travail OAuth2` → nœud *API La Bonne Boîte*
   - `Google Places API Key` → nœud *API Google Places*
   - `Google Sheets OAuth2` → nœud *Enregistrer dans Google Sheets*
3. **Créer votre Google Sheet** avec les colonnes : `Entreprise`, `Ville`, `SIRET`, `Dirigeant`, `Stack Technique`, `Projets / Activité`, `Usage IA`, `LinkedIn CTO (To)`, `LinkedIn RH (Cc)`, `LinkedIn Entreprise`
4. **Lier le nœud Google Sheets** à votre propre fichier Google Sheet (onglet `Feuille 1`)
5. *(Optionnel)* Modifier les villes cibles dans le nœud `Liste Villes Cibles`
6. **Activer** le workflow → il tournera automatiquement chaque lundi à 9h

---

## ⚠️ Limites connues

- **Pas de scraping LinkedIn direct** : le workflow génère des liens de recherche Google ciblés ; la qualification fine (stack réelle, projets, usage IA) est complétée manuellement dans le Google Sheet.
- **Google Places** peut ne pas toujours trouver le bon site web pour des entreprises peu référencées.
- Les résultats dépendent de la qualité des données **La Bonne Boîte** (entreprises qui recrutent activement selon France Travail).

---

## 🧰 Stack technique

![n8n](https://img.shields.io/badge/n8n-workflow-orange?logo=n8n)
![JavaScript](https://img.shields.io/badge/JavaScript-ES2020-yellow?logo=javascript)
![Google Sheets](https://img.shields.io/badge/Google%20Sheets-API-green?logo=googlesheets)
![France Travail](https://img.shields.io/badge/France%20Travail-API-blue)
![Google Places](https://img.shields.io/badge/Google%20Places-API-blue?logo=googlemaps)

---

*Workflow construit dans le cadre d'une recherche d'alternance en développement informatique (code ROME M1805) sur Bordeaux et Paris.*
