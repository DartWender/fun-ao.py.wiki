def cpf_number(doc):
    doc=input("Digite seu cpf sem ponto e virgula:")
    if len(doc) == 11:
        return True
    else:
        return False

import random
def gerar(resposta):
    resposta=random.randint(0, 100)
    return resposta

def get_nome(n):
    n=input("Digite seu nome:")
    if n == str and n != " ":
        return True
    else:
        return False 


import menu
import func_nome
import func_gerarSenha
import func_cpf

senha_gerador=()
senha=()
nome=()
opcao=()
cpf=()

menu=menu.menu_principal()

while opcao != 9:
    opcao=input("Digite a opção desejada Ou digite 9 para sair:")

    try:
        opcao = int (opcao)

        if opcao == 1:
            func_nome.get_nome(nome)
            if nome == False:
                 print("dados incorretos")
                 
            func_cpf.cpf_number(cpf)
            if cpf == False:
                 print("dados incorretos")


            else:
                senha_gerador=func_gerarSenha(senha)
                print("Sua senha de atendimento é:",senha_gerador)
            break



    except:
        print("Formato da opção é inválido")


def menu_principal ():
    print("========================")
    print("SISTEMA HOSPITALAR")
    print("ESCOLHA UMA OPÇÃO ABAIXO")
    print("1-Atendimento prioritário")
    print("2-Atendimento normal")
    print("3-Urgência/Emergência")
