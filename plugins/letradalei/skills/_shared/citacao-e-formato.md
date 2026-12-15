# Citação e formato (contrato compartilhado das peças)

Material de apoio das skills de redação (`peticao`, `contestacao`, `fundamentacao`, `analise`). Define **como uma fonte verificada entra na peça** e **como é formatada no `.docx`**. Para *localizar e verificar* lei e jurisprudência, siga a skill `letradalei:pesquisa` — ela é a autoridade sobre as ferramentas do MCP, os parâmetros e as verificações de vigência.

## Por que nada vem de memória

Toda lei e todo precedente da peça vêm do MCP da Letra da Lei. O modelo erra número de artigo, parágrafo e redação vigente — e as leis mudam (ex.: a Lei 14.905/2024 alterou os arts. 389 e 406 do Código Civil). Numa peça processual isso não é detalhe de estilo: citar dispositivo inexistente ou revogado é sancionável (CPC art. 80, II; art. 81) e compromete a credibilidade do(a) advogado(a) perante o juízo e a OAB. O MCP existe para eliminar essa classe de erro. Logo: pesquise, verifique, e só então cite.

Uma citação sem `citacao` + `source_url` (legislação) ou `citacao` + `search_id` (jurisprudência) retornados pela ferramenta não foi verificada — não entra na peça; vira `[CITAÇÃO PENDENTE]`. Isso vale também para dispositivos mencionados fora de um bloco de transcrição (em alertas, notas ou texto corrido): a referência precisa ser verificada via MCP.

## O que pode (e não pode) ser citado

- `situacao` ≠ `vigente` → `[VERIFICAR VIGÊNCIA, situação: <X>]`; não apresente como vigente.
- **Observações e relações lidas:** se o resultado traz `tem_observacoes`, leia-as em `acervo___consultar` antes de citar. Num precedente, confira as relações com comentário: um precedente **distinguido** ou **superado** no ponto que a peça usa não entra como se fosse pacífico (cite a ressalva, ou escolha outro).
- **Data dos fatos:** se o caso tem data certa, a norma citada é a redação daquela data (`data_referencia`), com a data na `Fonte:` quando difere da atual.
- `[FORA DO CORPUS]` só depois de buscar: a ferramenta devolveu `fora_de_cobertura` (órgão, UF ou município não indexado) ou nada relevante, ou a matéria nunca esteve no acervo (tabela de custas, feriados forenses, atos de tribunal local). Lei estadual, municipal e ato infralegal **têm** ferramenta própria: busque antes de marcar.
- Busca vazia, contraditória ou irrelevante → registre a lacuna via `acervo___enviar_feedback` antes de seguir. **Sem suplementação silenciosa:** se o MCP cobre pouco um instituto que a peça precisa, pare e pergunte ao usuário antes de buscar em outra fonte — a decisão é dele(a), não da skill.

## Bloco de citação — legislação

```
    [texto literal retornado pelo MCP, recuado 1,25 cm à esquerda,
     justificado, fonte 1pt menor que o corpo]
    Fonte: [citacao] | [source_url] | situação: [situacao] | norma: [norma_slug]

[linha em branco; o texto principal retoma aqui, em formatação normal]
```

## Bloco de citação — jurisprudência

A força do precedente vem de `vinculante` e `tipo`, lidos com as `observacoes`:
- **`vinculante: true`** — observância obrigatória (art. 927 CPC); cite sem ressalva.
- **Súmula, orientação jurisprudencial ou tese que não vem como vinculante** — cite com o enunciado literal e o que as `observacoes` disserem sobre sua força (ex.: súmulas do STJ em matéria infraconstitucional, art. 927, IV, do CPC).
- **Acórdão comum** (`tipo: acordao` sem `vinculante`) — subsídio argumentativo; marque `[JURISPRUDÊNCIA PERSUASIVA, revisar pertinência ao caso antes do protocolo]`.

```
    [enunciado literal do MCP, recuado 1,25 cm, justificado, fonte 1pt menor]
    Fonte: [citacao] | [autoridade] | [tipo] | search_id: [search_id] | situação: [situacao]
```

Acrescente `| vinculante` à `Fonte:` quando `vinculante: true`.

Enunciado truncado (`is_truncated: true`) → busque o inteiro teor com `acervo___consultar` (`dominio: "jurisprudencia"`, `esfera`) antes de citar. Resultado zero ou não pertinente → `[JURISPRUDÊNCIA, a ser inserida pelo(a) advogado(a)]`; nunca transcreva enunciado de memória.

## Formatação no `.docx`

A transcrição **não leva aspas**: o recuo e a fonte menor já a distinguem visualmente do texto do(a) advogado(a), e aspas sobre texto recuado são redundantes e fogem ao padrão forense. Mantenha o mesmo formato em toda a peça.

- **Recuo:** margem esquerda deslocada 1,25 cm (720 DXA) em relação ao texto principal.
- **Alinhamento:** justificado — em todo o documento, não só na transcrição (`AlignmentType.JUSTIFIED`).
- **Fonte da transcrição:** 1pt menor que o corpo (corpo 12pt → transcrição 11pt).
- **Linha "Fonte:"** imediatamente após o texto transcrito, no mesmo recuo e tamanho menor.
- **Linha em branco** separando o bloco do parágrafo seguinte.

Se o bloco `Fonte:` não puder ser preenchido (faltam `citacao`/`source_url`), o dispositivo não foi buscado via MCP e não entra na peça.
