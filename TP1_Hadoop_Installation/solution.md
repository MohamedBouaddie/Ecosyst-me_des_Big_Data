# TP1 — Installation Hadoop (Windows) — Correction (pas à pas)

Référence : **TP 1 BIG DATA.pdf** fileciteturn9file2

## 1) Téléchargements
- Hadoop (2.7.x ou 3.x)
- `winutils.exe` + utilitaires Windows (pour Hadoop sous Windows)
- **JDK 8** (Java) — recommandé par l’énoncé

## 2) Installation Java (JDK 8)
1. Installer le JDK 8.
2. Ajouter la variable système :
   - `JAVA_HOME = C:\Java\jdk1.8.0_211` (exemple)
3. Ajouter au `Path` :
   - `%JAVA_HOME%\bin`
4. Vérifier :
```bash
java -version
```

## 3) Installation Hadoop (exemple : C:\hadoop)
1. Extraire Hadoop dans `C:\hadoop`
2. Ajouter :
   - `HADOOP_HOME = C:\hadoop`
3. Ajouter au `Path` :
   - `%HADOOP_HOME%\bin`
   - `%HADOOP_HOME%\sbin`

## 4) Ajouter winutils
Copier le dossier **bin** de winutils vers :
- `C:\hadoop\bin`

## 5) Configuration des fichiers Hadoop
Selon l’énoncé, configurer ces fichiers dans :
`C:\hadoop\etc\hadoop` fileciteturn9file2

- `core-site.xml`
- `hdfs-site.xml`
- `mapred-site.xml`
- `yarn-site.xml`
- `hadoop-env.cmd` / `hadoop-env.sh` (mettre `JAVA_HOME`)

### Exemple minimal (à adapter)
**core-site.xml**
```xml
<configuration>
  <property>
    <name>fs.defaultFS</name>
    <value>hdfs://localhost:9000</value>
  </property>
</configuration>
```

**hdfs-site.xml**
```xml
<configuration>
  <property>
    <name>dfs.replication</name>
    <value>1</value>
  </property>
  <property>
    <name>dfs.namenode.name.dir</name>
    <value>file:/C:/hadoop/data/namenode</value>
  </property>
  <property>
    <name>dfs.datanode.data.dir</name>
    <value>file:/C:/hadoop/data/datanode</value>
  </property>
</configuration>
```

**mapred-site.xml**
```xml
<configuration>
  <property>
    <name>mapreduce.framework.name</name>
    <value>yarn</value>
  </property>
</configuration>
```

**yarn-site.xml**
```xml
<configuration>
  <property>
    <name>yarn.nodemanager.aux-services</name>
    <value>mapreduce_shuffle</value>
  </property>
</configuration>
```

## 6) Vérifier Hadoop
```bash
hadoop version
```

## 7) Démarrer HDFS & YARN
### a) Formatage NameNode (1 seule fois)
```bash
hdfs namenode -format
```
Vérifier création :
- `C:\hadoop\data\namenode\current\` (fsimage, edits, version) fileciteturn9file2

### b) Démarrage du cluster
```bash
start-dfs
start-yarn
```

### c) Vérifier les services (JPS)
```bash
jps
```
Tu devrais voir des processus du type **NameNode**, **DataNode**, **ResourceManager**, **NodeManager**. fileciteturn9file2

## 8) Arrêter
```bash
stop-dfs
stop-yarn
```
