# Isométrico de Tubulação

App web simples para desenhar isométricos de tubulação no formato de folha A4 (cabeçalho, lista de materiais, *Bending Data*, desenho isométrico cotado e rodapé). Roda direto no navegador e pode ser instalado como aplicativo (PWA), funcionando também sem internet.

## Como usar
**Aba Isométrico**
1. O tubo é montado de ponto a ponto (P0 = início). Em cada trecho preencha **uma** das formas – a outra é calculada:
   - **Comprimento + grau + para onde curvar** (ex.: 200 mm em +Y; depois 500 mm, curva de 90° para +X). Grau em branco = 90°.
   - **Coordenadas do ponto final** (mm) – o ponto fica fixo.
2. O desenho é unifilar (cantos vivos), com número e coordenadas de cada ponto (opcional em *Exibição*).
3. O raio de curvamento é opcional: serve para o comprimento desenvolvido e para avisar quando a reta é curta demais para curvar.
4. Conflitos aparecem em vermelho com a explicação: direção não escolhida, reta curta demais, interferência entre trechos, tubo voltando sobre si mesmo.
5. Em **Extremidades e conexões**, escolha o tipo de conexão (ou um item da biblioteca): o símbolo vai para o desenho e o comprimento de corte é calculado.
6. Todos os rótulos do cabeçalho, rodapé e tabelas são editáveis; a lista de materiais pode ficar em branco.
7. Exporte em PDF (Imprimir → Salvar como PDF, A4 paisagem), PNG ou SVG. Salve/abra o projeto em `.json`.

**Aba 3D** – visualização 3D do tubo (girar, zoom, vistas prontas). Trechos com erro aparecem em vermelho. Precisa de internet na primeira vez para carregar o motor 3D.

**Aba Materiais** – biblioteca de conexões (flanges WN/SO/SW/cego, roscados, anel cortante Ermeto, cravados/prensados, Straub, ranhurado, brasagem) com símbolo, modelo de leitura (até onde vai a cota e como chegar ao corte) e cadastro de itens. A biblioteca pode ser exportada/importada.

Eixos: X para baixo/direita, Y para cima/direita, Z para cima.

## Instalar como aplicativo
Abra o endereço do GitHub Pages no Chrome/Edge (PC ou Android) e use *Instalar app*; no iPhone, Safari → Compartilhar → *Adicionar à Tela de Início*.
