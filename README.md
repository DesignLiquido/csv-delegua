# csv-delegua

Leitura e escrita de CSV, escrito em Delégua e distribuído como pacote da [Pacoteca](https://github.com/DesignLiquido/pacoteca-api) (`csv`).

Por ser escrito só em Delégua, o mesmo código serve ao `deldel` (o interpretador de Delégua escrito em Delégua, do [delegua-delegua](https://github.com/DesignLiquido/delegua-delegua)) e às demais realizações. A interface segue a do pacote npm [`@designliquido/delegua-csv`](https://github.com/DesignLiquido/delegua-csv), que o delegua-node usa para `importar ... de "csv"`.

## Uso

```delegua
importar tudo como csv de "csv"

var texto = "nome,idade\nAna,30\nBeto,25"

var tabela = csv.textoParaObjetoCsv(texto)
// [["nome", "idade"], ["Ana", "30"], ["Beto", "25"]]

var registros = csv.textoParaObjetoCsv(texto, { "cabecalho": verdadeiro })
// [{"nome": "Ana", "idade": "30"}, {"nome": "Beto", "idade": "25"}]

escreva(csv.objetoCsvParaTexto([["nome", "observacao"], ["Ana", "gosta, de \"café\""]]))
// nome,observacao
// Ana,"gosta, de ""café"""

escreva(csv.vetorDicionariosParaCsv(registros, ["idade", "nome"]))
// idade,nome
// 30,Ana
// 25,Beto
```

## Funções

| Função | Descrição |
|---|---|
| `textoParaObjetoCsv(texto, opcoes?)` | Texto CSV para tabela (vetor de vetores de texto) ou, com `"cabecalho": verdadeiro`, vetor de dicionários indexados pela primeira linha (campos ausentes viram `""`). Aceita campos entre aspas com delimitadores, quebras de linha e aspas dobradas, e linhas terminadas em `\n` ou `\r\n`. |
| `objetoCsvParaTexto(linhas, opcoes?)` | Tabela para texto CSV. Campos com delimitador, aspas ou quebras de linha vão entre aspas; `nulo` vira campo vazio. |
| `vetorDicionariosParaCsv(registros, colunas?, opcoes?)` | Vetor de dicionários para texto CSV, com linha de cabeçalho. Sem `colunas`, usa as chaves do primeiro registro. |
| `lerCsv(caminho, opcoes?)` | Lê e analisa um arquivo CSV (função adicional, usa o pacote `arquivos`). |
| `escreverCsv(caminho, linhas, opcoes?)` | Grava uma tabela em um arquivo CSV (função adicional). |
| `escreverRegistrosCsv(caminho, registros, colunas?, opcoes?)` | Grava um vetor de dicionários em um arquivo CSV (função adicional). |

### Opções

| Opção | Padrão | Descrição |
|---|---|---|
| `"delimitador"` | `","` | Separador de campos. |
| `"aspas"` | `"\""` | Caractere de aspas. |
| `"quebraLinha"` | `"\n"` | Separador de linhas (`\r\n` também é reconhecido na leitura). |
| `"cabecalho"` | `falso` | Na leitura, devolve vetor de dicionários. |
| `"ignorarLinhasVazias"` | `verdadeiro` | Na leitura, descarta linhas só com espaços. |

## Diferenças em relação ao delegua-csv

- `lerCsv`, `escreverCsv` e `escreverRegistrosCsv` existem no delegua-csv só para TypeScript (recebem um sistema de arquivos); aqui são funções de Delégua. No delegua-node, `importar ... de "csv"` usa o delegua-csv, que não as oferece.
- Valores lógicos são escritos como `verdadeiro`/`falso` (o `texto()` de Delégua), não `true`/`false`.

## Testes

```sh
deldel testar testes        # ou: delegua testar
```

Os testes usam o pacote [`testes`](https://github.com/DesignLiquido/testes-delegua); para o `deldel`, instale-o (ou ligue-o) em `pacotes/llvm/testes`.
