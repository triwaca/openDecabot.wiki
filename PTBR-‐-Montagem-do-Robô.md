# Componentes ![Fácil](https://github.com/triwaca/openDecabot/blob/main/images/lickertDecabot4.png)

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

# Impressão 3D ![Mediano](https://github.com/triwaca/openDecabot/blob/main/images/lickertDecabot3.png)

Aqui temos a listagem das peças 3D necessárias para a impressão do chassi inteiro,e as recomendações que damos para a melhor qualidade em cada impressão. As peças podem ser impressas tanto em PLA quando ABS, e foram testadas em altura de camada 0,20mm. As peças que contém dobradiças não devem ser impressas com suportes, pois estes podem entupir as dobradiças, fazendo com que o mecanismo não funcione.

| peça | quant | arquivo | suporte | observação | imagem |
|------|------|------|------|------|------|
| bottom | 1 | [bottom_OpenDecabotMINIV1.stl](https://github.com/triwaca/openDecabot/blob/main/3dPrint/bottom_OpenDecabotMINIV1.stl) | Sem suporte | Contém dobradiças | ![bottom 3d](https://github.com/triwaca/openDecabot/blob/main/images/bottom3D_p.png) |
| left | 1 | [left_OpenDecabotMINIV1.stl](https://github.com/triwaca/openDecabot/blob/main/3dPrint/left_OpenDecabotMINIV1.stl) | Suporte padrão ou árvore | Se necessário imprimir com saias (brim) | ![left 3d](https://github.com/triwaca/openDecabot/blob/main/images/left3D_p.png) |
| right | 1 | [right_OpenDecabotMINIV1.stl](https://github.com/triwaca/openDecabot/blob/main/3dPrint/right_OpenDecabotMINIV1.stl) | Suporte padrão ou árvore | Se necessário imprimir com saias (brim)  | ![right 3d](https://github.com/triwaca/openDecabot/blob/main/images/right3D_p.png) |
| top | 1 | [top_OpenDecabotMINIV1.stl](https://github.com/triwaca/openDecabot/blob/main/3dPrint/top_OpenDecabotMINIV1.stl) | Sem suporte | Imprimir de cabeça para baixo, contém dobradiças | ![top 3d](https://github.com/triwaca/openDecabot/blob/main/images/top3D_p.png) |
| wheel | 2 | [wheel_OpenDecabotMINIV1.stl](https://github.com/triwaca/openDecabot/blob/main/3dPrint/wheel_OpenDecabotMINIV1.stl) ou [wheelWithSupport_OpenDecabotMINIV1.stl](https://github.com/triwaca/openDecabot/blob/main/3dPrint/wheelWithSupport_OpenDecabotMINIV1.stl)| Sem suporte | O modelo opcional _WithSupport_ faz o encaixe com o eixo do motor através do suporte que vem junto com o servo | ![wheel 3d](https://github.com/triwaca/openDecabot/blob/main/images/wheel3D_p.png) |
| linef | 1 | [lineFollow_OpenDecabotMINIV1.stl](https://github.com/triwaca/openDecabot/blob/main/3dPrint/accessories/lineFollow_OpenDecabotMINIV1.stl) | Sem suporte | Peça opcional. Imprimir inclinado a 45º e com bordas de fixação | ![line follow 3d](https://github.com/triwaca/openDecabot/blob/main/images/linef3D_p.png) |

![Peças 3D todas juntas](https://github.com/triwaca/openDecabot/blob/main/images/3dprinted_openDecabotMini.jpg)

# Ferramentas ![Fácil](https://github.com/triwaca/openDecabot/blob/main/images/lickertDecabot4.png)

As ferramentas necessárias para a montagem e programação são as seguintes:
| ferramenta | observação |
|-------|----------------|
| Chave philips ou de fenda  pequena | Escolha de acordo com os parafusos adquiridos |
| Cabo USB | Compatível com seu Wemos D1 Mini (geralmente microUSB) |
| Ferro de solda | Para a montagem das placas de circuito, necessário supervisão de adulto |
| Estanho para solda | Para a montagem das placas de circuito |
| Fita/malha dessoldadora | Para corrigir erros na montagem das placas de circuito |

# Montagem dos circuitos

## Microcontroladora Wemos D1 Mini ![Mediano](https://github.com/triwaca/openDecabot/blob/main/images/lickertDecabot3.png)

![Wemos D1 Mini](https://github.com/triwaca/openDecabot/blob/main/images/componentsWemos_wemosD1Mini.JPG)

A controladora ESP8266 do nosso projeto é vendida em geral sem as conexões (_headers_) soldadas. Para a montagem, escolha os pinos empilháveis (_stackable pin headers_) que já devem vir na compra do seu Wemos D1 Mini. O padrão das shields é montar os pinos fêmea para cima, e os machos para baixo, como na imagem abaixo:

![Wemos D1 Mini montado](https://github.com/triwaca/openDecabot/blob/main/images/componentsWemos_wemosD1MiniAssembled.JPG)

Para auxiliar na solda, encaixe seu Wemos D1 Mini em uma protoboard ou outra shield Wemos para alinhar as barras de pinos. 

![Wemos D1 Mini sendo soldado](https://github.com/triwaca/openDecabot/blob/main/images/componentsWemos_wemosD1MiniSoldering.jpeg)

## Servo Motores 360 ![Super fácil](https://github.com/triwaca/openDecabot/blob/main/images/lickertDecabot5.png)
O robô open Decabot usa dois servos do tipo 360º, ou giro livre. Este servo se caracteriza por não ter o potenciômetro dentro dele, o que permite que ele gire livremente. Os servos comuns só movem-se entre 0º e 180º.

![Diferença entre um servo motor normal e um 360](https://github.com/triwaca/openDecabot/blob/main/images/componentsWemos_servoDiferences.JPG)

O pacote de servo motores vêm junto com alguns acessórios. 

![Pacote de servo motor](https://github.com/triwaca/openDecabot/blob/main/images/componentsWemos_servoPackage.JPG)

O mais importante para a montagem são os pequenos parafusos que prendem a roda ao eixo do servo. Separe-os do pacote antes da instalação.

![Servo Motor 5v](https://github.com/triwaca/openDecabot/blob/main/images/componentsWemos_servo.JPG)

## Display Matriz de LED ![Mediano](https://github.com/triwaca/openDecabot/blob/main/images/lickertDecabot3.png)

![Wemos LED matrix](https://github.com/triwaca/openDecabot/blob/main/images/componentsWemos_ledMatrix.JPG)

O display Led Matrix no formato Wemos Mini é caracterizado por um conjunto de 64 LEDs dispostos em uma peça de 20mm de altura e largura. Permite que o seu Decabot se expresse através de olhos desenhados. Sua montagem exige a solda dos pinos macho na parte de baixo, como na imagem:

![Wemos LED matrix montado](https://github.com/triwaca/openDecabot/blob/main/images/componentsWemos_ledMatrixAssembled.jpg)

O display encaixa-se no Wemos D1 Mini como mostrado na figura abaixo:

![Wemos LED matrix montado](https://github.com/triwaca/openDecabot/blob/main/images/componentsWemos_ledMatrixConnected.JPG)

## Decabot Mini Shield Lite

A conexão entre as pilhas, os servo motores e a controladora é feita por uma shield específica, chamada de Decabot Mini Shield Lite. Ela pode ser adquirida com parceiros comerciais, ou pode ser montada uma versão simplificada dela usando uma placa de circuitos PCB pré-perfurada. A versão comprada tem, além das conexões dos servos nas portas D0 e D6, um Buzzer na porta D8, conexão para giroscópio, acelerômetro e magnetômetro I2C, conexão para tela OLED I2C, e conexão para sensores diversos (como seguidores de linha).

### Adquirindo uma Decabot Mini Shield ![Tranquilo](https://github.com/triwaca/openDecabot/blob/main/images/lickertDecabot5.png)

![Wemos Decabot Mini Shield Lite](https://github.com/triwaca/openDecabot/blob/main/decabotMiniShield/openDecabot_miniShieldOnHand.png)

Você pode comprar uma Decabot Mini Shield montada, ou mesmo um conjunto com todas as peças necessárias para programar seu openDecabot com nossos parceiros comerciais, através do link [parceiros comerciais Decabot](https://github.com/triwaca/openDecabot/wiki/Parceiros-Comerciais-Decabot).

### Montando uma Mini Shield ![Expert](https://github.com/triwaca/openDecabot/blob/main/images/lickertDecabot1.png)

Para montar uma mini shield recomendamos usar como base uma placa de circuitos virgem pré-perfurada. A placa que for usada precisa ter pelo menos 10 furos de lado a lado e o ideal de 9 ou 10 furos de cima a abaixo. A placa, após cortada, não pode ter mais de 30mm de largura nem de altura. Recomendamos a compra do modelo pré-perfurado de 30mm por 70mm, para ser cortado. 

![New perfboard](https://github.com/triwaca/openDecabot/blob/main/images/componentsWemos_perfBoardNew.JPG)

O circuito básico da placa está exibido a seguir. Trata-se apenas de uma ponte de conexão entre os servo motores aos pinos D0 e D6, além da alimentação com 5 volts. Também temos a conexão das pilhas até o pino 5 volts, antes passando por uma chave liga-desliga. 

![Homemade Mini Shield Lite](https://github.com/triwaca/openDecabot/blob/main/decabotMiniShield/openDecabot_basicCircuit.png)

A sugestão de solda das trilhas e conectores está diagramada a seguir. São necessários os seguintes componentes:
* 2 x barra de pinos fêmea 8x1
* 1 x chave liga-desliga pequena
* 2 x barra de pinos macho 3x1
* 1 x conector para o fio de baterias (opções KK, JST, Dupont, ou Borne KRE)

![Homemade Mini Shield Lite](https://github.com/triwaca/openDecabot/blob/main/decabotMiniShield/openDecabot_homemadePcb.png)

1. Corte a placa pré-perfurada de forma que você tenha uma matriz de furos de 10 de largura por 11 de altura. 

![Cut perfboard](https://github.com/triwaca/openDecabot/blob/main/images/miniShield_1.JPG)

2. Solde dois conectores de barras de pino 8x1 fêmea, deixando uma linha livre no topo. 

![perfboard with pin headers 8x1](https://github.com/triwaca/openDecabot/blob/main/images/miniShield_2.JPG)
![perfboard back with pin headers 8x1](https://github.com/triwaca/openDecabot/blob/main/images/miniShield_3.JPG)

3. Solde na parte de trás a chave liga-desliga e o conector de bateria (aqui no caso um Borne KRE para aparafusar os fios). Use as posições indicadas no diagrama apresentado anteriormente. 

![perfboard with basic components](https://github.com/triwaca/openDecabot/blob/main/images/miniShield_4.JPG)

4. Desenhe as trilhas do circuito indicado com solda. Esse processo exige uma boa técnica de solda. Revise as conexões com um multímetro. 

![perfboard with circuit trails](https://github.com/triwaca/openDecabot/blob/main/images/miniShield_5.JPG)

5. A montagem da placa com o restante das placas de LED e controladora deve ficar assim, com os conectores e chave liga-desliga para trás:

![Cut perfboard](https://github.com/triwaca/openDecabot/blob/main/images/miniShield_6.JPG)

Aqui uma imagem de outra shield caseira feita com um par de conectores KK macho fêmea para a bateria:

![Cut perfboard](https://github.com/triwaca/openDecabot/blob/main/images/miniShield_7.JPG)

# Montagem Geral ![Super fácil](https://github.com/triwaca/openDecabot/blob/main/images/lickertDecabot5.png)

Tenha à mão todos os componentes e ferramentas para a montagem antes de iniciar. 

1. Comece dobrando as laterais do chassi principal (peça _bottom_) para que eles fiquem móveis nas dobradiças. Essas abas servirão para instalar acessórios.

![Montando decabot passo 1](https://github.com/triwaca/openDecabot/blob/main/images/montagemOpenDecabot_0.png)

2. Encaixe um servo motor 360 no chassi principal, prendendo-o com a peça lateral, direita ou esquerda. Para prender, use dois parafusos 3mm (comprimento pelo menos 12mm), e chave phillips/fenda pequena. 

![Montando decabot passo 1](https://github.com/triwaca/openDecabot/blob/main/images/montagemOpenDecabot_1.png)

3. Ao encaixar os servo motores, use o gancho e passador de fio para posicionar e prender os fios dos motores. 

![Montando decabot passo 2](https://github.com/triwaca/openDecabot/blob/main/images/montagemOpenDecabot_2.PNG)

4. Encaixe o suporte de 4 pilhas AA na parte de baixo do chassi. Passe os fios pelas canaletas para que fiquem visíveis por cima do chassi. 

![Montando decabot passo 3](https://github.com/triwaca/openDecabot/blob/main/images/montagemOpenDecabot_3.PNG)

5. Coloque o segundo motor e prenda-o com a outra peça lateral e mais dois parafusos 3mm. 

![Montando decabot passo 4](https://github.com/triwaca/openDecabot/blob/main/images/montagemOpenDecabot_4.PNG)

6. Parafuse as rodas nos servo motores usando os parafusos pequenos presentes nos acessórios do seu servomotor. Use uma chave pequena phillips ou uma chave de relojoeiro. Os parafusos devem estar bem presos, ao ponto que ao forçar o giro das rodas, que os servo motores também girem. 

![Montando decabot passo 5](https://github.com/triwaca/openDecabot/blob/main/images/montagemOpenDecabot_5.PNG)

7. Se não tiver colocado ainda os pneus, coloque-os nas rodas com cuidado, se necessário rodando as rodas para encaixar. 

![Montando decabot passo 6](https://github.com/triwaca/openDecabot/blob/main/images/montagemOpenDecabot_6.PNG)

8. (Opcional) Encaixe a plaqueta de acrílico na frente do chassi usando dois parafusos de 3mm. 

![Montando decabot passo 7](https://github.com/triwaca/openDecabot/blob/main/images/montagemOpenDecabot_7.PNG)

9. Monte as placas de circuito entre si, e as encaixe no chassi por dentro, primeiro encaixando a parte da frente (matriz de LED) e depois posicionando a traseira. Nesse momento faça as devidas conexões dos motores servo e dos fios do suporte de bateria. Lembre-se que a **porta USB** do Wemos D1 mini deve apontar **para cima**!

![Montando decabot passo 8](https://github.com/triwaca/openDecabot/blob/main/images/montagemOpenDecabot_8.PNG)

10. Encaixe a peça guia das placas, posicionando-a de forma que as placas fiquem presas. Fixe tudo com um parafuso de 3mm.

![Montando decabot passo 9](https://github.com/triwaca/openDecabot/blob/main/images/montagemOpenDecabot_9.PNG)

11. Parafuse a capota usando dois parafusos de 3mm e chave correspondente. As portas devem fechar e abrir com facilidade. 

![Montando decabot passo final](https://github.com/triwaca/openDecabot/blob/main/images/montagemOpenDecabot_A.PNG)