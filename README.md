<!DOCTYPE html>
<html lang="pt-br">
<head>
  <meta charset="UTF-8" />
  <title>Lista de Usuários (API)</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f2f2f2;
      padding: 30px;
    }

    .container {
      max-width: 600px;
      margin: auto;
      background: #fff;
      padding: 20px;
      border-radius: 8px;
      box-shadow: 0 0 10px rgba(0,0,0,0.1);
    }

    button {
      padding: 10px 15px;
      cursor: pointer;
      margin-bottom: 10px;
    }

    ul {
      list-style: none;
      padding: 0;
    }

    li {
      background: #eee;
      padding: 10px;
      margin-bottom: 6px;
      border-radius: 4px;
    }

    .erro {
      color: red;
      margin-top: 10px;
    }

    .loading {
      color: #555;
      font-style: italic;
      margin-bottom: 10px;
    }
  </style>
</head>
<body>
  <div class="container">
    <h2>👥 Usuários</h2>

    <button id="carregarBtn">Carregar Usuários</button>

    <div id="mensagem" class="loading"></div>

    <ul id="listaUsuarios"></ul>
  </div>

  <script>
    const botao = document.querySelector("#carregarBtn");
    const lista = document.querySelector("#listaUsuarios");
    const mensagem = document.querySelector("#mensagem");

    botao.addEventListener("click", carregarUsuarios);

    async function carregarUsuarios() {
     
      lista.innerHTML = "";
      mensagem.textContent = "Carregando usuários...";
      mensagem.className = "loading";

      try {
        const response = await fetch("https://jsonplaceholder.typicode.com/users");

        if (!response.ok) {
          throw new Error("Falha na requisição");
        }

        const usuarios = await response.json();

        mensagem.textContent = "";

        usuarios.forEach((usuario) => {
          const li = document.createElement("li");
          li.textContent = `${usuario.name} - ${usuario.email}`;
          lista.appendChild(li);
        });
      } catch (error) {
        mensagem.textContent =
          "❌ Erro ao carregar os usuários, tente novamente mais tarde.";
        mensagem.className = "erro";
        console.error(error);
      }
    }
  </script>
</body>
</html>
