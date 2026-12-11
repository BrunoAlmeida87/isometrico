# Isométrico de Tubulação

App web simples para desenhar isométricos de tubulação no formato de folha A4 (cabeçalho, lista de materiais, *Bending Data*, desenho isométrico cotado e rodapé). Roda direto no navegador e pode ser instalado como aplicativo (PWA), funcionando também sem internet.

## Como usar
**Aba Isométrico**
1. Cada linha do traçado é um trecho reto: quanto ele anda em X, Y e Z (mm), entre os pontos de interseção das curvas.
2. **Grau**: deixe em branco para o app calcular, ou informe para conferir. Se não bater com as coordenadas, o campo fica vermelho.
3. Raio de curvamento (×D), diâmetro externo e reta mínima entre curvas são configurados abaixo da tabela.
4. Conflitos aparecem em vermelho com a explicação: grau que não confere, espaço insuficiente entre curvas, interferência entre trechos, curva de retorno.
5. Em **Extremidades e conexões**, escolha o tipo de conexão (ou um item da biblioteca): o símbolo vai para o desenho e o comprimento de corte é calculado.
6. Todos os rótulos do cabeçalho, rodapé e tabelas são editáveis; a lista de materiais pode ficar em branco.
7. Exporte em PDF (Imprimir → Salvar como PDF, A4 paisagem), PNG ou SVG. Salve/abra o projeto em `.json`.

**Aba 3D** – visualização 3D do tubo (girar, zoom, vistas prontas). Trechos com erro aparecem em vermelho. Precisa de internet na primeira vez para carregar o motor 3D.

**Aba Materiais** – biblioteca de conexões (flanges WN/SO/SW/cego, roscados, anel cortante Ermeto, cravados/prensados, Straub, ranhurado, brasagem) com símbolo, modelo de leitura (até onde vai a cota e como chegar ao corte) e cadastro de itens. A biblioteca pode ser exportada/importada.

Eixos: X para baixo/direita, Y para cima/direita, Z para cima.

## Instalar como aplicativo
Abra o endereço do GitHub Pages no Chrome/Edge (PC ou Android) e use *Instalar app*; no iPhone, Safari → Compartilhar → *Adicionar à Tela de Início*.
