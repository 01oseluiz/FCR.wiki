# INFORMAÇÕES DO PROJETO
Este projeto foi desenvolvido para a matéria de **Fundamentos Computacionais de Robótica** - 2018/2.  
Tendo como objetivo aplicar princípios e métodos de movimentação e sensoriamento de robôs.  
​Neste projeto foi utilizado o simulador [ROS](http://www.ros.org/) e o pacote [FCR2018](https://github.com/Gastd/fcr2018) (fornecido pela matéria), que possue o robô **Pioneer 3-AT**.

> Atualmente este repositório possui as funcionalidades que cobrem os requisitos para o **Trabalho 2** (Final) da matéria.  
> Para este trabalho tambem há um video exibindo o robô em funcionamento. Este video pode ser encontrado no rodapé desta página ou na pasta raiz do projeto.

# FEATURES
- Mover o robô do ponto A ao ponto B
- Evitar colisões com objetos e paredes
- Criação de mapa topológico (trabalho manual usando script em python)
- Criação de mapa ocupacional a partir do mapa topológico
- Interação com o usuário via terminal
- Navegar pelo mapa topológico e ocupacional exibindo a posição atual do robô no terminal

# INFORMAÇÕES DO SISTEMA
**Sistema Operacional​​:** Ubuntu 18.04  
**RosDistro​​:** Melodic [Full]  
**Roscpp​​:** 1.14.3  
**Rospy​​:** 1.14.3  
**Python:** 2.7.15  

# SUB-DIVISÃO DAS PASTAS
```python
assets                                                 # Banco de recursos
    imgs                                                    # Imagens do projeto
    text                                                    # Arquivos texto do projeto
src                                                    # Arquivos fonte (python)
    main.py                                                 # Arquivo principal (gerencia as funcionalidades do robô)
    cords_calc.py                                           # Referente à calculos de cordenadas
    data.py                                                 # Referente aos dados do robô
    graph.py                                                # Referente ao mapa topológico
    move_logic.py                                           # Referente a logica de movimentação do robô
    occupational_map.py                                     # Referente ao mapa ocupacional
    set_graph.py                                            # Script para criação do mapa topológico
```
> Para informações detalhadas dos arquivos fontes, acessar no menu lateral.