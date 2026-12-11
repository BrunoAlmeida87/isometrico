# Isométrico de Tubulação

App web simples para desenhar isométricos de tubulação no formato de folha A4 (cabeçalho, lista de materiais, *Bending Data*, desenho isométrico cotado e rodapé). Roda direto no navegador e pode ser instalado como aplicativo (PWA), funcionando também sem internet.

## Como usar
1. Em **Traçado**, monte o tubo linha a linha. Cada linha pode ser:
   - **Deslocamento X/Y/Z** (mm);
   - **Coordenada do ponto** final (m, absoluta);
   - **Curva: ângulo + raio** – ângulo da curva, rotação (0° = cima, 90° = direita, 180° = baixo, 270° = esquerda, olhando no sentido do fluxo) e comprimento reto.
   O raio da curva pode ser informado em ×D ou em mm.
2. Informe a coordenada de início (m) e o diâmetro externo — o app calcula o **comprimento desenvolvido** descontando as curvas.
3. Todos os rótulos do cabeçalho, rodapé e tabelas são editáveis. A lista de materiais pode ficar em branco.
4. Preencha extremidades (balão, identificação, BRA, coordenadas), cabeçalho, rodapé e lista de materiais.
5. Exporte em **PDF** (Imprimir → Salvar como PDF, A4 paisagem), **PNG** ou **SVG**. Use **Salvar/Abrir** para guardar o projeto em `.json`.

Eixos: X para baixo/direita, Y para cima/direita, Z para cima.

## Instalar como aplicativo
Abra o endereço do GitHub Pages no Chrome/Edge (PC ou Android) e use *Instalar app*; no iPhone, Safari → Compartilhar → *Adicionar à Tela de Início*.
