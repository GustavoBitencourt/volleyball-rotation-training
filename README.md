# Treino de rotação no vôlei 5x1

Jogo 3D no navegador para aprender o posicionamento no sistema **5x1** do vôlei, rotação por rotação.

## Como funciona

1. Escolha a sua posição: **ponteiro, oposto, central, levantador ou líbero**.
2. Em cada momento do rali, mova a sua bolinha até o lugar certo e confirme:
   - **Nosso saque:** posição no momento do saque → posição de defesa depois do saque.
   - **Saque deles:** formação de recepção → posição de ataque depois do passe.
3. Acertou? O jogo explica o porquê e segue. Errou? Ele mostra onde era (ponto amarelo) e repete o lance até você acertar.
4. Cada time faz 2 pontos em sequência, então a partida passa pelas **6 rotações**, sacando e recebendo (25 lances).

## Controles

| Ação | Teclado | Celular |
|---|---|---|
| Mover | `← ↑ → ↓` ou `W A S D` | setas na tela ou arrastar o dedo na quadra |
| Confirmar / continuar | `Enter` ou `Espaço` | botão **Confirmar** |
| Dica (zonas da quadra) | — | botão **Dica** |

## Regras usadas

- Rodízio no sentido horário quando o time recupera o saque.
- Regra de sobreposição no momento do saque (cada jogador em relação aos vizinhos do lado e da frente/trás).
- Líbero entra no fundo no lugar do central (sai quando o central vai sacar).
- Recepção com 3 passadores (2 ponteiros + líbero), em formações que respeitam a sobreposição.
- Defesa base: ponteiro do fundo na zona 6, líbero na zona 5 (alguns técnicos invertem).

## Rodar localmente

É um único `index.html` estático, sem build. Abra o arquivo no navegador ou sirva a pasta:

```bash
npx serve .
```

## Deploy

Funciona direto na [Vercel](https://vercel.com) (ou GitHub Pages): importe o repositório, sem framework e sem comando de build.

Feito com [three.js](https://threejs.org) r128.

## Licença

[MIT](LICENSE)
