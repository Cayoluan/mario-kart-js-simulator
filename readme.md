<h1>🏁 Desafio de Projeto: Mario Kart</h1>

<table>
    <tr>
        <td>
            <img src="./docs/header.gif" alt="Mario Kart" width="200">
        </td>
        <td>
            <b>Objetivo:</b>
            <p>Mario Kart é uma série de jogos de corrida desenvolvida e publicada pela Nintendo. Nosso desafio foi criar a lógica de um jogo de vídeo game para simular corridas de Mario Kart, aplicando conceitos de lógica de programação e funções assíncronas em Node.js.</p>
        </td>
    </tr>
</table>

<h2>Players</h2>
<table style="border-collapse: collapse; width: 800px; margin: 0 auto;">
    <tr>
        <td style="border: 1px solid black; text-align: center;">
            <p>Mario</p>
            <img src="./docs/mario.gif" alt="Mario" width="60" height="60">
        </td>
        <td style="border: 1px solid black; text-align: center;">
            <p>Velocidade: 4</p>
            <p>Manobrabilidade: 3</p>
            <p>Poder: 3</p>
        </td>
        <td style="border: 1px solid black; text-align: center;">
            <p>Peach</p>
            <img src="./docs/peach.gif" alt="Peach" width="60" height="60">
        </td>
        <td style="border: 1px solid black; text-align: center;">
            <p>Velocidade: 3</p>
            <p>Manobrabilidade: 4</p>
            <p>Poder: 2</p>
        </td>
        <td style="border: 1px solid black; text-align: center;">
            <p>Yoshi</p>
            <img src="./docs/yoshi.gif" alt="Yoshi" width="60" height="60">
        </td>
        <td style="border: 1px solid black; text-align: center;">
            <p>Velocidade: 2</p>
            <p>Manobrabilidade: 4</p>
            <p>Poder: 3</p>
        </td>
    </tr>
    <tr>
        <td style="border: 1px solid black; text-align: center;">
            <p>Bowser</p>
            <img src="./docs/bowser.gif" alt="Bowser" width="60" height="60">
        </td>
        <td style="border: 1px solid black; text-align: center;">
            <p>Velocidade: 5</p>
            <p>Manobrabilidade: 2</p>
            <p>Poder: 5</p>
        </td>
        <td style="border: 1px solid black; text-align: center;">
            <p>Luigi</p>
            <img src="./docs/luigi.gif" alt="Luigi" width="60" height="60">
        </td>
        <td style="border: 1px solid black; text-align: center;">
            <p>Velocidade: 3</p>
            <p>Manobrabilidade: 4</p>
            <p>Poder: 4</p>
        </td>
        <td style="border: 1px solid black; text-align: center;">
            <p>Donkey Kong</p>
            <img src="./docs/dk.gif" alt="Donkey Kong" width="60" height="60">
        </td>
        <td style="border: 1px solid black; text-align: center;">
            <p>Velocidade: 2</p>
            <p>Manobrabilidade: 2</p>
            <p>Poder: 5</p>
        </td>
    </tr>
</table>

<h3>🕹️ Regras & Mecânicas:</h3>

**Jogadores:**
- [x] O Computador deve receber dois personagens para disputar a corrida.

**Pistas:**
- [x] Os personagens irão correr em uma pista aleatória de 5 rodadas.
- [x] A cada rodada, será sorteado um bloco da pista (Reta, Curva ou Confronto).
    - **RETA:** Soma do dado + VELOCIDADE.
    - **CURVA:** Soma do dado + MANOBRABILIDADE.
    - **CONFRONTO:** Soma do dado + PODER. Perdedor perde 1 ponto.
- [x] Nenhum jogador pode ter pontuação negativa.

**Condição de vitória:**
- [x] Ao final, vence quem acumulou mais pontos.

---

## 🛠️ Tecnologias Utilizadas
- **Node.js** (Ambiente de execução)
- **Javascript (ES6+)**
- **Async/Await** (Operações assíncronas)

## 🚀 Como Executar
1. Instale o [Node.js](https://nodejs.org/).
2. No terminal, dentro da pasta do projeto, execute:
```bash
node src/index.js