# Roteiro da análise qualitativa dos trabalhos (02–03/12/2026)

Você vai avaliar qualitativamente trabalhos de graduação (TG) da ESEG gerados por um pipeline de agentes de IA. Faça o papel de um **professor orientador experiente**, que também conhece o gerador: diga a qualidade do trabalho e o que deveria melhorar, no trabalho e no processo que o gerou. Um juiz independente (outro modelo, às cegas) já avaliou a maioria deles; a sua leitura é **própria** e pode concordar ou divergir dele.

## Onde está cada coisa (só leitura)

Para o pedido final `NNNN` (4 dígitos) e o trabalho original `OOOO`:

| O quê | Arquivo |
|---|---|
| Encomenda (o que foi pedido) | `data/pedidos/NNNN/pedido.json`, campo `config`: `titulo`, `tema`, `curso`, `modalidade`, `paginasTextuais`, `qualidade`, `fontes.obrigatorias`, `fontes.periodoDe/periodoAte` |
| Texto do trabalho (igual ao PDF entregue) | `data/pedidos/NNNN/08-entrega/tcc.md` |
| Bastidores da geração (medidor, checklist, pendências, decisões) | `data/pedidos/NNNN/08-entrega/dossie.md` |
| Pareceres do juiz | `data/juiz/OOOO/rodadas/rNN/avaliacao/relatorio.md` (veredito, 5 problemas, 3 pontos fortes, seções por critério) e `notas.json` (nota por critério com motivo). A rodada de cada versão está no pedido que você recebeu |
| Etapas do pipeline, se precisar | `docs/PIPELINE.md` |

Etapas do pipeline, para apontar a causa de um problema: `e0` brief · `e1` delineamento (problema, objetivos, hipóteses, método; orientador e crítico) · `e2` levantamento (busca, triagem, corpus, obras obrigatórias) · `eD` dados do setor (séries públicas e indicadores calculados pelo sistema) · `e3` fichamento (leitura das obras com PDF) · `e4` argumentação e redação (arquitetura do argumento, plano de parágrafos, redação) · `e5` revisão (lentes de fidelidade, dados, similaridade, coerência) · `e6` ilustrações · `eP` pós-produção (PDFs e pedidos de ajuste depois da entrega) · `e7` montagem e checklist · `e8` entrega.

## Regras

1. **Só leitura.** Escreva apenas o seu arquivo de saída. Não rode `pnpm`, o juiz, o runner, `git` ou qualquer comando que altere algo, e não acesse a rede.
2. **Dados pessoais.** Não abra `data/cadastros/`, `entrega_1/`, `entrega_2/` nem `data/versoes-em-uso.csv`. Não escreva nome de estudante: identifique o trabalho pelo número e pelo tema.
3. **Ordem de leitura:** encomenda → trabalho inteiro → suas impressões → só então os pareceres do juiz. Assim a sua opinião não fica ancorada na dele.
4. **Evidência.** Toda afirmação sobre o trabalho aponta a seção (e a página, quando o texto a mostra) e, se ajudar, um trecho curto entre aspas. Nada inventado; o que não conferiu, escreva "não conferido".
5. **Extensão.** Passar da extensão pedida foi aceito pelos autores para não perder qualidade. Não penalize o tamanho em si; avalie economia, repetição e legibilidade.
6. **Contexto.** São trabalhos gerados, sem autoria de pessoa. Julgue como um TG da ESEG: responde à encomenda? Tem problema claro, método executado e reproduzível, conclusões sustentadas pela evidência, forma de acordo com o manual?

## Saída: um arquivo por trabalho, `data/relatorio/qualitativa/NNNN.md`

```markdown
# #NNNN, versão final de #OOOO: <tema curto>

- Modalidade · perfil · páginas de texto pedidas → aproximadas no texto (palavras) · notas do juiz: v1 → … → final (ou "sem avaliação do juiz")

## Encomenda e entrega
O que foi pedido, em uma frase. O que o trabalho entregou, em uma frase.

## Qualidade por dimensão
| Dimensão | Avaliação | Evidência |
|---|---|---|
| Aderência à encomenda | forte / adequada / fraca | … |
| Problema, objetivos e hipóteses | … | … |
| Método e reprodutibilidade | … | … |
| Uso das fontes | … | … |
| Dados do setor e análise | … | … |
| Argumentação e mérito | … | … |
| Forma (manual ESEG, ABNT) e legibilidade | … | … |

## Pontos fortes
Três, com evidência.

## O que poderia melhorar no trabalho
Até cinco, em ordem de impacto, cada um como ação concreta ("refazer a seção 4.2 com…", "trocar o quadro 2 por…").

## Causa no gerador
Para cada problema importante: a etapa do pipeline que o originou e o que mudaria nela.

## Concordância com o juiz
Onde concorda, onde diverge, com evidência. Se não houver avaliação do juiz, escreva isso.

## Veredito
Uma frase. Pronto para entrega à docente: sim / com ajustes / não.

```json
{"final": NNNN, "original": OOOO, "dimensoes": {"aderencia": "forte|adequada|fraca", "problema": "…", "metodo": "…", "fontes": "…", "dados": "…", "merito": "…", "forma": "…"}, "pronto": "sim|com ajustes|nao", "melhorias": ["…", "…", "…"], "causas": [{"etapa": "e1", "problema": "…"}], "concordaJuiz": "sim|parcial|nao|sem avaliacao"}
```
```

Escreva em português do Brasil, com frases curtas e diretas, entre 700 e 1.200 palavras por trabalho (sem contar o bloco JSON).
