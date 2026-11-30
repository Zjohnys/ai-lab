# Módulo 2 - Prompt engineering medido

Objetivo: trocar "esse prompt parece melhor" por "esse prompt acertou X de Y casos que ele nunca viu". Os números citados estão no [README](README.md) e foram medidos nesta máquina.

## 1. Por que medir

Um prompt bom em três testes manuais pode piorar em outros vinte. Sem casos fixos e gabarito:

- você não sabe se a mudança de hoje melhorou ou piorou;
- você não consegue comparar modelos;
- você se convence com os exemplos que lembra, que são os que funcionaram.

A técnica tem nome: **avaliação offline** (ou "evals"). É a parte do trabalho de engenharia de IA que mais aparece em vaga e menos aparece em tutorial.

## 2. As peças de uma bancada de avaliação

| Peça | Neste projeto | Para que serve |
| --- | --- | --- |
| Tarefa com resposta verificável | Classificar um chamado em 5 categorias | Sem resposta certa não há acerto para medir |
| Casos com gabarito | `support_triage.json`, 15 chamados | A mesma prova para todo prompt e todo modelo |
| Versões de prompt | `support_triage_prompts.toml`, v1 a v3 | Comparar uma mudança de cada vez |
| Pontuação | `scoring.py` | Transformar texto livre em certo ou errado |
| Executor | `runner.py` e `cli.py` | Rodar tudo do mesmo jeito, temperatura 0 |
| Resultados salvos | `results/*.json` | Comparar depois, sem rodar de novo |

Regras para os casos:

- **Gabarito escrito antes de rodar.** Se você decide a resposta certa depois de ver o que o modelo disse, está medindo a si mesmo.
- **Casos fáceis e difíceis.** Só fáceis dá 100% em tudo e não separa nada. Aqui, um caso por categoria é ambíguo de propósito e tem uma nota explicando o gabarito.
- **Categorias equilibradas.** Três por categoria, para que um modelo que sempre responde "rede" não pareça bom.

## 3. Duas medidas de formato, uma de acerto

Para cada resposta, a pontuação registra:

| Medida | Pergunta | Exemplo que falha |
| --- | --- | --- |
| Só JSON (`strict_json`) | A resposta inteira é o objeto pedido? | `Claro! {"category": "rede"}` |
| JSON encontrado (`json_found`) | Dá para aproveitar mesmo assim? | `A categoria é rede.` |
| Acerto (`correct`) | A categoria é a do gabarito? | `{"category": "hardware"}` para um caso de rede |

Separar formato de acerto mostra o problema certo. Um modelo que acerta a categoria mas escreve texto em volta precisa de outra correção (saída estruturada, Módulo 4) do que um modelo que erra a categoria (prompt ou modelo melhor).

Decisões de pontuação também são escolhas que precisam ser documentadas. Aqui, "Segurança" com acento e maiúscula conta como `seguranca`: a medida é sobre escolher a categoria, não sobre ortografia. Outra pessoa poderia decidir diferente, e o número mudaria.

## 4. O erro principal: ajustar o prompt ao próprio teste

O que aconteceu neste módulo:

1. Escrevi os 15 casos, incluindo os ambíguos, com o gabarito e uma nota de por quê.
2. Escrevi o v2 com regras de desempate, sabendo a resposta dos casos ambíguos.
3. O v2 acertou 15 de 15. O v1 tinha acertado 12.
4. Escrevi 10 casos novos, depois dos prompts, e não mudei nenhum prompt depois de rodar.
5. Nos casos novos, o v2 acertou 8 de 10. O v1 também.

O 15/15 media o quanto as regras combinavam com casos que o autor já conhecia. Isso se chama **overfitting ao conjunto de avaliação**, e acontece sempre que o mesmo conjunto serve para ajustar e para medir.

A proteção é a mesma de machine learning clássico:

- **Conjunto de desenvolvimento**: você olha os erros e muda o prompt à vontade.
- **Conjunto de validação (holdout)**: você só roda. Se mudar o prompt por causa de um erro dele, ele vira desenvolvimento e você precisa de outro.

Um detalhe que a separação não resolve: eu escrevi os dois conjuntos. Alguém de fora, com chamados reais, testaria melhor.

## 5. Quanto um número pequeno diz

Com 10 casos, cada caso vale 10 pontos percentuais. Um intervalo de confiança de 95% (método de Wilson) mostra o tamanho da incerteza:

| Resultado | Intervalo de 95% |
| --- | --- |
| 15 de 15 | 80% a 100% |
| 12 de 15 | 55% a 93% |
| 10 de 10 | 72% a 100% |
| 9 de 10 | 60% a 98% |
| 8 de 10 | 49% a 94% |

Os intervalos de 8/10 e 10/10 se sobrepõem quase inteiros. Com estes dados não dá para afirmar que um é melhor que o outro, só que a diferença pode existir.

Regra prática: antes de concluir "o prompt B é melhor", pergunte quantos casos separam os dois. Se for um ou dois, colete mais casos.

## 6. Técnicas de prompt testadas

| Versão | Técnica | Resultado (qwen3:8b, validação) |
| --- | --- | --- |
| v1_basic | Instrução mínima: categorias e formato | 8/10 |
| v2_definitions | Papel, definição de cada categoria, regras de desempate, formato estrito | 8/10 |
| v3_few_shot | v2 mais cinco exemplos resolvidos | 9/10 |

O que cada técnica faz:

- **Papel** ("você é um analista de service desk"): dá o ponto de vista. Barato e raramente atrapalha.
- **Definições**: dizem o que cada categoria inclui. Ajudam quando os nomes são ambíguos.
- **Regras de desempate**: dizem o que fazer quando duas categorias servem. São as que mais arriscam overfitting, porque costumam nascer de casos específicos.
- **Formato estrito**: "só o JSON, sem markdown". Neste módulo o `qwen3:8b` obedeceu 100% das vezes mesmo no v1.
- **Few-shot**: exemplos resolvidos. Os exemplos não podem vir do conjunto de teste; há um teste automatizado que verifica isso.

## 7. Thinking e tamanho de modelo

| Configuração | Validação | Latência por chamado |
| --- | --- | --- |
| qwen3:8b, thinking desligado, v2 | 8/10 | 0,35 s |
| qwen3:8b, thinking ligado, v2 | 10/10 | 7,8 s |
| qwen3:4b, thinking ligado, v2 | 8/10 | 10,6 s |

- O thinking corrigiu os dois erros do 8b, ao custo de 22 vezes mais tempo. Se isso compensa depende do uso: triagem de um chamado por vez aceita 8 s; reclassificar 10 mil chamados antigos, talvez não.
- O 4b gera tokens duas vezes mais rápido, mas é mais lento por resposta, porque só funciona raciocinando. Velocidade em tokens por segundo não é a métrica que o usuário sente.

## 8. Um erro de configuração que parecia resultado

A primeira rodada do `qwen3:4b` deu 0 de 25. O modelo não era ruim: a tag baixada é uma variante que só funciona com thinking, e com `think: false` o raciocínio foi parar no texto da resposta, cortado pelo limite de 64 tokens antes do JSON.

Duas lições:

- **Confira o que o modelo suporta antes de testar.** `ollama show <modelo>` lista as capacidades.
- **Resultado extremo pede investigação, não publicação.** 0% e 100% são os números que mais merecem desconfiança.
