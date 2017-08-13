# Importer Tool Data layer

## Database structure

All tables in the database schema are based on the xml element structure described in the xsd schemas. For each basic element there is database table associated to it (archive, archivedel, folder, register, dokumentbeskrivelse, document object etc.). Each table contains primary key, which is an unique auto-generated id. Dependencies between different tables are based on the primary key. For example: Arkive_del table contains parent_id colum; Parent_id colum contains id of the parent object. 

The following tables registering, mappe, document_objekt and document contain additional column parent_type. This additional column shows the type of the parent. This is necessary because different elements can contain an element from the same type. For example: Archive del, Registering and Mappe element can contains an element from type Mappe.

Store functions are used for all database operation. In this specific case to insert the extracted meta data into the database. There are no sql statements into the java code. Full description of all store functions can be found bellow.

### Schema name: arkivstruktur
Database schema can be found at dbSchema directory in the project. 

### Tables: 
> arkiv, arkivdel, arkivskaper, dokumentbeskrivelse, dokumentobjekt, elektronisksignatur, gradering, kassasjon,
>  konvertering, kryssreferanse, mappe, merknad, registrering, skjerming, sletting, utfoertkassasjon

### Store functions:
+  insert_arkiv
+  insert_arkiv_with_parent_id
+  insert_arkivdel
+  insert_mappe
+  insert_base_registrering
+  insert_registrering
+  insert_dokument_objekt
+  insert_dokumentbeskrivelse
+  insert_arkivskaper

## Installation instructions
* Open  pgAdmin.
* Press open file button.
* Select database schema file.
* Press execute button or f5.