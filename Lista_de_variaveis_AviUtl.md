# Lista de Variáveis AviUtl

Lista completa das variáveis disponíveis no AviUtl. A maioria das variáveis está na tabela `obj`. Variáveis marcadas como **ReadOnly** não podem ser alteradas pelo script.

| Variável | Descrição | ReadOnly | Observações |
|----------|-----------|----------|-------------|
| obj.ox | Coordenada relativa X em relação à coordenada base | Sim |  |
| obj.oy | Coordenada relativa Y em relação à coordenada base | Sim |  |
| obj.oz | Coordenada relativa Z em relação à coordenada base | Sim |  |
| obj.rx | Ângulo de rotação no eixo X (360.0 = uma rotação completa) | Sim |  |
| obj.ry | Ângulo de rotação no eixo Y (360.0 = uma rotação completa) | Sim |  |
| obj.rz | Ângulo de rotação no eixo Z (360.0 = uma rotação completa) | Sim |  |
| obj.cx | Coordenada relativa X do centro | Sim |  |
| obj.cy | Coordenada relativa Y do centro | Sim |  |
| obj.cz | Coordenada relativa Z do centro | Sim |  |
| obj.zoom | Taxa de ampliação (1.0 = tamanho original) | Sim |  |
| obj.alpha | Opacidade (0.0~1.0 / 0.0=transparente / 1.0=opaco) | Sim |  |
| obj.aspect | Proporção de aspecto (-1.0~1.0 / positivo=compressão horizontal / negativo=compressão vertical) | Sim |  |
| obj.x | Coordenada base de exibição X | Sim |  |
| obj.y | Coordenada base de exibição Y | Sim |  |
| obj.z | Coordenada base de exibição Z | Sim |  |
| obj.w | Tamanho da imagem W | Sim |  |
| obj.h | Tamanho da imagem H | Sim |  |
| obj.screen_w | Tamanho da tela W | Sim |  |
| obj.screen_h | Tamanho da tela H | Sim |  |
| obj.framerate | Taxa de frames | Sim |  |
| obj.frame | Número do frame atual em relação ao objeto | Sim |  |
| obj.time | Tempo atual em relação ao objeto (segundos) | Sim |  |
| obj.totalframe | Número total de frames do objeto | Sim |  |
| obj.totaltime | Tempo total do objeto (segundos) | Sim |  |
| obj.layer | Camada onde o objeto está posicionado | Sim |  |
| obj.index | Número quando múltiplos objetos (apenas para objetos individuais) | Sim |  |
| obj.num | Número de múltiplos objetos (1=objeto único / 0=indefinido) (apenas para objetos individuais) | Sim |  |
| obj.track0 | Valor do trackbar 0 | Sim | Apenas em arquivos de script |
| obj.track1 | Valor do trackbar 1 | Sim | Apenas em arquivos de script |
| obj.track2 | Valor do trackbar 2 | Sim | Apenas em arquivos de script |
| obj.track3 | Valor do trackbar 3 | Sim | Apenas em arquivos de script |
| obj.check0 | Valor da checkbox | Sim | Apenas em arquivos de script |

**Nota:** Variáveis "ReadOnly" não podem ser alteradas via script.

**Fonte:** [AviUtl Wiki - Variáveis](https://aviutl.memo.wiki/d/AviUtl変数一覧)

