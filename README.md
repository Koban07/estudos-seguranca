# 🔐 Estudos de Segurança da Informação

Este repositório registra meu estudo de **Segurança da Informação** em 28 dias. A ideia é estudar **teoria primeiro e prática depois**: começo pelas redes e pelo Linux, passo pelos fundamentos de segurança e termino num laboratório próprio e isolado.

Cada dia leva de 1h30 a 2h. Em cada um eu registro aqui o que estudei, os comandos que usei e o que ficou de dúvida. A cada 4 dias publico um resumo no LinkedIn.

> ⚠️ **Ética:** toda prática ofensiva deste repositório é feita **apenas no meu próprio laboratório** (VMs isoladas) ou em plataformas feitas para isso (TryHackMe, OverTheWire, PortSwigger). Nunca contra sistemas de terceiros sem autorização (Lei 12.737/2012).

---

## 📅 Progresso

| Dia | Fase | Tema | Notas | Status |
|:---:|---|---|---|:---:|
| 1 | Redes | Como a internet funciona | [dia-01](notas/fase-1-redes/dia-01-como-a-internet-funciona.md) | 🟡 |
| 2 | Redes | Modelos OSI e TCP/IP | | ⬜ |
| 3 | Redes | Endereçamento IP | | ⬜ |
| 4 | Redes | Sub-redes (CIDR) | | ⬜ |
| 5 | Redes | TCP, UDP e portas | | ⬜ |
| 6 | Redes | DNS, parte 1 | | ⬜ |
| 7 | Redes | DNS, parte 2 | | ⬜ |
| 8 | Redes | HTTP, parte 1 | | ⬜ |
| 9 | Redes | HTTP, parte 2: HTTPS e TLS | | ⬜ |
| 10 | Redes | Revisão com Wireshark | | ⬜ |
| 11 | Linux | Linux básico | | ⬜ |
| 12 | Linux | Usuários e permissões | | ⬜ |
| 13 | Linux | Processos, pacotes e rede no Linux | | ⬜ |
| 14 | Linux | Bash script básico | | ⬜ |
| 15 | Fundamentos | Conceitos base (tríade CIA) | | ⬜ |
| 16 | Fundamentos | Ética e lei | | ⬜ |
| 17 | Fundamentos | Autenticação e senhas | | ⬜ |
| 18 | Fundamentos | Criptografia básica | | ⬜ |
| 19 | Fundamentos | Ataques comuns (conceito) | | ⬜ |
| 20 | Fundamentos | OWASP Top 10, parte 1 | | ⬜ |
| 21 | Fundamentos | OWASP Top 10, parte 2 | | ⬜ |
| 22 | Fundamentos | Defesa | | ⬜ |
| 23 | Laboratório | Virtualização | | ⬜ |
| 24 | Laboratório | Montar o laboratório | | ⬜ |
| 25 | Laboratório | Reconhecimento com nmap | | ⬜ |
| 26 | Laboratório | Prática guiada (TryHackMe) | | ⬜ |
| 27 | Laboratório | Web no laboratório (DVWA) | | ⬜ |
| 28 | Laboratório | Revisão e próximos passos | | ⬜ |

Legenda: ⬜ a fazer · 🟡 em andamento · ✅ concluído

---

## 🗺️ As 4 fases

1. **Redes (dias 1 a 10):** como a internet funciona, OSI/TCP-IP, IP, sub-redes, portas, DNS, HTTP/HTTPS e Wireshark.
2. **Linux (dias 11 a 14):** terminal, permissões, processos e bash script, praticando no OverTheWire Bandit.
3. **Fundamentos de segurança (dias 15 a 22):** tríade CIA, ética e lei, senhas e hash, criptografia, ataques comuns, OWASP Top 10 e defesa.
4. **Laboratório (dias 23 a 28):** VirtualBox, Kali Linux e Metasploitable 2 em rede isolada, nmap, TryHackMe e DVWA.

## 📁 Estrutura do repositório

```
estudos-seguranca/
├── README.md              ← este arquivo (plano e progresso)
├── comandos.md            ← folha de comandos que cresce a cada dia
├── notas/
│   ├── fase-1-redes/
│   ├── fase-2-linux/
│   ├── fase-3-fundamentos/
│   └── fase-4-laboratorio/
├── scripts/               ← scripts que eu escrever (ex.: bash do dia 14)
└── imagens/               ← desenhos, prints e diagramas
```

## 📢 Entregas públicas

| Dia | Entrega |
|:---:|---|
| 1 | Criar este repositório com o README ✅ |
| 4 | Post 1: o que aprendi sobre redes em 4 dias |
| 8 | Post 2: DNS explicado de forma simples |
| 12 | Post 3: como o HTTP funciona por trás do navegador |
| 16 | Post 4: por que segurança começa pela ética |
| 20 | Post 5: o OWASP Top 10 em linguagem simples |
| 24 | Post 6: montei meu laboratório de segurança em casa |
| 28 | Post 7: retrospectiva de 4 semanas |

## 📚 Principais materiais

- [Cloudflare Learning Center](https://www.cloudflare.com/pt-br/learning/)
- [NIC.br no YouTube: série "Como funciona a Internet?"](https://www.youtube.com/watch?v=HNQD0qJ0TC4)
- [Professor Messer, Network+](https://www.professormesser.com/network-plus/n10-009/n10-009-video/n10-009-training-course/)
- [MDN Web Docs: HTTP](https://developer.mozilla.org/pt-BR/docs/Web/HTTP)
- [OverTheWire: Bandit](https://overthewire.org/wargames/bandit/)
- [TryHackMe](https://tryhackme.com)
- [PortSwigger Web Security Academy](https://portswigger.net/web-security)
- [OWASP Top 10](https://owasp.org/Top10/)
