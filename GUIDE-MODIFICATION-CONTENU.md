# Guide de modification du contenu d'un site Framer exporté

## Contexte

Ce document décrit la méthode complète pour modifier le contenu textuel d'un site web exporté depuis Framer. Le cas traité ici est la transformation du template "Finray" (fintech/SaaS) en site pour **Abajad IA** (infrastructure IA souveraine au Maroc).

---

## Architecture d'un export Framer

Un site Framer exporté n'est **pas** un simple site HTML statique. C'est une **application React** avec Server-Side Rendering (SSR). Comprendre cette architecture est essentiel.

### Les 3 couches de contenu

```
┌─────────────────────────────────────────────┐
│  COUCHE 1 — HTML statique (SSR)             │
│  index.html, index__2.html, about/index.html│
│  → S'affiche immédiatement au chargement    │
│  → Visible pendant ~500ms                   │
├─────────────────────────────────────────────┤
│  COUCHE 2 — Bundles JavaScript (.mjs)       │
│  assets/js/*.mjs                            │
│  → Contient les composants React compilés   │
│  → Remplace le HTML après hydratation       │
│  → C'EST CETTE COUCHE QUI GAGNE            │
├─────────────────────────────────────────────┤
│  COUCHE 3 — Données (JSON, search index)    │
│  assets/data/*.json                         │
│  → Index de recherche, données CMS          │
└─────────────────────────────────────────────┘
```

### Pourquoi modifier seulement le HTML ne suffit pas

1. Le navigateur charge `index.html` → le contenu modifié s'affiche brièvement
2. Le JS React se charge (`3551-script_main.h1zPS_Vc.mjs`)
3. React **hydrate** la page : il compare le DOM existant avec ses composants
4. **Mismatch détecté** → React abandonne l'hydratation et **re-render depuis ses composants JS**
5. Le contenu original (stocké dans les .mjs) **remplace** le HTML modifié

**Résultat visible** : le nouveau contenu flash pendant ~500ms puis l'ancien revient.

---

## Structure des fichiers du projet

```
AAA finray/
├── index.html                    ← Page d'accueil (SSR complet, ~500KB)
├── index__2.html                 ← Version hydratation de la homepage (~500KB)
├── index__2__2.html              ← Page 404
├── index__3.html                 ← Page 404
├── about/
│   ├── index.html                ← Page À propos (SSR)
│   └── index__2.html             ← Version hydratation
├── pricing/
│   ├── index.html
│   └── index__2.html
├── contact/
│   ├── index.html
│   └── index__2.html
├── blog/                         ← Articles de blog (sous-dossiers)
├── integration/                  ← Pages d'intégration (sous-dossiers)
├── reviews/                      ← Page témoignages
├── terms-condition/
├── privacy-policy/
├── 404/
├── assets/
│   ├── js/                       ← CRITIQUE : bundles React compilés
│   │   ├── 3551-script_main.h1zPS_Vc.mjs      ← Entry point React
│   │   ├── 3532-react.C4ua8Elt.mjs             ← React 18
│   │   ├── 3537-framer.B2RJoNZw.mjs            ← Framework Framer
│   │   ├── 0WYgxr5ed...BaVe4BCy.mjs            ← Composants page (CONTENU)
│   │   ├── 3535-0WYgxr5ed...BaVe4BCy.mjs       ← Duplicate chunk
│   │   ├── nQ8hJiITe.D-rQreIA.mjs              ← Composants (CONTENU)
│   │   ├── jdypTX7wR...2ZlPdwz5.mjs            ← Composants (CONTENU)
│   │   ├── i1EqZ_exM.C92abzP1.mjs              ← Composants (CONTENU)
│   │   ├── h9dCmh5rS...BQyviuNQ.mjs            ← Reviews component
│   │   ├── pHCdXR8hJ...x4T-MZ9P.mjs            ← Composants (CONTENU)
│   │   ├── WOLSbiDKv.C9tqmlKE.mjs              ← Composants (CONTENU)
│   │   ├── wjTYnI8N6...aVQEVWGW.mjs            ← Composants (CONTENU)
│   │   ├── shared-lib.Bxwq1lRa.mjs             ← Metadata du site
│   │   ├── script_main.h1zPS_Vc.mjs            ← Duplicate de 3551-*
│   │   ├── script.js / 3550-script.js           ← Analytics (pas de contenu)
│   │   ├── bootstrap.dc75...js                  ← Config Framer
│   │   └── ... (~113 fichiers .mjs au total)
│   ├── data/
│   │   ├── 3691-searchIndex-JfkAQ3NYBtgG.json  ← Index de recherche
│   │   └── api_a61ea948d4106bf0.json            ← Stub API auth
│   ├── img/                      ← Images
│   ├── fonts/                    ← Polices
│   └── css/                      ← Styles
├── Lancer_Sur_Mac.command        ← Serveur local Python
└── Lancer_Sur_Windows.bat        ← Serveur local Windows
```

