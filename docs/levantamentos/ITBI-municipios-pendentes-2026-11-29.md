# Levantamento: ITBI dos municípios ainda sem lei conferida
## Oráculo Imobiliário BR — 29/11/2026

Situação na base do site (`data/oraculo-calculadora.json`): **27 municípios com lei conferida**, 3 "a confirmar" (Jequiá da Praia, Porto de Pedras, Teotônio Vilela) e **72 sem dado**. Total pendente: 75.

Regra: só entra na base com lei, artigo, trecho literal, link oficial e data (padrão Penedo). Pista sem texto lido fica aqui, **NÃO VERIFICADO**.

## Fontes tentadas em 29/11/2026

1. **Busca na web** por Código Tributário + ITBI de cada município: poucas prefeituras pequenas publicam o código.
2. **Diário Oficial dos Municípios de Alagoas (AMA, diariomunicipal.com.br/ama)**, busca por município e por "Imposto sobre a Transmissão" e "Código Tributário" em todas as matérias desde 2009:
   - 42 dos 71 municípios pesquisados não têm nenhuma lei que cite o Código Tributário no Diário da AMA;
   - 29 têm leis que **alteram** o código, mas nenhum código completo publicado com o capítulo do ITBI;
   - Major Isidoro, Paripueira, São Brás e União dos Palmares não aparecem como entidade no Diário da AMA.
3. **Portais de transparência** (Coruripe, Porto de Pedras): o código aparece só como ementa, sem arquivo.
4. **Tabela enviada pelo Kenny** ("Tabela_Legislacao_Municipal_Alagoas_Oraculo.docx", 29/11/2026), conferida item a item abaixo.

## Conferência da tabela do Kenny contra a base

| Município | Tabela diz | Base do Oráculo (conferida) | Resultado |
|---|---|---|---|
| Maceió | Leis 4.486/1996 e 6.685/2017; ITBI 2% a 3% | Lei 6.685/2017, arts. 162 e 164 | confere (3%; 2% é o desconto de 30 dias) |
| Arapiraca | Lei 2.342/2003 | Lei 2.342/2003, art. 212 | confere |
| Marechal Deodoro | Leis 1.216/2017 e 1.359/2021; 3%, 0,5% MCMV | igual | confere |
| Maragogi | Lei 741/2021; 2% geral, 1% SFH | Lei 741/2021, art. 18 | confere |
| Passo de Camaragibe | Lei 001/2017 | LC 01/2017, art. 221 | confere |
| Santana do Ipanema | Lei 1.190/2023 | Lei 1.190/2023, art. 224 | confere |
| Palmeira dos Índios | Lei 1.862/2010 consolidada | Lei 1.862/2010, art. 250 (redação Lei 2.018/2015) | confere |
| Penedo | Lei 1.789/2022 | Lei 1.789/2022, art. 250 | confere |
| Japaratinga | Lei 558/2017 | **Lei 778/2025**, art. 211 | tabela desatualizada: vale a de 2025 |
| São Miguel dos Campos | Lei 711 | **Lei 1.399/2014**, art. 212 | divergência: a base usa a 1.399/2014 já conferida; a Lei 711 é anterior |
| Coruripe | Lei 733/1997 | (sem dado) | **conflito**: a Lei 733/1997 instituiu o código (ementa no portal, sem arquivo), mas decreto municipal de 17/02/2025 no Diário Oficial de Coruripe cita a **Lei 1.175/2010** "que instituiu o Código Tributário Municipal". Pista: 1.175/2010. NÃO VERIFICADO (texto não encontrado) |
| Rio Largo, Delmiro Gouveia, S. Miguel dos Milagres | "código vigente" | já conferidos (LC 002/2025; Lei 1.382/2022; Lei 509/2017) | base mais completa |
| Barra de São Miguel, Pilar, Paripueira, Porto de Pedras, União dos Palmares, Teotônio Vilela, Campo Alegre | "código vigente", sem número | (sem dado ou a confirmar) | sem lei identificada na tabela |

A tabela traz também Planos Diretores e Códigos de Obras: ficam registrados como pista para o módulo de regularização, NÃO VERIFICADOS.

## Pistas por município (NÃO VERIFICADO)

| Município | Pista | De onde |
|---|---|---|
| Coruripe | Código Tributário: Lei 1.175/2010 (substituiu a Lei 733/1997) | Diário Oficial de Coruripe, decreto de 17/02/2025; portal da transparência |
| Barra de São Miguel | Código Tributário: Lei 530/2013 | notícia oficial da Prefeitura (barradesaomiguel.al.gov.br/noticia/242) |
| Porto de Pedras | Código Tributário provável: Lei 695/2018 (citada pela Lei 797/2023 sobre parcelamento de tributos) | portal da transparência |
| Teotônio Vilela, Campo Alegre | leis de incentivo citam isenção de ITBI (Leis 931/2015 e 971/2020), não a alíquota | Diário da AMA |

## Próximo passo recomendado

Para os municípios sem código publicado, o caminho seguro é o **pedido pela Lei de Acesso à Informação (Lei 12.527/2011)** a cada Prefeitura, pedindo o texto vigente do Código Tributário e do capítulo do ITBI. O Oráculo continua mostrando "sem dado" até o texto chegar.
