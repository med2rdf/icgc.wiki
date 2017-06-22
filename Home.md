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