
Ubuntu 18.04

## Scripts

Pull this repository

    $ git clone https://github.com/med2rdf/icgc.git

## Install Docker

Add the OS user to docker group and login again to the console.

    $ sudo groupadd docker
    $ sudo usermod -aG docker $USER
    $ exit

Install docker via apt.

    $ sudo apt-get update
    $ sudo apt install docker.io
    $ sudo systemctl start docker
    $ docker --version
    Docker version 18.06.1-ce, build e68fc7a

## Download Data

    $ mkdir oracle
    $ cd oracle
    $ git clone https://github.com/oracle/docker-images.git

## Oracle Database (triplestore)

Build docker image (needs 4GB memory = EC2 t2.medium) for Oracle Database.

    $ cd ~/oracle/docker-images/OracleDatabase/SingleInstance/dockerfiles/
    $ bash buildDockerImage.sh -v 12.2.0.1 -e

Run a docker container.

    $ cd
    $ sudo docker run --name oracle \
      -p 1521:1521 -e ORACLE_PWD=Welcome1 \
      -v $PWD/icgc:/opt/icgc \
      oracle/database:12.2.0.1-ee

Configure triplestore.

    $ docker exec -it oracle sqlplus sys/Welcome1@ORCLPDB1 as sysdba @/opt/icgc/scripts/setup.sql

## Download Data

Create project list (project.tsv).

    $ bash download/01_projects.sh projects_2018_02_14_10_50_42.tsv

Download all files.

    $ bash 02_download_all.sh projects.tsv

## Generate RDF Data

    $ docker exec -it oracle sqlplus sys/Welcome1@ORCLPDB1 as sysdba @/opt/icgc/scripts/00_user.sql
    $ docker exec -it oracle sh /opt/icgc/scripts/00_run.sh download/projects.tsv

## Ontologies

* hco: https://github.com/med2rdf/hco
* med2rdf: https://github.com/med2rdf/med2rdf-ontology
* faldo: https://github.com/OBF/FALDO


このプロジェクトは ICGC Data Portal のデータを再利用性の高い RDF に変換することを目的としています。

### データ変換の手順

* [ICGC Data Portal](https://dcc.icgc.org/releases) の表形式のデータをデータベースに格納します
* マッピング定義（R2RML で記載）に従ってデータを RDF に変換します

詳細は以下のページを参照

* [[データの取得とデータベースへの格納]]
* [[データの変換（Oracle Database を使用）]]

### RDF データの定義方針

* [DBCLS のガイドライン](http://wiki.lifesciencedb.jp/mw/RDFizingDatabaseGuideline)に従います
* 参照するオントロジー： FALDO（変異のゲノム位置）
* 参照する外部 RDF リソース： UniProt（遺伝子名）