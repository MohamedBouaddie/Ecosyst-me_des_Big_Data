# TP2 — Commandes Shell Hadoop (HDFS) — Correction

Référence : **TP 2.pdf** fileciteturn9file3

> Avant de commencer : démarrer HDFS & YARN en administrateur
```bash
start-dfs
start-yarn
```

## 1) Créer des répertoires
Créer un répertoire :
```bash
hadoop fs -mkdir /hadoop/rep1
```

Créer avec parents (`-p`) :
```bash
hadoop fs -mkdir -p /hadoop/rep1
```

Créer plusieurs répertoires :
```bash
hadoop fs -mkdir /hadoop/rep2 /hadoop/rep3
```

Vérification via UI (selon version) :
- http://localhost:50070 ou http://localhost:9070 fileciteturn9file3

## 2) Lister le contenu
```bash
hadoop fs -ls /hadoop
hadoop fs -ls -R /hadoop
```

## 3) Upload : copier du local vers HDFS
Créer localement un dossier `C:\DATA` et des fichiers texte (ex : `data.txt`, `data1.txt`...). fileciteturn9file3

Copier un fichier dans rep1 :
```bash
hadoop fs -copyFromLocal /C:/DATA/data.txt /hadoop/rep1
```

Alternative `-put` :
```bash
hadoop fs -put /C:/DATA/data.txt /hadoop
hadoop fs -put /C:/DATA/data1.txt /C:/DATA/data2.txt /hadoop
```

## 4) Lire l’entrée clavier et écrire dans HDFS
```bash
hadoop fs -put - hdfs://localhost:9000/hadoop
```
Tape ton texte (ex: `bonjour youssef`) puis **Ctrl+C** pour arrêter. fileciteturn9file3  
Ensuite, vérifier qu’un dossier/fichier est apparu dans HDFS (via l’interface).

## 5) Download : copier du HDFS vers local
```bash
hadoop fs -get /hadoop/data1.txt /C:/hadoop/temp
```

## 6) Afficher contenu d’un fichier HDFS
```bash
hadoop fs -cat /hadoop/data1.txt
```

---

## ✅ Mini-checklist de validation
- Les répertoires `/hadoop/rep1`, `/hadoop/rep2`, `/hadoop/rep3` existent
- Les fichiers uploadés apparaissent dans l’interface
- `-cat` affiche le contenu
- `-get` récupère le fichier en local
