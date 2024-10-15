Welcome to the estagio-RB wiki!

1) Dado a sequência de Fibonacci, onde se inicia por 0 e 1 e o próximo valor sempre será a soma dos 2 valores anteriores (exemplo: 0, 1, 1, 2, 3, 5, 8, 13, 21, 34...), escreva um programa na linguagem que desejar onde, informado um número, ele calcule a sequência de Fibonacci e retorne uma mensagem avisando se o número informado pertence ou não a sequência.

IMPORTANTE: Esse número pode ser informado através de qualquer entrada de sua preferência ou pode ser previamente definido no código;

`def pertence_fibonacci(num):`

    `a, b = 0, 1  # Início da sequência de Fibonacci`
    `if num == 0 or num == 1:  # Caso especial, 0 e 1 pertencem sempre`
        `return True`
    
    `# Enquanto o número b (da sequência) for menor ou igual ao número informado`
    `while b <= num:`
        `if b == num:  # Se o número for igual ao número Fibonacci, retornamos True`
            `return True`
        `a, b = b, a + b  # Atualizamos a sequência com a soma dos dois anteriores`
    
    `return False  # Se não encontramos o número, retornamos False`

`# Entrada do número`
`numero = int(input("Informe um número: "))`

`# Verifica se o número pertence à sequência`
`if pertence_fibonacci(numero):`
    `print(f"O número {numero} pertence à sequência de Fibonacci.")`
`else:`
    `print(f"O número {numero} NÃO pertence à sequência de Fibonacci.")`

////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////

2) Escreva um programa que verifique, em uma string, a existência da letra ‘a’, seja maiúscula ou minúscula, além de informar a quantidade de vezes em que ela ocorre.

IMPORTANTE: Essa string pode ser informada através de qualquer entrada de sua preferência ou pode ser previamente definida no código;

`def conta_letra_a(texto):`
    `# Converte todo o texto para letras minúsculas`
    `texto = texto.lower()`
    
    `# Conta quantas vezes a letra 'a' aparece`
    `quantidade_a = texto.count('a')`
    
    `return quantidade_a`

`# Entrada da string`
`texto = input("Informe uma string: ")`

`# Calcula a quantidade de letras 'a'`
`quantidade = conta_letra_a(texto)`

`# Exibe o resultado`
`print(f"A letra 'a' aparece {quantidade} vezes na string.")`

//////////////////////////////////////////////////////////////////////////////////////////////////////////////////

3) Observe o trecho de código abaixo: int INDICE = 12, SOMA = 0, K = 1; enquanto K < INDICE faça { K = K + 1; SOMA = SOMA + K; } imprimir(SOMA);

Ao final do processamento, qual será o valor da variável SOMA?

`# Valores iniciais`
`indice = 12`
`soma = 0`
`k = 1`

`# Enquanto k for menor que o índice (12)`
`while k < indice:`
    `k = k + 1  # Incrementa k`
    `soma = soma + k  # Adiciona o valor de k à soma`

`# Exibe o valor da soma final`
`print(f"O valor da soma é: {soma}")`

O VALOR DA SOMA SERA:77


4) Descubra a lógica e complete o próximo elemento:

a) 1, 3, 5, 7, 9
b) 2, 4, 8, 16, 32, 64, 128
c) 0, 1, 4, 9, 16, 25, 36, 49
d) 4, 16, 36, 64, 100
e) 1, 1, 2, 3, 5, 8, 13
f) 2,10, 12, 16, 17, 18, 19, 200


5) Você está em uma sala com três interruptores, cada um conectado a uma lâmpada em salas diferentes. Você não pode ver as lâmpadas da sala em que está, mas pode ligar e desligar os interruptores quantas vezes quiser. Seu objetivo é descobrir qual interruptor controla qual lâmpada. Como você faria para descobrir, usando apenas duas idas até uma das salas das lâmpadas, qual interruptor controla cada lâmpada? 

primeiro Ligaria o primeiro interruptore
Depois, desliguei o primeiro interruptor
Em seguida, ligava o segundo interruptor

primeira ida ate a sala das lampadas ao ir até a sala das lâmpadas, encontraria três possíveis situações:
A lâmpada acesa estará conectado no segundo interruptor ,
Uma lâmpada apagada, mas quente ,primeiro interruptor ,
A lâmpada apagada e fria estará o terceiro interruptor