### Pattern de duplication des fichiers JS

Chaque fichier .mjs de contenu existe en **deux exemplaires** :
- `nom_original.mjs` — le module ES
- `3XXX-nom_original.mjs` — le chunk numéroté (même contenu)

**Il faut modifier LES DEUX.**

### Pattern de duplication des fichiers HTML

Chaque page existe en **deux versions** :
- `index.html` — rendu SSR complet (servi au premier chargement)
- `index__2.html` — version pour la navigation client-side (hydratation)

**Il faut modifier LES DEUX.**

---

## Méthode de modification complète

### Étape 1 — Identifier les fichiers contenant du contenu

```bash
# Trouver les fichiers .mjs avec du contenu original
grep -rl 'TEXTE_ORIGINAL' assets/js/ --include='*.mjs'

# Trouver les fichiers HTML
grep -rl 'TEXTE_ORIGINAL' . --include='*.html'

# Trouver les fichiers JSON
grep -rl 'TEXTE_ORIGINAL' . --include='*.json'
```

### Étape 2 — Modifier les fichiers JavaScript (.mjs)

C'est l'étape **la plus importante**. Le contenu dans les .mjs est stocké en template literals (backticks) :

```javascript
// Exemple de contenu dans un .mjs compilé
children:`Achieve Financial Success with AI Powered Insights`
PLPFfItTw:`Why Choose Finora`
children:`Finora simplifies finances with easy tracking...`
```

Utiliser `sed` pour remplacer :

```bash
# Exemple de remplacement dans un fichier .mjs
sed -i '' 's|Achieve Financial Success with AI Powered Insights|Nouveau titre ici|g' fichier.mjs

# Appliquer à TOUS les fichiers .mjs contenant du contenu
FILES=$(grep -rl 'ANCIEN_TEXTE' assets/js/ --include='*.mjs')
for FILE in $FILES; do
  sed -i '' 's|ANCIEN_TEXTE|NOUVEAU_TEXTE|g' "$FILE"
done
```

### Étape 3 — Modifier les fichiers HTML

Deux types de HTML à modifier :

**A. Meta tags (lignes 672-687 dans chaque fichier)** :
```html
<title>...</title>
<meta name="description" content="...">
<meta property="og:title" content="...">
<meta property="og:description" content="...">
<meta name="twitter:title" content="...">
<meta name="twitter:description" content="...">
```

**B. Contenu SSR (ligne 700 ou 808)** :
Le contenu visible est sur UNE SEULE LIGNE très longue. Utiliser `sed` :

```bash
sed -i '' 's|ANCIEN_TEXTE|NOUVEAU_TEXTE|g' index.html
sed -i '' 's|ANCIEN_TEXTE|NOUVEAU_TEXTE|g' index__2.html
```

### Étape 4 — Modifier les données JSON

```bash
sed -i '' 's|ANCIEN_TEXTE|NOUVEAU_TEXTE|g' assets/data/3691-searchIndex-JfkAQ3NYBtgG.json
```

### Étape 5 — Vérification

```bash
# Vérifier qu'aucun ancien contenu ne reste
grep -rl 'ANCIEN_TEXTE' . --include='*.mjs' --include='*.html' --include='*.json'
# Doit retourner 0 résultat
```

### Étape 6 — Vider le cache navigateur

**Crucial** : après modification, Chrome garde les anciens .mjs en cache.

- **Hard refresh** : `Cmd + Shift + R` (Mac) / `Ctrl + Shift + R` (Windows)
- **Ou** : DevTools (F12) > Network > cocher "Disable cache" > recharger
- **Ou** : navigation privée

---

## Liste complète des remplacements effectués (Finray → Abajad IA)

### Navigation
| Ancien | Nouveau |
|--------|---------|
| Home | Accueil |
| About Us | À propos |
| Pricing | Tarifs |
| Pages | Solutions |
| Request Demo | Demander une démo |

