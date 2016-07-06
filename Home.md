### Oque é o VSS-Vision? ###

O VSS-Vision é um sistema de visão computacional construído em cima do SO Linux e feito para o rastreamento de objetos, especialmente robôs e uma bola golfe para a categoria de futebol de robôs [IEEE Very Small Size Soccer][vss]. O mesmo faz parte de um framework que está sendo desenvolvido para a categoria, que consiste em:

> Um programa de Visão Computacional global para a categoria, o [VSS-Vision][vss-vision];

> Um simulador para a categoria, o [VSS-Simulator][vss-simulator];

> Um visualizador de estados em 3D para categoria, o [VSS-Viewer][vss-viewer];

> Uma base de estratégia que pode ser utilizada para obter e enviar dados dos três projetos citados, o [VSS-SampleStrategy][vss-sample].

Mais informações sobre o framework podem ser encontradas em [sirlab.github.io][sirlab_site].

### Funcionamento ###
O funcionamento do programa, isto é, como escolher uma câmera, calibrar uma cor, calibrar o campo, definir as cores de cada time e iniciar o rastreamento, pode ser visto em [Working][working].

### Aspectos Técnicos ###
O aspectos técnicos de implementação, isto é, técnicas de programação, metodologias empregadas e soluções, podem ser vistos em [Technical Aspects][tech].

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
[sirlab_site]: http://sirlab.github.io/vss.html
[working]: https://github.com/SIRLab/VSS-Vision/wiki/Working
[tech]: https://github.com/SIRLab/VSS-Vision/wiki/Technical-Aspects