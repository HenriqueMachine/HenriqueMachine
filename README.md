<p align="center">
  <img src="assets/retrato.svg" alt="Retrato em ASCII de Henrique Menezes, digitado num terminal: um programador de óculos e jaqueta jeans atrás de um notebook com adesivos" width="560">
</p>

```text
┌──────────────────────────────────────────────────────────────────────┐
│  ENTALHADO NO CUME                                                   │
│                                                                      │
│  O humano é dono da direção, do produto e da qualidade.              │
│  O agente implementa.                                                │
│                                                                      │
│  O humano gasta atenção onde ela vale mais: no começo (o que fazer)  │
│  e no fim (o review por risco). O meio é do harness.                 │
│                                                        — henrique    │
└──────────────────────────────────────────────────────────────────────┘
```

> **EN** · I'm Henrique Menezes, a programmer from São Paulo. I ship production software with a crew of AI agents.
> The human owns the direction, the product and the quality; the agent implements.
> Attention goes to the start and to the end. The middle belongs to the harness.

<br>

### `$ whoami`

Programador de Kotlin e Flutter que virou dono de um harness. Hoje eu toco o **FoodBot**, um SaaS para restaurantes de delivery, em produção, com um time de agentes de IA. Eu não digito a maior parte do código. Eu decido o que vale construir, desenho as travas e leio o que pode quebrar.

<br>

### `$ cat como-eu-trabalho.txt`

Três camadas. Os nomes dos agentes mudam; as camadas não.

```text
            ╔═══════════════════════════════════════════╗
  COMEÇO    ║  HUMANO · intenção                        ║
            ║  o que construir, e por quê               ║
            ╚════════════════════╤══════════════════════╝
                                 │  um card: problema, aceite, testes
                                 ▼
            ┌───────────────────────────────────────────┐
            │  HARNESS · o meio                         │
  MEIO      │                                           │
            │   planejar ──► construir ──► testar       │
            │      ▲                          │         │
            │      └─────── revisar ◄─────────┘         │
            │                                           │
            │   travas: nada vai pra produção, main,    │
            │   segredo ou banco sem um sim humano      │
            │                                           │
            │   memória: um cérebro local em texto,     │
            │   ligado a dados reais. sem fonte, não    │
            │   é fato                                  │
            └────────────────────┬──────────────────────┘
                                 │  verde = verificado
                                 ▼
            ╔═══════════════════════════════════════════╗
  FIM       ║  HUMANO · review por risco → release      ║
            ║  o que pode quebrar? o que não volta?     ║
            ╚════════════════════╤══════════════════════╝
                                 │  produção conferida
                                 ▼
                     achados, dores, clientes ───┐
                                 ▲               │
                                 └── volta pro começo
```

**Regras que eu não negocio**

- Trava dura só para o que não dá para desfazer. O resto é revisão.
- Ninguém aprova o próprio código. Ninguém além de mim toca produção.
- Sem estimativa em data: fluxo medido e probabilidade (Monte Carlo).
- Teste antes. Teste instável vai para a quarentena, não para debaixo do tapete.
- O cérebro do time é local, em texto, versionado. A memória de cada agente só aponta para ele.

<br>

### `$ ls ~/projetos`

```text
foodbot/                    SaaS para delivery: pedidos, avaliações, cardápio, repasses   → foodbotbrasil.com.br
RuneChest/                  terminal por teclado para rodar um time de agentes de IA
distributed-consistency-jvm sagas e falha como parte do fluxo, em Kotlin
sdui-backend / sdui-app     server-driven UI: Ktor + renderer Flutter, contrato em JSON Schema
AntaresOS/                  um macOS de trabalho, montado por um comando
OdinEngine/                 CLI de DevX em Go
```

<p>
<a href="https://github.com/HenriqueMachine/RuneChest">RuneChest</a> ·
<a href="https://github.com/HenriqueMachine/distributed-consistency-jvm">distributed-consistency-jvm</a> ·
<a href="https://github.com/HenriqueMachine/sdui-backend">sdui-backend</a> ·
<a href="https://github.com/HenriqueMachine/sdui-app">sdui-app</a> ·
<a href="https://github.com/HenriqueMachine/AntaresOS">AntaresOS</a> ·
<a href="https://github.com/HenriqueMachine/OdinEngine">OdinEngine</a>
</p>

<br>

### `$ cat ~/.stack`

```text
kotlin · ktor · flutter · dart · postgres · redis · aws · go · claude code
```

<details>
<summary><code>$ cat atividade.log</code></summary>
<br>
<img src="contrib.svg" alt="Contribuições nos últimos 12 meses" width="100%">
<img src="metrics.svg" alt="Métricas do GitHub de HenriqueMachine" width="100%">
</details>

<br>

```text
$ ./descer --montanha        →  https://henriquemachine.github.io   (a versão longa, com a escalada inteira)
$ open linkedin              →  https://www.linkedin.com/in/henrique-p-4141a8142/
```
