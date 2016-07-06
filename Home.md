Oque é o VSS-Vision?
--------------------
O VSS-Vision é um sistema de visão computacional construído em cima do SO Linux e feito para o rastreamento de robôs, especialmente para a categoria de futebol de robôs [IEEE Very Small Size Soccer][vss]. O mesmo faz parte de um framework que está sendo desenvolvido para a categoria, que consiste em:

> Um programa de Visão Computacional global para a categoria, o [VSS-Vision][vss-vision];

> Um simulador para a categoria, o [VSS-Simulator][vss-simulator];

> Um visualizador de estados em 3D para categoria, o [VSS-Viewer][vss-viewer];

> Uma base de estratégia que pode ser utilizada para obter e enviar dados dos três projetos citados, o [VSS-SampleStrategy][vss-sample].

Mais informações sobre o framework podem ser encontradas em [sirlab.github.io][sirlab_site].



**Features**
> **Calibration:** The system provide an ambience of calibration where is possible calibrate a rotation in Axis Y (Yaw) of camera, two points of cut denominated top and bottom point of the image and the colors: orange, blue, yellow, red, green, pink, purple and brown. The system check and list all cameras USB connected in any Linux Distros, it's possible use these cameras and use images JPG saved on the folder "/src/vision/Utils/Images".

> **GUI:** The system provide a graphical user interface to simplify the interaction like change camera mode, build a configuration of colors of both teams (or only one).

> **Data persistence:** The system provide a simple data storage that saves the calibration and configurations of teams, facilitating the interaction.

> **3D ambience:** The system provide a 3D world with a replica of field, ball and robots.

How VSS-Vision work?
--------------------

Why should I use VSS-Vision ?
-----------------------------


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
