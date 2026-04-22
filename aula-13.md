class Livro:
    def __init__(self, titulo, autor, ano, disponivel=True):
        self.titulo = titulo
        self.autor = autor
        self.ano = ano
        self.disponivel = disponivel

    def emprestar(self):
        if self.disponivel:
            self.disponivel = False
            print("Livro emprestado")
        else:
            print("Indisponível")

    def devolver(self):
        self.disponivel = True
        print("Livro devolvido")

    def info(self):
        status = "Disponível" if self.disponivel else "Indisponível"
        print(f"Título: {self.titulo}")
        print(f"Autor: {self.autor}")
        print(f"Ano: {self.ano}")
        print(f"Status: {status}")


livro1 = Livro("Dom Casmurro", "Machado de Assis", 1899)
livro2 = Livro("Harry Potter", "J.K. Rowling", 1997)

livro1.info()
livro1.emprestar()
livro1.info()
livro1.devolver()
livro1.info()

livro2.info()





class Funcionario:
    def __init__(self, nome, cargo, salario):
        self.nome = nome
        self.cargo = cargo
        self.salario = salario

    def aumentar_salario(self, percentual):
         p = self.salario * percentual
         print(p)
         self.salario = self.salario + p

         return self.salario

       
f = Funcionario('ana','programadora', float(input('>>')))
print(f.aumentar_salario(0.05))



class Calculadora:
    def numero_1(self, a):
        a = 10
        self.numero_1 = a

    def numero_2(self, b):
        b = 2
        self.numero_2 = b

    def somar(self):
        somar = self.numero_1 + self.numero_2
        return somar
    
    def subitrair(self):
        subitrair = self.numero_1 - self.numero_2
        return subitrair
    
    def multiplicar(self):
        multiplicar = self.numero_1 * self.numero_2
        return multiplicar
    
    def dividir(self):
        dividir = self.numero_1 / self.numero_2
        return dividir
    

resultados = Calculadora()

resultados.numero_1(10)
resultados.numero_2(2)

print(resultados.somar())
print(resultados.subitrair())
print(resultados.multiplicar())
print(resultados.dividir())

class Carro:
    def __init__(self, carro, acelerar, frear, velocidade):
        self.carro = carro
        self.acelerar = acelerar
        self.frear = frear
        self.velocidade = 0

    def velocidade_inicial(self):
        self.inicial = 0
        return self.inicial

    def acelerar1(self):
        velocidade = float(input('vai acelerar quanto toretto: '))
        v = self.inicial + velocidade
        if v > 200.00:
            print(f'freio de emergencia ativado')
        else:
            print('velocidade padrão')
        return v     

    def frear1(self):
        if self.velocidade  >=  200:
            
            print('freio de emergencia')
            print(self.velocidade)
        else:
            print('freiou bem')
            print(self.velocidade)



c =  Carro('fusca', 150,201,180)
c.velocidade_inicial()
print('velocidade atual',c.velocidade)
c.acelerar1()
v = c.acelerar1()
c.frear1()



class Contato:
    def __init__(self, nome, telefone, email):
        self.nome = nome
        self.telefone = telefone
        self.email = email

    def __str__(self):
        return f"Nome: {self.nome}\nTelefone: {self.telefone}\nEmail: {self.email}"


class Agenda:
    def __init__(self):
        self.contatos = []

    def adicionar_contato(self, contato):
        self.contatos.append(contato)
        print(f"{contato.nome} foi adicionado à agenda.")

    def listar_contatos(self):
        if not self.contatos:
            print("A agenda está vazia.")
            return

        print("\nContatos da agenda:")
        for contato in self.contatos:
            print("-" * 30)
            print(contato)

    def buscar_contato(self, nome):
        for contato in self.contatos:
            if contato.nome.lower() == nome.lower():
                print("\nContato encontrado:")
                print(contato)
                return

        print(f"\nContato '{nome}' não foi encontrado.")



agenda = Agenda()


contato1 = Contato("Ana", "(11) 99999-1111", "[ana@email.com](mailto:ana@email.com)")
contato2 = Contato("Bruno", "(11) 98888-2222", "[bruno@email.com](mailto:bruno@email.com)")
contato3 = Contato("Carla", "(11) 97777-3333", "[carla@email.com](mailto:carla@email.com)")



agenda.adicionar_contato(contato1)
agenda.adicionar_contato(contato2)
agenda.adicionar_contato(contato3)


agenda.listar_contatos()


agenda.buscar_contato("Bruno")
agenda.buscar_contato("João")