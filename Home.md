# Projeto 02

## Grupo:

* Caio Sampaio Oliveira, TIA 32195621;
* Guilherme Picoli Rodrigues, TIA 32147317;
* Leonardo Henrique de Oliveira Matos, TIA 32139561.

## Descrição:

**Implementação**

O exemplo a seguir, implementado na linguagem C1, apresenta uma operação de transferência de
fundos entre duas contas:

![image](https://user-images.githubusercontent.com/39320152/197406331-e12c523d-1b3e-46b8-a931-22dbd41f378c.png)
![image](https://user-images.githubusercontent.com/39320152/197406341-83c547d2-d25e-439a-a4a5-e11af5080a59.png)
![image](https://user-images.githubusercontent.com/39320152/197406364-a3727012-b713-43d0-855e-b2cb9029f1e1.png)

O trecho de código tem como objetivo zerar o saldo de uma conta (from) através de várias
transferências para a outra (to). Contudo, acontece uma falha em sua execução causada por um dos
problemas relativos à concorrência apresentados em sala. Para que o código seja executado com
sucesso, é necessário identificar o problema e apresentar uma solução, com base nas observações
relativas aos problemas e suas soluções discutidos em sala.

Considere os seguintes requisitos para o problema acima:

1. A conta to pode receber mais de uma transferência simultânea;
2. A conta from pode enviar mais de uma transferência simultânea;
3. A conta from não pode enviar dinheiro se não tiver mais saldo;
4. A conta to pode trocar de ordem com a conta from, ou seja, a conta que enviava pode
receber e a conta que recebia pode enviar;
5. Poderão ser realizadas até 100 transações simultâneas de transferência.

**PROJETO:** Utilizando o exemplo e os conceitos apresentados em sala, implemente uma solução
para a condição de corrida apresentada no problema.
