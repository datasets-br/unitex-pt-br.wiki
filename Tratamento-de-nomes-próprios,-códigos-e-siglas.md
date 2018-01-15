Nomes próprios subdivididos em topônimos, prenomes, sobrenomes, marcas (incluindo acrônimos), etc. devem ter um tratamento separado do dicionário da língua, por serem palavras vinculadas à formação dos nomes de entidades nomeadas. Idem as siglas relativas a nomes. Por exemplo sigla W3C e os códigos ISO de tamanho de papel (A4, A5, etc.) são também entram fazem parte do conjunto das palavras que podem vir a compor nomes próprios.

Na [issue #2](https://github.com/datasets-br/unitex-pt-br/issues/2) já foram destacados os Pr residuais do DELAS.

A flexão do nomes próprios é outra questão a ser avaliada. Alguns nomes como Abília e Abílio, Mário e Maria, podem ser entendidos como pares canônico-flexionado por flexão de gênero. Idem casos com diminutivo (Joãozinho), aumentativo, etc. O problema da geração de formas alternativas, pelo uso das regras de flexão, é que aumenta em demasia o número de possíveis palavras: útil num banco de dados para conferir oficialmente a validade de vocábulos (ex. site pesquisa VOLP), mas não vale para o uso em corretores ortográficos e demais aplicações práticas.

## Serviço de resolução 
Dada uma forma, devolver sua canônica e todas as possíveis classificações. É o que faz o VOLP e demais sites. 
E indicar as fontes: quais são os dicionários que consentem com o resultado apresentado. Uma das principais fontes de "nomes consagrados" (empresas, sobrenomes, siglas, códios, etc. que são bastante sensíveis ao corpus adotado) é a Wikidata. No caso de prenomes e topônimos o IBGE.

-----

## Lixo, revisar

Many are  usual human [given names](https://en.wikipedia.org/wiki/Given_name) (modern as zico, zilda or classic as zoroastro) or [surnames](https://en.wikipedia.org/wiki/Surname) (zingarelli, zucolotto). Other are  commom [toponyms](https://www.wikidata.org/wiki/Q7884789), as country names, city names (abrantes,zurique), etc.

So, at DELAS-pr must include a column indicating the type of entity where the name is usually used (ex. Italy is a country-name but in Brasil there is also a [female name](https://censo2010.ibge.gov.br/nomes/#/search/response/194)).

There are other sources of names and its use-statistics, see here  [datasets-br/prenomes](https://github.com/datasets-br/prenomes) or [datasets-br/city-codes](https://github.com/datasets-br/city-codes), for confirmed Brazilian names, and [world-cities](https://github.com/datasets/world-cities), etc. for international.

----

From examples:

graph_id | classifications
------------|---------
[N004](https://github.com/datasets-br/unitex-pt-br/blob/master/dump/Inflection/N004.fst2)   | ms
[N104](https://github.com/datasets-br/unitex-pt-br/blob/master/dump/Inflection/N104.fst2)   | :fs
[N304](https://github.com/datasets-br/unitex-pt-br/blob/master/dump/Inflection/N304.fst2)   | :ms:fs
[N306](https://github.com/datasets-br/unitex-pt-br/blob/master/dump/Inflection/N306.fst2)   | :ms:mp:fs:fp

So, relevant information is preserved as Graph, but cases as `abília,N104+Pr` and `abílio,N004+Pr` can be grouped with some  graph. <br/>PS: take care,  N304 is "all in one" (ex. `diabetes,N306`). "Os Yamamoto são da paz" is the `yamamoto` plural case? (so check if make sense `yamamoto,N306+Pr` ... or better is to classify all marked [familyName](http://schema.org/familyName)  as N306)... Can use Wikipedia [P734](https://www.wikidata.org/wiki/Property:P734) list, as [this one](https://query.wikidata.org/#%23Surnames%20%28need%20a%20WHERE%20clause%29%0ASELECT%20%3Fitem%20%3FitemLabel%20%3Fsobrenome%20%3FsobrenomeLabel%20WHERE%20%7B%0A%20%20%3Fitem%20wdt%3AP31%20wd%3AQ5.%0A%20%20SERVICE%20wikibase%3Alabel%20%7B%20bd%3AserviceParam%20wikibase%3Alanguage%20%22%5BAUTO_LANGUAGE%5D%2Cen%22.%20%7D%0A%20%20OPTIONAL%20%7B%20%3Fitem%20wdt%3AP734%20%3Fsobrenome.%20%7D%0A%7D%0ALIMIT%20100).

Entidades distintas como pessoa `jung,N304+Pr` (sobrenome) e empresa  `jvc,N304+Pr` (acronimo JVC), talvez possam também ser analisadas pela Wikidata.

-----

If all ok... Lets split!

Spliting with grep:
1. check `wc -l DELAS.csv` (75106)
1. `grep  -E "(Pr|SIGL)"  DELAS.csv > DELAS_Pr.csv` <br/> check 4898
2. prepend... DELAS_Pr.csv
3. `grep -vwE "(Pr|SIGL)" DELAS.csv > /tmp/DELAS_noPr.csv; mv /tmp/DELAS_noPr.csv DELAS.csv`<br/> check 70208
5. check `70208+4898=75106`?

...

Or by SQL...

* Check with `SELECT DISTINCT regexp_replace(graph_id,'^[^\+]+\+','') FROM dataset.vw2_delas WHERE graph_id like '%+%'`  shows:  <br/>`Dem`, ` PosXTra`, ` Art+Ind`, ` Ind`, ` Pr`, ` Pos`, ` Art+Def`, ` Num`, ` Tra`, ` Pes`, ` DemXInd`, ` Int`, ` Rel`. <br/>No SIGL.




