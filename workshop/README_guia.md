# Workshop ROS 2 — Mapeamento e Navegação Autônoma

Repositório com os pacotes desenvolvidos durante o workshop de ROS 2, Gazebo e Cartographer SLAM.

## Estrutura do Repositório

* src/robo_lp/ — Nó principal em C++ (route_mapper.cpp) que percorre waypoints usando odometria (/odom), publica velocidades em /cmd_vel e evita obstáculos próximos com /scan.
* src/robo_gazebo/ — Arquivos de simulação no Gazebo (sim.launch.py, mundo sala.sdf e configuração da ponte ROS–Gazebo em config/bridge.yaml).
* src/robo_description/ — Descrição URDF/Xacro do robô (robo.urdf.xacro).
* src/ttbot/ — Nó auxiliar de desvio de obstáculos (obstacle_avoider).
* maps/  — Arquivos de mapa gerados pelo Cartographer (.pgm e .yaml).
