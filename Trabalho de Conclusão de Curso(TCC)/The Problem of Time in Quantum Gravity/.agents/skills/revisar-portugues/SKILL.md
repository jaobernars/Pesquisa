---
name: revisar-portugues
description: Use quando John pedir a revisão do português, da gramática, da clareza ou da fluidez de um texto do TCC, ou a reescrita de um trecho confuso, longo ou repetitivo.
---

# Revisar português

O texto deve soar como John explicando física com clareza: português brasileiro fluido, direto e sem enrolação. Faça a menor mudança que resolva o problema.

Se a mesma versão também for passar pela revisão de matemática, faça a de matemática primeiro.

## O que procurar

- concordância, regência, crase, pontuação e grafia;
- frases que abrem sem dizer nada, como "é importante ressaltar que" e "no contexto de";
- a mesma ideia dita duas vezes;
- frases longas com várias ideias, que ficam melhores separadas;
- sujeito ou referência ambíguos, como "ele" e "isso" sem antecedente claro;
- parágrafos fora de ordem ou equações sem frase que as introduza;
- termos diferentes dos do `GLOSSARIO.md` para a mesma coisa.

## O que não muda

Equações, citações, rótulos (`\label`, `\ref`, `\cite`), números, nomes e hipóteses.

O grau de certeza também não muda. "Pode" continua "pode", e "sugere" não vira "mostra".

Se o trecho tiver um problema de física, não o corrija pela reescrita. Escreva a proposta com o mesmo sentido e avise em "Atenção" que a afirmação precisa de revisão de lógica.

## Escrever

Use o formato de `Versões/README.md`, na seção "Gramática e escrita" de `revisao.md`. Cada item traz o original, a proposta e o motivo. A proposta vem pronta para John colar no Overleaf, em LaTeX.

Quando um parágrafo inteiro precisar de reestruturação, faça um item só, com o parágrafo reescrito.

O motivo diz o que o leitor ganha. Se você só puder escrever "soa melhor", não crie o item. Pontuação facultativa também não vira item.

Se `revisao.md` já existir, acrescente a ele. Mantenha os itens dos outros e continue a numeração.

## Terminar

Atualize `uso-de-ia.md` e diga ali que houve proposta de reescrita. Responda a John com a quantidade de itens e o trecho que mais ganha com a revisão.
