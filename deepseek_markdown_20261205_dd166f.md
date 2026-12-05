# PROLUX – TECHNITOP : suivi d'avancement

## État des étapes
| # | Contenu | État |
|---|---------|------|
| 1-22 | Étapes précédentes | ✅ |
| 23 | Paramètres impression (taille police, N&B, orientation) | ✅ |
| 24 | **Impression professionnelle (10mm, pas de boutons)** | ✅ |
| 25 | **Numéro trésorerie TR + DDMMYYYY** | ✅ |
| 26 | **Suivi coût par endroit = montant BC** | ✅ |
| 27 | **Mauvais luminaires par période** | ✅ |
| 28 | **Suppression graphiques inutiles** | ✅ |
| 29 | IndexedDB, sauvegarde automatique | ⏳ |

## Changements v18

### Impression
- Marges 10mm (1 cm) configurables
- Retrait de TOUS les boutons/formulaires/filtres
- Retrait des colonnes "Actions"
- Retrait du formulaire "Créer BC" dans trésorerie
- Conversion N&B réelle (niveaux de gris)
- Taille de police adaptée
- Orientation portrait/paysage

### Trésorerie
- Numéro `TR + DDMMYYYY` → `TR05122026`
- Formulaire BC en `.no-print`
- Colonne Actions en `.no-print`

### Immobilisation
- Numéro `IMMO + DDMMYYYY`
- Suppression graphique "Suivi éclairement"
- Suppression graphique "Coût installation"
- Suivi coût par endroit = montant BC
- Nouveau tableau "Mauvais luminaires par période"