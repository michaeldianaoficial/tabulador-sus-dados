# Grupos de comparação de municípios e hospitais no SUS (tipologias) — metodologia

> [!NOTE]
> Cópia do documento `docs/tipologias_metodologia.md` do [Tabulador SUS](https://github.com/michaeldianaoficial/tabulador-sus),
> versão 2026.2, publicada junto com os dados (26/12/2026) porque essa versão do código ainda não está no repositório
> público. Os nomes de módulos e funções citados (`tabsus/...`, `tools/...`) são do código do Tabulador SUS. As
> tabelas aparecem como `painel.<tabela>` no painel e como `painel_<tabela>` neste repositório. A lista de possíveis
> trocas de CNES (seção 4.5) é só para revisão manual e **não é publicada** aqui. Os parâmetros do modelo (centróides,
> P99 dos vizinhos e margem de fronteira) estão em [modelo_2026.2.json](modelo_2026.2.json).

Versão 2026.2 · ano-base 2025 · decisões aprovadas em 25/12/2026 (2026.1) e 26/12/2026 (2026.2, U-1) · Tabulador SUS (`tabsus/tipologias.py`, `tabsus/tipologias_modelo.py`, `tools/tipologias_ajustar.py`)

## Versão 2026.2 (26/12/2026, decisão U-1 da equipe completa)

Três mudanças numa única versão nova, ajustada de novo no mesmo ano-base (2025), com o mesmo método e os mesmos k:

1. **Partos com 6 códigos** (`tabsus.dimensoes.PARTOS_SIH`: 03.10.01.003-9, 03.10.01.004-7, 03.10.01.005-5,
   04.11.01.002-6, 04.11.01.003-4, 04.11.01.004-2). A regra anterior (prefixos 0310 e 0411) contava a curetagem
   pós-abortamento e a sutura de lacerações (04.11.02): 1.861.802 contra 1.687.467 partos (+10,3%). Muda o
   `h_obstetrico` dos hospitais, a regra dos pequenos hospitais com parto e o `pct_obstetrico`.
2. **Leito SUS operante na B** (`x_leitos_sus`): leitos SUS (média dos meses do ano) só dos estabelecimentos com 12 AIH
   ou mais no ano (coluna `leitos_sus_operantes` do painel). Tira os "leitos de papel" (19.767 leitos SUS em CNES sem
   nenhuma AIH em 2024; em 434 municípios, todos os leitos estavam nessa situação e 65 deles caíam em grupos "com
   hospital"). O indicador `leitos_sus_mil` do painel também passou a ser o operante (o cadastrado fica em
   `leitos_sus_cad_mil`).
3. **Internação, ICSAP, % no privado e fuga bloqueadas na B** (seção 6): a B explica 5 vezes mais a ICSAP que a A
   (η² de 0,15 contra 0,03), e o leito operante usa a própria produção (circularidade maior). Esses indicadores são
   comparados na A ou nos vizinhos da A.

Todas as AIH dos cálculos passam pelo filtro único `tabsus.dimensoes.filtro_rd()` (aprovadas, tipo 1, sem longa
permanência; antes `ident <> 5`).

Resultado do ajuste: a A não muda (mesmos tamanhos: 1.132, 588, 1.464, 1.510, 445, 431). Na B, os centróides ficam
praticamente iguais (diferença máxima de 0,18 desvio-padrão no `x_leitos_sus`) e os tamanhos passam de 749, 914, 723,
979, 1.147, 624 e 434 para 770, 917, 755, 942, 1.133, 620 e 433: os nomes continuam valendo. Nos hospitais gerais
(k = 5), os perfis dos grupos se mantêm (pequeno sem UTI, cirúrgico, obstétrico, alta complexidade, grande), mas os
tamanhos mudam de 485, 307, 476, 66 e 384 para 578, 276, 307, 70 e 501: o obstétrico fica mais nítido (centróide do
`h_obstetrico` de 1,09 para 1,60) sem a curetagem e a sutura.

**Comparação de hospitais (U-11):** o padrão passa a ser o O/E de óbito sem terapia intensiva **relativo ao grupo**
(O/E do hospital ÷ O/E do grupo no ano), no funil de Spiegelhalter com o φ do grupo; abaixo de 20 óbitos esperados no
ano, junta 3 anos; o O/E absoluto fica ao lado (`drg/funil_grupo.parquet`; dimensão "Mortalidade do estabelecimento
frente ao grupo" do conjunto de complexidade das internações).

## Decisões aprovadas (25/12/2026)

As sete recomendações da equipe (estatístico, sanitarista e especialista em hospitais) foram aprovadas pelo usuário em 25/12/2026:

| # | Decisão | Onde está |
|---|---|---|
| 1 | **Sede da região de saúde = o município mais populoso da região**, com a **marca "sede que atrai menos que a demanda"** para as sedes da tipologia B com atração hospitalar abaixo de 1 (ex.: Águas Lindas de Goiás) | seção 3.2; colunas `sede_regiao`, `atracao` e `sede_atrai_menos` de `painel.tipologia_municipio` |
| 2 | **DF fora das comparações** (governo distrital); vizinhos do DF só informativos | seções 3.1 e 3.3 |
| 3 | **IBP só para validação**, fora da formação dos grupos | seções 3.2 e 3.6 |
| 4 | **Padronização pelo escore z** dentro do ano (régua da ONS) | seção 3.3 |
| 5 | **Hospitais gerais com k = 5** | seção 4.2 |
| 6 | **Lista de possíveis trocas de CNES para revisão manual**, sem alterar a série automaticamente | seção 4.5; `painel.hospital_trocas_cnes` |
| 7 | **Atualização anual** com novo ano-base depois do fechamento do SIH do ano, avisada pela sincronização | seção 5 |

## 1. Perguntas que os grupos respondem

1. **Com quem um município pode ser comparado no SUS?** Com os que têm condições de partida parecidas: tamanho, território, população, dependência do SUS, base fiscal e posição na região de saúde. Isso é a tipologia **A (Contexto SUS)**.
2. **E quando a rede hospitalar importa?** Para olhar internação, ocupação ou fluxo entre municípios, a comparação justa também precisa considerar se o município tem leitos e se recebe pacientes de fora. Isso é a tipologia **B (Contexto SUS e rede hospitalar)**.
3. **Quais municípios são os mais parecidos com o meu?** São os 20 vizinhos, procurados no Brasil, na mesma UF ou na mesma macrorregião de saúde.
4. **Com que hospitais um hospital pode ser comparado?** O grupo de hospitais parecidos é formado pela estrutura e pelo perfil de atendimento. Os 15 hospitais mais parecidos são procurados dentro do mesmo grupo funcional.

Os grupos **não medem desempenho, não formam ranking e não são tipos naturais**. Servem para escolher a régua da comparação: as diferenças dentro do grupo apontam onde vale olhar de perto.

**Princípio da não circularidade.** Nada do que a gestão produz entra na formação dos grupos: atenção primária, equipes, médicos, Mais Médicos, provimento, uso e desfechos ficam de fora (Schisterman et al., 2009). O que entra na formação também não é comparado dentro do grupo: são os indicadores bloqueados (seção 6).

## 2. Camadas

| Camada | O que é | Onde está no painel |
|---|---|---|
| 0 | Estratos oficiais usados como filtro: porte × PIB per capita, porte, rural-urbano do IBGE (2017), hierarquia urbana da REGIC 2018, região e macrorregião de saúde, UF e estrato do IED da APS | colunas de `painel.tipologia_municipio`; tipos de referência 1 e 2 em `painel.comparacao_estrato` |
| 1 | Tipologias A (6 grupos) e B (7 grupos): uma partição de cada, a cada ano | `painel.tipologia_municipio`; tipos de referência 3 e 4 |
| 2 | Os 20 municípios mais parecidos, no Brasil, na mesma UF ou na mesma macrorregião de saúde, com a marca "sem pares próximos" | `painel.tipologia_vizinhos`; tipos de referência 5 e 6 (escopo Brasil) |

## 3. Municípios

### 3.1 Universo

Entram todos os municípios do painel municipal no ano: 5.570, ou 5.571 em 2025 com Boa Esperança do Norte (MT).

O **Distrito Federal** fica fora do ajuste, da padronização, das comparações e da lista de vizinhos dos demais. O território do DF é comparável ao de um município, mas o governo é distrital, com receitas de Estado e de município. Ele recebe o grupo "Distrito Federal (governo distrital, sem grupo de comparação)" (códigos 300 e 400) e a marca "sem pares próximos". Os vizinhos que aparecem para o DF são só informativos. O sanitarista concordou com esse tratamento.

São classificados os anos de 2016 a 2025 que têm receita declarada para 95% ou mais dos municípios. Os anos de 2020 e 2021 ficam fora, por causa da covid.

### 3.2 Variáveis

Cada ano usa os dados do próprio ano. As variáveis de fluxo usam a média da janela de 3 anos, sem 2020 e 2021.

| Variável | Medida e transformação | Fonte | Por que entra |
|---|---|---|---|
| Porte | ln(população) | IBGE (estimativas) | Escala, oferta possível e custo fixo |
| Densidade | ln(população ÷ área em km²) | IBGE (malha municipal; área calculada no Tabulador) | Dispersão e custo de acesso |
| Urbanização | % da população urbana | IBGE, Censo 2022 (SIDRA 9923) | Organização do acesso e perfil da demanda |
| Idosos | % da população com 60 anos ou mais | IBGE | Carga de doença crônica e de uso (Veras, 2009) |
| Dependência do SUS | −ln(1,001 − fração sem plano de saúde) | ANS (beneficiários) e IBGE | Demanda que cai no SUS (Malta et al., 2017; Fontenelle et al., 2019) |
| Receita corrente por habitante | ln, em R$ constantes, média de 3 anos | Tesouro Nacional (Siconfi) e IPCA | Base fiscal (Lima, 2007; Cruz et al., 2022) |
| Autonomia tributária | ln(1 + 100 × receita tributária própria ÷ receita corrente) | Siconfi | Dependência de transferências (Cruz et al., 2022) |
| Distância à sede da região de saúde | ln(1 + km entre os centróides) | Regiões de saúde do Ministério da Saúde e malha do IBGE | Acesso à média complexidade (Oliveira, Travassos e Carvalho, 2004) |
| **Só na B:** leitos SUS operantes por mil | ln(1 + leitos SUS operantes por mil habitantes): média dos meses, só estabelecimentos com 12 AIH ou mais no ano (versão 2026.2) | CNES e SIH | Oferta hospitalar local que funciona |
| **Só na B:** atração | ln(AIH por ocorrência ÷ AIH por residência), média de 3 anos, mínimo 0,01 | SIH | Papel do município na rede hospitalar (Oliveira, Travassos e Carvalho, 2004) |

**Sede da região de saúde** é o município mais populoso da região. Não é o que mais interna, para que a tipologia A não use produção do SIH. As duas definições coincidem em 86,5% das regiões. O agrupamento quase não muda: o ARI entre os dois resultados é de 0,94 na A e 0,96 na B. O rótulo correto é "município mais populoso da região de saúde", não "polo assistencial". Há sedes pela população que não são referência hospitalar, como Águas Lindas de Goiás, no Entorno do DF.

**Marca "sede que atrai menos que a demanda"** (decisão de 25/12/2026). Na tipologia B, a sede cuja atração hospitalar fica abaixo de 1 (internações ocorridas no município ÷ internações dos residentes, média de 3 anos sem a covid, a mesma variável da B) recebe a marca `sede_atrai_menos`. Ela é sede pela população, mas manda mais pacientes para fora do que recebe: não é a referência hospitalar da região. O grupo não muda (a sede continua onde o centróide mais próximo a põe); a marca só avisa que a comparação com as sedes que são referência deve ser lida com cuidado. Na tipologia A a coluna fica vazia (a A não usa produção do SIH). `painel.tipologia_municipio` também traz `sede_regiao` (o município é a sede) e `atracao` (o valor, oculto por padrão).

**Dados faltantes.** Faltando uma variável (município novo ou receita não declarada), ela recebe a mediana da região de saúde; sem ela, a mediana nacional. O município recebe a marca `imputado`. No ano-base, foram 7 municípios.

**Variáveis avaliadas e deixadas de fora:**
- **Índice Brasileiro de Privação** (Allik et al., 2025), médio por município, ponderado pela população dos setores (cálculo nosso, com dados de 2010):
  - correlação ρ = −0,84 com a dependência do SUS e VIF de 5,07;
  - com ele, o agrupamento muda pouco (ARI de 0,66), mas fica refém de um dado de 2010.
  
  Ficou só para validação.
- **PIB per capita:** mede a economia, não a capacidade fiscal do governo, e já está na camada 0 (estrato porte × PIB).
- **Cobertura de APS, equipes e médicos:** são produto da gestão (princípio da não circularidade).

### 3.3 Padronização e método

1. **Escore z dentro do ano** (régua relativa): média e desvio-padrão populacional do ano, sem o DF. É o mesmo padrão da ONS (Office for National Statistics, 2025). A régua relativa mantém o sentido de "parecido com os outros do mesmo ano" quando a receita ou a urbanização sobem para todos.
2. **k-means**, com 100 inícios k-means++ e semente 0 (Steinley, 2006; Arthur e Vassilvitskii, 2007; Pedregosa et al., 2011), sobre as variáveis do ano-base (2025).
3. Os grupos são numerados pelo porte mediano, do menor para o maior.
4. **Centróides fixos por versão** (`tipologias_modelo.py`): em cada ano, o município vai para o centróide mais próximo, em distância euclidiana sobre o escore z do ano.
5. **Margem** = distância ao 2º centróide − distância ao próprio. Com margem abaixo do P10 do ano-base da própria tipologia (0,162 na A e 0,185 na B), o município recebe a marca **fronteira**: o grupo pode mudar com pouco.
6. **Vizinhos:** os 20 municípios mais próximos na distância euclidiana do escore z do ano-base, no Brasil, na mesma UF e na mesma macrorregião de saúde.
   - Quando a distância média aos 20 vizinhos do Brasil passa do P99 (1,98 na A e 2,28 na B), o município recebe a marca **sem pares próximos**. São 56 municípios na A, como Fernando de Noronha.
   - Os vizinhos são fixos na versão (ano-base) e servem a todos os anos.

**Por que o k-means e não um modelo de misturas.** Não há estrutura natural de grupos: a silhueta fica entre 0,17 e 0,23, "sem estrutura substancial" na escala de Struyf, Hubert e Rousseeuw (1997). O gap cresce sem parar (Tibshirani et al., 2001). Nessa situação, o agrupamento é uma partição útil de um contínuo (Hennig, 2015; Hennig e Liao, 2013). O k-means dá grupos compactos de tamanho parecido, uma regra de atribuição simples (centróide mais próximo) e alta estabilidade. A mistura gaussiana (Fraley e Raftery, 2002) concordou pouco com ele (ARI de 0,46 a 0,56) e foi menos estável.

### 3.4 Escolha de k

**Critério pré-especificado:** entre k = 6 e k = 10, o k em que **todos** os grupos têm Jaccard bootstrap ≥ 0,75 (bom, segundo Hennig, 2007), com desempate pela estabilidade temporal e pela interpretação. Silhueta, CH, DB, gap e BIC entram como apoio; nenhum deles é decisivo sem estrutura natural (Milligan e Cooper, 1985; Arbelaitz et al., 2013).

**Índices internos (k-means, 20 inícios, ano-base):**

| k | Silhueta A | CH A | DB A | BIC (cheio) A | Silhueta B | CH B | DB B | BIC (cheio) B |
|---|---|---|---|---|---|---|---|---|
| 4 | 0,231 | 1.879 | 1,34 | 92.026 | 0,216 | 1.632 | 1,46 | 57.273 |
| 5 | 0,219 | 1.620 | 1,38 | 90.792 | 0,206 | 1.476 | 1,52 | 56.185 |
| 6 | 0,207 | 1.482 | 1,49 | 84.185 | 0,203 | 1.378 | 1,46 | 49.630 |
| 7 | 0,187 | 1.369 | 1,53 | 84.142 | 0,201 | 1.305 | 1,45 | 49.250 |
| 8 | 0,188 | 1.289 | 1,48 | 83.962 | 0,198 | 1.226 | 1,50 | 49.284 |
| 9 | 0,174 | 1.223 | 1,48 | 83.903 | 0,197 | 1.159 | 1,51 | 49.069 |
| 10 | 0,179 | 1.164 | 1,49 | 83.579 | 0,195 | 1.093 | 1,48 | 48.880 |

Leitura: o BIC tem um cotovelo em k = 6 nas duas tipologias. Depois dele, os ganhos são pequenos.

**Estabilidade.** Jaccard de Hennig com 100 reamostragens bootstrap. Sub80 é o ARI médio de subamostras de 80% (Hubert e Arabie, 1985).

| k | A: Jaccard médio | A: Jaccard mínimo | A: grupos < 0,75 | A: sub80 | B: Jaccard médio | B: Jaccard mínimo | B: grupos < 0,75 | B: sub80 |
|---|---|---|---|---|---|---|---|---|
| 6 | **0,918** | **0,798** | **0** | 0,92 | 0,917 | 0,836 | 0 | 0,96 |
| 7 | 0,832 | 0,628 | 2 | 0,85 | **0,951** | **0,915** | **0** | **0,97** |
| 8 | 0,832 | 0,743 | 2 | 0,95 | 0,882 | 0,732 | 1 | 0,92 |
| 9 | 0,810 | 0,729 | 1 | 0,87 | 0,886 | 0,757 | 0 | 0,92 |
| 10 | 0,776 | 0,703 | 4 | 0,78 | 0,809 | 0,492 | 1 | 0,85 |

**Decisão:**
- Na **A, k = 6** é o único k da faixa com todos os grupos estáveis.
- Na **B, k = 7** é o mais estável da faixa, com o menor Jaccard em 0,915. O k = 6 também passaria, mas é menos estável e junta os municípios sem leito com os de hospital pequeno.

**Sensibilidade a outras escolhas** (ARI contra a solução final):

| Alternativa | A (k = 6) | B (k = 7) |
|---|---|---|
| Winsorização p1/p99 | 0,97 | 0,98 |
| Ward seguido de k-means | 0,985 | 0,996 |
| Ward puro | 0,50 | 0,63 |
| Padronização robusta (mediana e IQR) | 0,84 | 0,50 |
| Padronização pela amplitude | 0,40 | 0,74 |
| Postos (ranks) | 0,56 | 0,60 |
| k-medianas em Manhattan sobre a amplitude (aproximação de Gower, 1971) | 0,49 | 0,79 |
| Mistura gaussiana (matriz cheia) | 0,56 | 0,46 |
| Peso ½ em densidade e urbanização | 0,60 | 0,88 |

A solução é robusta à winsorização e à inicialização (Ward → k-means), mas **sensível à forma de padronizar**, como se espera sem estrutura natural (Milligan e Cooper, 1988). O escore z foi escolhido antes da análise, por dar a cada variável o mesmo peso em unidades de desvio-padrão, como faz a ONS.

**Retirada de uma variável** (ARI contra a solução com todas):

| Variável retirada | A | B |
|---|---|---|
| porte | 0,85 | 0,91 |
| densidade | 0,53 | 0,85 |
| urbanização | 0,83 | 0,85 |
| idosos | 0,60 | 0,81 |
| dependência do SUS | 0,74 | 0,77 |
| receita | 0,76 | 0,82 |
| autonomia | 0,76 | 0,83 |
| distância à sede | 0,56 | 0,74 |
| leitos SUS | — | 0,76 |
| atração | — | 0,62 |

Nenhuma variável sozinha comanda a solução. O VIF máximo é 4,4 na A (porte) e 6,4 na B (porte). A análise paralela de Horn retém 2 componentes na A e 3 na B. Por isso as variáveis originais foram mantidas, sem componentes principais, para preservar a leitura.

**Estabilidade no tempo** (% de municípios em grupo diferente do de 2025, com os centróides fixos):

| Ano | 2016 | 2017 | 2018 | 2019 | 2022 | 2023 | 2024 |
|---|---|---|---|---|---|---|---|
| A | 9,1 | 8,5 | 7,5 | 7,1 | 5,1 | 3,3 | 1,9 |
| B | 12,3 | 11,3 | 10,1 | 9,1 | 6,0 | 4,0 | 2,0 |

Cerca de 2% dos municípios mudam de grupo por ano, menos que a reclassificação intercensitária de Willemann et al. (2019): 15,1% em 5 anos.

**Tamanho mínimo.** O menor grupo tem 431 municípios na A e 434 na B. O critério era de pelo menos 30.

### 3.5 Grupos (2025)

Nomes e descrições do sanitarista. Os valores são medianas do grupo.

**Tipologia A — Contexto SUS (k = 6)**

| Código | Grupo | Municípios | População | Leitura |
|---|---|---|---|---|
| 301 | Muito pequenos, mais idosos e com receita por habitante alta | 1.132 | 3,3 mil | 23% com 60 anos ou mais; receita alta por escala mínima e cotas de transferência, não por folga fiscal; 77% no Sul e no Sudeste |
| 302 | Extensos, pouco povoados e distantes da sede da região | 588 | 10,5 mil | Densidade muito baixa, mais de 100 km até a sede, quase todos sem plano; 48% no Norte |
| 303 | Pequenos e médios urbanizados, com alguma cobertura de planos | 1.464 | 12 mil | 83% urbanos, cerca de 13% com plano; interior do Sul e do Sudeste |
| 304 | Pouco urbanizados, com receita baixa e quase sem planos | 1.510 | 12,8 mil | Menor receita e autonomia; 80% no Nordeste |
| 305 | Urbanos e densos perto da sede, com mais planos e arrecadação | 445 | 59 mil | Metropolitanos, a cerca de 24 km da sede, maior autonomia |
| 306 | Sedes de região de saúde (o município mais populoso da região) | 431 | 92 mil | Porte muito variável, de 17 mil a 11 milhões |
| 300 | Distrito Federal (governo distrital, sem grupo de comparação) | 1 | — | — |

**Tipologia B — Contexto SUS e rede hospitalar (k = 7)**

| Código | Grupo | Municípios | População | Leitos SUS por mil | Atração |
|---|---|---|---|---|---|
| 401 | Muito pequenos, mais idosos, receita alta e sem leitos SUS | 749 | 3,0 mil | 0 | 0 |
| 402 | Pequenos pouco urbanizados, sem leitos SUS e quase sem planos | 914 | 6,4 mil | 0 | 0 |
| 403 | Pequenos urbanizados sem leitos SUS, perto da sede da região | 723 | 8,7 mil | 0 | 0 |
| 404 | Pequenos com hospital local e muitos leitos SUS por habitante | 979 | 10,5 mil | 2,75 | 0,52 |
| 405 | Interior pouco urbanizado com hospital local, longe da sede | 1.147 | 18 mil | 1,63 | 0,46 |
| 406 | Urbanos e densos fora da sede, com hospital e mais planos | 624 | 44 mil | 1,26 | 0,66 |
| 407 | Sedes de região de saúde (referência hospitalar) | 434 | 91 mil | 1,89 | 1,28 |
| 400 | Distrito Federal (governo distrital, sem grupo de comparação) | 1 | — | — | — |

O ARI entre A e B é de 0,40: são cortes diferentes. O grupo 302, da Amazônia, não tem grupo próprio na B e se divide entre 405 e 402. Para ler distância e dispersão, use a A ou os vizinhos.

### 3.6 Validação

**Externa** (concordância com classificações oficiais, que não foram usadas na formação):

| Classificação | A: ARI | A: AMI | A: V de Cramér | B: ARI | B: AMI | B: V de Cramér |
|---|---|---|---|---|---|---|
| Porte | 0,24 | 0,31 | 0,47 | 0,18 | 0,31 | 0,48 |
| Estrato porte × PIB | 0,18 | 0,32 | 0,59 | 0,15 | 0,31 | 0,55 |
| Rural-urbano do IBGE | 0,17 | 0,26 | 0,41 | 0,12 | 0,21 | 0,35 |
| REGIC (grupo) | 0,11 | 0,20 | 0,36 | 0,08 | 0,18 | 0,34 |
| IED da APS | 0,17 | 0,25 | 0,49 | 0,14 | 0,24 | 0,50 |
| Região do país | 0,23 | 0,23 | 0,44 | 0,15 | 0,18 | 0,38 |

A associação é moderada (V entre 0,34 e 0,59), com sentido coerente. Exemplos: o 301 é 92% rural adjacente ou remoto; o 306 é 94% centros de zona ou acima na REGIC; o 304 tem 78% nos estratos 1 e 2 do IED. Os grupos não repetem nenhuma classificação oficial: a concordância não passa de 0,24 de ARI. É isso que justifica a camada 1.

**Homogeneidade dos indicadores do painel** (R² do indicador explicado pela classificação; "variância entre vizinhos" é a variância média entre os 20 vizinhos ÷ a variância total):

| Indicador | R² grupo A | R² grupo B | R² estrato porte × PIB | R² região de saúde | Variância entre vizinhos (A) | Variância no estrato |
|---|---|---|---|---|---|---|
| Internações por mil | 0,15 | 0,20 | 0,20 | 0,51 | 0,68 | 0,80 |
| Internações sensíveis à APS (%) | 0,04 | 0,19 | 0,05 | 0,37 | 0,84 | 0,95 |
| Gasto próprio por habitante | 0,44 | 0,46 | 0,67 | 0,56 | **0,23** | 0,33 |
| Mortalidade infantil | 0,11 | 0,11 | 0,16 | 0,16 | 0,78 | 0,84 |
| Pré-natal com 7 consultas | 0,10 | 0,06 | 0,09 | 0,54 | 0,67 | 0,91 |
| Equipes de APS por 10 mil | 0,33 | 0,34 | 0,42 | 0,32 | 0,49 | 0,58 |
| Médicos (CNES) por mil | 0,33 | 0,35 | 0,30 | 0,43 | 0,51 | 0,70 |
| Leitos SUS por mil (bloqueado na B) | 0,08 | 0,70 | 0,13 | 0,21 | 0,77 | 0,87 |
| % de internações fora (bloqueado na B) | 0,31 | 0,71 | 0,42 | 0,28 | 0,44 | 0,58 |

**Leitura:**
- Os grupos não "explicam" os desfechos. Isso é desejável: eles definem o contexto, e a variação que sobra é a que interessa à gestão.
- Para gasto e oferta, os **vizinhos** são a régua mais justa: no gasto próprio, sobram 23% da variância, contra 33% no estrato.
- Para os desfechos, a região de saúde e a UF explicam mais. Nesses casos, use os vizinhos com o filtro de UF ou de macrorregião.

**Vizinhos (A, Brasil).**
- Distância média P50 de 0,96, P99 de 1,98.
- 88% dos vizinhos estão no mesmo grupo; 75% têm o mesmo porte; 32% são da mesma UF.

## 4. Hospitais

Parecer do especialista em hospitais e SIH.

### 4.1 Universo e regras

**Universo.** Estabelecimentos do CNES em dezembro de cada ano, do grupo de unidade hospitalar (tipos 5, 7, 15 e 62), com leito de internação: 7.462 em 2025. São separados em dois universos:
- **SUS:** presta internação SUS no CNES (5.544);
- **sem atendimento SUS:** 1.918.

O perfil de atendimento vem das AIH aprovadas no ano, sem a AIH de continuação (tipo 5).

**Mínimo de produção: 50 AIH no ano.** Botega, Andrade e Guedes (2020) chamam de "praticamente inoperantes" os hospitais com menos de 50 internações por ano. A estabilidade do perfil entre 50 e 99 AIH é igual à de volumes maiores: correlação de 0,97 em `p_cir` entre 2024 e 2025.

O corte de 100 tiraria mais 132 hospitais gerais, 72% deles públicos e 92% pequenos. Os municípios sem nenhum hospital com produção passariam de 93 para 212. Com **menos de 365 AIH** (menos de 1 por dia), o hospital recebe a marca **"menos de 1 internação por dia"**: as taxas de evento raro ficam instáveis (Dimick, Welch e Birkmeyer, 2004). É uma marca, não um corte.

**Regras, em ordem** (vale a primeira que se aplica). "Com produção" quer dizer 50 AIH ou mais.

| Ordem | Grupo | Regra | Hospitais em 2025 |
|---|---|---|---|
| 1 | 10 Hospital-dia e cirurgia sem pernoite | Tipo 62; ou metade ou mais dos leitos de hospital-dia; ou, com produção, 70% de altas no mesmo dia e 80% de internações cirúrgicas | 205 |
| 2 | 11 Hospital psiquiátrico | Metade ou mais dos leitos de psiquiatria (47, 87); ou metade das AIH de tratamento em psiquiatria (03.03.17) | 110 |
| 3 | 12 Cuidados prolongados e reabilitação | Metade ou mais dos leitos de crônicos e reabilitação (34, 48); ou metade das AIH de longa permanência | 64 |
| 4 | 13 Maternidade | Com produção: 60% ou mais das AIH de parto, gestação ou recém-nascido com menos de 28 dias. Sem produção: 60% dos leitos obstétricos | 241 |
| 5 | 14 Hospital infantil | Com produção: 60% ou mais das AIH de menores de 15 anos. Sem produção: 60% dos leitos pediátricos | 116 |
| 6 | 15, 16, 17 Especializado (câncer, coração, outras áreas) | Com produção e 60% ou mais das AIH num grupo de diagnóstico, com a habilitação correspondente (oncologia 117, cardiologia 108, trauma 125 e 134) ou cadastro de hospital especializado (tipo 7) | 51, 35, 28 |
| 7 | 21, 22, 23 Pequeno hospital com parto, cirúrgico ou clínico | Com produção, até 50 leitos e sem UTI. Com parto: 52 partos ou mais no ano. Cirúrgico: 40% ou mais cirúrgico, sem a cesariana. Clínico: os demais | 758, 133, 1.182 |
| 8 | 31 a 35 Gerais (agrupamento) | Com produção e fora das regras acima | 1.701 |
| — | 41 Produção SUS muito baixa | 1 a 49 AIH | 127 |
| — | 42 Leito SUS sem internação no ano | 0 AIH: confira o cadastro | 748 |
| — | 51 a 59 Sem atendimento SUS | Só estrutura: hospital-dia, psiquiátrico, maternidade, infantil, cuidados prolongados e gerais por porte (até 50 leitos sem UTI, até 50 com UTI, 51 a 150, mais de 150) | 1.963 |

Os 117 hospitais de até 50 leitos **com UTI** vão para o agrupamento dos gerais, não para os pequenos hospitais. A definição de pequeno hospital (até 50 leitos) segue Ugá e López (2007). Para o subtipo "com parto", foi usado 1 parto por semana (52 por ano), um limiar mais exigente que o de 12 partos por ano usado por Silva et al. (2014) para definir a rede de atenção ao parto: com 12, seriam 1.082 hospitais.

### 4.2 Agrupamento dos gerais (1.718 hospitais em 2025)

**Variáveis** (escore z no universo dos gerais do ano):
- porte: ln(1 + leitos de internação);
- % de leitos de UTI;
- ln(1 + grupos de habilitação);
- % cirúrgico sem a cesariana;
- % de alta complexidade;
- amplitude do perfil: entropia dos capítulos da CID principal, com a correção de Miller-Madow;
- % obstétrico.

**Ficam de fora, de propósito:**
- permanência, ocupação, mortalidade e valor médio da AIH: são resultados, comparados depois dentro do grupo;
- % de pacientes de fora: mostrado ao lado, como contexto;
- número de procedimentos e volume: porte já entra;
- tomógrafo e ressonância: redundantes com as habilitações.

**Escolha de k** (critério: todos os grupos com Jaccard ≥ 0,75 e equilíbrio entre detalhe e estabilidade temporal):

| k | Silhueta | CH | DB | BIC | Jaccard médio | Jaccard mínimo | Menor grupo | Winsor (ARI) | Ward → k-means (ARI) |
|---|---|---|---|---|---|---|---|---|---|
| 3 | 0,231 | 448 | 1,54 | 16.077 | 0,90 | 0,84 | 257 | 0,96 | 0,96 |
| 4 | 0,239 | 411 | 1,45 | 15.376 | 0,72 | 0,57 | 72 | 0,95 | 0,51 |
| **5** | 0,206 | 405 | 1,39 | 12.828 | **0,82** | **0,79** | 66 | **0,96** | 0,86 |
| 6 | 0,214 | 389 | 1,33 | 8.544 | 0,69 | 0,48 | 68 | 0,97 | 0,60 |
| 7 | 0,205 | 382 | 1,30 | 8.783 | 0,82 | 0,77 | 58 | 0,96 | 0,98 |
| 8 | 0,209 | 367 | 1,33 | 7.529 | 0,76 | 0,67 | 55 | 0,93 | 0,89 |

Grupos em outro ano diferentes dos de 2025, com centróides fixos e sem a regra dos 2 anos:

| | 2024 | 2023 | 2022 | 2019 |
|---|---|---|---|---|
| k = 5 | 7,4% | 10,1% | 14,2% | 20,1% |
| k = 7 | 10,1% | 13,9% | 17,9% | 24,3% |

**Decisão: k = 5.**
- k = 3 é o mais estável, mas junta o hospital de alta complexidade concentrada com o de referência.
- k = 7 cria um grupo de 102 hospitais clínicos de longa permanência, que a regra de cuidados prolongados não pegou, e muda mais no tempo.

A solução é sensível à padronização pela amplitude (ARI de 0,44) e aos postos (0,38). É robusta à winsorização (0,96) e à troca de leitos totais por leitos SUS (0,81).

| Código | Grupo | Hospitais (2025) | Leitos (mediana) | Leitura |
|---|---|---|---|---|
| 31 | Hospital geral clínico, sem UTI | 482 | 60 | Poucas habilitações; cerca de 16% cirúrgico |
| 32 | Hospital geral cirúrgico com UTI | 308 | 80 | Cerca de 65% cirúrgico; perfil concentrado; metade dos pacientes de fora |
| 33 | Hospital geral com parto | 476 | 87 | Perfil amplo; cerca de 20% obstétrico |
| 34 | Hospital geral de alta complexidade concentrada | 63 | 118 | Cerca de metade das AIH de alta complexidade; perfil estreito |
| 35 | Hospital geral de referência | 372 | 206 | UTI, cerca de 10 grupos de habilitação; perfil amplo |

**Homogeneidade.** Os grupos explicam o que não entrou na formação, mais que o porte em 4 faixas:

| Indicador | R² do grupo | R² do porte em 4 faixas |
|---|---|---|
| Valor médio da AIH | 0,52 | 0,20 |
| % com UTI | 0,13 | 0,07 |
| % de pacientes de fora | 0,13 | 0,03 |
| Permanência | 0,08 | 0,09 |

A mortalidade bruta quase não é explicada (R² de 0,02): é para comparar com cautela, sem ajuste de risco (Mohammed et al., 2009; Lilford et al., 2004).

### 4.3 Classificação anual e regra dos 2 anos

O grupo é calculado em todo ano, de 2008 a 2025. O **grupo publicado** só muda quando o novo grupo é observado em **2 anos seguidos**: o perfil de um ano é ruidoso (Bailit e Garrett, 2004).

- Os anos de 2020 e 2021 não confirmam nem quebram uma mudança.
- A regra só segura mudanças dentro do universo SUS com produção (grupos 10 a 35). Mudar de universo (deixar de prestar SUS, ficar sem produção ou voltar a ter) entra direto, para o hospital não ser comparado com o universo errado.
- Um hospital novo, ou que volta depois de 2 anos ou mais fora, entra direto no grupo observado.
- O painel mostra sempre o grupo observado no ano (`grupo_ano`) e a marca **em transição**: 8% dos hospitais em 2025.

Se uma regra mudar, a série inteira é refeita: a versão muda.

### 4.4 Vizinhos e comparação

**Os 15 hospitais mais parecidos** são procurados dentro do mesmo bloco:
- todos os gerais (31 a 35) formam um bloco;
- todos os pequenos hospitais (21 a 23) formam outro;
- nos especializados e nos sem atendimento SUS, o bloco é o próprio grupo.

A distância usa as variáveis dos gerais. No universo sem atendimento SUS, só a estrutura. A marca "sem pares próximos" vale quando a distância média passa do P99: 60 hospitais.

**Comparação** (`painel.hospital_comparacao`): permanência, % de óbito, valor médio da AIH, % com UTI, % de pacientes de fora, % obstétrico, % cirúrgico e % de alta complexidade. Cada indicador aparece ao lado do P10 ao P90 do grupo (tipo 1) ou dos vizinhos (tipo 2), sem ranking, só para hospitais com 50 AIH ou mais.

O perfil que forma o grupo **não é comparado**, nem com o grupo nem com os vizinhos (que usam as mesmas variáveis): nos gerais, o % cirúrgico, o % de alta complexidade e o % obstétrico; no hospital-dia, o % cirúrgico; nas maternidades, o % obstétrico; nos pequenos hospitais, o % cirúrgico e o % obstétrico.

### 4.5 Possíveis trocas de CNES (lista para revisão manual)

Um hospital que fecha e reabre com outro código CNES (mudança de mantenedora, de natureza jurídica ou recadastramento) quebra a série: o código antigo some e o novo começa do zero, às vezes em outro grupo. Por decisão de 25/12/2026, **nada é juntado automaticamente**: a sincronização monta uma lista de pares prováveis (`painel.hospital_trocas_cnes`, um registro por par, partição pelo ano em que o novo começou) para alguém conferir no cadastro do CNES.

**Critério** (todos obrigatórios), sobre as AIH processadas dos anos com grupos de hospitais (sem as de continuação):
1. os dois CNES têm 50 internações ou mais na série;
2. **mesmo município** de internação (o mais frequente de cada um);
3. **meses próximos**: o novo começa entre 3 meses antes e 6 meses depois do último mês com internação do antigo (a sobreposição curta cobre a transição);
4. o antigo para pelo menos 3 meses antes do fim da série, e o novo começa pelo menos 3 meses depois do início (para não confundir com a borda dos dados);
5. **mesmo endereço** (coordenadas do cadastro do CNES a até 300 m) **ou nome parecido** (2/3 ou mais das palavras significativas do nome mais curto em comum, sem as genéricas, como hospital, municipal, santa casa e maternidade);
6. ficam de fora os hospitais de campanha e as unidades temporárias da covid (nome com COVID, CAMPANHA, CORONAVÍRUS ou SÍNDROME GRIPAL).

**Indícios registrados em cada par:** `mesmo_endereco`, `nome_parecido`, `perfil_parecido` (internações por mês até 2 vezes maiores ou menores e soma das diferenças das proporções de internações cirúrgicas, de parto, de alta complexidade e pediátricas de até 0,3) e `mesma_mantenedora` (mesmo CNPJ básico do responsável; só indício, porque a prefeitura mantém muitos estabelecimentos). A **força** é 1 (alta) quando há endereço e nome, ou um deles com perfil parecido; e 2 (média) quando há só um dos dois. O painel mostra também os meses entre os dois, as internações por mês e o grupo de comparação de cada um.

A lista é só um ponto de partida: um mesmo CNES antigo pode aparecer com mais de um novo, e hospitais vizinhos de verdade (no mesmo complexo) podem entrar. O CSV de revisão, com os nomes do cadastro, sai de `tipologias.exportar_trocas_csv`.

## 5. Implementação e versionamento

| Peça | Papel |
|---|---|
| `tools/tipologias_ajustar.py` | Ajuste (scikit-learn, fora do Tabulador): grava `tabsus/tipologias_modelo.py` com a versão, o ano-base, os centróides, os tamanhos, o P99 dos vizinhos e a margem de fronteira |
| `tabsus/tipologias.py` | Aplicação em SQL (DuckDB) a cada sincronização: variáveis, atribuição, vizinhos, regras dos hospitais, regra dos 2 anos e comparação dos hospitais |
| `painel_municipio.sincronizar` | Monta os painéis, chama `tipologias.sincronizar` e refaz a comparação de todos os anos quando os grupos mudam |

Fatos: `painel.tipologia_municipio`, `painel.tipologia_vizinhos`, `painel.tipologia_hospital`, `painel.tipologia_hospital_vizinhos`, `painel.hospital_comparacao`, `painel.hospital_trocas_cnes` (lista para revisão), e os tipos de referência 3 a 6 em `painel.comparacao_estrato`.

Todas as linhas trazem a coluna `versao` (hoje, 2026.2). A assinatura das entradas (painel municipal, população por idade, CNES de dezembro, SIH, e-Gestor, referências, e o conteúdo de `tipologias.py` e `tipologias_modelo.py`) decide quando refazer. Se o ano-base da versão não tiver dados classificáveis, a sincronização falha e avisa, sem refazer nada. Os vizinhos de anos-base antigos são apagados. Os desempates de distância são arredondados a 9 casas e resolvidos pelo código, para o resultado não depender da ordem do cálculo paralelo.

**Atualização anual** (decisão de 25/12/2026). Uma vez por ano sai uma nova versão, com novo ano-base, depois do fechamento do SIH do ano: pela regra M+6, a competência de dezembro do ano Y só conta a partir de 1º de junho de Y+1. A sincronização (`painel_municipio.sincronizar` → `tipologias.sincronizar`) confere isso a cada rodada (`tipologias.ano_base_pendente`): quando o ano seguinte ao ano-base já fechou e é classificável (receita declarada para 95% dos municípios e SIH carregado), registra um aviso no painel (menu ⋯ › Avisos) com o comando do ajuste. Até o ajuste, os grupos seguem na versão em vigor, aplicada a todos os anos. Passos da nova versão:
1. `python -I tools/tipologias_ajustar.py --versao AAAA.N --ano-base Y --ka 6 --kb 7 --kh 5` (precisa de numpy e scikit-learn; grava `tabsus/tipologias_modelo.py`);
2. conferir a estabilidade (Jaccard bootstrap ≥ 0,75 em todos os grupos) e os nomes dos grupos; se o k mudar, rever os nomes com o sanitarista;
3. a próxima sincronização refaz a série inteira (a versão entra na assinatura) e os vizinhos do novo ano-base.

Os centróides de uma versão nunca mudam. As referências de território (Censo 2022, rural-urbano 2017, REGIC 2018) só mudam quando o IBGE publicar novas edições.

## 6. Indicadores bloqueados e com aviso

Tabela `sih_aux.painel_tipologia_bloqueios`. **Bloqueado:** o indicador não é comparado na referência, porque entrou na formação dos grupos ou é espelho de uma variável dela.

| Tipologia | Bloqueados | Com aviso de leitura |
|---|---|---|
| A | cobertura de planos; receita corrente por habitante | gasto próprio por habitante (total e por SUS-dependente); despesa com saúde por habitante; % aplicado em saúde; dependência de transferências; internações e leitos por SUS-dependente; % de internações fora; ressarcimento; mortalidade geral |
| B | os da A, mais leitos SUS por mil (total e por SUS-dependente), % de internações fora (do município, da região e da macrorregião: espelho da atração) e, desde a versão 2026.2, internações por mil (total e por SUS-dependente), internações sensíveis à APS (taxa e %) e % de internações no privado | os da A, mais médicos por mil, equipes da APS por 10 mil e custeio federal da APS por habitante (efeito da regra de financiamento) |

Se o painel ganhar indicadores de internações por ocorrência ou de produção hospitalar, eles entram no bloqueio da B.

**Aviso do painel:** "Grupos de comparação: reúnem municípios com condições parecidas para o SUS (porte, território, população, dependência do SUS, receita e posição na região de saúde e, na tipologia B, leitos e papel na rede hospitalar). Não são tipos naturais, não medem desempenho nem qualidade da gestão e não formam ranking."

## 7. Alternativas descartadas

| Alternativa | Por que não |
|---|---|
| Uma tipologia só, com APS e desfechos | Circular: compara o resultado com quem tem o mesmo resultado |
| Componentes principais antes do k-means | Perde a leitura das variáveis; o VIF já era aceitável |
| Mistura gaussiana ou Ward como método final | Menos estáveis (Jaccard mais baixo) e pouco concordantes entre si |
| Padronização pela amplitude, robusta ou por postos | Escolhida a priori a régua do escore z (a da ONS); as alternativas mudam a solução (ARI de 0,40 a 0,84), o que está registrado como limitação |
| Régua absoluta (centróides em valores reais) | Os municípios "migrariam" juntos com o crescimento da receita e da urbanização |
| Sede da região pela produção (a que mais interna) | Põe produção do SIH na tipologia A |
| IBP na formação | Colinear com a dependência do SUS e de 2010 |
| Corte de 100 AIH nos hospitais | Tira hospitais pequenos e públicos, sem ganho de estabilidade |
| Permanência, ocupação, mortalidade e valor da AIH na formação dos grupos de hospitais | São resultado: seriam comparados com eles mesmos |
| Tipologias de estudos brasileiros: Calvo et al. (2016) e Willemann et al. (2019) | Análise fatorial com quartis, não agrupamento; incluem indicadores de saúde que, aqui, são resultado |
| Tipologias de estudos brasileiros: Viana et al. (2015) e Duarte et al. (2015) | Feitas para regiões de saúde, não para municípios; Duarte et al. fixaram k = 5 a priori |

## 8. Limitações

1. **Sem estrutura natural:** os grupos cortam um contínuo, e quem está na fronteira (cerca de 10%) pode mudar com pouco. Use a marca de fronteira e os vizinhos.
2. **Sensibilidade à padronização** (seção 3.4).
3. **Sede da região pela população:** em regiões metropolitanas e no Entorno do DF, a sede pela população pode não ser a referência real. Na tipologia B, essas sedes levam a marca "sede que atrai menos que a demanda" (seção 3.2).
4. **Hospitais:**
   - o CNES pode ter leitos desatualizados, e 748 hospitais SUS não tiveram nenhuma internação em 2025;
   - a mortalidade é bruta, sem ajuste de risco;
   - trocas de CNES (fechamento e reabertura com outro código) quebram a série e não são reconciliadas automaticamente; os pares prováveis vão para a lista de revisão manual (seção 4.5).
5. **IBP:** a média municipal ponderada pela população é cálculo nosso, sobre dados de 2010.
6. **Antes de 2016**, não há grupos de municípios: falta receita declarada para 95% deles na série do painel. Os grupos de hospitais vão de 2008 a 2025.
7. **Vizinhos fixos no ano-base:** nos anos antigos, a comparação com os vizinhos usa os vizinhos de 2025. A comparação com os vizinhos dos municípios só existe nos anos com grupos (2016 a 2019 e 2022 a 2025).
8. **São Paulo** está sozinho na sua macrorregião de saúde: não tem vizinhos no escopo "mesma macrorregião". RR e AP têm menos de 20 municípios: no escopo "mesma UF", têm 14 ou 15 vizinhos.

## 9. Referências

Referências conferidas pelo agente bibliográfico. Os DOIs foram resolvidos.

1. Allik M, Pinto-Júnior EP, Ramos D, et al. A small area deprivation index for monitoring and evaluating health inequalities in a diverse, low and middle income country: the Índice Brasileiro de Privação (IBP). Int J Popul Data Sci. 2025;10(3). doi:10.23889/ijpds.v10i3.2974. Dados: doi:10.5525/gla.researchdata.980.
2. Arbelaitz O, Gurrutxaga I, Muguerza J, Pérez JM, Perona I. An extensive comparative study of cluster validity indices. Pattern Recognit. 2013;46(1):243-56. doi:10.1016/j.patcog.2012.07.021.
3. Arthur D, Vassilvitskii S. k-means++: the advantages of careful seeding. In: Proc 18th ACM-SIAM SODA. 2007. p. 1027-35.
4. Bailit JL, Garrett JM. Stability of risk-adjusted primary cesarean delivery rates over time. Am J Obstet Gynecol. 2004;190(2):395-400. doi:10.1016/j.ajog.2003.07.024.
5. Botega LA, Andrade MV, Guedes GR. Profile of general hospitals in the Unified Health System. Rev Saude Publica. 2020;54:82. doi:10.11606/s1518-8787.2020054001982.
6. Brasil. Ministério da Saúde. Portaria GM/MS nº 3.493, de 10 de abril de 2024 (IED da APS).
7. Calvo MCM, Lacerda JT, Colussi CF, Schneider IJC, Rocha TAH. Estratificação de municípios brasileiros para avaliação de desempenho em saúde. Epidemiol Serv Saude. 2016;25(4):767-76. doi:10.5123/S1679-49742016000400010.
8. Caliński T, Harabasz J. A dendrite method for cluster analysis. Commun Stat. 1974;3(1):1-27. doi:10.1080/03610927408827101.
9. Cruz WGN, Barros RD, Souza LEPF. Financiamento da saúde e dependência fiscal dos municípios brasileiros entre 2004 e 2019. Cienc Saude Colet. 2022;27(6):2459-69. doi:10.1590/1413-81232022276.15062021.
10. Davies DL, Bouldin DW. A cluster separation measure. IEEE Trans Pattern Anal Mach Intell. 1979;PAMI-1(2):224-7. doi:10.1109/TPAMI.1979.4766909.
11. Dimick JB, Welch HG, Birkmeyer JD. Surgical mortality as an indicator of hospital quality: the problem with small sample size. JAMA. 2004;292(7):847-51. doi:10.1001/jama.292.7.847.
12. Duarte CMR, Pedroso MM, Bellido JG, Moreira RS, Viacava F. Regionalização e desenvolvimento humano: uma proposta de tipologia de Regiões de Saúde no Brasil. Cad Saude Publica. 2015;31(6):1163-74. doi:10.1590/0102-311X00097414.
13. Fontenelle LF, Sarti TD, Camargo MBJ, Maciel ELN, Barros AJD. Utilization of the Brazilian public health system by privately insured individuals: a literature review. Cad Saude Publica. 2019;35(4):e00004118. doi:10.1590/0102-311X00004118.
14. Fraley C, Raftery AE. Model-based clustering, discriminant analysis, and density estimation. J Am Stat Assoc. 2002;97(458):611-31. doi:10.1198/016214502760047131.
15. Gower JC. A general coefficient of similarity and some of its properties. Biometrics. 1971;27(4):857-71. doi:10.2307/2528823.
16. Hennig C. Cluster-wise assessment of cluster stability. Comput Stat Data Anal. 2007;52(1):258-71. doi:10.1016/j.csda.2006.11.025.
17. Hennig C. What are the true clusters? Pattern Recognit Lett. 2015;64:53-62. doi:10.1016/j.patrec.2015.04.009.
18. Hennig C, Liao TF. How to find an appropriate clustering for mixed-type variables with application to socio-economic stratification. J R Stat Soc Ser C Appl Stat. 2013;62(3):309-69. doi:10.1111/j.1467-9876.2012.01066.x.
19. Hubert L, Arabie P. Comparing partitions. J Classif. 1985;2(1):193-218. doi:10.1007/BF01908075.
20. IBGE. Classificação e caracterização dos espaços rurais e urbanos do Brasil: uma primeira aproximação. Rio de Janeiro: IBGE; 2017.
21. IBGE. Regiões de influência das cidades: 2018. Rio de Janeiro: IBGE; 2020.
22. Lilford R, Mohammed MA, Spiegelhalter D, Thomson R. Use and misuse of process and outcome data in managing performance of acute medical care: avoiding institutional stigma. Lancet. 2004;363(9415):1147-54. doi:10.1016/S0140-6736(04)15901-1.
23. Lima LD. Conexões entre o federalismo fiscal e o financiamento da política de saúde no Brasil. Cienc Saude Colet. 2007;12(2):511-22. doi:10.1590/S1413-81232007000200027.
24. Malta DC, Stopa SR, Pereira CA, Szwarcwald CL, Oliveira M, Reis AC. Cobertura de planos de saúde na população brasileira, segundo a Pesquisa Nacional de Saúde, 2013. Cienc Saude Colet. 2017;22(1):179-90. doi:10.1590/1413-81232017221.16782015.
25. Milligan GW, Cooper MC. An examination of procedures for determining the number of clusters in a data set. Psychometrika. 1985;50(2):159-79. doi:10.1007/BF02294245.
26. Milligan GW, Cooper MC. A study of standardization of variables in cluster analysis. J Classif. 1988;5(2):181-204. doi:10.1007/BF01897163.
27. Mohammed MA, Deeks JJ, Girling A, et al. Evidence of methodological bias in hospital standardised mortality ratios: retrospective database study of English hospitals. BMJ. 2009;338:b780. doi:10.1136/bmj.b780.
28. Office for National Statistics. Clustering similar local authorities and statistical nearest neighbours in the UK, methodology. Newport: ONS; 2025.
29. Oliveira EXG, Carvalho MS, Travassos C. Territórios do Sistema Único de Saúde: mapeamento das redes de atenção hospitalar. Cad Saude Publica. 2004;20(2):386-402. doi:10.1590/S0102-311X2004000200006.
30. Oliveira EXG, Travassos C, Carvalho MS. Acesso à internação hospitalar nos municípios brasileiros em 2000: territórios do Sistema Único de Saúde. Cad Saude Publica. 2004;20 Supl 2:S298-309. doi:10.1590/S0102-311X2004000800023.
31. Pedregosa F, Varoquaux G, Gramfort A, et al. Scikit-learn: machine learning in Python. J Mach Learn Res. 2011;12:2825-30.
32. Rousseeuw PJ. Silhouettes: a graphical aid to the interpretation and validation of cluster analysis. J Comput Appl Math. 1987;20:53-65. doi:10.1016/0377-0427(87)90125-7.
33. Schisterman EF, Cole SR, Platt RW. Overadjustment bias and unnecessary adjustment in epidemiologic studies. Epidemiology. 2009;20(4):488-95. doi:10.1097/EDE.0b013e3181a819a1.
34. Silva et al. Rev Saude Publica. 2014;48:682. doi:10.1590/s0034-8910.2014048004605. Usada para o limiar de partos da rede de atenção ao parto.
35. Steinley D. K-means clustering: a half-century synthesis. Br J Math Stat Psychol. 2006;59(Pt 1):1-34. doi:10.1348/000711005X48266.
36. Struyf A, Hubert M, Rousseeuw PJ. Clustering in an object-oriented environment. J Stat Softw. 1997;1(4). doi:10.18637/jss.v001.i04. Tabela 2: faixas da silhueta, ditas "subjetivas" pelos autores.
37. Tibshirani R, Walther G, Hastie T. Estimating the number of clusters in a data set via the gap statistic. J R Stat Soc Series B Stat Methodol. 2001;63(2):411-23. doi:10.1111/1467-9868.00293.
38. Ugá MAD, López EM. Os hospitais de pequeno porte e sua inserção no SUS. Cienc Saude Colet. 2007;12(4):915-28. doi:10.1590/S1413-81232007000400013.
39. Veras R. Envelhecimento populacional contemporâneo: demandas, desafios e inovações. Rev Saude Publica. 2009;43(3):548-54. doi:10.1590/S0034-89102009000300020.
40. Viana ALd'A, Bousquat A, Pereira APCM, et al. Tipologia das regiões de saúde: condicionantes estruturais para a regionalização no Brasil. Saude Soc. 2015;24(2):413-22. doi:10.1590/S0104-12902015000200002.
41. Ward JH Jr. Hierarchical grouping to optimize an objective function. J Am Stat Assoc. 1963;58(301):236-44. doi:10.1080/01621459.1963.10500845.
42. Willemann MCA, Medeiros JM, Lacerda JT, Calvo MCM. Atualização intercensitária de estratificação de municípios brasileiros para avaliação de desempenho em saúde, 2015. Epidemiol Serv Saude. 2019;28(3):e2018377. doi:10.5123/S1679-49742019000300004.

**Nota sobre as fontes:** as faixas de Hennig (2007) usadas aqui são só "≤ 0,5 dissolvido" e "> 0,75 bom"; as faixas intermediárias vêm da documentação do pacote fpc. As faixas da silhueta vêm de Struyf, Hubert e Rousseeuw (1997), não de Kaufman e Rousseeuw (1990).
