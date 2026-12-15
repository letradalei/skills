---
name: pesquisa
description: Pesquisa e cita legislação (federal, estadual, municipal e infralegal) e jurisprudência brasileiras, com verificação de vigência, observações editoriais e fontes verificáveis. Skill-base carregada pelas peças para qualquer busca jurídica.
metadata:
  version: "0.3.0"
---

# Pesquisa Jurídica, Letra da Lei (MCP)

Skill-base de toda consulta à lei e à jurisprudência brasileiras. As outras skills da Letra da Lei (petição inicial, contestação, fundamentação, análise processual) **carregam esta** para buscar e citar. Aqui ficam as ferramentas, os campos retornados e as verificações obrigatórias antes de citar.

## Pré-requisito

O servidor MCP **`letradalei`** deve estar conectado (`https://mcp.letradalei.com/mcp`; login no primeiro uso). Verifique antes de começar. Se não estiver, avise o usuário e pare: não responda de memória.

## Quando usar

- O usuário pergunta o que a lei brasileira diz sobre um tema, ou precisa localizar um artigo, código ou estatuto.
- É preciso jurisprudência (súmulas, temas, IRDR/IAC, orientações jurisprudenciais, acórdãos) ou conferir se um precedente ainda vale.
- Uma peça precisa de fundamentação verificada (as skills de redação carregam esta).

## Quando não usar

**Aconselhamento jurídico ou prognóstico.** Esta skill recupera e cita fontes; quem aplica aos fatos é o(a) advogado(a) habilitado(a).

## Regra absoluta

**Pesquise primeiro, responda depois.** Nunca cite artigo ou precedente de memória: leis mudam (ex.: a Lei 14.905/2024 alterou os arts. 389 e 406 do CC) e a redação que o modelo conhece pode estar desatualizada ou errada. Fundamente a resposta no texto recuperado.

## Ferramentas

Os nomes terminam assim, qualquer que seja o prefixo que o host acrescente.

| Para quê | Ferramenta |
|---|---|
| Lei federal (CF, emendas, leis, MPs, decretos) | `legislacao___buscar_federal` |
| Resoluções, instruções normativas, portarias, regimentos e normas de agências e conselhos (CNJ, BCB, CMN, ANS, ANEEL, OAB, ...) | `legislacao___buscar_infralegal` (`autoridade` obrigatória) |
| Lei estadual (constituições estaduais, RICMS, ...) | `legislacao___buscar_estadual` (`uf` obrigatória) |
| Lei municipal | `legislacao___buscar_municipal` (`municipio` obrigatório) |
| Jurisprudência federal: STF, STJ, TST, TSE, STM, TRFs, TRTs, TNU, TREs, TCU, CARF, CFOAB | `jurisprudencia___buscar_federal` |
| Jurisprudência estadual: TJs, TJMs, Tribunais de Contas estaduais e municipais | `jurisprudencia___buscar_estadual` (`autoridade` obrigatória) |
| Texto integral, observações e relações de um resultado, ou de um ato/precedente já conhecido | `acervo___consultar` |
| Cobertura e valores dos filtros (`area`, `autoridade` infralegal, municípios) | `acervo___listar` |
| Avisar a equipe de uma lacuna ou erro | `acervo___enviar_feedback` |

**Escolha a ferramenta pela fonte da norma**, não pelo assunto: uma resolução do CNJ não está em `buscar_federal`, nem uma lei estadual.

## Buscar

- `query` em português, linguagem natural ou palavras-chave; para jurisprudência estadual, o vocabulário de uma ementa. **Um tema jurídico por chamada**: para vários temas, várias chamadas.
- Filtros úteis: `norma` (sigla ou slug: `CDC`, `CF-1988`, `Lei-8078-1990`; descubra em `acervo___listar`), `area`, `tipo`, `autoridade`, `limit` (padrão 5, máx. 10).
- **Data dos fatos:** quando o caso se passou numa data certa (contrato, fato, averbação), informe `data_referencia` (AAAA-MM-DD). `criterio: "vigente"` devolve o texto em vigor na data; `"com_efeitos"` o texto que regia os fatos. Sem ela, vem a redação atual, que pode não ser a aplicável ao caso. Atos infralegais e leis estaduais só têm histórico quando carregado: a resposta avisa.
- Jurisprudência federal sem `autoridade` busca só STF e STJ: informe o tribunal quando for outro. Para só os precedentes vinculantes (art. 927 do CPC), use `somente_vinculantes: true`; na busca ampla eles já vêm marcados com `vinculante: true`.
- Precedentes não vigentes ficam de fora; `incluir_nao_vigentes: true` os traz (nunca para citar como vigentes).

