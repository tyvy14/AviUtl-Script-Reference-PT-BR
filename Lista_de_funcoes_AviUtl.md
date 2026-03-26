# Lista de Funções AviUtl

Lista completa das funções definidas para AviUtl. A maioria das funções está armazenada na tabela `obj`. Algumas descrições foram baseadas no `lua.txt` do AviUtl.

| Função | Retorno | Descrição |
|--------|---------|-----------|
| obj.mes | - | Exibe o texto especificado como um objeto de texto. |
| obj.effect | - | Aplica um efeito de filtro arbitrário ao objeto. |
| obj.draw | - | Desenha o objeto carregado na tabela obj. |
| obj.drawpoly | - | Desenha o objeto carregado na tabela obj, recortado em uma forma quadrada arbitrária. |
| obj.load | - (exceto em alguns casos) | Carrega um objeto na tabela obj. |
| obj.setfont | - | Especifica a fonte a ser usada ao carregar um objeto de texto. |
| obj.rand | Número aleatório específico do objeto aleatório | Gera um número aleatório específico do objeto. |
| obj.setoption | - | Define várias opções para o objeto, incluindo valores iniciais. |
| obj.getoption | Informações do objeto | Obtém várias informações sobre o objeto. |
| obj.getvalue | Valor de configuração do objeto | Obtém valores numéricos como trackbars do objeto. |
| obj.setanchor | Número de pontos de âncora | Exibe pontos de âncora. |
| obj.getaudio | Dados de áudio do objeto | Obtém os dados de áudio do objeto. |
| obj.filter | - | Aplica um filtro na tela inteira. |
| obj.copybuffer | Sucesso/Falha | Copia o buffer de imagem. |
| obj.getpixel | Informações do pixel | Obtém informações do pixel do objeto. |
| obj.putpixel | - | Altera as informações do pixel do objeto. |
| obj.copypixel | - | Copia as informações do pixel do objeto. |
| obj.pixeloption | - | Define opções de processamento para obj.getpixel, obj.putpixel, obj.copypixel. |
| obj.getpixeldata | Dados arbitrários e tamanho da tela | Obtém dados do objeto atual para enviar a um DLL externo. |
| obj.putpixeldata | - | Reflete dados recebidos de um DLL externo no objeto. |
| obj.getpoint | Informações do trackbar | Obtém várias informações do trackbar. |
| obj.getinfo | Informações do script | Obtém várias informações sobre o script. |
| obj.interpolation | - | Interpola coordenadas entre 2 pontos com curva e obtém coordenadas em cada tempo. |
| RGB | Valor da cor | Converte entre RGB hexadecimal e valores de R/G/B. |
| HSV | Valor da cor | Converte entre RGB hexadecimal e valores de matiz/saturação/brilho. |
| OR | Resultado do cálculo | Realiza operação bit a bit OR. |
| AND | Resultado do cálculo | Realiza operação bit a bit AND. |
| XOR | Resultado do cálculo | Realiza operação bit a bit XOR. |
| SHIFT | Resultado do cálculo | Realiza shift aritmético. |
| debug_print | - | Envia string para OutputDebugString() e exibe mensagem de debug. |

**Fonte:** [AviUtl Wiki](https://aviutl.memo.wiki/d/AviUtl%b4%d8%bf%f4%b0%ec%cd%f7)

