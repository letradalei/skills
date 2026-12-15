# Utilitários do `.docx` (código de apoio)

Material de apoio das skills de redação (`peticao`, `contestacao`, `fundamentacao`, `analise`). O plugin não distribui scripts executáveis: o código abaixo faz parte desta referência. Para usá-lo, siga `saida.md` (grave os dois blocos num diretório temporário, importe e rode). Requer `python-docx` (`pip install python-docx`).

## `montar_docx.py`

Padrão forense: corpo justificado em Times New Roman 12pt; blocos de citação recuados 1,25 cm em 11pt, sem aspas, com a linha `Fonte:` logo abaixo e uma linha em branco depois. `fonte_linha` deve começar com `Fonte:` e conter citação + `source_url` (lei) ou autoridade/tipo/`search_id`/eficácia (jurisprudência), conforme `citacao-e-formato.md`.

```python
import os

from docx import Document
from docx.shared import Pt, Cm
from docx.enum.text import WD_ALIGN_PARAGRAPH

CORPO_PT = 12      # corpo do texto
RECUO_CM = 1.25    # recuo do bloco de citação (≈720 DXA)
FONTE = "Times New Roman"


def nova_peca(corpo_pt: int = CORPO_PT, fonte: str = FONTE) -> Document:
    """Documento novo com o estilo Normal já justificado, na fonte do padrão."""
    doc = Document()
    normal = doc.styles["Normal"]
    normal.font.name = fonte
    normal.font.size = Pt(corpo_pt)
    normal.paragraph_format.alignment = WD_ALIGN_PARAGRAPH.JUSTIFY
    return doc


def paragrafo(doc: Document, texto: str, negrito: bool = False, centralizado: bool = False):
    """Parágrafo de corpo (justificado por padrão)."""
    p = doc.add_paragraph()
    p.alignment = WD_ALIGN_PARAGRAPH.CENTER if centralizado else WD_ALIGN_PARAGRAPH.JUSTIFY
    run = p.add_run(texto)
    run.bold = negrito
    return p


def titulo(doc: Document, texto: str):
    """Título centralizado em negrito (ex.: a denominação da ação)."""
    return paragrafo(doc, texto, negrito=True, centralizado=True)


def bloco_citacao(doc: Document, texto: str, fonte_linha: str, corpo_pt: int = CORPO_PT):
    """Transcrição recuada 1,25 cm, 1pt menor, sem aspas; + linha 'Fonte:'; + linha em branco.

    `fonte_linha` deve começar com 'Fonte:' e conter citacao + source_url (lei)
    ou autoridade/tipo/search_id/eficacia (jurisprudência), conforme
    _shared/citacao-e-formato.md.
    """
    menor = Pt(corpo_pt - 1)
    for linha in (texto, fonte_linha):
        p = doc.add_paragraph()
        p.alignment = WD_ALIGN_PARAGRAPH.JUSTIFY
        p.paragraph_format.left_indent = Cm(RECUO_CM)
        run = p.add_run(linha)
        run.font.size = menor
    doc.add_paragraph()  # linha em branco separando do texto seguinte


def salvar(doc: Document, caminho: str) -> str:
    """Cria o diretório se preciso e salva. Retorna o caminho."""
    os.makedirs(os.path.dirname(caminho) or ".", exist_ok=True)
    doc.save(caminho)
    return caminho
```

## `colorir_marcadores.py`

Colore em vermelho e negrito os marcadores de revisão (qualquer trecho entre colchetes que comece por `VERIFICAR`, `CITAÇÃO PENDENTE`, `FORA DO CORPUS`, `JURISPRUDÊNCIA`, `DOC. A NUMERAR`, `CONVICÇÃO JUDICIAL`, `A REVISAR`, `TEMA PENDENTE` ou `ATENÇÃO`). Placeholders comuns como `[Cidade]` não são tocados. O arquivo é sobrescrito. Limitação: o marcador precisa estar num único run do `.docx`; se não for colorido, aplique `#FF0000` manualmente.