**Campos de um resultado de legislação:** `search_id`, `citacao` (ex.: `"CDC, art. 14"`), `norma_slug`, `norma_titulo`, `numero`, `texto`, `is_truncated`, `situacao`, `vigente_desde`, `breadcrumb`, `source_url`, `score` (0–1; ~0,5–0,6 é correspondência fraca: leia e avalie). **De jurisprudência:** `search_id`, `citacao`, `autoridade`, `tipo`, `vinculante`, `situacao`, `enunciado`, `data_julgamento`, `orgao_julgador`, `relator`, `numero_processo`, `source_url` (quando houver).

## Texto integral, observações e relações: `acervo___consultar`

Devolve o texto **não truncado** (até 5 registros por chamada; o excedente volta em `omitidos`; artigo muito longo vem em partes: continue com `texto_offset`).

- Legislação: `search_ids` (de uma busca, podem ser de leis diferentes) **ou** `norma` + `numeros` (até 5 artigos da mesma norma). Para infralegal, `esfera: "infralegal"` e a `norma` começa pelo órgão (`CNJ Resolução 345/2020`); estadual, `esfera: "estadual"` com a UF (`SP Lei 10.261/1968`); municipal, `esfera: "municipal"` com `municipio`.
- Jurisprudência: `esfera` (`federal` ou `estadual`) + `search_ids` **ou** `citacao` (`STF SV 11`, `STJ Tema 69`, `STJ Súmula 7`, `TST OJ 191`, `STJ REsp 1782418`). Devolve o registro **mesmo se não vigente**: confira `situacao`.
- **Observações** (`observacoes`; nas buscas só aparece `tem_observacoes: true`, ou o texto com `incluir_observacoes: true`): notas editoriais com ressalvas, alcance e vigência. **Leia antes de citar.**
- **Relações** (grupos `legislacao` e `jurisprudencia`, cada item com `citacao`, `search_id`, `situacao` e `comentario`): o que o dispositivo ou precedente cita, quem o aplica, **distingue**, supera ou altera. As relações com comentário também vêm nas buscas. Para um grupo específico, `relacao_tipo` (+ `relacoes_offset`/`relacoes_limit`). As relações não são exaustivas: a ausência de uma relação não prova a ausência de remissão; o teor integral é que confirma.

## Situação

- Legislação: `vigente`; qualquer outra (revogado, vetado, superado) nunca como vigente.
- Jurisprudência: `vigente`; `parcial` (julgado, com recurso pendente: a tese já se aplica, mas pode mudar); `parcialmente_cancelada` / `parcialmente_superada` (veja em `observacoes` quais itens seguem valendo); `pendente` e `nao_admitido` (sem tese firmada); `cancelada`, `revogada`, `superada`, `prejudicada` e `rejeitada` (não cite como autoridade).

## Verificações obrigatórias antes de citar

1. **Vigência:** confira `situacao`. Só `vigente` é citado sem ressalva.
2. **Texto integral:** se `is_truncated: true`, chame `acervo___consultar` e cite a partir do texto não truncado.
3. **Observações e relações:** se há `tem_observacoes`, leia-as; num precedente, veja se há relação de `distinguido_por` ou de superação que afete a tese que você vai usar.
4. **Handle de verificação:** legislação precisa de `citacao` + `source_url`; jurisprudência precisa de `citacao` + `search_id`. Sem isso, não cite.
5. **Data:** se o caso tem data certa, a redação citada é a daquela data (`data_referencia`), não a de hoje.

## Cobertura e lacunas

- Quando a consulta está fora da cobertura, a resposta traz `fora_de_cobertura` (órgão, UF ou município não indexado; ou nada relevante) **em vez** do resultado mais próximo. Diga ao usuário o que não está coberto; **nunca** use o ato de outro órgão, estado ou município como se fosse o pedido.
- Vazio não é prova de inexistência: confira a sigla em `acervo___listar` e reformule uma vez antes de concluir.
- Busca vazia, contraditória ou irrelevante: registre com `acervo___enviar_feedback` (`category`: `gap`, `inconsistencia`, `erro_factual`, `resultado_irrelevante`, `feature_request` ou `outro`; `description` específica; `context` com a consulta e os resultados). É esperado pela equipe e melhora o acervo. Depois, diga ao usuário, de forma explícita, o que não está coberto e onde procurar.

## Como apresentar e citar

- Lei: `citacao` + `source_url`. Jurisprudência: `citacao`, `autoridade`, `tipo`, `search_id` e, se for o caso, `vinculante`.
- Cole o `texto` ou o `enunciado` verbatim; não parafraseie texto de lei ou de enunciado. Distinga o texto da fonte da sua própria síntese.
- Não apresente informação como aconselhamento jurídico.
- Responda no idioma do usuário; preserve o português original do texto legal.
