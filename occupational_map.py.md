## Descrição
&emsp;Este módulo corresponde à criação do mapa ocupacional de um nó.  
&emsp;O mapa ocupacional é constituido por uma matriz de tamanho váriavel com quantidade de linhas e colunas correspondente à escala do mapa e do tamanho do nó, onde cada célula corresponde à um pedaço do mapa real.  
&emsp;Toda a matriz é iniciada como indefinida, caracter X  
&emsp;Para cada leitura indicando presença de objeto é adicionado 0.25 à célula  
&emsp;Para cada leitura indicando ausência de objeto é subtraido 0.25 à célula  
&emsp;As células que possuem pontuação acima de 1 é considerada ocupada e as celulas que possuem pontuação abaixo de -1 são consideradas desocupadas.  
&emsp;A saida é escrita em um arquivo .txt indicado pelo numero do nó (map_numero.txt).  


## Variáveis
```python
node (int)                                        # nó do mapa ocupacional
x_max_global (float)                              # maior coordenada x da área do nó
x_min_global (float)                              # menor coordenada x da área do nó
y_max_global (float)                              # maior coordenada y da área do nó
y_min_global (float)                              # menor coordenada y da área do nó
blocks_number_x (int)                             # quantidade de colunas
blocks_number_y (int)                             # quantidade de linhas
occ_map_mtx = [[]] (Array[Array[float]])          # matriz do mapa ocupacional -> occ_map_mtx[x_point][y_point]
margin_size = 10 (int)                            # margem do mapa
block_size (int)                                  # tamanho da divisão do mapa (resolução)
```

## Métodos
<details><summary><b>initialize_new_map(node_param, block_size_param) => nil</b></summary>

<b>Descrição:</b><br/>
&emsp;Inicializa as variáveis, iniciando assim um novo mapa, relativo à um nó do grafo.

<b>Ambiente:</b><br/>
&emsp;

<b>Entradas:</b><br/>
&emsp;1-> node_param (hash):  
&emsp;&emsp;hash que contém as informações do nó para construção do mapa, este hash é o mesmo do grapho.py  
&emsp;2-> block_size_param (float):  
&emsp;&emsp;escala dos blocos, 1.0 é escala real  

<b>Saidas:</b><br/>
&emsp;

</details>

<details><summary><b>print_map() => nil</b></summary>

<b>Descrição:</b><br/>
&emsp;Escreve no arquivo .txt a saida do mapa. O nome do arquivo é composto pelo número do nó (map_numero.txt).

<b>Ambiente:</b><br/>
&emsp;

<b>Entradas:</b><br/>
&emsp;

<b>Saidas:</b><br/>
&emsp;

</details>

<details><summary><b>scanner() => nil</b></summary>

<b>Descrição:</b><br/>
&emsp;Responsável por fazer uma varredura utilizando os sensores, escaneando por objetos, preenchendo o mapa com espaços ocupados e desocupados

<b>Ambiente:</b><br/>
&emsp;

<b>Entradas:</b><br/>
&emsp;

<b>Saidas:</b><br/>
&emsp;

</details>