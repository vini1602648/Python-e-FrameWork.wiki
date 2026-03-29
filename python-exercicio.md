viagens = {
    "Paris": {
         "preco": 5000,
         "vagas": 5
     },
     "Nova York": {
         "preco": 4000,
         "vagas": 3
     },
     "Tokyo": {
         "preco": 6000,
         "vagas": 2
     }
}

destino = input(f'digite a viagem: {list(viagens.keys())}: ')

print(viagens.get(destino, {}))

pessoas = int(input('digite o numeros de pessoas: '))

existe = destino in viagens

preco = viagens.get(destino, {}).get('preco', 0)
vagas = viagens.get(destino, {}).get('vagas', 0)

total = preco * pessoas * existe

print(total)

d1 = total * 0.10 * (pessoas > 3)
d2 = total * 0.05 * (total > 10000)

d3 = 500 * (vagas < pessoas)

d4 = total * (not existe)

print(d1)
print(d2)
print(d3)
print(d4)