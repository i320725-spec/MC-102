# MC-102
notas de mc102
# funções

1. print(" ")
input
print("argumento 1", "argumento 2", "argumento 3")
output
argumento 1 argumento 2 argumento 3
## parâmentro sep
- é um parâmetro da função print() que define o que será colocado entre os elementos
ex: normal 
input
print("olá", "mundo")
output
olá mundo
- isso acontece porque, por padrão sep = " "

### mudando o sep
input
print("olá", "mundo", sep= "-")

## quebra de linha (\n)
sem:
input
print("2022", "unicamp", "MC102", sep = " - ", end = "!")
print("Novo texto")
output
2022 - unicamp - MC102!Novo texto

com:
input
print("2022", "unicamp", "MC102", sep = " - ", end = "!\n")
print("Novo texto")
output
2022 - unicamp - MC102!
Novo texto!

## comentários
- é possível adicionar um comentário usando #
ex:
input
print("Hello world!") # Exemplo de função print
output
Hello world
- o caractere # é usado para comentar uma única linha
- é possivel comentar mais de uma linha usando '''
ex:
'''
parâmetros importantes da função print
sep: Texto usado na separação dos argumentos recebidos.
end: Texto impresso no final da execução da função.
'''

## funções -- tipos
int -- inteiros
float -- numeros reais
str -- caracteres
bool -- true / false

a função type mostra o tipo, exemplo:
type(<argumento>)

## atualizações (de variáveis) compactas
x += y é equivalente a x = x + y
x -= y é equivalente a x = x - y
e assim por diante...

## operadores com strings
ordem:
1. replicação
2. concatenação
ex 
"a" + "b" * 3
abbb

## comparações numéricas
5 != 4   (5 é diferente de 4)
5 == 5 (5 éigual a 5)
obs.:
"==" compara valores 
"=" atribui um valor

ordem considerada para os caracteres do alfabeto:
ABC...XYZabc...xyz
