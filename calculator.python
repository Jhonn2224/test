import math

def calculadora():
    print("=== Calculadora Python ===")
    print("Operações disponíveis:")
    print("1 - Adição (+)")
    print("2 - Subtração (-)")
    print("3 - Multiplicação (*)")
    print("4 - Divisão (/)")
    print("5 - Potenciação (^)")
    print("6 - Raiz Quadrada (√)")
    print("0 - Sair")

    while True:
        try:
            opcao = int(input("\nEscolha a operação (0-6): "))
        except ValueError:
            print("Entrada inválida! Digite um número entre 0 e 6.")
            continue

        if opcao == 0:
            print("Encerrando a calculadora. Até mais!")
            break

        # Operações que precisam de dois números
        if opcao in (1, 2, 3, 4, 5):
            try:
                num1 = float(input("Digite o primeiro número: "))
                num2 = float(input("Digite o segundo número: "))
            except ValueError:
                print("Entrada inválida! Digite números válidos.")
                continue

            if opcao == 1:
                resultado = num1 + num2
                print(f"Resultado: {num1} + {num2} = {resultado}")
            elif opcao == 2:
                resultado = num1 - num2
                print(f"Resultado: {num1} - {num2} = {resultado}")
            elif opcao == 3:
                resultado = num1 * num2
                print(f"Resultado: {num1} * {num2} = {resultado}")
            elif opcao == 4:
                if num2 == 0:
                    print("Erro: Divisão por zero não é permitida.")
                else:
                    resultado = num1 / num2
                    print(f"Resultado: {num1} / {num2} = {resultado}")
            elif opcao == 5:
                resultado = num1 ** num2
                print(f"Resultado: {num1} ^ {num2} = {resultado}")

        # Raiz quadrada (apenas um número)
        elif opcao == 6:
            try:
                num = float(input("Digite o número: "))
            except ValueError:
                print("Entrada inválida! Digite um número válido.")
                continue

            if num < 0:
                print("Erro: Não é possível calcular raiz quadrada de número negativo.")
            else:
                resultado = math.sqrt(num)
                print(f"Resultado: √{num} = {resultado}")
        else:
            print("Opção inválida! Escolha entre 0 e 6.")

if __name__ == "__main__":
    calculadora()
