# PROJETO-DESPESAS
Despesa
import datetime

# Lista para armazenar despesas
despesas = []

def registrar_despesa():
    valor = float(input("Digite o valor da despesa (R$): "))
    categoria = input("Digite a categoria (Ex: alimentação, transporte, lazer): ")
    descricao = input("Digite uma descrição curta: ")
    data = datetime.date.today()

    despesa = {
        "valor": valor,
        "categoria": categoria,
        "descricao": descricao,
        "data": data
    }

    despesas.append(despesa)
    print("\n✅ Despesa registrada com sucesso!\n")


def listar_despesas():
    if not despesas:
        print("\nNenhuma despesa registrada ainda.\n")
        return

    print("\n📋 Lista de despesas:\n")
    for i, d in enumerate(despesas, start=1):
        print(f"{i}. R$ {d['valor']:.2f} - {d['categoria']} - {d['descricao']} ({d['data']})")
    print()


def resumo_mensal():
    if not despesas:
        print("\nNenhuma despesa registrada ainda.\n")
        return

    mes_atual = datetime.date.today().month
    total = sum(d["valor"] for d in despesas if d["data"].month == mes_atual)

    print(f"\n📊 Resumo do mês {mes_atual}: R$ {total:.2f}\n")


def menu():
    while True:
        print("=== Controle de Despesas ===")
        print("1. Registrar nova despesa")
        print("2. Listar despesas")
        print("3. Resumo mensal")
        print("4. Sair")

        opcao = input("Escolha uma opção: ")

        if opcao == "1":
            registrar_despesa()
        elif opcao == "2":
            listar_despesas()
        elif opcao == "3":
            resumo_mensal()
        elif opcao == "4":
            print("Encerrando o programa. Até mais!")
            break
        else:
            print("❌ Opção inválida! Tente novamente.\n")


if __name__ == "__main__":
    menu()
