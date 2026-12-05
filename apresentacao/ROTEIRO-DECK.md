# Roteiro do deck: SDD na prática (primeira versão, 03/12/2026)

Tema: **como usamos o próprio método SDD (Spec-Driven Development) para criar os trabalhos.** Público: a docente e a turma de Metodologia Científica da ESEG. Tom: direto, técnico, sem jargão desnecessário; frases curtas. Todo número abaixo já foi conferido no relatório (`data/relatorio/relatorio.html`, `data/relatorio/analises.json`); não invente outros.

SDD, como os autores usam em outro projeto: **princípios → especificação → plano → tarefas → código**, com verificação no fim. Aqui ele aparece em duas camadas: na construção do gerador e na geração de cada trabalho.

Gráficos prontos (SVG, embutir inline): `data/relatorio/graficos/gNN-*.svg`. Indicados por slide abaixo.

---

## 1. Capa
- **SDD na prática: como geramos trabalhos de graduação com agentes de IA**
- Gerador de TG · Metodologia Científica (ESEG) · Docente: Lina Cardona · Felipe Marins (RA 44776) e Tadeu Graça (RA 46305)
- Dezembro de 2026 · primeira versão
- Notas: apresentar o projeto como experimento de método, não como atalho para fazer TG.

## 2. A pergunta do projeto
- Dá para gerar um TG da ESEG com agentes de IA, **com integridade**, e **medir** a qualidade?
- Humano no loop nas decisões de mérito.
- Etapas derivadas do método científico e da bibliografia da disciplina.
- Tudo registrado: custo, tempo, decisões e qualidade.
- Notas: o trabalho gerado não é atribuído a uma pessoa; a comparação com TGs de colegas é etapa final e separada.

## 3. O que é SDD
- Diagrama em 5 passos: **Princípios → Especificação → Plano → Tarefas → Código/Texto**, com uma seta de volta de **Verificação**.
- Frase-chave: "a especificação manda; o código e o texto obedecem".
- Notas: em vez de pedir "escreva um TG", escrevemos primeiro as regras e o que conta como pronto.

## 4. SDD em duas camadas
Diagrama de duas colunas, mesmas cinco linhas:

| Passo do SDD | Camada 1: construir o gerador | Camada 2: gerar cada trabalho |
|---|---|---|
| Princípios | Decisões travadas e invariantes de integridade | Invariantes I1–I8 aplicados por etapa |
| Especificação | ARQUITETURA.md, PIPELINE.md, PERFIL-ESEG.md (manual da ESEG) | A encomenda do aluno, congelada ao entrar na fila |
| Plano | Roteiro de fases F0 a F6 | Projeto da Etapa 1 (problema, objetivos, método) |
| Tarefas | Commits, cada um com teste | Arquitetura do argumento e plano de parágrafos |
| Código / texto | Runner, agentes, interface | Parágrafos, figuras, DOCX e PDF |
| Verificação | Testes automáticos; reexecução sem mudança = 0 chamadas | Revisão em lentes, checklist ESEG/ABNT, medidor e juiz independente |

## 5. Princípios: a "constituição"
- I1 Nenhuma referência nasce do modelo: toda obra vem de metadado autoritativo (DOI, ISBN) ou do humano.
- I2 Citação direta só entra se o trecho foi achado literalmente na fonte, com página.
- I3 Toda afirmação aponta para evidência: parágrafo → ficha → fonte → página.
- I4 Dado primário nunca é gerado.
- I5 Trecho parecido demais com uma fonte, fora de aspas, bloqueia.
- I6 Toda chamada de agente é registrada.
- I7 O uso de IA é declarado.
- I8 Texto integral só de origem legal (acesso aberto ou upload do aluno); bibliotecas-sombra nunca.
- Mais: o original nunca é sobrescrito (refazer gera cópia); o juiz só roda por comando; manual da ESEG > NBR > padrão do sistema.

## 6. Especificação antes do código
- 23/09: arquitetura, pipeline e perfil da ESEG escritos e conferidos (APIs acadêmicas testadas, normas ABNT vigentes, manual da ESEG). "Até aqui, só documentação."
- 24/09: F0 implementada (runner local, etapas 0 e 1, fila, interface).
- 25–26/09: o pipeline vai do pedido ao PDF; o #4 é o primeiro TG inteiro.
- Números do código: 126 commits locais, cerca de 25 mil linhas, 31 arquivos de teste, cerca de 2 mil linhas de documentação.
- Gráfico: `g17-commits.svg` (commits por semana: o grosso na primeira semana, depois picos a cada mudança de desenho).

