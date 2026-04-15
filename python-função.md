# 2. Validador de CPF (simplificado)

def validar_cpf(cpf):
    if len(cpf) != 11 or not cpf.isdigit():
        return False

    
    soma = sum(int(cpf[i]) * (10 - i) for i in range(9))
    d1 = (soma * 10 % 11) % 10

 
    soma = sum(int(cpf[i]) * (11 - i) for i in range(10))
    d2 = (soma * 10 % 11) % 10

    return cpf[-2:] == f"{d1}{d2}"


print(validar_cpf("12345678909"))
#3. Tabuada




def tabuada(numero, inicio=1, fim=10):
    for i in range(inicio, fim + 1):
        print(f"{numero} x {i} = {numero * i}")

tabuada(5)
#4. Contador de Palavras



def contar_palavras(texto):
    palavras = texto.split()
    contagem = {}

    for p in palavras:
        contagem[p] = contagem.get(p, 0) + 1

    return contagem

texto = input("Digite uma frase: ")
print(contar_palavras(texto))
#5. Ordenação Personalizada (Bubble Sort)


def ordenar_lista(lista, crescente=True):
    n = len(lista)
    nova = lista[:]

    for i in range(n):
        for j in range(0, n - i - 1):
            if (crescente and nova[j] > nova[j+1]) or (not crescente and nova[j] < nova[j+1]):
                nova[j], nova[j+1] = nova[j+1], nova[j]

    return nova

print(ordenar_lista([5, 2, 9, 1], True))
#6. Jogo de Adivinhação



import random

def jogar():
    numero = random.randint(1, 100)
    tentativas = 0

    while True:
        palpite = int(input("Adivinhe o número: "))
        tentativas += 1

        if palpite < numero:
            print("Maior")
        elif palpite > numero:
            print("Menor")
        else:
            print("Acertou!")
            return tentativas

print("Tentativas:", jogar())
#7. Conversor de Bases


def converter_base(numero, base_origem, base_destino):
    decimal = int(numero, base_origem)

    if base_destino == 2:
        return bin(decimal)[2:]
    elif base_destino == 8:
        return oct(decimal)[2:]
    elif base_destino == 16:
        return hex(decimal)[2:].upper()
    else:
        return str(decimal)

print(converter_base("1010", 2, 16))
#8. Caixa Eletrônico


def sacar(valor):
    if valor % 2 != 0:
        return None

    notas = [100, 50, 20, 10, 5, 2]
    resultado = {}

    for nota in notas:
        qtd = valor // nota
        resultado[nota] = qtd
        valor %= nota

    return resultado

print(sacar(186))
#9. Analisar Lista



def analisar_lista(lista):
    menor = min(lista)
    maior = max(lista)
    soma = sum(lista)
    media = soma / len(lista)
    return menor, maior, soma, media

numeros = []
while True:
    n = int(input("Digite um número (-1 para sair): "))
    if n == -1:
        break
    numeros.append(n)

menor, maior, soma, media = analisar_lista(numeros)

print("Menor:", menor)
print("Maior:", maior)
print("Soma:", soma)
print("Média:", media)
#10. Sistema de Estoque



estoque = []

def adicionar_produto(nome, quantidade):
    global estoque
    estoque.append({"nome": nome, "quantidade": quantidade})

def remover_produto(nome):
    global estoque
    estoque = [p for p in estoque if p["nome"] != nome]

def listar_estoque():
    for p in estoque:
        print(p)


while True:
    print("\n1 - Adicionar")
    print("2 - Remover")
    print("3 - Listar")
    print("0 - Sair")

    op = input("Escolha: ")

    if op == "1":
        nome = input("Nome: ")
        qtd = int(input("Quantidade: "))
        adicionar_produto(nome, qtd)
    elif op == "2":
        nome = input("Nome: ")
        remover_produto(nome)
    elif op == "3":
        listar_estoque()
    elif op == "0":
        break