# Wiki home of agimatec-tools

You can find the latest version on maven-central:
<a href="http://search.maven.org/#search|ga|1|g%3A%22de.viaboxx%22">here</a>

# Introduction

agimatec-tools contains 3 frameworks, more or less independent of each other:

  - [DBMigrate](dbmigrate), if you need a framework for database migration or other tools contained in dbmigrate (e.g. sql script execution, schema transformation, code generation sql->java) (see [Why use dbmigrate and who can use it](DBMigrate Why))

 - [DBImport](dbimport), if you need to import data from excel, csv, fixed-length, xml files/streams
 
  - [Annomark](annomark), if you want to generate source code or other files (properties, xml) driven by annotations

and - on a separate side -
  - [NLSTools], if you want to manage resource bundles with XML/excel, generate properties for Java and Adobe Flex, SQL, merge etc.

You can 
  - use dbimport without any other agimatec framework.
  - use dbmigrate (and optionally dbimport from within some of your scripts)
  - use annomark, but this requires dbmigrate in the classpath as well (because annomark uses some common-utility classes from dbmigrate)


![Overview](https://cloud.githubusercontent.com/assets/370653/7972575/e270d368-0a4d-11e5-9045-fc329dec0102.png)

## What's new?

  - [ReleaseNotes](Release-Notes)

# Building the project with Maven2

[[Build Agimatec Tools|How to build agimatec-tools]]

![Interoperation and files](https://cloud.githubusercontent.com/assets/370653/7972564/c478de28-0a4d-11e5-9182-5ff405e1f8c4.jpg)
