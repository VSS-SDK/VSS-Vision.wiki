Oque é o VSS-Vision?
--------------------
O VSS-Vision é um sistema de visão computacional construído em cima do SO Linux e feito para o rastreamento de robôs, especialmente para a categoria de futebol de robôs [IEEE Very Small Size Soccer][vss]. O mesmo faz parte de um framework que está sendo desenvolvido para a categoria, que consiste em:

> Um programa de Visão Computacional global para a categoria, o [VSS-Vision][vss-vision];

> Um simulador para a categoria, o [VSS-Simulator][vss-simulator];

> Um visualizador de estados em 3D para categoria, o [VSS-Viewer][vss-viewer];

> Uma base de estratégia que pode ser utilizada para obter e enviar dados dos três projetos citados, o [VSS-SampleStrategy][vss-sample].

Mais informações sobre o framework podem ser encontradas em [sirlab.github.io][sirlab_site].

Aspectos Técnicos
-----------------

#### Input Data (Entrada de Dados) ####
Nessa seção é escolhido a entrada de dados do sistema, ou seja, as imagens que iram alimentar o algorimo de visão computacional, existem três opções: Camera, Imagem salva e Video Salvo. Como pode ser visto na figura abaixo.

![screenshot 1](https://raw.githubusercontent.com/SIRLab/VSS-Vision/master/images/input_data.png)

O sistema automáticamente reconhece qualquer camera USB conectada a qualquer distro Linux (Testado em Ubuntu 14.04, Ubuntu 16.04, Debian 8, Fedora 21 e Raspbian), caso não haja nenhuma camera o mesmo desabilita a opção de escolha. O mesmo funciona para as imagens salvas e videos salvos, o programa procura imagens no diretório **VSS-Vision/src/images** e videos em **VSS-Vision/src/videos**.

#### Calibrate Colors (Calibrar Cores) ####
O sistema possibilita a calibragem de 8 cores, Laranja, Amarelo, Azul, Vermelho, Verde, Rosa, Roxo, Marrom. Após o usuário escolher uma cor para calibrar o mesmo deve encontrar um intervalo de cor, no espaço de cores HSV, que represente-a. Ao clicar na tela com o botão direito o sistema da um zoom na área para ajuste fino. Um exemplo de calibragem pode ser visto abaixo.

![screenshot 2](https://raw.githubusercontent.com/SIRLab/VSS-Vision/master/images/calibrate.png)

#### Execution Config (Configuração dos Times) ####
Nessa seção é escolhido a configuração de cores dos times, ou seja, as cores primarias: Azul e Amarelo, e as cores secundárias de cada robôs, se existente. Um exemplo de configuração pode ser visto abaixo.

![screenshot 3](https://raw.githubusercontent.com/SIRLab/VSS-Vision/master/images/exec_conf.png)


[gpl3]: http://www.gnu.org/licenses/gpl-3.0/
[sirface]: https://www.facebook.com/sirlab.faeterj/
[siryou]: https://www.youtube.com/channel/UCLXQhza5oA2EJYsYDbr41ZQ
[sirlink]: https://www.linkedin.com/company/sir-lab
[vss]: http://www.cbr09.fei.edu.br/Regras/VerySmall2008_en.pdf
[protobuf]: https://developers.google.com/protocol-buffers/
[zmq]: http://zeromq.org/
[opencv]: http://opencv.org/
[glfw]: http://www.glfw.org/
[imgui]: https://github.com/ocornut/imgui/
[travis]: https://travis-ci.org/SIRLab/VSS-Vision
[samplestrategy]: https://github.com/SIRLab/VSS-SampleStrategy
[install]: https://github.com/SIRLab/VSS-Vision/blob/master/INSTALL.md

[vss-vision]: https://github.com/SIRLab/VSS-Vision
[vss-simulator]: https://github.com/SIRLab/VSS-Simulator
[vss-viewer]: https://github.com/SIRLab/VSS-Viewer
[vss-sample]: https://github.com/SIRLab/VSS-SampleStrategy
