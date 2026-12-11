# Isométrico de Tubulação

App web simples para desenhar isométricos de tubulação no formato de folha A4 (cabeçalho, lista de materiais, *Bending Data*, desenho isométrico cotado e rodapé). Roda direto no navegador e pode ser instalado como aplicativo (PWA), funcionando também sem internet.

## Como usar
1. Em **Traçado**, cada linha é um trecho reto em mm (deslocamento X, Y, Z). A coluna **R** é o raio da curva no fim do trecho, em vezes o diâmetro externo (ex.: 2.5 = 2.5D).
2. Informe a coordenada de início (m) e o diâmetro externo — o app calcula o **comprimento desenvolvido** descontando as curvas.
3. Preencha extremidades (balão, identificação, BRA, coordenadas), cabeçalho, rodapé e lista de materiais.
4. Exporte em **PDF** (Imprimir → Salvar como PDF, A4 paisagem), **PNG** ou **SVG**. Use **Salvar/Abrir** para guardar o projeto em `.json`.

Eixos: X para baixo/direita, Y para cima/direita, Z para cima.

## Instalar como aplicativo
Abra o endereço do GitHub Pages no Chrome/Edge (PC ou Android) e use *Instalar app*; no iPhone, Safari → Compartilhar → *Adicionar à Tela de Início*.
