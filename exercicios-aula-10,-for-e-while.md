#1. Tabuada Personalizada

numero = int(input("Digite um número: "))

for i in range(1, 11):
    print(f"{numero} x {i} = {numero * i}")
    
    
#2. Contagem Regressiva com Pausa

numero = int(input("Digite um número: "))

while numero >= 0:
    print(numero)
    numero -= 1

print("Fogo!")

#3. Média de Notas com while


soma = 0
quantidade = 0

while True:
    nota = float(input("Digite uma nota (ou -1 para sair): "))
    
    if nota == -1:
        break
    
    if nota < 0 or nota > 10:
        print("Nota inválida!")
        continue
    
    soma += nota
    quantidade += 1

if quantidade > 0:
    media = soma / quantidade
    print(f"Média: {media:.2f}")
else:
    print("Nenhuma nota válida foi inserida.")
    
    
#4. Validação de Senha com Limite de Tentativas
senha_correta = "python123"
tentativas = 0

while tentativas < 3:
    senha = input("Digite a senha: ")
    
    if senha == senha_correta:
        print("Acesso liberado")
        break
    else:
        print("Senha incorreta")
    
    tentativas += 1

if tentativas == 3:
    print("Conta bloqueada")
    
    
#5. Números Primos


numero = int(input("Digite um número: "))

if numero <= 1:
    print("Não é primo")
else:
    for i in range(2, numero):
        if numero % i == 0:
            print("Não é primo")
            break
    else:
        print("É primo")
        
        
#6. Sequência de Fibonacci


n = int(input("Quantos termos da sequência Fibonacci? "))
a, b = 0, 1

for _ in range(n):
    print(a)
    a, b = b, a + b
    
    
#7. Soma de Dígitos


numero = int(input("Digite um número: "))
soma = 0

while numero > 0:
    digito = numero % 10
    soma += digito
    numero //= 10

print(f"Soma dos dígitos: {soma}")


#8. Menu Interativo


import datetime

while True:
    print("\n1 - Olá")
    print("2 - Data e hora")
    print("3 - Sair")
    
    opcao = input("Escolha uma opção: ")
    
    if opcao == "1":
        print("Olá!")
    elif opcao == "2":
        agora = datetime.datetime.now()
        print("Data e hora:", agora)
    elif opcao == "3":
        print("Saindo...")
        break
    else:
        print("Opção inválida!")
        
        
#9. Simulador de Lançamento de Dados


import random

contagem = [0] * 6

for _ in range(100):
    resultado = random.randint(1, 6)
    contagem[resultado - 1] += 1

for i in range(6):
    print(f"Face {i+1}: {contagem[i]} vezes")