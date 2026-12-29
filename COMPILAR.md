# Compilar los documentos LaTeX sin Claude

Este repositorio tiene **1 documento LaTeX**: 0 compilan sin errores, 1 generan el PDF con errores menores y 0 no generan PDF (verificado compilando cada uno en una copia limpia del repositorio).

## Instalar una vez (Windows)

1. [MiKTeX](https://miktex.org/download). En *MiKTeX Console → Settings → General*, deja "Install missing packages on-the-fly" en **Yes** (instala solo los paquetes que falten).
2. Un editor: [TeXstudio](https://www.texstudio.org/) (recomendado) o TeXworks, que viene con MiKTeX.

## Tres formas de compilar

- **`compilar.bat`** (raíz del repositorio): doble clic, eliges el número del documento (o `todos`). Hace motor → bibliografía → motor → motor en la carpeta del documento. No necesita Perl.
- **TeXstudio**: abre el `.tex` y pulsa F5. Los documentos que usan XeLaTeX/LuaLaTeX o Biber llevan en la primera línea `% !TEX program = ...` / `% !BIB program = biber`, y TeXstudio los obedece. Si no, cambia el motor en *Opciones → Configurar → Producción*.
- **Terminal** (en la carpeta del documento):

```
pdflatex documento.tex
bibtex documento      (o: biber documento)
pdflatex documento.tex
pdflatex documento.tex
```

Con `latexmk` (necesita Perl, p. ej. Strawberry Perl): `latexmk -pdf documento.tex` (`-xelatex` o `-lualatex` según la tabla).

## Documentos

Rutas relativas a la raíz. Motor y bibliografía detectados del preámbulo.

### `(raíz)`

| Documento | Motor | Bibliografía | Estado | Págs. |
|---|---|---|---|---|
| `title_page_1.tex` | pdfLaTeX | Biber | ⚠️ genera el PDF con errores | 35 |

## Errores que quedan

“Genera el PDF con errores”: TeXstudio/MiKTeX muestran errores pero el PDF sale (igual que en Overleaf). Casi todos son borradores antiguos, plantillas o versiones reemplazadas por una posterior que sí compila.

| Documento | Primer error |
|---|---|
| `title_page_1.tex` | ! LaTeX Error: There's no line here to end. |