### Hero
| Ancien | Nouveau |
|--------|---------|
| Achieve Financial Success with AI Powered Insights | L'intelligence artificielle souveraine, conçue pour le Maroc |
| Leverage AI for smarter financial decisions with real-time insights and personalized investment strategies. | Construisez votre avenir numérique avec une IA qui comprend votre contexte, respecte vos données et tourne sur des serveurs au Maroc. |
| View Demo | Voir la démo |
| Try for free | Essai gratuit |
| AI-powered analytics | IA souveraine |
| AI-Powered Budgeting for Smarter Financial Spending. | Des solutions IA adaptées au contexte marocain. |

### Section "Why Choose"
| Ancien | Nouveau |
|--------|---------|
| Why Choose Finora | Pourquoi Abajad IA |
| Your path to smarter Financial success | Votre chemin vers la souveraineté numérique |
| Finora simplifies finances with easy tracking... | Abajad IA démocratise l'intelligence artificielle au Maroc... |
| Optimize your spending with smart, AI-powered financial insights | Optimisez votre productivité avec une IA qui parle votre langue |
| Automated Expense Tracking Get real-time reports & alerts... | Comptabilité automatisée — Des agents IA qui maîtrisent le Plan Comptable Marocain. |
| Secure Payments, Anytime, Anywhere | Données souveraines, hébergées au Maroc |

### Section "Key Benefits"
| Ancien | Nouveau |
|--------|---------|
| Key Benefits | Avantages clés |
| Unlock the advantage of smarter Financial solutions | Les avantages d'une IA souveraine et locale |
| Secure transactions | Souveraineté des données |
| Encrypted payments ensure safety... | Vos données ne quittent jamais le Maroc. Conformité CNDP et loi 09-08 garantie. |
| AI-Powered insights | IA adaptée au contexte |
| Optimize your spending and savings... | Des modèles fine-tunés sur la réglementation, la fiscalité et les métiers marocains. |
| Innovative technology | Infrastructure propriétaire |
| Use advanced technology... | Nos propres serveurs au Maroc font tourner des modèles IA open source optimisés. |

### Section "Key Features"
| Ancien | Nouveau |
|--------|---------|
| Key Features | Nos solutions |
| Key features that make Finora powerful | Des solutions métier qui transforment votre productivité |
| Smart expense tracking with AI | Compta Hub — Comptabilité IA |
| AI tracking for smarter spending... | Un agent IA qui maîtrise le Plan Comptable Marocain de bout en bout. |
| Easy payment connections | ERP AI-native |
| Connect with over 10,000 banks globally. | Gestion commerciale, achats, stocks et facturation pilotés par l'IA. |
| Comprehensive finance dashboard overview | Standard téléphonique intelligent |
| View all cards, and transactions in one place. | L'IA comprend l'appel et oriente vers le bon interlocuteur. |
| Finora AI: your smart finance assistant | Abajad IA : votre partenaire numérique |

### Témoignages
| Ancien | Nouveau |
|--------|---------|
| Sbastin Moy | Ahmed B. |
| Content Creator | Expert-comptable, Casablanca |
| Rayan Kay | Karim M. |
| Photographer | Expert-comptable à Rabat |
| Finora streamlines financial planning!... | Abajad IA a transformé notre cabinet... |
| FinSync simplifies financial planning!... | Depuis que nous utilisons Compta Hub... |

### Section "How it Works"
| Ancien | Nouveau |
|--------|---------|
| How it Work | Comment ça marche |
| Get started in just a 4 simple steps | Démarrez en 4 étapes simples |
| 1. Create Your Account | 1. Créez votre compte |
| 2. Connect your accounts | 2. Connectez vos outils |
| 3. Set your goals | 3. Configurez vos besoins |
| 4. Track & Succeed | 4. Laissez l'IA travailler |

### Tarifs
| Ancien | Nouveau |
|--------|---------|
| Our Pricing | Nos tarifs |
| Free plan | Offre Découverte |
| Pro plan | Offre Pro |
| Business plan | Offre Entreprise |
| $250 /month | 2 500 MAD /mois |
| $500 /month | 5 000 MAD /mois |
| Basic expense tracking | Accès aux modèles IA de base |
| AI expense categorization | Agent comptable IA complet |
| Budget & savings goals | Plan Comptable Marocain intégré |

### FAQ
| Ancien | Nouveau |
|--------|---------|
| 1. How does your financial tool help manage my money? | 1. Qu'est-ce qu'Abajad IA ? |
| 2. Do I need any financial knowledge to use this? | 2. Ai-je besoin de compétences techniques ? |
| 3. Is there a free trial option available for users? | 3. Mes données sont-elles en sécurité ? |
| 4. What payment methods do you accept currently? | 4. Quels moyens de paiement acceptez-vous ? |
| 5. Can I cancel my plan anytime? | 5. Puis-je annuler mon abonnement à tout moment ? |

