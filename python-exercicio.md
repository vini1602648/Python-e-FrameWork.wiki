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



destino = input(f'degite a viagem:  {viagens.keys()}')
print(viagens[destino])

pessoas = int(input('digite o numeros de pessoas: '))
total= viagens[destino]['preco'] * pessoas

print(total)
d1 = total * 0.10 * (pessoas>3)
d2 = total * 0.05 * (total>10000)
d3 = (viagens[destino]['vagas'] < pessoas)* total +500
d4 = (viagens[destino]['destino'] != destino) = 0
print(d1)
print(d2)
print(d3)
print(d4)
