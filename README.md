# Tabulador SUS: dados

Dados prontos para o [Tabulador SUS](https://github.com/michaeldianaoficial/tabulador-sus) e para quem precisar:
os conjuntos da **Atenção Primária à Saúde (SIAPS)**, agregados por município e competência, em Parquet.

> [!IMPORTANT]
> **Origem: acesso público.** Todos os dados deste repositório foram baixados do **acesso público** do SIAPS:
> o painel público [Práticas assistenciais](https://siaps.saude.gov.br/publico/praticas-assistenciais) do
> Ministério da Saúde e a API pública que o alimenta (`apisiaps.saude.gov.br/api/public/praticas-assistenciais`).
> Nada aqui veio de login, credencial ou acesso restrito. Não há dado de pessoa: só contagens agregadas por
> município, competência e as categorias de cada tabela.

Estes arquivos são uma derivação feita pelo Tabulador SUS, não uma publicação oficial do Ministério da Saúde. Ao
usá-los, cite como fonte o Ministério da Saúde (SIAPS, painel público Práticas assistenciais) e este repositório
como responsável pela organização dos dados.

## Conjuntos

Cada arquivo tem a coluna `competencia` (DATE, 1º dia do mês), as colunas da tabela e `quantidade` (BIGINT).

| Tabela | Conteúdo | Colunas | Quantidade |
|---|---|---|---|
| `ai_diagnostico` | Atendimentos individuais | `municipio`, `diagnostico`, `faixa_etaria`, `sexo` | atendimentos |
| `od_faixa_sexo` | Atendimentos odontológicos | `municipio`, `faixa_etaria`, `sexo` | atendimentos |
| `pr_procedimento` | Procedimentos | `municipio`, `procedimento`, `faixa_etaria`, `sexo` | procedimentos |
| `vd_desfecho` | Visitas domiciliares | `municipio`, `desfecho_visita`, `faixa_etaria`, `sexo` | visitas |
| `ac_tipo` | Atividades coletivas | `municipio`, `tipo_atividade` | atividades coletivas |

A cobertura atual (competências, linhas e tamanho por tabela e ano) está em [aps/COBERTURA.md](aps/COBERTURA.md).

### Códigos

| Coluna | Códigos |
|---|---|
| `municipio` | Código IBGE de 6 dígitos do município onde o registro foi feito |
| `diagnostico` | `CID10:<código>` ou `CIAP2:<código>`, como o SIAPS informa |
| `procedimento` | Código SIGTAP de 10 dígitos, guardado como número (sem o zero à esquerda: 0301010072 vira 301010072) |
| `faixa_etaria` | 1 = menor de 1 ano; 2 = 1 a 4; 3 = 5 a 9; 4 = 10 a 14; 5 = 15 a 19; 6 = 20 a 29; 7 = 30 a 39; 8 = 40 a 49; 9 = 50 a 59; 10 = 60 a 69; 11 = 70 a 79; 12 = 80 e mais; 99 = sem informação |
| `sexo` | `M`, `F`; `I` = sem informação |
| `desfecho_visita` | 1 = visita realizada; 2 = visita recusada; 3 = ausente |
| `tipo_atividade` | Tipo de atividade coletiva da ficha do e-SUS APS (98 = dado inconsistente, como a fonte o chama em 2016) |

Os nomes dos capítulos e códigos CID-10/CIAP2, do SIGTAP e das categorias estão no catálogo do SIAPS,
`catalogos.json` (release [aps-catalogos](../../releases/tag/aps-catalogos)).

### Como os números foram obtidos

- O painel não tem microdados: cada consulta devolve uma tabela cruzada de uma competência, com filtros. Cada
  tabela daqui é a soma de um laço dessas consultas, por município.
- **Sem informação de sexo ou de faixa etária** (`I` e 99): calculados por diferença, como a consulta sem o filtro
  menos a soma das consultas filtradas. Combinações com quantidade zero não aparecem nos arquivos.
- **Competências fechadas:** uma competência M só é baixada a partir do dia 1º de M + 6, depois do prazo de envio,
  das 4 competências de complementação e da validação do SIAPS. Por isso os números não mudam depois de publicados,
  salvo reprocessamento.
- **Período:** de abril de 2013 (primeira competência da API pública) em diante. Os anos de 2013 a 2015 estão
  sendo publicados; a cobertura de cada ano está em [aps/COBERTURA.md](aps/COBERTURA.md).

## Arquivos

- Um release por ano, `aps-AAAA`, com um anexo por tabela e competência: `<tabela>_<AAAAMM>.parquet`.
- [aps/manifesto.json](aps/manifesto.json): índice com endereço, tamanho, SHA-256, linhas e quantidade de cada
  arquivo. Quem sincroniza lê o índice e baixa só o que mudou.
- Atualização automática: quando uma competência fecha, os arquivos dela entram no release do ano e o índice é
  atualizado.

## Como usar

**No Tabulador SUS:** em *Gerenciar dados*, marque *Atenção Primária (SIAPS)* e o período. A sincronização baixa
deste repositório o que faltar.

**No DuckDB**, lendo direto do GitHub:

```sql
INSTALL httpfs; LOAD httpfs;
SELECT sexo, sum(quantidade) AS atendimentos
FROM read_parquet('https://github.com/michaeldianaoficial/tabulador-sus-dados/releases/download/aps-2025/ai_diagnostico_202501.parquet')
GROUP BY sexo;
```

**Em Python**, baixando um ano inteiro pelo índice:

```python
import json, urllib.request
idx = json.load(urllib.request.urlopen(
    "https://raw.githubusercontent.com/michaeldianaoficial/tabulador-sus-dados/main/aps/manifesto.json"))
for a in idx["arquivos"]:
    if a["tabela"] == "od_faixa_sexo" and a["competencia"].startswith("2025"):
        urllib.request.urlretrieve(a["url"], a["url"].rsplit("/", 1)[1])
```

Dúvidas ou problemas nos dados: abra uma *issue* neste repositório.
