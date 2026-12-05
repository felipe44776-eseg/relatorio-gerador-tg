<div align="center">

# Gerador de trabalhos de graduação por agentes de inteligência artificial: uma aplicação de SDD guiada pelo método científico

**Metodologia Científica · ESEG · Docente: Lina Cardona**

Felipe Marins (RA 44776) e Tadeu Graça (RA 46305)

[![Slides 1, 7 e 9 da Apresentação Resumo ESEG: capa, a IA alucina? (fidelidade às fontes) e quanto uma revisão de IA agrega](apresentacao-resumo/faixa-slides.png)](https://felipe44776-eseg.github.io/relatorio-gerador-tg/apresentacao-resumo/apresentacao-resumo-eseg.html)

### [▶ Abrir a Apresentação Resumo ESEG](https://felipe44776-eseg.github.io/relatorio-gerador-tg/apresentacao-resumo/apresentacao-resumo-eseg.html) · [PDF](https://felipe44776-eseg.github.io/relatorio-gerador-tg/apresentacao-resumo/apresentacao-resumo-eseg.pdf)

<sub>10 slides · <kbd>←</kbd> <kbd>→</kbd> navegam · <kbd>N</kbd> mostra as notas · <kbd>F</kbd> tela cheia · site: <a href="https://felipe44776-eseg.github.io/relatorio-gerador-tg/">felipe44776-eseg.github.io/relatorio-gerador-tg</a></sub>

</div>

Um gerador local de trabalhos de graduação (TG) conduzido por agentes de IA, com etapas tiradas do método científico e da
bibliografia da disciplina, decisões de mérito com humano no loop e um juiz independente que avalia cada trabalho às cegas.
Este repositório publica o site do trabalho: as apresentações, o relatório de uso e criação e os dados das análises.

## Comece por aqui

| | O que é | Abrir |
|---|---|---|
| **Apresentação Resumo ESEG** | O trabalho em 10 slides: o que foi nosso projeto, SDD aplicado à metodologia, o que analisamos, os problemas que o juiz encontrou e os principais achados. | [HTML](https://felipe44776-eseg.github.io/relatorio-gerador-tg/apresentacao-resumo/apresentacao-resumo-eseg.html) · [PDF](https://felipe44776-eseg.github.io/relatorio-gerador-tg/apresentacao-resumo/apresentacao-resumo-eseg.pdf) |
| **Relatório interativo** | As 17 perguntas do projeto, com respostas e gráficos interativos, a jornada, o consumo, o juiz e a leitura qualitativa de cada trabalho. | [relatorio.html](https://felipe44776-eseg.github.io/relatorio-gerador-tg/relatorio.html) |
| **O software** | O que é o gerador, as etapas por que passa cada trabalho, os agentes de cada uma e as telas. | [software.html](https://felipe44776-eseg.github.io/relatorio-gerador-tg/software.html) |
| **Deck completo** | SDD na prática em 19 slides, com notas do apresentador e roteiro. | [HTML](https://felipe44776-eseg.github.io/relatorio-gerador-tg/apresentacao/sdd-gerador-tg.html) · [PDF](https://felipe44776-eseg.github.io/relatorio-gerador-tg/apresentacao/sdd-gerador-tg.pdf) · [roteiro](apresentacao/ROTEIRO-DECK.md) |

Também: [como a análise foi feita](https://felipe44776-eseg.github.io/relatorio-gerador-tg/processo.html) · [21 tabelas em CSV](https://felipe44776-eseg.github.io/relatorio-gerador-tg/dados/) · [analises.json](analises.json) ·
[perguntas.json](perguntas.json) · [19 gráficos em SVG](https://felipe44776-eseg.github.io/relatorio-gerador-tg/graficos/) · [17 fichas qualitativas](https://felipe44776-eseg.github.io/relatorio-gerador-tg/qualitativa/)

## A escala do projeto

**Só o raciocínio do modelo equivale a 3,6 mil trabalhos inteiros do tamanho dos entregues.**

| Número | O que mede, com o fator e a base |
|---|---|
| **1,01 bilhão** | **de tokens processados**: 156,1 milhões de raciocínio. Gerador: 372,0 milhões, 152,8 de raciocínio; juiz: 636,3 milhões, 3,3 de raciocínio.<br><sub>Fator e base: entrada, com o cache, mais saída, que já inclui o raciocínio; juiz nas 39 chamadas do registro.</sub> |
| **3,6 mil** | **trabalhos inteiros: o equivalente só ao raciocínio**: O raciocínio equivale a 55,1 milhões de palavras, ou 165 mil páginas no formato da ESEG. Toda a saída: 4,3 mil trabalhos.<br><sub>Fator e base: 0,353 palavra por token, medida na saída de 2.488 chamadas do redator; 335 palavras por página e 15.376 por trabalho, nos 15 PDFs entregues.</sub> |
| **4.372** | **tokens por palavra entregue**: 677 deles de raciocínio, para as 230.634 palavras dos 15 PDFs entregues.<br><sub>Fator e base: tokens do projeto inteiro, com testes e cópias, ÷ palavras dos PDFs entregues.</sub> |
| **18,1 dias** | **de modelo sem parar**: 434,3 h de modelo em 188,6 h de relógio (paralelismo de 2,3), ao longo de 69 dias de calendário, 32 deles com chamada; 7,5 h de relógio por trabalho. Juiz: 15,6 h em 39 chamadas.<br><sub>Fator e base: horas de modelo ÷ 24, só chamadas concluídas.</sub> |
| **12.167** | **páginas lidas no texto integral**: 599 fichas de 576 obras: 17,7 páginas lidas por página entregue.<br><sub>Fator e base: fichas do fichamento e da pós-produção; a ficha herdada pela cópia conta uma vez.</sub> |
| **3.697** | **afirmações conferidas pelo juiz nas fontes**: 1.917 na v1 e 1.780 na versão final, somadas; mais 1.162 números refeitos, também nas duas versões.<br><sub>Fator e base: v1 e versão final dos 14 trabalhos avaliados.</sub> |
| **8.104** | **chamadas de modelo**: 8.065 no gerador e 39 no juiz, de 32 agentes, em 55 pedidos.<br><sub>Fator e base: registros de execução do gerador e do juiz.</sub> |
| **637 mil** | **palavras em todos os exports**: 51 exports, com 2.377 páginas de PDF.<br><sub>Fator e base: texto de cada export, sem as referências; páginas pelo dossiê de cada um.</sub> |

<sub>Tudo medido nos registros do projeto, sem fator de fora; a definição de cada item está em [analises.json](analises.json), chave <code>escala</code>.</sub>

<details>
<summary><b>Principais resultados e termos</b></summary>

| Resultado | O que significa |
|---|---|
| **4,6 → 5,4** | nota média do juiz (0 a 10), da v1 à versão final, nos 14 trabalhos avaliados; aprovados com ressalvas de 3 para 10; 12 subiram, 2 ficaram iguais e 0 caíram (Wilcoxon, p = 0,002) |
| **93,9%** | das afirmações conferíveis fiéis à fonte na versão final (90,4% na v1); contando também as sem texto para conferir, 90,6% (86,8% na v1) |
| **ρ = 0,21** | entre o medidor interno do gerador (mediana 98 de 100) e a nota do juiz, em 33 avaliações (p = 0,237): o medidor não prevê a nota |
| **2,2×** | as páginas pedidas, em mediana, no PDF da v1 dos 21 trabalhos feitos do zero: a IA tende a escrever mais do que o pedido |
| **22%** | do custo de gerar (US$ 209) foi o de melhorar por cópia (US$ 47): melhorar tende a subir a nota e custa cerca de um quinto |

Termos: **v1** é a primeira versão de cada trabalho; **versão final**, a cópia melhorada depois da pós-produção; o **juiz** é um modelo de IA
(Fable 5.2) que avalia às cegas, de 0 a 10; o **medidor interno** é a nota de 0 a 100 que o próprio gerador dá ao terminar; **ρ** é a correlação
de Spearman. **Afirmação conferível** é a que tem o texto da obra citada para conferir. **Tokens**: entrada, com o contexto lido do cache, mais saída,
que já inclui o raciocínio; no juiz, as 39 chamadas do registro, a mesma base do custo. O juiz relê o contexto em cache a cada turno
(5.160 turnos), e por isso soma mais tokens que o gerador. O quadro "Termos usados nesta seção" do relatório explica os demais.

- **Avaliados ao menos duas vezes:** os 14 trabalhos, na v1 e na versão final; 5 deles também numa versão intermediária, a light.
- **A nota tende a acompanhar a encomenda e o mérito, não a fidelidade:** numa regressão linear, encomenda e mérito têm R² = 0,84 com a nota,
  e a fidelidade, R² = 0,11. É associação, não causa: as notas vêm do mesmo avaliador. A nota de encomenda média foi de
  3,4 para 3,9.
- **Sem respaldo na fonte:** 1 afirmação na v1 e 0 na versão final; o juiz conferiu 1.917 afirmações na v1 e 1.780 na final.
- **Medidor:** 46 dos 50 pedidos concluídos (originais e cópias) ficaram acima de 90.
- **Extensão:** nas 14 versões finais, o PDF tem 2,8 vezes as páginas pedidas, em média.
- **Onde nasce o problema:** na leitura qualitativa, o delineamento (Etapa 1) aparece como origem de problema em 17 de 17 trabalhos.
- **Melhor trabalho:** o #22, com 6,5 na versão final.
- **Consumo do gerador:** 8.065 chamadas de modelo, 434 h de modelo e US$ 5.017 equivalentes ao preço de tabela da API;
  com o juiz (US$ 730), US$ 5.747 no projeto.

</details>

## Como o gerador funciona

Cada pedido passa pelas etapas abaixo, com um ponto de aprovação em cada uma; referência, citação e número não vêm do modelo.
O juiz fica fora do gerador e avalia às cegas o trabalho entregue. O que cada etapa faz, os agentes e as telas estão em [O software](https://felipe44776-eseg.github.io/relatorio-gerador-tg/software.html).

```mermaid
flowchart TB
  subgraph G["Gerador"]
    direction TB
    subgraph L1[" "]
      direction LR
      e0["0 · Pedido e materiais"] --> e1["1 · Delineamento"] --> e2["2 · Levantamento bibliográfico"]
    end
    subgraph L2[" "]
      direction LR
      ed["D · Dados do setor"] --> e3["3 · Leitura analítica e fichamento"] --> ea["A · Artefato (opcional)"]
    end
    subgraph L3[" "]
      direction LR
      e4["4 · Argumentação e redação"] --> e5["5 · Revisão"] --> e6["6 · Figuras e tabelas"]
    end
    subgraph L4[" "]
      direction LR
      ep["P · Pós-produção"] --> e7["7 · Normalização ABNT e montagem"] --> e8["8 · Entrega e dossiê"]
    end
    L1 --> L2 --> L3 --> L4
  end
  G -- "trabalho entregue" --> J["Juiz · Avaliação às cegas, fora do gerador"]
  J -. "parecer orienta ajustes numa cópia" .-> G
  classDef etapa fill:#ECEDFF,stroke:#000653,color:#000653
  classDef juiz fill:#000653,stroke:#000653,color:#ffffff
  classDef opcional fill:#ffffff,stroke:#000653,color:#000653,stroke-dasharray:4 3
  class e0,e1,e2,ed,e3,ea,e4,e5,e6,ep,e7,e8 etapa
  class J juiz
  class ea opcional
  style G fill:none,stroke:#8a8fd6
  style L1 fill:none,stroke:none
  style L2 fill:none,stroke:none
  style L3 fill:none,stroke:none
  style L4 fill:none,stroke:none
```

<details>
<summary><b>O relatório: seções e as 17 perguntas do projeto</b></summary>

**Seções:** [Resumo](https://felipe44776-eseg.github.io/relatorio-gerador-tg/relatorio.html#resumo) · [A escala do projeto](https://felipe44776-eseg.github.io/relatorio-gerador-tg/relatorio.html#escala) · [Perguntas do projeto](https://felipe44776-eseg.github.io/relatorio-gerador-tg/relatorio.html#perguntas) · [A jornada](https://felipe44776-eseg.github.io/relatorio-gerador-tg/relatorio.html#jornada) · [Consumo](https://felipe44776-eseg.github.io/relatorio-gerador-tg/relatorio.html#consumo) · [Resultado: a avaliação do juiz](https://felipe44776-eseg.github.io/relatorio-gerador-tg/relatorio.html#resultado) · [Números cruzados](https://felipe44776-eseg.github.io/relatorio-gerador-tg/relatorio.html#cruzamentos) · [Análise qualitativa dos trabalhos](https://felipe44776-eseg.github.io/relatorio-gerador-tg/relatorio.html#qualitativa) · [O que melhorar no gerador](https://felipe44776-eseg.github.io/relatorio-gerador-tg/relatorio.html#melhorar) · [Processo da análise](https://felipe44776-eseg.github.io/relatorio-gerador-tg/relatorio.html#processo) · [Arquivos](https://felipe44776-eseg.github.io/relatorio-gerador-tg/relatorio.html#arquivos)

**Perguntas do projeto:**

- [1. Quais os principais problemas que o juiz encontrou?](https://felipe44776-eseg.github.io/relatorio-gerador-tg/relatorio.html#pq-problemas)
- [2. O que é cada critério do juiz, e qual a causa das notas baixas?](https://felipe44776-eseg.github.io/relatorio-gerador-tg/relatorio.html#pq-criterios)
- [3. Por que o medidor interno quase sempre achou que os trabalhos estavam bons?](https://felipe44776-eseg.github.io/relatorio-gerador-tg/relatorio.html#pq-medidor)
- [4. Trabalhos mais longos têm resultado melhor? E por que a IA escreveu mais do que devia?](https://felipe44776-eseg.github.io/relatorio-gerador-tg/relatorio.html#pq-extensao)
- [5. Trabalhos que custaram mais têm nota maior?](https://felipe44776-eseg.github.io/relatorio-gerador-tg/relatorio.html#pq-dinheiro)
- [6. Qual foi o trabalho melhor avaliado pelo juiz?](https://felipe44776-eseg.github.io/relatorio-gerador-tg/relatorio.html#pq-melhor)
- [7. Quantos agentes trabalharam em conjunto em cada trabalho?](https://felipe44776-eseg.github.io/relatorio-gerador-tg/relatorio.html#pq-agentes)
- [8. O que custa mais?](https://felipe44776-eseg.github.io/relatorio-gerador-tg/relatorio.html#pq-custo)
- [9. O que entrega o melhor custo-benefício?](https://felipe44776-eseg.github.io/relatorio-gerador-tg/relatorio.html#pq-custobeneficio)
- [10. Quanto tempo leva, e o que acelera?](https://felipe44776-eseg.github.io/relatorio-gerador-tg/relatorio.html#pq-velocidade)
- [11. Por que o #7 e o #22 "demoraram tantas horas" sem ficarem caros?](https://felipe44776-eseg.github.io/relatorio-gerador-tg/relatorio.html#pq-horas)
- [12. O que faz o editor, e por que é o agente mais caro?](https://felipe44776-eseg.github.io/relatorio-gerador-tg/relatorio.html#pq-editor)
- [13. A revisão pelo parecer do juiz melhora a nota?](https://felipe44776-eseg.github.io/relatorio-gerador-tg/relatorio.html#pq-revisao)
- [14. Quantas fontes foram baixadas e conferidas, e quanto a IA alucina?](https://felipe44776-eseg.github.io/relatorio-gerador-tg/relatorio.html#pq-fontes)
- [15. O ganho de ter um revisor está diminuindo?](https://felipe44776-eseg.github.io/relatorio-gerador-tg/relatorio.html#pq-rodadas)
- [16. Por que a aderência à encomenda fica fraca, se a Etapa 1 se esforça tanto?](https://felipe44776-eseg.github.io/relatorio-gerador-tg/relatorio.html#pq-encomenda)
- [17. Que dificuldades de cada etapa geraram os problemas? O juiz fez essa avaliação?](https://felipe44776-eseg.github.io/relatorio-gerador-tg/relatorio.html#pq-etapas)

</details>

<details>
<summary><b>O que tem neste repositório</b></summary>

```text
index.html            página inicial do site
relatorio.html        relatório completo, autocontido (abre sem internet)
processo.html         como a análise foi feita
software.html         o software: o que é, as etapas, os agentes e as telas
software/             capturas de tela do software (PNG), usadas em software.html
apresentacao/         deck "SDD na prática" (HTML, PDF e roteiro)
apresentacao-resumo/  "Apresentação Resumo ESEG" (HTML e PDF) e as miniaturas dela
graficos/             gráficos em SVG; graficos/deck/ tem a versão com letra maior para projeção
dados/                tabelas em CSV para o Excel
qualitativa/          uma ficha por trabalho, o roteiro de leitura e qualitativa.json
analises.json         números das seções gerais do relatório
perguntas.json        números da seção "Perguntas do projeto"
```

</details>

<details>
<summary><b>Como foi feito e limites</b></summary>

- Os números vêm dos registros de execução do gerador e dos arquivos do juiz, lidos por scripts, sem chamada de modelo.
  O passo a passo está em [processo.html](https://felipe44776-eseg.github.io/relatorio-gerador-tg/processo.html).
- Um só avaliador externo, o juiz, que é um modelo de IA; a leitura qualitativa também foi feita por modelos.
- Poucos casos: 14 trabalhos com juiz, de temas diferentes. Correlação aqui é tendência, não prova.
- Custos em US$ equivalentes ao preço de tabela da API; o gasto real foi a assinatura.
- O código do gerador fica num repositório privado; este repositório tem só o que o site mostra.

</details>

**Privacidade:** nenhum trabalho é atribuído a uma pessoa, e não há nome nem e-mail de estudante no site ou neste repositório.
Os trabalhos são identificados pelo número do pedido e pelo tema.
