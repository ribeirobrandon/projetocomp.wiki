Bem-vindo ao Wiki para o projeto da disciplina de Compiladores!

Este projeto visa a implementação da estrutura Léxica, Sintática e Semântica de uma linguagem de nossa preferência. 

# Requisitos da Linguagem

Utilizaremos como base algumas palavras reservadas de linguagens previamente conhecidas, sendo elas: Portugol, C e Java. 

Exemplo de código:
```
inteiro<10>: vetor!                  
inteiro: i!                         

início
    para i>0 até i>10 faça passo 1 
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


 2. Palavras e Símbolos Reservados 

    **!** - indica final de linha

    **:** - indica a declaração de uma variável

    **para..até..faça..passo** - indica uma estrutura de repetição
    
    **}** - símbolo de atribuição
    
    **' + ', ' - ', ' * ', ' / '** - símbolos aritméticos de adição, subtração, multiplicação e divisão, respectivamente

    **=** - símbolo relacional de igualdade
    
    **#** símbolo relacional de diferente

    **)** - símbolo relacional de maior que

    **(** - símbolo relacional de menor que

    **=)** - símbolo relacional de maior ou igual

    **=(** - símbolo relacional de menor ou igual
    

# Parte 1
Analisador Léxico (24/04)