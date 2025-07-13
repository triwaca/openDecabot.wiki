# Componentes

Aqui você encontrará a lista de componentes necessários para montar um Decabot completo. Os links apresentados são referências de lojas parceiras, mas que podem ser encontrados em outros locais.
| componente | quant | link 1 | link 2 | Observação |
|------------|------------|------------|------------|------------|
| Wemos D1 Mini | 1 | [Smartkits](https://www.smartkits.com.br/placa-wemos-d1-mini-esp8266-12f-wifi)|[Autocore](https://www.autocorerobotica.com.br/placa-wemos-d1-mini-wifi-esp8266-12f)| Microcontroladora|
| Wemos LED Matrix Shield | 1 | [Eletronik LV](https://eletroniklv.com.br/matriz-shield-led-8x8-v1-0) | [Wemos](https://www.wemos.cc/en/latest/d1_mini_shield/matrix_led.html) | Tamanho tela 20 x 20 mm |
| Micro Servo 360º | 2 | [Smartkits](https://www.smartkits.com.br/micro-servo-9g-sg90-360-graus) | [Curto circuito](https://curtocircuito.com.br/servo-motor-9g-sg90-digital-360.html) | Certifique-se que é o de 360 graus |
| Suporte para 4 pilhas AA | 1 | [Autocore](https://www.autocorerobotica.com.br/caixa-para-pilha-4-slots) | [Smartkits](https://www.smartkits.com.br/suporte-4-pilhas-aa) | Sem plugue nem chave de liga-desliga |
| Parafusos 3mm x 12mm | +7 | [Parafuso fácil](https://www.parafusofacil.com.br/parafuso-maquina/parafuso-phillips-maquina/parafuso-phillips-maquina-panela-ma-3-x-12-ferro-bicromatizado/) | | Philips ou fenda |
| Shield conexão Servos | 1 | [Smartkits (Placa virgem)](https://www.smartkits.com.br/placa-perfurada-de-fibra-de-vidro-dupla-face-3x7-cm) | [Autocore (Placa virgem)](https://www.autocorerobotica.com.br/placa-perfurada-dupla-face-3x7cm) | Para montagem |
| Pilha AA padrão | 4 | | | De preferência alcalinas |
| Borracha de vedação 2" | 2 | [Leroy Merlin](https://www.leroymerlin.com.br/anel-de-vedacao-borracha-esgoto-50mm-ou-2-tigre_85301230) | | Material de construção, referência DN50 |
| Chassi impresso em 3D | 1 | | | Imprima você mesmo! [Download](https://github.com/triwaca/openDecabot/tree/main/3dPrint) |

# Impressão 3D

Aqui temos a listagem das peças 3D necessárias para a impressão do chassi inteiro,e as recomendações que damos para a melhor qualidade em cada impressão. As peças podem ser impressas tanto em PLA quando ABS, e foram testadas em altura de camada 0,20mm. As peças que contém dobradiças não devem ser impressas com suportes, pois estes podem entupir as dobradiças, fazendo com que o mecanismo não funcione.

| peça | quant | arquivo | suporte | observação | imagem |
|------|------|------|------|------|------|
| bottom | 1 | [bottom_OpenDecabotMINIV1.stl](/3dPrint/bottom_OpenDecabotMINIV1.stl) | Sem suporte | Contém dobradiças | ![bottom 3d](https://github.com/triwaca/openDecabot/blob/main/images/bottom3D_p.png) |
| left | 1 | [left_OpenDecabotMINIV1.stl](/3dPrint/left_OpenDecabotMINIV1.stl) | Suporte padrão ou árvore | Se necessário imprimir com saias (brim) | ![left 3d](https://github.com/triwaca/openDecabot/blob/main/images/left3D_p.png) |
| right | 1 | [right_OpenDecabotMINIV1.stl](/3dPrint/right_OpenDecabotMINIV1.stl) | Suporte padrão ou árvore | Se necessário imprimir com saias (brim)  | ![right 3d](https://github.com/triwaca/openDecabot/blob/main/images/right3D_p.png) |
| top | 1 | [top_OpenDecabotMINIV1.stl](/3dPrint/top_OpenDecabotMINIV1.stl) | Sem suporte | Imprimir de cabeça para baixo, contém dobradiças | ![top 3d](https://github.com/triwaca/openDecabot/blob/main/images/top3D_p.png) |
| wheel | 2 | [wheel_OpenDecabotMINIV1.stl](/3dPrint/wheel_OpenDecabotMINIV1.stl) | Suporte árvore | Configurar para que não precise de suporte nas bordas | ![wheel 3d](https://github.com/triwaca/openDecabot/blob/main/images/wheel3D_p.png) |
| linef | 1 | [lineFollow_OpenDecabotMINIV1.stl](/3dPrint/accessories/lineFollow_OpenDecabotMINIV1.stl) | Sem suporte | Peça opcional. Imprimir inclinado a 45º | ![line follow 3d](https://github.com/triwaca/openDecabot/blob/main/images/linef3D_p.png) |

![Peças 3D todas juntas](https://github.com/triwaca/openDecabot/blob/main/images/3dprinted_openDecabotMini.jpg)

# Ferramentas

As ferramentas necessárias para a montagem e programação são as seguintes:
| ferramenta | observação |
|-------|----------------|
| Chave philips ou de fenda  pequena | Escolha de acordo com os parafusos adquiridos |
| Cabo USB | Compatível com seu Wemos D1 Mini (geralmente microUSB) |

# Montagem do chassi e componentes

Tenha à mão todos os componentes e ferramentas para a montagem antes de iniciar. 

1. Inicie encaixando um servo motor 360 no chassi principal (peça _bottom_), e prendendo-o com a peça lateral, direita ou esquerda. Para prender, use dois parafusos 3mm (comprimento pelo menos 12mm), e chave phillips/fenda pequena. 

![Montando decabot passo 1](https://github.com/triwaca/openDecabot/blob/main/images/montagemOpenDecabot_1.png)

2. Ao encaixar os servo motores, use o gancho e passador de fio para posicionar e prender os fios dos motores. 

![Montando decabot passo 2](https://github.com/triwaca/openDecabot/blob/main/images/montagemOpenDecabot_2.PNG)

3. Encaixe o suporte de 4 pilhas AA na parte de baixo do chassi. Passe os fios pelas canaletas para que fiquem visíveis por cima do chassi. 

![Montando decabot passo 3](https://github.com/triwaca/openDecabot/blob/main/images/montagemOpenDecabot_3.PNG)

4. Coloque o segundo motor e prenda-o com a outra peça lateral e mais dois parafusos 3mm. 

![Montando decabot passo 4](https://github.com/triwaca/openDecabot/blob/main/images/montagemOpenDecabot_4.PNG)

5. Parafuse as rodas nos servo motores usando os parafusos pequenos presentes nos acessórios do seu servomotor. Use uma chave pequena phillips ou uma chave de relojoeiro. Os parafusos devem estar bem presos, ao ponto que ao forçar o giro das rodas, que os servo motores também girem. 

![Montando decabot passo 5](https://github.com/triwaca/openDecabot/blob/main/images/montagemOpenDecabot_5.PNG)

6. Se não tiver colocado ainda os pneus, coloque-os nas rodas com cuidado, se necessário rodando as rodas para encaixar. 

![Montando decabot passo 6](https://github.com/triwaca/openDecabot/blob/main/images/montagemOpenDecabot_6.PNG)

7. (Opcional) Encaixe a plaqueta de acrílico na frente do chassi usando dois parafusos de 3mm. 

![Montando decabot passo 7](https://github.com/triwaca/openDecabot/blob/main/images/montagemOpenDecabot_7.PNG)

8. Monte as placas de circuito entre si, e as encaixe no chassi por dentro, primeiro encaixando a parte da frente (matriz de LED) e depois posicionando a traseira. Nesse momento faça as devidas conexões dos motores servo e dos fios do suporte de bateria. Lembre-se que a **porta USB** do Wemos D1 mini deve apontar **para cima**!

![Montando decabot passo 8](https://github.com/triwaca/openDecabot/blob/main/images/montagemOpenDecabot_8.PNG)

9. Encaixe a peça guia das placas, posicionando-a de forma que as placas fiquem presas. Fixe tudo com um parafuso de 3mm.

![Montando decabot passo 9](https://github.com/triwaca/openDecabot/blob/main/images/montagemOpenDecabot_9.PNG)

10. Parafuse a capota usando dois parafusos de 3mm e chave correspondente. As portas devem fechar e abrir com facilidade. 

![Montando decabot passo final](https://github.com/triwaca/openDecabot/blob/main/images/montagemOpenDecabot_A.PNG)