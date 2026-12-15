# Saída e revisão (contrato compartilhado das peças)

Material de apoio das skills de redação. Define os arquivos de saída e como sinalizar, para o(a) revisor(a) humano(a), tudo o que ficou pendente.

## Dois arquivos

Salve sempre:
- `outputs/<tipo>-<slug>-<AAAA-MM-DD>.docx` — a peça. `<tipo>` é o prefixo que a skill indica (ex.: `peticao`, `contestacao`).
- `outputs/<tipo>-<slug>-NOTAS.md` — o bloco de notas de revisão (esqueleto abaixo).

## Montagem do `.docx`

Gere o `.docx` com a ferramenta de criação de documentos disponível no ambiente, aplicando o padrão forense abaixo a **todas** as peças. Se nenhuma estiver disponível, entregue a minuta em Markdown, com os mesmos marcadores, e avise o usuário.

- **Corpo:** texto justificado, Times New Roman 12pt.
- **Título da peça** (a denominação da ação ou do recurso): centralizado, em negrito.
- **Seções** (`I, DOS FATOS`, `II, DO DIREITO`...): em negrito.
- **Transcrição de lei ou precedente:** bloco recuado 1,25 cm à esquerda, justificado, fonte 11pt (1pt menor que o corpo), **sem aspas**, com a linha `Fonte:` logo abaixo no mesmo recuo e uma linha em branco depois.
- **Nome do arquivo:** `outputs/<tipo>-<slug>-<AAAA-MM-DD>.docx`.

## Marcadores em vermelho

Os marcadores (`[VERIFICAR]`, `[CITAÇÃO PENDENTE]`, `[FORA DO CORPUS]`, `[JURISPRUDÊNCIA…]`, `[DOC. A NUMERAR]` e os próprios de cada peça) sinalizam o que o(a) profissional precisa resolver antes de assinar. Aplique **cor vermelha (#FF0000) e negrito** a cada um, no `.docx` pronto. Placeholders comuns de preenchimento (`[Cidade]`, `[NOME DO AUTOR]`) ficam em formatação normal.

## Aviso ao usuário (incluir sempre, após entregar a minuta)

> ⚠️ **ITENS EM VERMELHO — VERIFICAÇÃO NECESSÁRIA ANTES DO PROTOCOLO**
> Os trechos em vermelho indicam pontos que o(a) advogado(a) precisa resolver antes de assinar e protocolar:
> - `[VERIFICAR: ...]` — dado não confirmado, presumido ou ausente
> - `[CITAÇÃO PENDENTE]` — dispositivo não localizado via MCP; inserir manualmente com fonte verificada
> - `[FORA DO CORPUS]` — matéria que a busca não cobre (ex.: tabela de custas, ato do tribunal local, município não indexado); conferir na fonte local
> - `[JURISPRUDÊNCIA, a ser inserida pelo(a) advogado(a)]` — espaço para súmula/julgado a critério do(a) advogado(a)
> - `[JURISPRUDÊNCIA PERSUASIVA, ...]` — precedente persuasivo; revisar a pertinência ao caso antes do protocolo
> - `[DOC. A NUMERAR]` — documento referenciado sem número; numerar ao juntar
>
> Nenhum desses marcadores pode permanecer na peça no momento do protocolo.

(Inclua na lista os marcadores específicos da peça, se houver.)

## Esqueleto do `NOTAS.md`

```
## Notas de revisão, [Peça], [data]

**Skill:** [nome] (Letra da Lei)
**Fonte da legislação:** MCP Letra da Lei (texto verbatim do Planalto)

### Marcadores inline a resolver
- `[VERIFICAR: ...]`, N
- `[CITAÇÃO PENDENTE]`, N
- `[FORA DO CORPUS]`, N
- `[JURISPRUDÊNCIA, ...]`, N

### Dispositivos citados (todos verificados via MCP)
- [norma_slug]-[Art-N], [source_url]

### Pontos abertos para o(a) advogado(a)
- [premissas a confirmar; decisões estratégicas que a skill não toma]

### O que esta skill NÃO fez
- [limites: jurisprudência não encontrada, prazos não calculados, nada protocolado etc.]
```
