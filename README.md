# validator-config-naviforest

[![License: AGPL-3.0](https://img.shields.io/badge/License-AGPL--3.0-blue.svg)](LICENSE)

## Description

Dépôt de gestion de la configuration de [IGNF/validator](https://github.com/IGNF/validator) pour la validation du standard national de données dessertes pour le transport de bois dans le cadre du projet [Naviforest](https://naviforest.ign.fr/).

## Mises en garde

* Les schémas sont actuellement gérés avec un outil dédié travaillant sur le contenu `config-backup`.
* L'organisation de ce dépôt est amenée à évoluer.
* Les issues sont les bienvenues en cas de détection d'un problème.
* Les contributions directes sur ce dépôt (pull request) ne sont pas souhaitées dans l'immédiat.

## Principes de gestion des modèles

* Les méta-modèles sont gérés en base de données à l'aide de 4 tables :

  * [validator_document_model](config-backup/validator_document_model.csv) : Liste des standards modélisant le contenu des archives pour les SNB
  * [validator_file_model](config-backup/validator_file_model.csv) : Liste des fichiers attendus pour chaque standard
  * [validator_feature_type](config-backup/validator_feature_type.csv) : Modélisation des fichiers de type "table"
  * [validator_attribute_type](config-backup/validator_attribute_type.csv) : Modélisation des colonnes des tables
  * [validator_static_table](config-backup/validator_static_table.csv) : Liste des tables de codes

* La base de données est exportée en CSV dans le dossier `config-backup/` pour permettre la gestion des versions à l'aide de GIT.

* La base de données est exportée dans le dossier `config/` dans un format JSON attendu par [IGNF/validator](https://github.com/IGNF/validator).

## Options de validation par défaut

Le modèle `cnig_SNDD_2019` déclare dans la propriété `defaultOptions` de son `files.json` les seuils de complexité des géométries (`complexity-tolerance`, mêmes valeurs que `validator-config-gpu`) et l'encodage `UTF-8`. Aucun plugin n'est activé. Le validateur ([validator-cli](https://github.com/IGNF/validator) ≥ 4.7.5) les applique quand l'option n'est pas donnée en ligne de commande, qui reste prioritaire. Un validateur plus ancien ignore `defaultOptions`.

Le `files.json` étant exporté de la base de données, la même propriété doit être ajoutée à l'outil d'export, sinon le prochain export l'efface.

## Remarques

* La gestion des modèles directement en JSON devra elle aussi être envisagés. Pour l'heure, le modèle BDD/CSV offre une notion d'héritage non présente en JSON qui facilite la gestion des standards pour les différentes catégories de SUP.
