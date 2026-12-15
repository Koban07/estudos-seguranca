# Dia 1: Como a internet funciona

**Fase:** 1. Redes · **Data:** ____ · **Tempo estudado:** ____

## 🎯 Objetivo
Entender o caminho que uma requisição faz do meu PC até um site e de volta.

## 📺 O que eu assisti
- [ ] [NIC.br: Como funciona a Internet? Parte 1, o protocolo IP](https://www.youtube.com/watch?v=HNQD0qJ0TC4)
- [ ] [NIC.br: Como funciona a Internet? Parte 3, DNS](https://www.youtube.com/watch?v=ACGuo26MswI)
- [ ] [NIC.br: Introdução ao roteamento de pacotes IP](https://www.youtube.com/watch?v=y9Vx5l-th9Y)
- [ ] [Curso em Vídeo: Como a Internet funciona?](https://www.youtube.com/watch?v=nlO5hySqJFA)

## 🧠 Conceitos-chave (com minhas palavras)

| Conceito | O que é |
|---|---|
| Cliente | |
| Servidor | |
| Pacote | |
| Endereço IP | |
| Roteador | |
| Provedor (ISP) | |
| DNS | |

## 🛣️ O caminho de uma requisição

O que acontece quando eu digito um site no navegador:

1.
2.
3.
4.
5.

**Desenho:** foto do desenho no papel em `imagens/dia-01-caminho.jpg`

![Caminho da requisição](../../imagens/dia-01-caminho.jpg)

## 💻 Prática: `tracert`

```powershell
tracert google.com
```

O que eu observei (quantos saltos, qual o IP do meu roteador, onde entra o provedor):

```
(cole aqui a saída)
```

## 🔐 Relação com segurança
Onde, nesse caminho, alguém poderia atacar?

-

## ❓ Dúvidas que ficaram

-

## ✅ Autoteste
1. Qual a diferença entre cliente e servidor?
2. Por que os dados são divididos em pacotes?
3. Um roteador conhece o caminho inteiro até o destino?
4. Para que serve o DNS?
5. Por que abrir uma única página gera várias requisições?
