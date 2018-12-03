## Descrição
Este é um script responsável por facilitar a criação dos nós do mapa topológico.  
Este script não é um modulo, ele funciona idependente dos demais e possui um único objetivo de criar o arquivo contendo os nós do mapa topológico.  
Abaixo segue como utiliza-lo.

## Como Usar
1º Defina onde sera salvo o arquivo no linha 31, e lembre-se de colocar o endereço completo, padrão:(text/grafo.txt)
2º Rode o set_graph.py
3º Diga o número do novo nó
4º Diga os numeros dos nós adjacentes, separados por um único espaço
5º Mova o robô pelo contorno do quadrante retornando para o mesmo local de partida
6º O nó será salvo
7º Repita do 3º passo em diante ou pressione Ctrl + C para sair

OBS1: O algoritmo funciona salvando os rastros do robô com uma taxa de 1hz, e calcula o ponto central com base nos pontos salvos

FORMATO DE SAIDA:

numero_no   [nos conectados]    [ponto central x, ponto central y]  [[passo1 x, passo1 y], [passo2 x, passo2 y], ...]

OBS: separados por TAB

OBS2: Para alterar o formato de saida mude as linhas 60 - 63

## Variáveis
```python
global_position(hash)          # Coordenadas X e Y atuais do robô
```

## Métodos
<details><summary><b>callback_pose(odometry) => nil</b></summary>

<b>Descrição:</b><br/>
&emsp;Alimenta os dados de posição absoluta em x, y e z, e os dados de roll, pitch e yaw.

<b>Ambiente:</b><br/>
&emsp;

<b>Entradas:</b><br/>
&emsp;1-> scan (sensor_msgs.msg.Odometry):  
&emsp;&emsp;dados da odometria  

<b>Saidas:</b><br/>
&emsp;

</details>

<details><summary><b>append_to_file(msg_str) => nil</b></summary>

<b>Descrição:</b><br/>
&emsp;Adiciona ao final do arquivo a mensagem enviada por parametro

<b>Ambiente:</b><br/>
&emsp;

<b>Entradas:</b><br/>
&emsp;1-> msg_str(string):  
&emsp;&emsp;mensagem a ser adicionanda ao finla do arquivo  

<b>Saidas:</b><br/>
&emsp;

</details>

<details><summary><b>save_new_node(node_number, connected_nodes) => nil</b></summary>

<b>Descrição:</b><br/>
&emsp;Lógica para criar e salvar um novo nó. Realiza a leitura da posição do robô na frequencia de 1hz e obtem os dados que compõem um nó.

<b>Ambiente:</b><br/>
&emsp;

<b>Entradas:</b><br/>
&emsp;1-> node_number(int):  
&emsp;&emsp; número do nó a ser salvo  
&emsp;1-> connected_nodes(Array[int]):  
&emsp;&emsp; nós conectado a este nó  

<b>Saidas:</b><br/>
&emsp;

</details>

<details><summary><b>is_in_range((p_x, p_y), p_range) => nil</b></summary>

<b>Descrição:</b><br/>
&emsp;Verifica se um dado ponto, esta contido no range ao redor do robô

<b>Ambiente:</b><br/>
&emsp;

<b>Entradas:</b><br/>
&emsp;1-> (p_x, p_y) (tupla):  
&emsp;&emsp;coordenadas x e y do ponto para verificação  
&emsp;1-> p_range (float):  
&emsp;&emsp;distância ao redor do robô  

<b>Saidas:</b><br/>
&emsp;

</details>

<details><summary><b>calc_middle(arr_points) => nil</b></summary>

<b>Descrição:</b><br/>
&emsp;Dado um conjunto de pontos, que formam as laterais do nó, calcula o ponto do meio

<b>Ambiente:</b><br/>
&emsp;

<b>Entradas:</b><br/>
&emsp;1-> arr_points (Array[Array[float]]):  
&emsp;&emsp;conjunto de pontos, que formam a área do nó.  

<b>Saidas:</b><br/>
&emsp;

</details>

<details><summary><b>listener() => nil</b></summary>

<b>Descrição:</b><br/>
&emsp;Esta função é definida como raiz para o nó de comunicação do ros. Sua função é semelhante a de uma main em c,
realizando a captuda de dados enseridos pelo usuário e iniciando a leitura dos dados do grapho.

<b>Ambiente:</b><br/>
&emsp;

<b>Entradas:</b><br/>
&emsp;

<b>Saidas:</b><br/>
&emsp;

</details>