## 7. A encomenda é a especificação do trabalho
- Cadastro por QR code → pedido: título, tema, curso, modalidade (monografia ou artigo), páginas, perfil de qualidade, obras obrigatórias e vetadas, período e idiomas das fontes.
- Congelada ao entrar na fila; materiais externos (entrevistas, bases) só antes do início.
- Mudar a especificação depois = cópia nova, nunca sobrescrever.
- Notas: exemplo recente, uma obra vetada (o artigo original de 2007 no #55) saiu do levantamento por regra, antes de qualquer modelo ver.

## 8. O pipeline como plano e tarefas
- Linha de etapas: 0 brief · 1 delineamento · 2 levantamento · D dados do setor · 3 fichamento · 4 argumentação e redação · 5 revisão · 6 ilustrações · P pós-produção · 7 montagem · 8 entrega.
- Raciocínio externalizado em artefatos: problema → plano → fichas → síntese → mapa → plano de parágrafos → parágrafo → revisão.
- "Nenhum agente escreve prosa sem o artefato de planejamento."
- Agentes não têm ferramentas: buscas, downloads e cálculos são do runner; números do texto só vêm de código.

## 9. Verificação em três níveis
1. **Testes do gerador:** suíte automática; reexecutar uma etapa sem mudança custa 0 chamadas.
2. **Aceite interno:** lentes de revisão (fidelidade, dados, similaridade), checklist da ESEG e da ABNT, medidor de 0 a 100.
3. **Aceite externo:** juiz independente (outro modelo, Fable 5.2), às cegas, com a encomenda, o PDF, as fontes e as normas; confere afirmações na página, refaz números e verifica referências.

## 10. O ciclo de correção
- Laço: juiz avalia → plano com tarefas → os autores decidem → implementação no gerador → refazer em cópia → nova avaliação.
- Caso do artigo da docente (#9): 4,5 na v1 → 6,0 na revisão final, aprovado com ressalvas, depois de 15 PDFs fichados e 14 pedidos de ajuste.
- Notas: cada fase é um comando dos autores; nada dispara sozinho.

## 11. A jornada em números (blocos de KPI)
- 55 pedidos · 25 trabalhos do zero (21 concluídos, 4 cancelados) · 30 cópias de melhoria
- 8.065 chamadas · 434 h de modelo (só chamadas concluídas; a conta antiga, 710 h, somava chamadas que ficaram presas durante a suspensão do computador)
- US$ 5.017 equivalentes no gerador + US$ 730 no juiz (34 avaliações)
- US$ 201 por trabalho novo · US$ 47 por melhoria (2 cópias por trabalho)
- Rodapé: "equivalente" = preço de tabela da API; o gasto real foi a assinatura.
- Gráfico pequeno: `g04-consumo-por-dia.svg`.

## 12. Onde vai o esforço
- Gráfico: `g02-custo-por-etapa.svg`.
- Revisão (38%) e redação (24%) são 62% de todo o custo do gerador (73% do custo dos originais); levantamento e dados quase não gastam modelo, porque o trabalho é do runner.
- Agentes simultâneos: em média 2,4 horas de modelo por hora de relógio.

## 13. Resultado
- Gráfico: `g08-notas-evolucao.svg`.
- Nota média do juiz: 4,6 → 5,4 nos 14 trabalhos de estudantes; aprovados (com ressalvas) de 3 para 10.
- Doze subiram, dois ficaram iguais, nenhum caiu.

## 14. O que a especificação garantiu
- Gráfico: `g10-fidelidade.svg` (ou `g09-criterios.svg`).
- 93,9% das afirmações fiéis na versão final (1.780 conferidas nos PDFs); afirmações distorcidas de 14 para 5.
- 2 de 545 números divergentes.
- Mensagem: os princípios I1 a I3 funcionaram: o texto não inventa, e o que afirma está na fonte.

## 15. Onde a especificação falhou
- Gráficos: `g14-correlacao-criterios.svg` e `g12-medidor-vs-nota.svg`.
- A nota do juiz segue encomenda (ρ = 0,81) e mérito (ρ = 0,90); a fidelidade pesa bem menos (0,35).
- O medidor interno dá ~95/100 e não prevê a nota (ρ = 0,21).
- Gastar mais não deu nota maior (ρ = 0,10).
- Mensagem: o aceite interno media conformidade e integridade; faltou o critério "responde à encomenda".

## 16. Análise qualitativa dos 17 trabalhos
- Seis agentes de leitura, roteiro comum, opinião formada antes de ver o juiz.
- Origem dos problemas: delineamento em 17 de 17, levantamento 15, dados do setor 14, pós-produção 12.
- Método fraco em 16 de 17; dados fracos em 14 (números certos, séries pouco pertinentes); forma fraca em 13 (legibilidade).
- Prontos para entregar: 10 com ajustes, 7 não.
- Achado confirmado no código: o Analista de dados só via os 30 últimos valores de cada série.

## 17. Lições de SDD
1. Princípios escritos e verificáveis funcionam: a integridade ficou alta em todos.
2. O critério de aceite precisa espelhar o que o cliente pediu; senão o sistema otimiza a coisa errada.
3. Corrigir na origem rende mais que remendar no fim: a pós-produção deu +0,8 ponto, sem relação com o gasto.
4. Registro total (I6) permitiu medir tudo isto.
5. Nunca sobrescrever permitiu comparar versões lado a lado.

## 18. Próximos passos
- Etapa 1: teste de viabilidade do corpus e pergunta da encomenda preservada.
- Busca registrada entra sozinha no capítulo 3.
- Obras obrigatórias sem DOI: buscar por título, ISBN e URL e pedir o PDF antes de redigir.
- Dados do setor: série inteira para o Analista, filtro de pertinência.
- Pós-produção: reconciliar quadros, apêndices e contagens.
- Checklist com "a pergunta foi respondida" e lente de legibilidade.

## 19. Encerramento
- "Especificar primeiro, medir sempre, corrigir na origem."
- Perguntas.
