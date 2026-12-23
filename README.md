<p align="center">
  <img src="assets/retrato.svg" alt="Retrato em ASCII de Henrique Menezes, digitado num terminal: um programador de óculos e jaqueta jeans atrás de um notebook" width="520">
</p>

<p align="center"><img src="assets/polvo-placa.svg" alt="O polvo, a marca de Henrique Menezes" width="44" align="middle">&nbsp; <b>Henrique Menezes</b> · founder · Applied AI Engineer · São Paulo<br>
<sub>EN · I ship production software with a crew of AI agents. The human owns the direction, the product and the quality; the agent implements.</sub></p>

<br>

### `$ cat numeros.log`

<p align="center">
  <img src="assets/metrics-card.svg" alt="Métricas de engenharia do FoodBot: releases em produção, PRs mesclados na semana e por dia, arquivos de teste e commits, atualizadas toda semana" width="560">
</p>

<sub>Um humano e um time de agentes no FoodBot, um SaaS para restaurantes de delivery em produção: releases, mudanças por semana e a rede de testes. O código é privado; os números são reais e uma rotina local os atualiza toda segunda.</sub>

<br>

### `$ cat agentes.txt`

**O humano é dono da direção, do produto e da qualidade. O agente implementa.**
A atenção humana fica no começo e no fim. O meio é do harness.

```text
  COMEÇO · humano      o que construir, e por quê → um card com problema, aceite e testes
     │
     ▼
  MEIO · harness       agentes planejam, constroem, testam e revisam dentro de travas
     │                 papéis: produto · entrega · líder técnico · executores · revisores
     │                 memória: um cérebro local em texto, ligado a dados reais
     ▼
  FIM · humano         review por risco, depois o release. produção só com um sim
     │
     └──► o que a produção ensina volta para o começo
```

- **Papéis, não pessoas.** Os nomes dos agentes mudam; as camadas não.
- **Trava dura só para o que não dá para desfazer:** produção, branch principal, segredos, banco.
- **Ninguém aprova o próprio código.** Sem estimativa em data: fluxo medido e Monte Carlo.

<br>

### `$ ./case`

O case inteiro é um terminal, guiado pelo polvo (o agente), em **[henriquemachine.github.io](https://henriquemachine.github.io)**:

- **Linha de comando de verdade:** `ls`, `cat`, `/help` e `/agente <pergunta>`, que responde só com o que está no case.
- **O fluxo dos agentes em 3D:** uma maquete para girar, com um card que atravessa as 9 paradas e grava tudo no cofre.
- **A busca, salto por salto:** como o time acha uma resposta sem ler o cofre inteiro (RAG sem vetor, BM25 e um grafo de código).
- **`/lancar`:** um jogo. Você é o polvo, leva o módulo de cada mão do time até a plataforma, monta o foguete e segura a ignição. Ninguém pula etapa.

<p align="center"><a href="https://henriquemachine.github.io"><b>→ abrir o terminal, em henriquemachine.github.io</b></a></p>
