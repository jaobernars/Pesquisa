---
name: revisar-logica-e-matematica
description: Use quando John pedir a revisão de uma versão do TCC, de um capítulo ou de um caderno quanto a contas, sinais, fatores, índices, hipóteses, argumentos ou citações de resultados.
---

# Revisar lógica e matemática

Leia o texto como alguém que não acompanhou a conversa em que ele nasceu. Use só a versão, o `GLOSSARIO.md`, as referências e a revisão anterior.

## Passada 1: suspeitar

Percorra o texto linha por linha e liste para você mesmo tudo o que pode estar errado:

- sinais, fatores numéricos, posição e contração de índices;
- dimensões dos dois lados de cada equação;
- passagens com "logo", "portanto" e "é claro que" sem justificativa;
- hipóteses usadas sem terem sido ditas, como $\Sigma$ fechada ou $\det h \neq 0$;
- afirmações gerais ("todo", "sempre", "qualquer") que tenham exceção conhecida;
- convenções diferentes das do `GLOSSARIO.md`.

## Passada 2: confirmar

Refaça cada conta suspeita por um caminho independente: outra ordem de cálculo, um caso particular, um limite ou um teste numérico. SymPy ajuda quando estiver instalado.

Só vira item o que sobreviver a essa passada. Se você não conseguir decidir, ponha em "Não verificado" e diga o que falta.

Confira também a parte que parece certa. Um resultado final correto pode esconder um erro no meio.

## Escrever

Use o formato de `Versões/README.md`, na seção "Lógica e matemática" de `revisao.md`. No caso de um caderno, escreva `revisao-caderno.md` na pasta da etapa.

- **Problema:** diga o que está errado e como se percebe.
- **Dica:** uma pergunta ou pista. O valor corrigido e a conta refeita ficam de fora, a menos que John peça a solução.
- **Gravidade:** grave se muda um resultado ou uma conclusão, média se falta uma justificativa ou hipótese, leve nos demais casos.

Preencha a seção "Conferido" com as linhas que você refez e o método usado.

Se `revisao.md` já existir, acrescente a ele. Mantenha os itens dos outros e continue a numeração.

## Compilar

Copie a fonte para uma pasta temporária e compile lá. O compilador é o `tectonic`. Se ele não estiver no PATH, procure em `%USERPROFILE%\tools\tectonic\tectonic.exe`.

## Terminar

Atualize `uso-de-ia.md`. Responda a John com a quantidade de itens por gravidade, o item por onde começar e o que não foi verificado. Lembre que os erros de física podem ser discutidos com o Claude.
