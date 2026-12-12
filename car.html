<!DOCTYPE html>
<html lang="pt-PT">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Cadastro de Carro — Encapsulamento</title>
  <style>
    * {
      box-sizing: border-box;
      font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
    }

    body {
      margin: 0;
      min-height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      background: #0f172a;
      color: #f8fafc;
      padding: 20px;
    }

    .container {
      width: 100%;
      max-width: 780px;
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 24px;
    }

    @media (max-width: 680px) {
      .container {
        grid-template-columns: 1fr;
      }
    }

    .painel, .cartao-carro {
      background: #1e293b;
      border: 1px solid #334155;
      border-radius: 16px;
      padding: 24px;
      box-shadow: 0 12px 30px rgba(0, 0, 0, 0.35);
    }

    h2 {
      margin-top: 0;
      font-size: 1.25rem;
      margin-bottom: 16px;
      color: #38bdf8;
    }

    .campo {
      margin-bottom: 14px;
    }

    label {
      display: block;
      font-size: 0.9rem;
      margin-bottom: 6px;
      color: #cbd5e1;
    }

    input {
      width: 100%;
      padding: 10px 12px;
      border-radius: 8px;
      border: 1px solid #475569;
      background: #0f172a;
      color: #f8fafc;
      font-size: 0.95rem;
    }

    input:focus {
      outline: none;
      border-color: #38bdf8;
    }

    button {
      width: 100%;
      padding: 12px;
      border: none;
      border-radius: 8px;
      background: #0284c7;
      color: white;
      font-weight: 600;
      font-size: 1rem;
      cursor: pointer;
      transition: background 0.2s;
    }

    button:hover {
      background: #0369a1;
    }

    .aviso {
      margin-top: 12px;
      min-height: 20px;
      font-size: 0.88rem;
      color: #f87171;
    }

    .sucesso {
      color: #4ade80;
    }

    .badge {
      display: inline-block;
      background: #0f172a;
      color: #38bdf8;
      border: 1px solid #38bdf8;
      padding: 4px 10px;
      border-radius: 999px;
      font-size: 0.75rem;
      margin-bottom: 14px;
    }

    .linha-dado {
      display: flex;
      justify-content: space-between;
      padding: 10px 0;
      border-bottom: 1px solid #334155;
    }

    .linha-dado:last-child {
      border-bottom: none;
    }

    .rotulo {
      color: #94a3b8;
    }

    .valor {
      font-weight: 600;
      color: #f8fafc;
    }
  </style>
</head>
<body>
  <div class="container">
    <!-- Formulário de entrada -->
    <div class="painel">
      <h2>Configurar Carro</h2>

      <div class="campo">
        <label for="motorista">Nome do Motorista</label>
        <input type="text" id="motorista" value="Vanessa" />
      </div>

      <div class="campo">
        <label for="ano">Ano</label>
        <input type="number" id="ano" value="2022" />
      </div>

      <div class="campo">
        <label for="valor">Valor do Carro (R$)</label>
        <input type="number" id="valor" step="0.01" value="75000" />
      </div>

      <button id="btnAtualizar">Atualizar Carro</button>
      <div id="mensagem" class="aviso"></div>
    </div>

    <!-- Visualização do objeto encapsulado -->
    <div class="cartao-carro">
      <span class="badge">Objeto Carro</span>
      <h2>Resumo do Veículo</h2>

      <div class="linha-dado">
        <span class="rotulo">Motorista</span>
        <span class="valor" id="outMotorista">-</span>
      </div>
      <div class="linha-dado">
        <span class="rotulo">Ano</span>
        <span class="valor" id="outAno">-</span>
      </div>
      <div class="linha-dado">
        <span class="rotulo">Valor</span>
        <span class="valor" id="outValor">-</span>
      </div>
    </div>
  </div>

  <script>
    class Carro {
      #valorDoCarro;

      constructor(nomeDoMotorista = "", ano = 0, valorDoCarro = 0) {
        this.nomeDoMotorista = nomeDoMotorista;
        this.ano = ano;
        this.#valorDoCarro = 0;
        this.setValorDoCarro(valorDoCarro);
      }

      setValorDoCarro(v) {
        const numero = Number(v);
        if (Number.isNaN(numero) || numero < 0) {
          throw new Error("O valor do carro não pode ser negativo!");
        }
        this.#valorDoCarro = numero;
      }

      getValorDoCarro() {
        return this.#valorDoCarro;
      }

      mostrar() {
        return {
          nomeDoMotorista: this.nomeDoMotorista,
          ano: this.ano,
          valorDoCarro: this.#valorDoCarro
        };
      }
    }

    const carro = new Carro("Vanessa", 2022, 75000);

    const inputMotorista = document.getElementById("motorista");
    const inputAno = document.getElementById("ano");
    const inputValor = document.getElementById("valor");
    const btnAtualizar = document.getElementById("btnAtualizar");
    const mensagem = document.getElementById("mensagem");

    const outMotorista = document.getElementById("outMotorista");
    const outAno = document.getElementById("outAno");
    const outValor = document.getElementById("outValor");

    function renderizar() {
      const dados = carro.mostrar();
      outMotorista.textContent = dados.nomeDoMotorista || "Não informado";
      outAno.textContent = dados.ano || "-";
      outValor.textContent = dados.valorDoCarro.toLocaleString("pt-BR", {
        style: "currency",
        currency: "BRL"
      });
    }

    btnAtualizar.addEventListener("click", () => {
      mensagem.className = "aviso";
      mensagem.textContent = "";

      const novoAno = parseInt(inputAno.value, 10);
      if (Number.isNaN(novoAno) || novoAno < 1886) {
        mensagem.textContent = "Ano inválido! Digite um ano a partir de 1886.";
        return;
      }

      try {
        carro.nomeDoMotorista = inputMotorista.value.trim();
        carro.ano = novoAno;
        carro.setValorDoCarro(inputValor.value);
        renderizar();
        mensagem.className = "aviso sucesso";
        mensagem.textContent = "Dados atualizados com sucesso!";
      } catch (erro) {
        mensagem.textContent = erro.message;
      }
    });

    renderizar();
  </script>
</body>
</html>
