# TP3 — Installation Apache Spark (Windows) — Correction

Référence : **TP 3.pdf** fileciteturn9file0

## 1) Télécharger Spark
1. Aller sur le site officiel Spark : https://spark.apache.org/downloads.html fileciteturn9file0
2. Choisir une version (ex : **Spark 3.5.7** ou dernière)
3. Choisir : **Pre-built for Apache Hadoop 3.4 and later**
4. Télécharger le `.tgz`

## 2) Extraire et placer Spark
- Extraire le fichier `.tgz`
- Déplacer le dossier dans un chemin simple, ex :
  - `C:\spark\spark-3.5.x-bin-hadoop3`

## 3) Installer Java (obligatoire)
Spark nécessite **Java 8 ou Java 11** (l’énoncé mentionne 8/11). fileciteturn9file0

## 4) Variables d’environnement
Créer / modifier (Variables système) :
- `JAVA_HOME = ...\jdk-11...` (exemple)
- `SPARK_HOME = C:\spark\spark-3.5.x-bin-hadoop3`
- (optionnel) `HADOOP_HOME = C:\hadoop` si tu utilises `winutils`

Modifier `Path` :
- `%JAVA_HOME%\bin`
- `%SPARK_HOME%\bin`
- `%HADOOP_HOME%\bin` (si applicable)

👉 Fermer et rouvrir le terminal après modification. fileciteturn9file0

## 5) Installer PySpark
```bash
pip install pyspark
```
fileciteturn9file0

## 6) Tester
```bash
pyspark
```
Si tout est OK, Spark démarre et tu obtiens une console Python avec Spark.