```python
import copy
import re
import sys

try:
    from docx import Document
    from docx.oxml.ns import qn
    from docx.oxml import OxmlElement
    from docx.shared import RGBColor
    from docx.text.run import Run
except ImportError:
    sys.exit(
        "Erro: python-docx não está instalado. Rode: pip install python-docx\n"
        "Ou aplique a cor #FF0000 manualmente aos marcadores entre colchetes."
    )

RED = RGBColor(0xFF, 0x00, 0x00)

# Palavras-chave que identificam um marcador (sem acento e com acento cobertos).
KEYWORDS = [
    r"VERIFICAR",
    r"CITA[ÇC][ÃA]O PENDENTE",
    r"FORA DO CORPUS",
    r"JURISPRUD[ÊE]NCIA",
    r"DOC\.? A NUMERAR",
    r"CONVIC[ÇC][ÃA]O JUDICIAL",
    r"A REVISAR",
    r"TEMA PENDENTE",
    r"ATEN[ÇC][ÃA]O",
]
KEYWORD_RE = re.compile("|".join(KEYWORDS), re.IGNORECASE)
# Um marcador é um colchete cujo conteúdo (após espaços iniciais) bate uma keyword.
BRACKET_RE = re.compile(r"\[[^\[\]]*\]")


def _is_marker(bracket_text: str) -> bool:
    return bool(KEYWORD_RE.search(bracket_text))


def _clone_run(src_r, text: str):
    """Clona um <w:r> preservando rPr, substituindo o texto."""
    new_r = copy.deepcopy(src_r)
    for child in list(new_r):
        if child.tag in (qn("w:t"), qn("w:br"), qn("w:tab"), qn("w:cr")):
            new_r.remove(child)
    t = OxmlElement("w:t")
    t.set(qn("xml:space"), "preserve")
    t.text = text
    new_r.append(t)
    return new_r


def _color_paragraph(paragraph) -> int:
    """Colore marcadores nos runs de um parágrafo. Retorna nº de marcadores."""
    count = 0
    for run in list(paragraph.runs):
        text = run.text
        if not text or not KEYWORD_RE.search(text):
            continue
        spans = [(m.start(), m.end()) for m in BRACKET_RE.finditer(text) if _is_marker(m.group(0))]
        if not spans:
            continue

        # Quebra o texto do run em segmentos (texto normal vs. marcador).
        segments = []
        idx = 0
        for start, end in spans:
            if start > idx:
                segments.append((text[idx:start], False))
            segments.append((text[start:end], True))
            idx = end
        if idx < len(text):
            segments.append((text[idx:], False))

        src_r = run._r
        parent = src_r.getparent()
        for seg_text, is_marker in segments:
            new_r = _clone_run(src_r, seg_text)
            src_r.addprevious(new_r)
            if is_marker:
                wrapped = Run(new_r, paragraph)
                wrapped.font.color.rgb = RED
                wrapped.font.bold = True
                count += 1
        parent.remove(src_r)
    return count


def _iter_paragraphs(container):
    """Percorre parágrafos do corpo e de tabelas (recursivo)."""
    for paragraph in container.paragraphs:
        yield paragraph
    for table in container.tables:
        for row in table.rows:
            for cell in row.cells:
                yield from _iter_paragraphs(cell)


def main(argv):
    if len(argv) != 2:
        sys.exit("Uso: python colorir_marcadores.py caminho/para/peca.docx")
    path = argv[1]
    try:
        doc = Document(path)
    except Exception as exc:  # noqa: BLE001
        sys.exit(f"Não foi possível abrir '{path}': {exc}")

    total = sum(_color_paragraph(p) for p in _iter_paragraphs(doc))
    doc.save(path)
    print(f"{total} marcador(es) colorido(s) em vermelho/negrito → {path}")
    if total == 0:
        print("Nenhum marcador encontrado. Confira se a peça realmente os contém.")


if __name__ == "__main__":
    main(sys.argv)
```
