O [VERO](https://pt-br.libreoffice.org/projetos/vero/), que implementa o corretor ortográfico do LibreOffice, é provavelmente o maior e mais bem revisado dicionário do Português do Brasil em código aberto.  Mesmo o [VOLP integrando o VOC](http://voc.cplp.org/index.php?action=simplesearch&query=a&sel=start), continua com a [sua base de dados fechada](https://pt.stackoverflow.com/q/10287/4186). 

## Exportação de listas de palavras

1. No LibreOffice, instale as macros do arquivo [docs/MinhasMacros.txt](docs/MinhasMacros.txt).

2. Pelo LibreOffice, abra o arquivo-texto com os dados do VOLP (VOLP-ps-parcial.txt por exemplo). 

3. Execute a macro extraiPalavraExistenteNova  - Ela gerará, em outro arquivo, a lista de palavras do VERO contempladas no referido arquivo. Importante: não use o VOLP inteiro, fracione os dados para não ficar muito pesado.

O inverso vale para a macro extraiPalavraInexistenteNova.

## Análise do VERO-VOLP-parcial.txt

No dump temos os de maio de 2014
