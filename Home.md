
***
## ## 
***

***
## Caderno Python

***
 ## Novo Tec 19/04/2023


`print("Olá Mundo!")`
***
 No sistema operacional Windows o interpretador Python deverá ser instalado para que possa ser utilizado, nos sistemas operacionais derivados de Linux na sua maioria já vem com o interpretador Python instalado por padrão, no macOS também. Para saber se o interpretador Python está instalado e qual sua versão utilize o comando a seguir:

`python --versio` 

Caso não tenha o interpretador Python instalado, faça a instalação, é um pré-requisito para poder construir programas e scripts em Python.

Para entrar no prompt de comando do windows devo digitar cmd na barra de pesquisa do windows:

`cmd`

Para entrar no prompt do python digitar python:

`python`

Para sair do prompt do python digitar:

`exit()`

***
`Identação`
if 5>2:
**TAB** print("cinco é maior que  2")

  Dentro dos parenteses em vez de colocar 2 em numero,é so colocar dois por extenso,com isso não a erro
***

##  2 - Exercicio de programação
***

2.1 - Faça um programa que receba a como entrada dois números inteiros e faça a multiplicação entre esses dois números
respostas:https://github.com/Rabelaqbv/Caderno-Python/blob/main/multiplicador.py

2.2 -  Faça um programa que pergunte ao usuario sua idade, o programa responde se ele é de maior ou menor de idade
respostas:https://github.com/Rabelaqbv/Caderno-Python/blob/main/idadeusuario.py 
***

## 3 - Exercicio
Questões:

3.1 - O que é RENPY?

R:O Ren’Py é, como dito anteriormente, um engine opensource que utiliza a linguagem de Python. Ele contém em si uma biblioteca de códigos já prescritos onde consta-se com uma estrutura base para se desenvolver um jogo do gênero visual novel

***


3.2 - Como Fazemos para instalar e criar um novo jogo no RENPY

R:Para instalar, basta descompactar o arquivo para uma pasta de seu computador, e executar o software clicando no executável conforme a versão do seu sistema, e a tela principal do programa já será exibida, permitindo acesso a todas as funcionalidades do programa.O Ren'Py Visual Novel Engine é um motor de jogo open source que facilita a criação de visual novels, uma forma de narrativa mediada pelo computador.
***


3.3 - Qual o comando para criar um novo personagem?

R: `define i = Character('nome')`

   `define s = Character('nome')`
***


3.4 - Como exibir a fala do personagem?

R:È preciso adicionar o personagem vai ser usado o comando:
`Show`

Adicionar "Character" define o personagem e na mesma linha escrever dentro de aspas a fala

***

 s "Sure, but what's a \"visual novel?\""

menu:

    "It's a videogame.":
        jump game

    "It's an interactive book.":
        jump book

label game:

    m "It's a kind of videogame you can play on your computer or a console."

    jump marry

label book:

    m "It's like an interactive book that you can read on a computer or a console."

    jump marry

label marry:

    "And so, we become a visual novel creating duo."

***
## 4.1 - Descreva como Criar um menu interativo na Engine RENPY, mostre um exemplo de código:

R:Primeiro temos que decidir a pergunta a ser feita, depois disso determinar as respostas, uma para sim e outra para não, após isso colocar aas ações a serem feitas depois da decisão tomada. A seguir um exemplo do codigo. menu:

s "Sure, but what's a \"visual novel?\""
menu:

`"It's a videogame.":
    jump game

"It's an interactive book.":
    jump book`

label game:

`m "It's a kind of videogame you can play on your computer or a console."

jump marry`

label book:

`m "It's like an interactive book that you can read on a computer or a console."

jump marry`

label marry:

´"And so, we become a visual novel creating duo.`
***
## 5.1 - Faça um programa que pergunte o nome do usuário e responda o usuário com: Seja bem vindo[nome do usuário].
`nome=input("Qual seu nome?")´

`print("Seja bem vindo", nome)´

## 5.2 - Faça um Programa que peça a temperatura em graus Fahrenheit, transforme e mostre a temperatura em graus Celsius.

C = 5 * ((F-32) / 9).

`f=input ("Qual a temperatura em °F?")`

`x=float(f)`

`print (x)`

`C= 5 * (x-32) /9`

`print(C)` 
***
 ## 5.3 - Faça um programa que peça para o usuario digitar uma letra e verifique se a letra é vogal ou consoante
`letrinha=input("Digite uma letra: \n")

if letrinha=="a":

`print("Você digitou uma vogal")`

elif letrinha=="e":

`print("Vovê digitou uma vogal")`

elif letrinha=="i":

`print("Você digitou uma vogal")`

elif letrinha=="o":

`print("Você digitou uma vogal")`

else:

`print("Você digitou uma consoante")`