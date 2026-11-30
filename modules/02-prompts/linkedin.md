# Post para LinkedIn - Módulo 2

Meu prompt acertou 15 de 15 chamados de suporte. Em chamados novos, acertou 8 de 10.

Montei uma bancada de avaliação para classificar chamados de TI em cinco categorias, rodando modelos locais (qwen3, via Ollama) em uma RTX 3050 de 8 GB.

O erro que cometi, e que a bancada pegou: escrevi as regras de desempate do prompt conhecendo a resposta dos casos difíceis. O prompt ficou perfeito no teste que eu mesmo tinha montado. Com 10 casos escritos depois, sem mexer no prompt, ele caiu para o mesmo resultado da versão mais simples.

Outros números:

- Ligar o raciocínio ("thinking") no qwen3:8b corrigiu os dois erros restantes: 10 de 10. Mas cada chamado passou de 0,35 s para 7,8 s.
- O qwen3:4b gera o dobro de tokens por segundo e mesmo assim é mais lento por resposta, porque só funciona raciocinando.
- A primeira rodada do 4b deu 0 de 25. Não era o modelo: era configuração minha. Resultado extremo pede investigação antes de conclusão.

O que levo disso:

- Conjunto de desenvolvimento e conjunto de validação separados, como em qualquer projeto de machine learning.
- Com 10 casos, 8/10 e 10/10 têm intervalos de confiança quase iguais. Número pequeno mostra tamanho de efeito, não vencedor.
- Medir formato (JSON válido) separado de acerto, porque cada falha tem uma correção diferente.

Stack: Python, FastAPI, Pydantic, React, TypeScript, Ollama. 102 testes no backend rodam sem modelo, no CI.

O benchmark virou um projeto próprio, que roda sozinho com qualquer modelo do Ollama: https://github.com/Zjohnys/local-llm-triage-bench

Curso completo: https://github.com/Zjohnys/ai-lab

#AIEngineering #LLM #Evals #PromptEngineering #Ollama #OpenSource
