This proposal is a set of conventions and data-structures in SQL.

The proposal for *standard CSV files* is a consequence of the SQL proposal, and all standard files will be expressed by a SQL `COPY CSV` command:

* input for DELA-SQL: both are possible, Unitex data or *standard CSV files* defined here. 
* export to Unitex: all basic UTF8 Unitex-files.
* export for digital preservation: the same *standard CSV files* of the input.

The *standard CSV files* are for open data interoperation, using [FrictionLessData](http://frictionlessdata.io) standards as reference, and database models as specfified below.

## Language hierarchical naming conventions

The focus of naming conventions are the [Unitex-lingua](https://github.com/UnitexGramLab/unitex-lingua) language naming conventions, based on IETF ([RFC 5646](https://tools.ietf.org/html/rfc5646)) standard. 

We will use here 3 examples: 
* [`es`](https://github.com/UnitexGramLab/unitex-lingua/tree/master/es): Spanish; 
* [`pt-BR`](https://github.com/UnitexGramLab/unitex-lingua/tree/master/pt-BR): Brazilian Portuguese;
* [`pt-PT`](https://github.com/UnitexGramLab/unitex-lingua/tree/master/pt-PT): European Portuguese; 

and will suppose 3 language variants: `pt-BR-1971`, `pt-BR-2009` and `pt-BR-2016`.

The syntax of the hierarchy is: 
1. *LANG*: the basic two-letter name (ISO 639-1) as default or tree-letter (ISO 639-2) when the 2-letter code is not defined. Example: `es`, `grc`, `pt`, `sr`.

2. *LANG-VARIANT*: a community-specific variant of the *LANG* language. Example: `sr-Cyrl`, `pt-BR`.

3. *LANG-YEAR*: a variant of the *LANG* language, adopted from a *YEAR* to nowadays, or an approximate range of years, starting by *YEAR*. Example: `pt-1970`.

4. *LANG-VARIANT-YEAR*: same as *LANG-YEAR*, but about *LANG-VARIANT* instead *LANG*. Example: `pt-BR-1971`.

There are an order relation, so we can suppose precedence order from most general to specific language.

It is not true, but in a rough simplification, to understand the semantic of this order, we can suppose that `A`, `A-B` and `A-B-C`  are sets of words (or canonic forms), so a chain of subsets, `A-B-C` ⊂ `A-B` ⊂ `A`.

In automatic operations (ex. merging languages) we will also use this simplified view.
<!--
## The lang name as an URN

Even with no `urn:lang` [namespace defined at IANA](https://www.iana.org/assignments/urn-namespaces/urn-namespaces.xhtml), we can internally use `urn:lang:X` as a valid URN syntax constructor.

-->

## The DELA_source table
The standard  input CSV files are transformed into JSONb fields, 

![](https://yuml.me/73250f50.png)

one pair `commoms-exclusives` for each language. The `lang` field is the name (as naming conventions above), `lang_id` an internal serial indentifier, and 

The internal database identifiers must to use ... each DELA_source instance .. Examples: see CSV files. 

Other datasets: Alphabet, Alphabet_sort, etc. all into the `info` JSONB field.

If DELA_source table will be reused for VIEWS in the system, the separation into `commons` as an text array, `exclusives` as JSONb array of objects, and `info` for metadata in JSONb.

## The standard CSV files
...

Folder structure: 

`data/pt`,   `data/pt/pt-BR`, `data/pt/pt-BR/2009`, ... 

* `pt-BR`: DELA_SRC-commons.csv   DELA_SRC-exclusives.csv .. can be empty, depends on the DELAS-commom.csv in the root folder. 

* `pt-PT`: 

## The efficient SQL internal representation
...


## UML class diagrams

``` 
[DELA_source|lg_id serial; lang_urn text;  info jsonb]
[DELAS_commom|id;is_commom;langref_id; lemma; graphs{bg:cornsilk}]

[DELA_source]<>info.commons---1..*[Commom|lemma]
[DELA_source]<>info.exclusives---*[Exclusive|lemma;graphs]

[Commom]*---1>[DELAS_commom]
[DELA_source]*---lang>[DELAS_commom]
```

## Endorsements 

Global endorsements are given indirectly by dictionaries. Direct endorsements are necessary complement for problemadic itens in DELA_commom ... Ensorsements also must used to select  corpus and its items.
