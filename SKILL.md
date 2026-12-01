---
name: sanzo-wada-palettes
description: Recomenda, organiza e exporta combinacoes de cores inspiradas em A Dictionary of Color Combinations (Vol. 1) de Sanzo Wada (348 combinacoes de 2, 3 e 4 cores com conversao CMYK para HEX) e extrai paletas visuais a partir de PDFs ou livros de cor. Use sempre que o utilizador pedir paletas estilo Sanzo Wada, combinacoes historicas japonesas (Taisho/Showa), extracao de codigos CMYK/HEX de catalogos de cor ou geracao de PDFs visuais de amostras cromaticas.
---

# Sanzo Wada Palettes

Esta skill permite trabalhar com o sistema cromatico de Sanzo Wada (348 combinacoes de 2, 3 e 4 cores baseadas em 159 cores oficiais) e automatizar a extracao de paletas CMYK/HEX e a criacao de catalogos visuais em PDF.

## When to Use

- O utilizador pede recomendacoes de paletas de 2, 3 ou 4 cores no estilo de Sanzo Wada (periodos Taisho e Showa).
- O utilizador fornece um PDF de catalogo de cores e pede para extrair combinacoes, converter CMYK para HEX e gerar um documento visual.
- O utilizador quer aplicar combinacoes historicas japonesas a design grafico, UI, video, thumbnails ou direcao de arte.

## Steps

1. Identifique o objetivo do pedido:
   - Se o utilizador pedir sugestoes de paletas, selecione combinacoes adequadas de 2, 3 ou 4 cores com base no tom emocional, contraste ou tema pedido.
   - Se o utilizador fornecer um PDF ou ficheiro de catalogo, extraia primeiro o indice de cores base (nomes e valores CMYK) e depois mapeie cada combinacao numerada.

2. Converta valores CMYK para HEX de forma consistente:
   - Utilize a formula padrao de conversao sRGB a partir de CMYK (0 a 100):
     `R = round(255 * (1 - C/100) * (1 - K/100))`
     `G = round(255 * (1 - M/100) * (1 - K/100))`
     `B = round(255 * (1 - Y/100) * (1 - K/100))`
   - Formate sempre os codigos em maiusculas com `#` (exemplo: `#DE4500`).

3. Apresente as combinacoes de forma visual e estruturada:
   - Agrupe por numero de cores (2 cores: 001 a 120; 3 cores: 121 a 240; 4 cores: 241 a 348).
   - Inclua o numero da combinacao, o nome original da cor em ingles, o valor CMYK (quando relevante) e o codigo HEX.

4. Gere ficheiros de exportacao quando pedido:
   - Para PDFs visuais, crie blocos ou barras de cor lado a lado para cada combinacao, com rotulos legiveis abaixo de cada amostra.
   - Para uso em web ou design, disponibilize tambem tokens CSS ou JSON se o utilizador solicitar.

## Gotchas

- Em PDFs digitalizados com OCR imperfeito, o caractere `0` nos codigos CMYK aparece frequentemente como a letra `O` (exemplo: `CO M30 Y6 KO`). Normalize `O` para `0` antes de converter para HEX.
- A conversao matematica direta de CMYK para RGB produz aproximacoes de ecra; avise o utilizador que pequenas diferencas face a impressao fisica em papel sao normais.
- Nao invente numeros de combinacoes fora do intervalo oficial (001 a 348) quando citar o Volume 1 de Sanzo Wada.
