---
name: fechar-etapa
description: Use quando John disser que terminou por hoje, quiser registrar a sessão, encerrar uma etapa do Workspace ou abrir a próxima.
---

# Fechar etapa

Fechar uma sessão e fechar uma etapa são coisas diferentes. A sessão termina quando John para. A etapa termina quando o critério "Concluída quando" do `README.md` dela é cumprido.

## Registrar a sessão

Sempre faça isto, no `README.md` da etapa:

1. Acrescente uma linha em "Sessões" com a data, o que foi feito e o próximo passo.
2. Marque só as tarefas que John confirmou ou que você viu prontas nos arquivos.
3. Atualize as seções abaixo, criando a que faltar, quando houver o que registrar:
   - **Resultados e hipóteses:** o que ficou estabelecido e o que ele supõe.
   - **Caminhos que não funcionaram:** a tentativa e o motivo.
   - **Dúvidas abertas**
   - **Uso de IA:** data, ferramenta e o que fez.

## Fechar a etapa

Compare cada parte do critério "Concluída quando" com o que existe.

**Se tudo estiver cumprido:** mude a situação em `CRONOGRAMA.md`, no `README.md` do TCC e em `Workspace/README.md`. Depois abra a próxima etapa.

**Se faltar algo, mesmo que John tenha pedido para fechar:** registre a sessão e pare. Mostre o que falta e pergunte se ele quer fechar mesmo assim. A etapa continua aberta e a próxima não é criada até ele responder.

**Se John responder que quer fechar com pendências:** leve cada pendência para as tarefas da próxima etapa e escreva "fechada com pendências" no cronograma.

## Abrir a próxima etapa

1. Crie a pasta `Workspace/Work/[ número ] - Nome da Etapa`, com o nome que está no `CRONOGRAMA.md`.
2. Escreva o `README.md` com objetivo, "Concluída quando", tarefas e sessões, no formato da etapa anterior.
3. Copie o modelo `caderno.tex` da etapa 1 e troque só o título.
4. Acrescente a etapa à lista de `Workspace/README.md`.
