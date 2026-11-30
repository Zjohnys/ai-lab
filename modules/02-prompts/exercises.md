# Módulo 2 - Checklist e exercícios

Para marcar um item, edite este arquivo e troque `[ ]` por `[x]`.

## Checklist

### No app
- [ ] Rodei as três versões de prompt no conjunto de desenvolvimento pelo Laboratório de prompts
- [ ] Rodei as mesmas três no conjunto de validação e comparei a queda
- [ ] Abri "Ver erros" e li a resposta bruta de pelo menos um caso errado
- [ ] Rodei o `qwen3:4b` com thinking ligado e comparei a latência com o `qwen3:8b`

### No código
- [ ] Li os casos difíceis em `support_triage.json` e concordo (ou não) com cada gabarito
- [ ] Achei em `scoring.py` onde o acento é removido da categoria
- [ ] Achei o teste que impede exemplos do few-shot de virem do dataset
- [ ] Rodei `uv run python -m app.features.evals.cli --help` e entendi cada opção

## Exercício solo (até 30 minutos)

Faça sem pedir para a IA escrever. Ela só entra na etapa 5.

**Seus próprios casos de validação.** Você trabalhou com suporte de TI; seus casos serão mais realistas que os meus.

1. Crie a branch `feat/my-holdout-cases`.
2. Crie `backend/app/features/evals/data/support_triage_holdout_2.json` com 10 chamados escritos por você, dois por categoria, inspirados em chamados reais (sem nomes nem dados de pessoas). Copie a estrutura de `support_triage_holdout.json`, incluindo `"prompt_set": "support_triage"`.
3. Escreva o gabarito de cada um **antes** de rodar qualquer modelo.
4. Rode: `uv run python -m app.features.evals.cli --dataset support_triage_holdout_2`
5. Compare com os resultados do README. Peça ao Claude Code para revisar seu dataset (gabaritos ambíguos, categorias desequilibradas), sem alterar arquivos.
6. Os testes de `test_eval_data.py` vão falhar, porque esperam exatamente dois datasets. Corrija o teste você mesmo, abra o pull request e registre o resultado no README.

Não altere nenhum prompt depois de ver o resultado. Se quiser melhorar o prompt, isso transforma o seu conjunto em desenvolvimento, e você precisará de outro para validar.

## Perguntas para responder com suas palavras

1. Por que o v2 acertou 15/15 em um conjunto e 8/10 no outro? O que teria acontecido se só houvesse o primeiro?
2. Com 10 casos, o v3 (9/10) é melhor que o v2 (8/10)? Que dado você precisaria para afirmar isso?
3. Qual a diferença entre um modelo que erra o formato e um que erra a categoria? Que correção serve para cada um?
4. Um colega diz que o modelo novo tirou 0% e deve ser descartado. Quais as três primeiras coisas que você verificaria?
5. Para classificar 10 mil chamados antigos durante a noite, você usaria o qwen3:8b com ou sem thinking? E para um chamado por vez, enquanto o usuário espera?
