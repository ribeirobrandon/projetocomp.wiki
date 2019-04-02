Bem-vindo ao Wiki para o projeto da disciplina de Compiladores!

Este projeto visa a implementação da estrutura Léxica, Sintática e Semântica de uma linguagem de nossa preferência. 

# Requisitos da Linguagem

Utilizaremos como base algumas palavras reservadas de linguagens previamente conhecidas, sendo elas: Portugol, C e Java. 

Exemplo de código:
```
inteiro<10>: vetor!                  
inteiro: i!                         

início
    para i de 0 até 10 faça passo 1 
        tela vetor<i>!                
fim
```
  ###    Componentes da Linguagem

 1. Variáveis

       **Inteiro** - para representar números inteiros

       **Real** - para representar números com casas decimais
         
       **ABC** - para representar caracteres
         
       **Inteiro<Quantidade_de_Elementos_do_Vetor>** - para representar um vetor de números inteiros. Onde, dentro do <>
         deve ser especificada a quantidade de elementos
         
       **Real<Quantidade_de_Elementos_do_Vetor>**- para representar um vetor de números reais. Onde, dentro do <> deve 
         ser especificada a quantidade de elementos
         
       **ABC<Quantidade_de_Elementos_do_Vetor>** - para representar um vetor de caracteres. Onde, dentro do <> deve ser 
         especificada a quantidade de elementos

# Parte 1
Analisador Léxico (24/04)