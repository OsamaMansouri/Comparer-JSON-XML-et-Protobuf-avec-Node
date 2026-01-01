# Comparer JSON, XML et Protobuf avec Node.js

Un projet de laboratoire qui compare les formats de sérialisation JSON, XML et Protobuf en termes de taille et de structure.

## Description

Ce projet démontre comment convertir des données d'employés entre différents formats de sérialisation (JSON, XML, Protobuf) et compare leurs tailles respectives. Il utilise Node.js avec les bibliothèques `xml-js` et `protobufjs`.

## Fonctionnalités

- Conversion de données JSON vers XML
- Sérialisation de données en format Protobuf binaire
- Comparaison de la taille des fichiers générés
- Validation des données avec le schéma Protobuf

## Technologies

- **Node.js** - Runtime JavaScript
- **xml-js** - Conversion JSON ↔ XML
- **protobufjs** - Manipulation de Protobuf

## Installation

1. Cloner le repository
2. Installer les dépendances :
```bash
npm install
```

## Utilisation

Exécuter le script principal :
```bash
node index.js
```

Le script génère trois fichiers :
- `data.json` - Format JSON
- `data.xml` - Format XML
- `data.proto` - Format Protobuf binaire

Et affiche une comparaison des tailles de fichiers.

## Structure du projet

```
.
├── index.js          # Script principal
├── employee.proto    # Schéma Protobuf
├── data.json         # Données JSON (généré)
├── data.xml          # Données XML (généré)
├── data.proto        # Données Protobuf binaires (généré)
└── package.json      # Dépendances du projet
```
