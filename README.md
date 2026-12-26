# Tabulador SUS: dados

Dados prontos para o [Tabulador SUS](https://github.com/michaeldianaoficial/tabulador-sus) e para quem precisar, em
Parquet. Cada conjunto tem uma pasta neste repositório com o índice (`manifesto.json`) e, na maioria, a cobertura
(`COBERTURA.md`); os arquivos de dados ficam como anexos dos releases.

> [!IMPORTANT]
> **Origem: acesso público.** Todos os dados deste repositório foram baixados de fontes de **acesso público**
> (FTP do DATASUS, OpenDataSUS, dados abertos da ANS, do IBGE, do Tesouro Nacional, do Fundo Nacional de Saúde, do
> Ministério do Trabalho e Emprego, painéis públicos do Ministério da Saúde). Nada veio de login, credencial ou acesso
> restrito. **Não há identificação de pessoa:** sem nome, CPF, Cartão Nacional de Saúde (CNS), número de declaração ou
> de AIH, endereço, data de nascimento nem data completa de evento. Alguns conjuntos (óbitos, nascidos vivos, SRAG,
> DRG) têm uma linha por registro, como os microdados públicos de onde vêm, mas só com as datas reduzidas a mês ou
> semana; os demais são contagens e somas agregadas.

Estes arquivos são uma **derivação feita pelo Tabulador SUS, não uma publicação oficial** do Ministério da Saúde nem
dos outros órgãos de origem. Ao usá-los, cite como fonte o órgão de origem de cada conjunto (indicado abaixo) e este
repositório como responsável pela organização dos dados.

| Pasta | Conjunto | Fonte de origem | Releases |
|---|---|---|---|
| [aps](aps/) | Atenção Primária (SIAPS): atendimentos, procedimentos, visitas | Ministério da Saúde, painel público do SIAPS | `aps-AAAA`, `aps-catalogos` |
| [cnes](cnes/) | CNES: leitos, habilitações, equipamentos, serviços, estabelecimentos, equipes, profissionais | Ministério da Saúde, DATASUS | `cnes-AAAA`, `cnes-auxiliares`, `cnes-cadastro` |
| [egestor](egestor/) | e-Gestor APS: pagamento, validação de equipes, suspensões, homologação | Ministério da Saúde, relatórios públicos do e-Gestor APS | `egestor-AAAA` |
| [siops](siops/) | SIOPS: orçamentos públicos em saúde | Ministério da Saúde, consulta pública do SIOPS | `siops-AAAA`, `siops-referencias` |
| [sim](sim/) | Óbitos (SIM) | Ministério da Saúde, DATASUS | `sim-AAAA`, `sim-auxiliares` |
| [sinasc](sinasc/) | Nascidos vivos (SINASC) | Ministério da Saúde, DATASUS | `sinasc-AAAA`, `sinasc-auxiliares` |
| [srag](srag/) | Síndrome respiratória aguda grave (SIVEP-Gripe) | Ministério da Saúde, OpenDataSUS | `srag-AAAA`, `srag-auxiliares` |
| [sipni](sipni/) | Doses de vacina aplicadas (SI-PNI) | Ministério da Saúde, OpenDataSUS | `sipni-AAAA`, `sipni-auxiliares` |
| [rais](rais/) | Vínculos de profissionais de saúde (RAIS) | Ministério do Trabalho e Emprego, PDET | `rais-AAAA`, `rais-auxiliares` |
| [mix](mix/) | Mix público-privado dos estabelecimentos | Ministério da Saúde (CNES, SIH, SIA) e ANS | `mix-AAAA`, `mix-auxiliares` |
| [ressarcimento](ressarcimento/) | Ressarcimento ao SUS | Agência Nacional de Saúde Suplementar (ANS) | `ressarcimento-AAAA`, `ressarcimento-auxiliares` |
| [entes](entes/) | Painel dos entes (municípios e Estados) | IBGE, Tesouro Nacional, Fundo Nacional de Saúde, ANS, Ministério da Saúde e outros | `entes-AAAA`, `entes-auxiliares` |
| [painel](painel/) | Painel municipal de cruzamentos (município × ano, comparação por estrato, estudos de evento) | Derivado dos conjuntos acima (Ministério da Saúde, IBGE, ANS, Tesouro Nacional, FNS, MTE) | `painel-AAAA`, `painel-geral`, `painel-auxiliares` |
| [drg](drg/) | DRG experimental das internações | Ministério da Saúde, DATASUS (SIH/SUS); lógica adaptada do NordDRG | `drg-AAAA`, `drg-auxiliares` |
| [tipologias](tipologias/) | Tipologias: grupos de comparação de municípios e hospitais (classificação própria, não oficial) | Derivado de fontes públicas (IBGE, Tesouro Nacional, ANS, Ministério da Saúde: CNES, SIH, e-Gestor APS) | `tipologias-AAAA`, `tipologias-auxiliares` |

## Atenção Primária (SIAPS)

Os conjuntos da **Atenção Primária à Saúde (SIAPS)**, agregados por município e competência. Origem: o painel
público [Práticas assistenciais](https://siaps.saude.gov.br/publico/praticas-assistenciais) do Ministério da Saúde e
a API pública que o alimenta (`apisiaps.saude.gov.br/api/public/praticas-assistenciais`). Só contagens agregadas por
município, competência e as categorias de cada tabela. Cite como fonte o Ministério da Saúde (SIAPS, painel público
Práticas assistenciais).

### Tabelas

Cada arquivo tem a coluna `competencia` (DATE, 1º dia do mês), as colunas da tabela e `quantidade` (BIGINT).

| Tabela | Conteúdo | Colunas | Quantidade |
|---|---|---|---|
| `ai_diagnostico` | Atendimentos individuais | `municipio`, `diagnostico`, `faixa_etaria`, `sexo` | atendimentos |
| `od_faixa_sexo` | Atendimentos odontológicos | `municipio`, `faixa_etaria`, `sexo` | atendimentos |
| `pr_procedimento` | Procedimentos | `municipio`, `procedimento`, `faixa_etaria`, `sexo` | procedimentos |
| `vd_desfecho` | Visitas domiciliares | `municipio`, `desfecho_visita`, `faixa_etaria`, `sexo` | visitas |
| `ac_tipo` | Atividades coletivas | `municipio`, `tipo_atividade` | atividades coletivas |

A cobertura atual (competências, linhas e tamanho por tabela e ano) está em [aps/COBERTURA.md](aps/COBERTURA.md).

#### Códigos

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

#### Como os números foram obtidos

- O painel não tem microdados: cada consulta devolve uma tabela cruzada de uma competência, com filtros. Cada
  tabela daqui é a soma de um laço dessas consultas, por município.
- **Sem informação de sexo ou de faixa etária** (`I` e 99): calculados por diferença, como a consulta sem o filtro
  menos a soma das consultas filtradas. Combinações com quantidade zero não aparecem nos arquivos.
- **Competências fechadas:** uma competência M só é baixada a partir do dia 1º de M + 6, depois do prazo de envio,
  das 4 competências de complementação e da validação do SIAPS. Por isso os números não mudam depois de publicados,
  salvo reprocessamento.
- **Período:** de abril de 2013 (primeira competência da API pública) em diante. Os anos de 2013 a 2015 estão
  sendo publicados; a cobertura de cada ano está em [aps/COBERTURA.md](aps/COBERTURA.md).

### Arquivos

- Um release por ano, `aps-AAAA`, com um anexo por tabela e competência: `<tabela>_<AAAAMM>.parquet`.
- [aps/manifesto.json](aps/manifesto.json): índice com endereço, tamanho, SHA-256, linhas e quantidade de cada
  arquivo. Quem sincroniza lê o índice e baixa só o que mudou.
- Atualização automática: quando uma competência fecha, os arquivos dela entram no release do ano e o índice é
  atualizado.

### Como usar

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

## Conjuntos montados pelo Tabulador SUS (óbitos, nascidos vivos, SRAG, vacinas, RAIS, mix, ressarcimento, entes, painel, DRG, tipologias)

### Como os arquivos estão organizados

- **Um release por conjunto e ano**, `<conjunto>-AAAA`, com um anexo Parquet por arquivo do armazém do Tabulador SUS:
  `<tabela>_<AAAA>_<arquivo>.parquet` (por exemplo, `sim_obitos_2024_SP.parquet`: óbitos de residentes em São Paulo
  em 2024; `sipni_doses_2025-03.parquet`: doses de março de 2025).
- **Tabelas de códigos** (as "auxiliares") no release `<conjunto>-auxiliares`, como `aux_<nome>.parquet`, quase
  sempre com as colunas `codigo` e `descricao`. Os nomes dos municípios, regiões de saúde e UFs estão em
  `aux_munic_res_municipios.parquet`; a CID-10 em `aux_diag_princ_cid10.parquet`; as ocupações (CBO) em
  `aux_sp_pf_cbo_ocupacoes.parquet`.
- **Índice** `<conjunto>/manifesto.json`: fonte, tabelas com as colunas e os tipos, e cada arquivo com endereço,
  caminho no armazém, tamanho, SHA-256 e linhas. **Cobertura** (anos, arquivos, linhas e tamanho):
  `<conjunto>/COBERTURA.md`.
- **Códigos comuns:** `municipio*` é o código IBGE de 6 dígitos; `cnes` é o código do estabelecimento no CNES (nome e
  cadastro no release [cnes-cadastro](../../releases/tag/cnes-cadastro)); `uf_arquivo` é a sigla da UF do arquivo
  de origem. Nos campos de categoria, **97** = não se aplica (o campo não existia no formulário daquele ano), **98** =
  em branco e **99** = ignorado ou fora do domínio. Campos `lista_*` são listas de códigos (ver a auxiliar de mesmo nome).
- **Atualização:** os anos recentes de SIM, SINASC, SRAG e SI-PNI são preliminares na origem e mudam; o índice
  sempre aponta para o arquivo mais novo (compare o SHA-256 para baixar só o que mudou).

### Óbitos (SIM) — pasta [sim](sim/)

- **Origem:** Sistema de Informações sobre Mortalidade, arquivos públicos de declarações de óbito do FTP do DATASUS
  (`ftp.datasus.gov.br/dissemin/publicos/SIM`), finais e preliminares, **1996 em diante**. Cite: Ministério da Saúde,
  DATASUS, SIM.
- **Tabela `sim_obitos`:** uma linha por declaração de óbito (não fetais por UF de residência; fetais e de residentes
  no exterior em arquivos próprios), com as várias versões da declaração (1996, 2006, 2011, 2014) num esquema comum.
- **Colunas principais:** `tipo_obito` (1 fetal, 2 não fetal), `municipio_residencia`, `municipio_ocorrencia`,
  `local_ocorrencia`, `cnes`, `obito_mes` (mês do óbito, dia 1), `obito_mes_epi` e `obito_semana_epi` (semana
  epidemiológica AAAASS), `idade` com `cod_idade` (unidade: 1 horas, 2 dias, 3 meses, 4 anos), `sexo` (`M`, `F`,
  `I` ignorado), `raca_cor`, `ocupacao` (CBO), `causa_basica` (CID-10), `causa_capitulo`, `causas_mencionadas`
  (códigos CID-10 das linhas do atestado), `lista_grupos_causas`, escolaridade, dados da gestação e do parto nos
  óbitos fetais e infantis, investigação (`investigado`, `dias_ate_investigacao`) e `dias_ate_recebimento`.
- **Não publicado** (nem está no armazém): data de nascimento, data e hora do óbito, número da declaração, CRM do
  médico, nome do estabelecimento e texto do atestado.

### Nascidos vivos (SINASC) — pasta [sinasc](sinasc/)

- **Origem:** Sistema de Informações sobre Nascidos Vivos, arquivos públicos do FTP do DATASUS
  (`ftp.datasus.gov.br/dissemin/publicos/SINASC`), **1996 em diante**. Cite: Ministério da Saúde, DATASUS, SINASC.
- **Tabela `sinasc_nascimentos`:** uma linha por declaração de nascido vivo, por UF de residência da mãe.
- **Colunas principais:** `municipio_residencia`, `municipio_nascimento`, `cnes`, `nascimento_mes` (**só mês e
  ano**), `sexo`, `raca_cor`, `peso_g`, `apgar1`, `apgar5`, `semanas_gestacao` e `gestacao_faixa`, `tipo_parto`,
  `grupo_robson`, `consultas_prenatal`, `mes_inicio_prenatal`, `kotelchuck`, `anomalias` (CID-10) e `lista_anomalias`,
  e dados da mãe (`idade_mae`, `escolaridade_mae`, `ocupacao_mae`, `paridade`, gestações e partos anteriores).
- **Não publicado:** data e hora do nascimento, data de nascimento da mãe, data da última menstruação, datas da
  declaração e do cadastro, lote e número da declaração.

### Síndrome respiratória aguda grave (SRAG) — pasta [srag](srag/)

- **Origem:** microdados públicos de SRAG hospitalizada e óbitos por SRAG do SIVEP-Gripe no OpenDataSUS
  ([dadosabertos.saude.gov.br](https://dadosabertos.saude.gov.br/), conjunto "SRAG 2019 a 2026"), **2019 em
  diante**. Cite: Ministério da Saúde, OpenDataSUS, SIVEP-Gripe.
- **Tabela `srag_casos`:** uma linha por ficha, pelo ano epidemiológico dos primeiros sintomas.
- **Colunas principais:** `municipio_residencia`, `municipio_notificacao`, `municipio_internacao`,
  `cnes_internacao` (achado pelo nome do hospital no cadastro do CNES; `cnes_casamento` diz como), 
  `sintomas_semana_epi` e `sintomas_mes_epi`, `idade_anos`, `sexo`, `raca_cor`, `gestante`, vacinas
  (`vacina_gripe`, `vacina_covid`, `doses_covid`, `fabricante_covid`), `hospitalizado`, `uti`,
  `suporte_ventilatorio`, exames e resultados, `classificacao_final`, `evolucao`, `lista_sintomas`,
  `lista_fatores_risco` (item × 10 + situação: 1 sim, 2 não, 9 ignorado), `lista_agentes` (vírus detectados) e
  intervalos em dias contados dos primeiros sintomas (`dias_sintomas_*`, `dias_uti`...).
- **Não publicado:** número da notificação, nome, CPF, CNS, nome da mãe, data de nascimento, endereço, CEP, telefone,
  lote de vacina, nomes de profissional, laboratório ou unidade e texto livre. **Nenhuma data com dia**: só a semana
  epidemiológica dos sintomas; as outras datas ficam como intervalos. Os anos recentes são "banco vivo".

### Doses de vacina aplicadas (SI-PNI) — pasta [sipni](sipni/)

- **Origem:** "Doses aplicadas pelo Programa Nacional de Imunizações (PNI)", OpenDataSUS (microdados da Rede Nacional
  de Dados em Saúde, RNDS), **2024 em diante**, agregados. Cite: Ministério da Saúde, OpenDataSUS, SI-PNI/RNDS.
- **Foco:** cruzar com os outros conjuntos e saber **qual sistema registra as doses** (não é a cobertura vacinal).
- **Tabelas** (um arquivo por mês em `sipni_doses` e `sipni_doses_residencia`; um por ano nos perfis):
  - `sipni_doses`: `mes`, `municipio`, `cnes`, `sistema_origem` (instalação do sistema na RNDS), `tipo_sistema`
    (1 PEC do e-SUS APS conectado, 2 via SISAB, 3 SI-PNI, 4 sistema próprio ou de terceiros, 9 sem informação),
    `vacina`, `dose`, `estrategia`, `origem_registro`, `idade` (limite inferior de uma faixa fina; 999 ignorada),
    `sexo`; medidas `doses`, `doses_com_data_rnds`, `dias_ate_rnds`, `doses_rnds_1d`, `doses_rnds_7d`,
    `doses_registro_tardio` (entrada na RNDS mais de 30 dias depois);
  - `sipni_doses_residencia`: doses por `municipio_residencia` × `municipio` do estabelecimento × vacina × dose ×
    idade × tipo do sistema;
  - `sipni_perfil_cnes` e `sipni_perfil_municipio`: doses por tipo de sistema e o perfil de registro de cada
    estabelecimento e município no mês (`pec_desde`: primeiro mês com o PEC conectado).
- **Não publicado:** identificador do paciente e do documento, CPF, CNS, nome, data de nascimento, raça/cor, CEP e
  lote. Só contagens.

### Vínculos de profissionais de saúde (RAIS) — pasta [rais](rais/)

- **Origem:** microdados públicos de vínculos da Relação Anual de Informações Sociais no FTP do PDET
  (`ftp.mtps.gov.br/pdet/microdados/RAIS`), **2010 em diante**, só ocupações de saúde (CBO), em qualquer atividade
  econômica. Cite: Ministério do Trabalho e Emprego, RAIS.
- **Tabela `rais_vinculos_saude`:** somas por `municipio` (do estabelecimento) × `cbo` × `cnae_classe` ×
  `natureza_juridica` × `tipo_vinculo` × `sexo` × `faixa_etaria` × `raca_cor` × `escolaridade` × `faixa_horas` ×
  `faixa_remuneracao`; medidas `vinculos`, `vinculos_ativos` (em 31/12), remuneração de dezembro e média em R$
  nominais (`val_rem_*`) e horas contratadas. Um arquivo por UF (até 2017) ou região (desde 2018).
- **Não publicado:** CNPJ, CPF, PIS, nome e data de nascimento (a versão pública da RAIS já não os traz).

### Mix público-privado dos estabelecimentos — pasta [mix](mix/)

- **Origem:** derivado de conjuntos públicos: cadastro e leitos do CNES e produção do SIH e do SIA (FTP do DATASUS),
  rede hospitalar dos planos de saúde (ANS, dados abertos, produtos e prestadores hospitalares) e ressarcimento ao SUS
  (ANS); **08/2005 em diante**. Cite: Ministério da Saúde (CNES, SIH, SIA) e ANS.
- **Tabela `mix_estabelecimentos`:** uma linha por estabelecimento (`cnes`) e mês (`competencia`): tipo de unidade,
  natureza jurídica, gestão, `convenios` atendidos, `classe_mix` (1 só SUS, 2 SUS e mercado, 3 sem SUS), leitos
  existentes e SUS por grupo, AIH e APAC aprovadas e valores, operadoras e planos que têm o estabelecimento na rede,
  atendimentos a beneficiários de planos identificados no SUS (`abi_*`) e ressarcimento.
- **Atenção:** a produção do SIH e do SIA só aparece nos meses que esses conjuntos tinham no armazém quando o mix foi
  montado; os demais meses ganham os valores quando forem recalculados e republicados.

### Ressarcimento ao SUS — pasta [ressarcimento](ressarcimento/)

- **Origem:** dados abertos da ANS ([dadosabertos.ans.gov.br/FTP/PDA](https://dadosabertos.ans.gov.br/FTP/PDA/)):
  beneficiários identificados no SUS (ABI) e ressarcimento ao SUS por operadora e plano, **2001 em diante**, e o
  cadastro de operadoras ativas e canceladas. Cite: Agência Nacional de Saúde Suplementar (ANS).
- **Tabelas:**
  - `ans_ressarcimento`: atendimentos do SUS (AIH desde 2001, APAC desde 2012) a beneficiários de planos, agregados
    por `competencia` (de processamento), `tipo_atendimento`, `cnes`, `procedimento` (SIGTAP), `cid` (categoria CID-10),
    `faixa_etaria`, `sexo`, `uf_beneficiario`, `operadora` (registro na ANS), modalidade, segmentação, contratação,
    época do contrato e situações da análise e da cobrança; medidas `atendimentos`, `dias_permanencia`,
    `valor_atendimento` (tabela SUS × 1,5), `valor_cobrado`, `valor_pago`;
  - `ans_ressarcimento_producao`: produção SUS e atendimentos identificados por estabelecimento e mês (2016 em diante).
- **Não publicado:** identificador do atendimento, número da AIH, plano, idade exata e datas. A operadora (pessoa
  jurídica) aparece pelo registro na ANS; o nome está em `aux_ressarcimento_operadoras.parquet`.

### Painel dos entes (municípios e Estados) — pasta [entes](entes/)

- **Origem:** só fontes públicas, citadas variável a variável na coluna `fonte` de `aux_entes_variaveis.parquet`:
  PIB dos municípios (IBGE, SIDRA 5938); receitas declaradas ao Siconfi (Tesouro Nacional, 2013–2017) e ao SIOPS
  (2018 em diante); repasses fundo a fundo e emendas (consulta pública do Fundo Nacional de Saúde e Portal da
  Transparência); CAPAG (Tesouro Transparente); MUNIC e ESTADIC (IBGE); Programa Mais Médicos (dados abertos do
  Ministério da Saúde); beneficiários de planos (ANS); e indicadores de capacidade e de provimento de médicos
  calculados com o CNES, a RAIS, o SIOPS e o e-Gestor APS.
- **Tabelas, em formato longo** (uma linha por ente × período × variável; um arquivo por fonte e ano):
  - `entes_municipio_ano`: `municipio`, `variavel`, `valor`, `provisorio`; nas receitas (`siconfi_dca` e
    `siops_receitas`) também `valor_declarado` (o que o município declarou) e `correcao` (código em
    `aux_entes_correcoes.parquet`: 0 sem correção; os demais dizem qual fonte oficial substituiu o valor declarado);
  - `entes_municipio_mes`: o mesmo, com `mes` (FNS, Mais Médicos, provimento, beneficiários de planos);
  - `entes_uf_ano`: `uf` (código IBGE de 2 dígitos), `variavel`, `valor`, `provisorio` (capacidades, CAPAG, ESTADIC).
- **Variáveis:** `aux_entes_variaveis.parquet` traz, para cada código de `variavel`, a descrição, a unidade, a fonte,
  o grupo, como agregar e notas. `provisorio = true` marca valor que ainda muda (ano incompleto, edição ainda não
  fechada).
- O Distrito Federal é ente distrital: no território conta como município e como UF.

### Painel municipal de cruzamentos — pasta [painel](painel/)

- **Origem:** derivado, pelo Tabulador SUS, só de conjuntos de **acesso público** já tratados (nada vem de login ou
  acesso restrito): internações (SIH) e produção ambulatorial (SIA) do FTP do DATASUS, CNES, APS (SIAPS), SIM,
  SINASC, e-Gestor APS, SIOPS, Mais Médicos, RAIS (MTE), beneficiários de planos e ressarcimento (ANS), mix
  público-privado e as variáveis do [painel dos entes](#painel-dos-entes-municípios-e-estados--pasta-entes) (IBGE,
  Siconfi/Tesouro Nacional, Fundo Nacional de Saúde, Portal da Transparência, CAPAG, MUNIC). **2000 em diante**; cada
  coluna começa no ano em que a fonte existe (SIH e SIA de 2008, FNS de 2013, CAPAG de 2017...). Cite o órgão de
  origem de cada coluna e este repositório como responsável pelo cálculo.
- **Tabelas:**
  - `painel_municipio_ano` (release `painel-AAAA`): uma linha por `municipio` e ano. População total (IBGE) e
    `populacao_sus` (SUS-dependente), `porte`, `quintil_pib`, `estrato`, e os agregados de todos os conjuntos com o
    prefixo da fonte (`sih_*`, `sia_*`, `aps_*`, `leitos_*`, `equipes_*`, `cnes_*`, `sim_*`, `sinasc_*`, `rais_*`,
    `pmm_*`, `prov_*`, `fin_*` receitas, `fns_*` repasses do Fundo Nacional de Saúde por categoria, `emendas_*`,
    `siops_*`, `capag_*` e `cap_*` capacidades estatais, `ans_*`, `ress_*`, `mix_*`, `egestor_*`); colunas `*_real` em
    R$ constantes (IPCA, `ipca_fator`); `meses_*` (meses com dado no ano), `provisorio` e `provisorio_fontes`. Fluxos
    (AIH, produção, gasto, receitas) são a soma do ano; estoques (leitos, equipes, beneficiários, médicos), a média dos
    meses com dado. Coluna sem dado no ano = nulo (não zero).
  - `painel_comparacao_estrato` (`painel-AAAA`): município × `indicador` × `tipo_estrato`: `valor`, `numerador`,
    `denominador`, a distribuição dos pares do estrato (`p10`, `p25`, `mediana`, `p75`, `p90`, `n_estrato`),
    `faixa_estrato`, `razao_mediana`, `pct_pares_acima` e `pct_pares_iguais`, a mediana do porte e a nacional.
    **Comparação só dentro do estrato** (porte × quintil de PIB per capita ou de receita corrente por habitante),
    **sem ranking**.
  - `painel_mediana_brasil` (`painel-AAAA`): mediana nacional de cada indicador por ano (contexto de calendário).
  - `painel_pmm_naotratados` (`painel-geral`): estudo de evento do Programa Mais Médicos, cada município tratado ×
    municípios do mesmo estrato ainda sem o programa (`v_*` valor, `ref_*` referência, `n_ref_*` pares, `dif_*`).
  - `painel_cuba_mes` (`painel-geral`): estudo de evento da saída dos médicos cubanos (11/2018), município × mês
    (`competencia`, `meses_desde_evento`), com reposição de médicos, APS, internações sensíveis e equipes sem médico;
    `ctx_*` = mediana nacional do mês, só como contexto.
  - `painel_alerta_gasto` (`painel-geral`): **alertas de gasto em saúde**, município × ano (2013 em diante), um
    arquivo com todos os anos. Veja o quadro abaixo antes de usar.
- **Códigos:** `municipio` é o código IBGE de 6 dígitos; `porte`, `quintil_pib`, `estrato`, `tipo_estrato`,
  `faixa_estrato` e `indicador` estão em `aux_painel_*.parquet` (`aux_painel_indicadores.parquet` traz o numerador,
  o denominador, o fator, a unidade e notas de cada indicador); as variáveis vindas dos entes, em
  `aux_entes_variaveis.parquet`.
- **Dois denominadores:** as taxas aparecem pela população total e pela população **SUS-dependente** (população −
  beneficiários de planos de assistência médica da ANS, média dos trimestres do ano). A taxa por SUS-dependente é um
  **limite superior**: o beneficiário de plano também usa o SUS e a ANS conta vínculos (quem tem dois planos conta
  duas vezes). A taxa verdadeira fica entre as duas.
- **Distrito Federal:** ente distrital. No território conta como município (530010) e como UF; no governo é
  "distrital" e fica **fora** dos estratos, das medianas, das comparações e dos alertas.
- **Alertas de gasto em saúde (`painel_alerta_gasto`):**

  > [!IMPORTANT]
  > **Alerta é um sinal estatístico para olhar de perto, não é prova de irregularidade.** Ele mostra que o número
  > declarado ficou longe do esperado para municípios parecidos. A explicação pode ser um erro de declaração, uma
  > forma diferente de contabilizar, um ano atípico ou uma situação local; só a análise do caso diz qual é.

  - **Duas regras, independentes:**
    1. `alerta_gasto_proprio`: o gasto próprio em saúde por habitante (recursos do próprio município aplicados em
       ações e serviços públicos de saúde, declarados ao SIOPS) ficou **abaixo de 70% da mediana** dos municípios do
       mesmo estrato **em 2 anos seguidos**. O estrato junta municípios do mesmo porte e do mesmo quintil de **receita
       corrente por habitante** (Siconfi, Tesouro Nacional); estratos pequenos se juntam ao quintil vizinho, e só há
       alerta em estrato com 10 municípios ou mais. Por isso o primeiro ano com alerta possível é 2014.
    2. `abaixo_piso_asps`: o município aplicou em saúde **menos de 15% da receita de impostos e transferências
       constitucionais** no ano (indicador 3.2 do SIOPS; piso da Lei Complementar 141/2012).
  - **Colunas:** `municipio`, `ano_arquivo`, `receita_corrente_hab`, `quintil_rc`, `estrato_rc`, `n_estrato_rc`
    (municípios no estrato), `mediana_gasto_proprio_rc` (mediana do estrato, R$ por habitante),
    `razao_gasto_proprio_rc` (gasto do município ÷ mediana), `alerta_gasto_proprio`, `abaixo_piso_asps`.
  - **Fontes:** SIOPS (Ministério da Saúde: gasto próprio e percentual aplicado), Siconfi (Tesouro Nacional: receita
    corrente) e IBGE (população). Todas de acesso público.
  - **Ressalvas:** os valores são os **declarados** pelos municípios; declaração atrasada, retificada ou com erro de
    preenchimento muda o resultado, e um ano ainda aberto (`provisorio` no painel) pode mudar na próxima carga.
    Receitas com erro evidente de declaração vêm corrigidas pelo Tabulador SUS (o valor declarado e o código da
    correção ficam no [painel dos entes](#painel-dos-entes-municípios-e-estados--pasta-entes)). O Distrito Federal
    fica fora. Contagens por ano: de cerca de 320 a 660 municípios com alerta de gasto próprio (2014–2025) e de 5 a
    52 abaixo do piso. O Tabulador SUS, no painel, mostra só as contagens.
- **Atenção:** é uma **derivação do Tabulador SUS, não publicação oficial** de nenhum órgão; os indicadores,
  estratos, alertas e estudos de evento são cálculos próprios, para leitura junto do contexto local, não para
  classificar municípios. Anos com `provisorio = true` (ano incompleto, base preliminar) mudam a cada carga; quebras
  de série estão nas notas de `aux_painel_indicadores.parquet`.

### DRG experimental das internações — pasta [drg](drg/)

> [!WARNING]
> **Adaptação experimental baseada na lógica NordDRG da Noruega (Helsedirektoratet). Não é o NordDRG oficial.** As
> tabelas norueguesas do NordDRG não são redistribuídas aqui (a licença não permite): a lógica foi reimplementada
> pelo Tabulador SUS com equivalências brasileiras próprias. Lista oficial dos DRG e definições:
> [Helsedirektoratet, DRG-systemet](https://www.helsedirektoratet.no/tilskudd-og-finansiering/finansiering/innsatsstyrt-finansiering-isf/drg-systemet).

- **Origem dos dados:** AIH do SIH/SUS (arquivos públicos RD e SP do FTP do DATASUS), **2008 a 2025**, todos os
  anos com a mesma lógica (NordDRG 2026 adaptada) e os mesmos pesos congelados. Cite: Ministério da Saúde, DATASUS, SIH/SUS; lógica adaptada do NordDRG (Helsedirektoratet,
  Noruega); agrupamento e pesos do Tabulador SUS.
- **Objetivo:** comparar a complexidade dos casos (índice de case-mix, gravidade, grande grupo) entre hospitais,
  municípios e regiões; não serve para pagar nem para comparar valores.
- **Tabela `drg_aih`:** uma linha por AIH normal: `competencia`, `uf_arquivo`, `cnes`, `munic_mov`, `munic_res`,
  `sexo` (1 masculino, 3 feminino), `idade_anos`, `car_int` (caráter), `proc_rea` (SIGTAP), `diag_princ` (CID-10),
  `tipo_aih` (1 clínica, 2 obstétrica, 3 cirúrgica, 4 doação de órgãos), `situacao_drg` (1 agrupada pela lógica
  nórdica; 2 agrupada pelo procedimento; 3 cirúrgica sem equivalência do procedimento; 4 não agrupável; 5 episódio
  incompleto; 6 doação de órgãos — **só 1 e 2 entram no índice**), `drg`, `mdc` (grande grupo), `gravidade` e
  `gravidade_sem_uti` (0, 1, 2), marcadores (`cc_cid`, `cc_procedimento`, `uti`, `dialise`, `transfusao`, `nutricao`,
  `cirurgia_secundaria`), `selo_sigtap`, `adaptacao_br`, `dias`, `dias_uti`, `obito`, `val_tot`, `val_uti`.
  Sem número da AIH, nome, CNS, CPF nem datas (só a competência).
- **Pesos brasileiros** (release `drg-auxiliares`, prefixo `drg__pesos__brasil_2024_2025_v1__`): calculados com o
  SIH de 2024–2025, **versão "Brasil 2024–2025 v1"**, congelados (não mudam a cada carga):
  - `drgs.parquet`: peso e dias esperados por DRG (sem o peso norueguês);
  - `celulas.parquet`: peso e dias esperados por DRG × esquema (com e sem UTI) × nível de gravidade;
  - `obito_esperado.parquet`: óbito esperado por DRG × esquema × nível × faixa etária;
  - `versao.json`: anos, fator da UTI (um dia de UTI = 6,1 dias de enfermaria), mínimo por célula, médias e o fator
    nacional de dias.
- **Nomes em português:** `drg__nomes_pt.csv` e `aux_drg_drgs.parquet` (coluna `descricao`) são **tradução do
  Tabulador SUS**, não nomes oficiais. Os nomes originais (inglês e norueguês) e os pesos noruegueses foram retirados
  da cópia publicada.
- **Limitações:** cirurgias cujo procedimento SIGTAP não tem equivalência na classificação nórdica ficam **fora do
  índice** (`situacao_drg` = 3); a **gravidade é brasileira e fica fora da lógica** NordDRG (marcadores do SIH, sem
  diagnóstico inventado); a CID-10 brasileira foi convertida para a norueguesa por uma tabela de equivalência
  própria; algumas adaptações (parto, intoxicações, UTI neonatal, suporte ventilatório) estão marcadas em
  `adaptacao_br`. Resultado experimental, sujeito a revisão.
- **Anos anteriores a 2024 (ressalvas):** a lógica e os pesos são os mesmos, então o índice mede a mudança do perfil
  dos casos frente a 2024–2025 (índice de complexidade Brasil, com terapia intensiva: 0,80 em 2008, 0,85 a 0,88 em
  2011–2014, 0,89 em 2015, 0,91 a 0,92 em 2016–2019, 1,03 em 2020 e 1,09 em 2021 com a covid-19, 1,01 em
  2022–2023, 1,00 em 2024–2025). Mais cirurgias ficam fora do índice nos anos antigos (23% das AIH cirúrgicas em
  2008, 19% em 2014–2016, 15–16% em 2023–2025), sobretudo
  cirurgias múltiplas e de politraumatizado (grupo 04.15 do SIGTAP), que não têm equivalência; códigos do SIGTAP que
  só existem nos anos antigos quase não pesam (0,4% dessas AIH em 2016). A terapia intensiva registrada cresceu (6,2% das
  AIH em 2015, 9% em 2024; 4,3% em 2008), o que pesa no índice com UTI; compare também o índice sem UTI.
- **Diagnóstico secundário antes e depois de 2015:** até 12/2014 o SIH tinha **um só** campo de diagnóstico
  secundário (`DIAG_SECUN`); de 01/2015 em diante são nove (`DIAGSEC1`…`DIAGSEC9`). O agrupamento usa os dois (sem
  repetir o mesmo CID). A proporção de AIH com algum secundário é contínua (11% em 2008, 16% em 2014, 17% em 12/2014 e
  em 01/2015, 22–23% em 2020–2025), mas a partir de 2015 uma parte das AIH tem mais de um, e a complicação pelo
  diagnóstico aparece um pouco mais (1,8% das AIH em 2014, 2,7% em 2015). De 12/2014 para 01/2015 o índice sobe
  cerca de 2% (com UTI, 0,889 → 0,908; sem UTI, 0,962 → 0,979), perto da alta sazonal de janeiro (12/2013 → 01/2014:
  +1,7%); no ano, 2014 → 2015 sobe 1,8% com UTI e 2,4% sem UTI, contra cerca de 1% ao ano em 2011–2014. Considere
  uma pequena quebra (perto de 1 ponto percentual) na virada de 2014 para 2015. Antes da carga do `DIAG_SECUN`
  (versão anterior deste conjunto) a quebra era de cerca de 4%, e 2008–2014 não eram publicados.
- **Funil de mortalidade** (release `drg-auxiliares`: `drg__funil.parquet`; rótulos das classes em
  `aux_drg_funil.parquet`):

  > [!WARNING]
  > **Experimental.** O funil **não é ranking** nem medida de qualidade isolada: compara os óbitos de cada hospital
  > com os esperados para o perfil dos seus casos, e o que sai dos limites é um sinal para olhar de perto (pode ser
  > perfil de casos que o DRG não capta, transferências, registro, cuidados de fim de vida, epidemia...). Como todo
  > este conjunto, usa uma adaptação experimental baseada na lógica NordDRG, não o NordDRG oficial.

  - Uma linha por estabelecimento (`cnes`) × ano (`ano_arquivo`) × `esquema` (`com_uti`: nível de gravidade
    contando a terapia intensiva; `sem_uti`: sem contar, porque a UTI também reflete a oferta de leitos).
  - `obitos` (observados) e `obitos_esperados` (soma, AIH a AIH, da taxa nacional de óbito do DRG × nível de
    gravidade × faixa etária, dos pesos "Brasil 2024–2025 v1").
  - **Fora da conta:** os DRG definidos pelo tipo de alta (óbito ou transferência), em que observado = esperado por
    construção, e as AIH fora do índice.
  - **Mínimo de 20 óbitos esperados no ano:** abaixo disso, `classe` = 0 (sem comparação).
  - `classe`: 1 e 2 abaixo do esperado, 3 dentro, 4 e 5 acima, com limites de **99,8%** e **95%** ajustados para a
    **superdispersão** (Spiegelhalter, *Statistics in Medicine* 2005;24:1185-1202): z = (O − E) ÷ √E; fator `phi`
    = média dos z² (aparados a 10% nas pontas) dos hospitais com 20 ou mais óbitos esperados, por ano e esquema
    (mínimo 1); limites O/E = 1 ± k √(phi ÷ E), k = 1,96 e 3,09. Em 2020–2021 (covid-19) o `phi` é muito maior (31 a
    85, contra 13 a 20 nos outros anos) e os limites ficam bem mais largos.

### Tipologias: grupos de comparação de municípios e hospitais — pasta [tipologias](tipologias/)

> [!IMPORTANT]
> **Derivação do Tabulador SUS, não classificação oficial** do Ministério da Saúde, do IBGE nem de outro órgão. Os
> grupos **não medem desempenho nem qualidade da gestão, não são tipos naturais e não formam ranking**: servem para
> escolher com quem comparar. As diferenças dentro do grupo apontam onde vale olhar de perto.

- **Metodologia completa:** documento *Grupos de comparação de municípios e hospitais no SUS (tipologias) —
  metodologia*, versão 2026.1 (`docs/tipologias_metodologia.md` do [Tabulador SUS](https://github.com/michaeldianaoficial/tabulador-sus)).
  Como essa versão do código ainda não está no repositório público, a cópia está aqui, em
  [tipologias/METODOLOGIA.md](tipologias/METODOLOGIA.md), com os parâmetros do modelo (centróides, P99 dos vizinhos,
  margem de fronteira) em [tipologias/modelo_2026.1.json](tipologias/modelo_2026.1.json).
- **Origem dos dados de entrada:** só fontes de **acesso público**, já tratadas pelo Tabulador SUS: população,
  área, urbanização (Censo 2022), rural-urbano (2017) e REGIC 2018 (IBGE); receitas declaradas ao Siconfi (Tesouro
  Nacional) e IPCA; beneficiários de planos (ANS); leitos, cadastro e habilitações do CNES e internações do SIH/SUS
  (FTP do DATASUS); regiões e macrorregiões de saúde (Ministério da Saúde); estrato do IED da APS (e-Gestor APS). Os
  grupos são cálculo próprio. Cite essas fontes e este repositório como responsável pela classificação.
- **Versão 2026.1, ano-base 2025.** Os centróides são fixos na versão: em cada ano, o município (ou o hospital
  geral) vai para o centróide mais próximo, sobre o escore z do próprio ano. Todas as linhas trazem a coluna
  `versao`. Uma versão nova sai uma vez por ano, depois do fechamento do SIH do ano, e refaz a série inteira.
- **Camadas:** 0 = estratos oficiais ao lado, como filtro (porte, porte × PIB, rural-urbano, REGIC, região e
  macrorregião de saúde, UF, IED); 1 = tipologias A e B (uma partição de cada, por ano); 2 = os 20 municípios mais
  parecidos (vizinhos).
- **Tipologia A — Contexto SUS (6 grupos, 301 a 306):** condições de partida para o SUS, sem nada que a gestão
  produza. Variáveis: porte (ln da população), densidade, % urbana, % com 60 anos ou mais, dependência do SUS (fração
  sem plano), receita corrente por habitante (R$ constantes, média de 3 anos), autonomia tributária e distância à
  sede da região de saúde. Grupos: 301 muito pequenos, mais idosos e com receita alta; 302 extensos, pouco povoados e
  distantes da sede; 303 pequenos e médios urbanizados, com alguma cobertura de planos; 304 pouco urbanizados, com
  receita baixa e quase sem planos; 305 urbanos e densos perto da sede; 306 sedes de região de saúde.
- **Tipologia B — Contexto SUS e rede hospitalar (7 grupos, 401 a 407):** as variáveis da A mais leitos SUS por mil
  e atração hospitalar (internações ocorridas ÷ internações dos residentes, média de 3 anos). Para ler internação,
  ocupação e fluxo. Grupos: 401 muito pequenos, idosos, sem leitos SUS; 402 pequenos pouco urbanizados, sem leitos;
  403 pequenos urbanizados sem leitos, perto da sede; 404 pequenos com hospital local e muitos leitos; 405 interior
  pouco urbanizado com hospital, longe da sede; 406 urbanos e densos fora da sede, com hospital; 407 sedes de região
  de saúde (referência hospitalar).
- **Hospitais:** estabelecimentos do CNES com leito de internação em dezembro (7.462 em 2025), em dois universos
  (presta internação SUS ou não). Regras em ordem (hospital-dia, psiquiátrico, cuidados prolongados, maternidade,
  infantil, especializados em câncer, coração e outras áreas, pequenos hospitais com parto, cirúrgicos ou clínicos)
  e, para os gerais, agrupamento em 5 grupos (31 clínico sem UTI, 32 cirúrgico com UTI, 33 com parto, 34 de alta
  complexidade concentrada, 35 de referência) pelo porte, % de leitos de UTI, habilitações, % cirúrgico, % de alta
  complexidade, amplitude do perfil e % obstétrico. Grupos 41 (1 a 49 AIH no ano), 42 (leito SUS sem internação) e
  51 a 59 (sem atendimento SUS, só estrutura). Nomes e regras em `aux_painel_hospital_grupos.parquet`.
  - **Mínimo de 50 AIH no ano** para ter perfil; abaixo de 365 AIH (menos de 1 internação por dia), a marca
    `volume_baixo`, sem tirar o hospital do grupo.
  - **Regra dos 2 anos:** o grupo publicado (`grupo`) só muda quando o novo grupo é observado em 2 anos seguidos
    (2020 e 2021 não confirmam nem quebram); `grupo_ano` é o observado no ano e `em_transicao` marca a diferença.
    Mudar de universo (deixar de prestar SUS, ficar sem produção) entra direto.
- **Vizinhos:** os 20 municípios mais parecidos de cada um, na distância do escore z do ano-base, em três escopos
  (`escopo`: 1 Brasil, 2 mesma UF, 3 mesma macrorregião de saúde), com a marca `sem_pares_proximos` quando a
  distância média passa do P99. Nos hospitais, os 15 mais parecidos dentro do mesmo bloco (gerais, pequenos ou o
  próprio grupo). Os vizinhos são do ano-base e servem a todos os anos.
- **Distrito Federal fora:** território comparável a município, mas governo distrital. Fica fora do ajuste, da
  padronização e das comparações, com os grupos 300 e 400; os vizinhos que aparecem para ele são só informativos.
- **Sede que atrai menos:** a sede da região de saúde é o município mais populoso da região (não o que mais interna,
  para a A não usar produção do SIH). Na tipologia B, a sede com atração abaixo de 1 recebe a marca
  `sede_atrai_menos`: é sede pela população, mas não é a referência hospitalar da região (ex.: Águas Lindas de Goiás).
  107 de 439 sedes em 2025. Na A, a coluna é nula.
- **Tabelas** (releases `tipologias-AAAA`):
  - `painel_tipologia_municipio` (2016 a 2019 e 2022 a 2025: anos com receita declarada para 95% dos municípios,
    sem 2020 e 2021): `municipio` × `tipologia` (1 = A, 2 = B), `grupo`, `distancia_centroide`, `grupo_segundo`,
    `margem`, marcas `fronteira` (margem abaixo do P10: o grupo pode mudar com pouco), `sem_pares_proximos`,
    `imputado` (variável faltante preenchida pela mediana da região), `sede_regiao`, `atracao`, `sede_atrai_menos`, e
    a camada 0 ao lado (`porte`, `rural_urbano`, `regic_nivel`, `regiao_saude`, `macrorregiao`, `ied`).
  - `painel_tipologia_vizinhos` (`tipologias-2025`): `municipio`, `tipologia`, `escopo`, `ordem`, `vizinho`,
    `distancia`, `mesmo_grupo`, `distancia_media_brasil`, `sem_pares_proximos`.
  - `painel_tipologia_hospital` (2008 a 2025): `cnes`, `munic`, `tipo_unidade`, `esfera`, `universo`, `grupo`,
    `grupo_funcional`, `grupo_ano`, `em_transicao`, `distancia_centroide`, `margem`, `aih`, `volume_baixo`, leitos,
    habilitações, partos, o perfil (% cirúrgico, de alta complexidade, obstétrico, de fora, de UTI), permanência, %
    de óbito, valor médio e `publico_fora_sus`. Nome e cadastro do hospital: release
    [cnes-cadastro](../../releases/tag/cnes-cadastro).
  - `painel_tipologia_hospital_vizinhos` (`tipologias-2025`): `cnes`, `ordem`, `vizinho`, `distancia`,
    `distancia_media`, `sem_pares_proximos`.
  - `painel_hospital_comparacao` (2008 a 2025): hospital × `indicador` × `tipo` (1 = grupo, 2 = vizinhos): `valor`
    ao lado do `p10` ao `p90` dos pares, `n_pares`, `poucos_pares`, `faixa`, `razao_mediana`, `pct_pares_acima`. Só
    hospitais com 50 AIH ou mais; sem ranking.
  - No Tabulador SUS, `painel_comparacao_estrato` ganhou as referências 3 e 4 (grupo da A e da B) e 5 e 6 (os 20
    mais parecidos na A e na B). A cópia do [painel municipal](#painel-municipal-de-cruzamentos--pasta-painel)
    publicada aqui ainda tem só as referências 1 e 2; as novas entram na próxima publicação do painel.
- **Códigos** (release `tipologias-auxiliares`): `aux_painel_tipologias`, `aux_painel_tipologia_grupos` (nome e
  leitura de cada grupo), `aux_painel_tipologia_escopos`, `aux_painel_hospital_*` (grupos, grupos funcionais,
  universos, esferas, indicadores, tipos de comparação), `aux_painel_rural_urbano`, `aux_painel_regic`,
  `aux_painel_ied`, `aux_painel_portes`, `aux_estabelecimentos_tipos_unidade` e os municípios.
- **Indicadores bloqueados** (`aux_painel_tipologia_bloqueios.parquet`, `regra` = `bloqueado` ou `aviso`): o que
  forma o grupo não é comparado dentro dele. Na A, cobertura de planos e receita corrente por habitante; na B,
  também leitos SUS por mil e % de internações fora (espelho da atração). Nos hospitais, o perfil que forma o grupo
  (% cirúrgico, de alta complexidade, obstétrico) não é comparado.
- **Limitações:**
  - **Sem grupos naturais:** a silhueta fica em cerca de 0,2; os grupos cortam um contínuo e quem está na fronteira
    (cerca de 10%) pode mudar com pouco. Use a marca `fronteira` e os vizinhos.
  - **Dependência da padronização:** a solução é robusta à winsorização e à inicialização, mas muda com a forma de
    padronizar (ARI de 0,40 a 0,84 contra a amplitude, a robusta ou os postos). O escore z foi escolhido antes da
    análise, como na ONS.
  - Sede pela população pode não ser a referência real (regiões metropolitanas, Entorno do DF): veja
    `sede_atrai_menos`.
  - Hospitais: leitos do CNES podem estar desatualizados; mortalidade bruta, sem ajuste de risco; um hospital que
    fecha e reabre com outro CNES quebra a série (a lista de possíveis trocas, para revisão manual, **não é
    publicada**).
  - Antes de 2016 não há grupos de municípios; os vizinhos são os do ano-base também nos anos antigos.
  - Grupos estáveis no bootstrap (Jaccard médio de 0,92 na A, 0,95 na B e 0,82 nos hospitais gerais) e no tempo
    (cerca de 2% dos municípios mudam de grupo por ano), com concordância só moderada com as classificações oficiais
    (ARI de 0,08 a 0,24): os grupos não as repetem.

### Como usar

**No DuckDB**, lendo direto do GitHub:

```sql
INSTALL httpfs; LOAD httpfs;
SELECT causa_capitulo, count(*) AS obitos
FROM read_parquet('https://github.com/michaeldianaoficial/tabulador-sus-dados/releases/download/sim-2024/sim_obitos_2024_SP.parquet')
GROUP BY ALL ORDER BY obitos DESC;
```

**Em Python**, baixando um conjunto inteiro pelo índice:

```python
import json, urllib.request
idx = json.load(urllib.request.urlopen(
    "https://raw.githubusercontent.com/michaeldianaoficial/tabulador-sus-dados/main/sinasc/manifesto.json"))
for a in idx["arquivos"] + idx["auxiliares"]:
    urllib.request.urlretrieve(a["url"], a["url"].rsplit("/", 1)[1])
```

Dúvidas ou problemas nos dados: abra uma *issue* neste repositório.
