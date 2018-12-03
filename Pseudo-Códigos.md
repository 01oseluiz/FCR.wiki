# PSEUDO-CÓDIGOS

### Movimentar de um ponto A ao ponto B
```python
INICIO
    enquanto verdade
        se está no ponto B
            comemorar
        se não
            calcular ponto intermediário

            se yaw certo para ir ao ponto intermediário
                vá reto
            se não
                vire para o yaw certo
            fim se

            se próximo de colidir
                mude yaw para longe do objeto (direita ou esquerda)
            fim se
        fim se
    fim enquanto
FIM
```

### Cálculo do ponto intermediário
```python
PONTO INTERMEDIARIO
    para cada range do scan
        se existem 10 ranges lado a lado com distância > 6
            adicionar aos possíveis caminhos
        fim se
    fim para

    para cada possível caminho
        pontuação = yaw para este caminho - yaw para o ponto B
    fim para

    definir x e y do novo caminho baseado no caminho com menor pontuação
FIM
```