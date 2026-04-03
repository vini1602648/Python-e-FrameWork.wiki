temperatura = float(input('temperatura: '))
umidade =  float(input('aumidade: '))
gas_inflamavel = int(input('gás inflamável (0/1): '))

Critico = gas_inflamavel == 1 and temperatura >= 40  and umidade >= 80
criti = Critico and print('risco critico')

Alto = temperatura >= 40 and umidade >= 80 and gas_inflamavel == 0
altu = Alto and print('risco alto')


Medio =  temperatura >= 25 and temperatura <= 40 and umidade >= 50 and umidade <= 80
midi = Medio and print('risco medio')

baixo = not Critico == True and not Alto == True and not Medio == True and print('risco baixo')