### Footer & CTA
| Ancien | Nouveau |
|--------|---------|
| Try Finora for free | Essayez Abajad IA gratuitement |
| Secure, reliable, and trusted by thousands | Sécurisé, fiable et souverain |
| © Copyright 2025, All Rights Reserved by UiMile... | © 2025 Abajad IA. Tous droits réservés. |
| Subscribe | S'abonner |
| Privacy Policy | Politique de confidentialité |
| Terms & Conditions | Conditions générales |

### Remplacement global
| Ancien | Nouveau |
|--------|---------|
| Finora | Abajad IA |
| Finray | Abajad IA |
| FinSync | (remplacé par témoignage Abajad IA) |

---

## Problèmes rencontrés et solutions

### Problème 1 — Le contenu modifié dans le HTML disparaît après chargement
**Cause** : React hydrate la page depuis les bundles JS, pas depuis le HTML.
**Solution** : Modifier aussi les fichiers `.mjs` dans `assets/js/`.

### Problème 2 — Certains sed ne matchent pas dans les .mjs
**Cause** : Le script batch avait remplacé "Finora" → "Abajad IA" en premier, donc "Why Choose Finora" était devenu "Why Choose Abajad IA" et le sed cherchant "Why Choose Finora" ne matchait plus.
**Solution** : Faire le remplacement global de la marque EN DERNIER, après les remplacements de phrases complètes.

### Problème 3 — Fichiers en double (index.html / index__2.html)
**Cause** : Framer exporte deux versions de chaque page.
**Solution** : Appliquer les modifications aux DEUX fichiers.

### Problème 4 — Fichiers .mjs en double (file.mjs / 3XXX-file.mjs)
**Cause** : Code-splitting de Framer avec chunks numérotés.
**Solution** : Utiliser `grep -rl` pour trouver TOUS les fichiers contenant le texte.

### Problème 5 — Le navigateur affiche encore l'ancien contenu après modification
**Cause** : Cache navigateur des fichiers .mjs.
**Solution** : Hard refresh (`Cmd+Shift+R`) ou navigation privée.

### Problème 6 — Erreurs React #418/#425 dans la console
**Cause** : Mismatch inévitable entre le HTML SSR et les composants JS quand les textes ont des longueurs différentes.
**Solution** : Ces erreurs sont "recoverable" selon Framer. Le site fonctionne, mais il peut y avoir un léger flash. C'est cosmétique.

### Problème 7 — Caractères spéciaux dans sed (apostrophes françaises)
**Cause** : Les apostrophes dans le texte français cassent les commandes sed.
**Solution** : Utiliser des guillemets doubles pour les commandes sed contenant des apostrophes, ou échapper avec `'\''`.

---

## Script de remplacement réutilisable

Pour un futur remplacement, créer un script `remplacer.sh` :

```bash
#!/bin/bash
# Usage: ./remplacer.sh "ANCIEN_TEXTE" "NOUVEAU_TEXTE"

ANCIEN="$1"
NOUVEAU="$2"
DIR="."

echo "Remplacement de: $ANCIEN"
echo "Par: $NOUVEAU"

# 1. Fichiers HTML
find "$DIR" -name "*.html" -exec sed -i '' "s|$ANCIEN|$NOUVEAU|g" {} \;

# 2. Fichiers JavaScript (.mjs)
find "$DIR/assets/js" -name "*.mjs" -exec sed -i '' "s|$ANCIEN|$NOUVEAU|g" {} \;

# 3. Fichiers JSON
find "$DIR/assets/data" -name "*.json" -exec sed -i '' "s|$ANCIEN|$NOUVEAU|g" {} \;

# 4. Vérification
REMAINING=$(grep -rl "$ANCIEN" "$DIR" --include='*.html' --include='*.mjs' --include='*.json' | wc -l)
echo "Fichiers restants avec l'ancien texte: $REMAINING"
```

---

## Ordre recommandé des opérations

1. **D'abord** : remplacer les phrases complètes et spécifiques (les plus longues en premier)
2. **Ensuite** : remplacer les termes courts et génériques
3. **En dernier** : remplacer le nom de marque global (Finora → Abajad IA)
4. **Vérifier** : `grep -rl` pour confirmer zéro résidu
5. **Tester** : hard refresh ou navigation privée

Cet ordre évite le problème où un remplacement partiel empêche un remplacement ultérieur de matcher.
