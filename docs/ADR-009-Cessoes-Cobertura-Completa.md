# ADR-009 — Cessões imobiliárias: cobertura completa
## Oráculo Imobiliário BR

**Status:** ✅ **Aprovado e publicado** — Kenny Wilson, 29/11/2026 ("aprovo #138" no site; este registro em PR próprio).
**Data:** 2026-11-29
**Referência:** ADR-003 (o Oráculo não indica advogado); ADR-006; ADR-008; PRs #137 e #138 do site
**Redação:** Claude

---

## Contexto

Ao testar a nova busca "Escreva com suas palavras" (PR #137), o Kenny pediu a revisão de todos os tipos de cessão imobiliária: "o Oráculo precisa demonstrar cobertura total". A natureza `cessao_direitos` cobria a cessão de contrato de compra, a de herança e os casos sem matrícula.

## Método

Leitura, no planalto.gov.br em 29/11/2026, de:
- Código Civil, arts. 1.196 a 1.510-E: todo artigo que fala em ceder, cessão, transferir, transmitir ou alienar;
- Lei 6.015/1973, art. 167: todos os itens que citam cessão;
- Leis 4.591/1964, 6.766/1979, 9.514/1997, 10.150/2000, 10.257/2001, 13.465/2017; DL 271/1967; DL 3.365/1941; MP 2.220/2001; CTN, art. 35.

Na Lei 4.591/1964, art. 32, § 2º, o Planalto mostra a anotação "(Revogado pela MP 1.085/2021)" riscada: a revogação não foi mantida na conversão, e vale a redação da Lei 10.931/2004.

## Decisão

A pergunta "Cessão de quê?" passa a cobrir 13 tipos, cada um com nota da lei. A tabela completa está em `biblioteca/matrizes/matriz_naturezas_especificas.json`, chave `tipos_de_cessao`.

| Tipo | Base legal | Caminho |
|---|---|---|
| Contrato de compra (gaveta) | Lei 6.015, art. 167, I, 9; CC 1.418 | N1 / N0 |
| Herança | CC 1.793 a 1.795 | N2.5 |
| Loteamento sem registro | Lei 6.766, art. 37 | N3.5 |
| Imóvel financiado | Lei 9.514, art. 29; Lei 10.150, art. 20 | N1 |
| Loteamento registrado | Lei 6.766, art. 31 | N1 |
| Imóvel na planta | Lei 4.591, art. 32, § 2º | N1 |
| Superfície | CC 1.369, 1.372, 1.373; Lei 10.257, arts. 21 e 22 | N1 |
| Imissão provisória na posse | DL 3.365, art. 15, § 4º; Lei 6.015, art. 167, I, 36 | N1 (posse) |
| Multipropriedade | CC 1.358-I, III; 1.358-L | N1 |
| Laje | CC 1.510-A, §§ 3º e 6º; 1.510-D | N1 |
| Exercício do usufruto | CC 1.393 | sem caminho até a matrícula |
| CDRU, CUEM, legitimação de posse | DL 271, art. 7º, § 4º; MP 2.220, art. 7º; Lei 13.465, art. 25, § 1º | sem caminho até a matrícula |

Já cobertas em outro ponto: cessão de posse (natureza `escritura_posse`; CC 1.206 e 1.207) e terreno de marinha (marcação de marinha; DL 2.398, art. 3º).

Fora do escopo do cliente final, avaliadas e registradas: cessão de crédito com garantia real (CC 286; Lei 9.514, art. 28; Lei 6.015, art. 167, II, 21) e anticrese (CC 1.506). São operações entre credores.

## ITBI na cessão

A ficha do STF, Tema 1124, ainda sem mérito no portal do STF (conferido em 29/11/2026), passa a mostrar também o CTN, art. 35, III, na redação da LC 227/2026: o ITBI tem como fato gerador "a cessão inter vivos, por ato oneroso, de direitos relativos às transmissões referidas nos incisos I e II deste caput". As duas fontes ficam lado a lado, sem conclusão do Oráculo (Regra 4).

## Regras

1. Opções novas entram no fim da lista. Códigos de Raio-X já salvos continuam abrindo o caso certo. "Não sei" é mostrado por último.
2. Opção sem caminho até a matrícula (usufruto, concessão, legitimação) mostra "Sem caminho de cartório" e a nota.
3. A busca por texto (`lib/oraculo-situacao.js`) reconhece os termos populares de cada tipo.
4. Golden de custos: 1.938 casos iguais; 4 de herança mudaram só pela nota; 36 casos novos.
