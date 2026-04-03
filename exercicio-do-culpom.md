loja = {



    'clientes':

        {

            'junior':{

                'vip': 'sim',

                'compra':201.0,

                'primeira_compra':'sim',

                'reclamacao':False



            },

            'fernando':{

                'vip': 'não',

                'compra':500.0,

                'primeira_compra':'não',

                'reclamacao':True

            }

        }}




nome = input('Nome: ')


verificar_vip  =   loja['clientes'][nome]['vip'] == 'sim'

print(verificar_vip)

verifica_valor  =  loja['clientes'][nome]['compra'] > 200

print(verifica_valor)

verificar_p_compr =  loja['clientes'][nome]['primeira_compra'] == 'sim'

print(verificar_p_compr)

recla = loja['clientes'][nome]['reclamacao']  == False

print(recla)



saida = verificar_vip and verifica_valor and verificar_p_compr and recla and "Cupom liberado" or 'sem cupom'



print(saida)