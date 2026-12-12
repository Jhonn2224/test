import tkinter as tk


def clicar(valor):
    entrada.set(entrada.get() + str(valor))


def limpar():
    entrada.set("")


def calcular():
    try:
        resultado = eval(entrada.get())
        entrada.set(resultado)
    except:
        entrada.set("Erro")


# Janela principal
janela = tk.Tk()
janela.title("Calculadora")
janela.geometry("320x450")
janela.resizable(False, False)
janela.configure(bg="#2C3E50")

entrada = tk.StringVar()

# Display
display = tk.Entry(
    janela,
    textvariable=entrada,
    font=("Arial", 24),
    bd=10,
    justify="right"
)
display.pack(fill="both", padx=10, pady=10, ipady=10)

# Frame dos botões
frame = tk.Frame(janela, bg="#2C3E50")
frame.pack(expand=True, fill="both")

botoes = [
    ["7", "8", "9", "/"],
    ["4", "5", "6", "*"],
    ["1", "2", "3", "-"],
    ["0", ".", "=", "+"],
]

for linha in botoes:
    linha_frame = tk.Frame(frame, bg="#2C3E50")
    linha_frame.pack(expand=True, fill="both")

    for botao in linha:
        if botao == "=":
            cmd = calcular
            cor = "#27AE60"
        else:
            cmd = lambda x=botao: clicar(x)
            cor = "#34495E"

        tk.Button(
            linha_frame,
            text=botao,
            font=("Arial", 18, "bold"),
            bg=cor,
            fg="white",
            command=cmd
        ).pack(side="left", expand=True, fill="both", padx=2, pady=2)

# Botão limpar
tk.Button(
    janela,
    text="C",
    font=("Arial", 18, "bold"),
    bg="#E74C3C",
    fg="white",
    command=limpar
).pack(fill="both", padx=10, pady=10)

janela.mainloop()
