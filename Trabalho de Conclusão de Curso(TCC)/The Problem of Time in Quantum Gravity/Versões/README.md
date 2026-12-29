# Versões

Cada versão do texto tem uma pasta (`v01`, `v02` e assim por diante) com:

- `fonte/`: o código-fonte baixado do Overleaf. Não é editado aqui.
- `revisao.md`: a revisão feita pelo Codex.
- `uso-de-ia.md`: o que cada IA fez na versão.

## Ciclo

1. John escreve no Overleaf e baixa o código-fonte em .zip.
2. O conteúdo do .zip vai para `vNN/fonte`.
3. O Codex revisa e escreve `revisao.md`.
4. John marca cada item como aceito ou recusado e corrige no Overleaf.
5. A revisão seguinte confere os itens pendentes. Sem itens graves abertos, a versão é fechada e não muda mais.

## Formato de `revisao.md`

```markdown
# Revisão da v01

**Resumo**: situação geral em duas ou três frases.
**Não verificado**: o que não foi possível conferir, e por quê.

## Lógica e matemática

### 1. Título curto do problema
- **Local**: arquivo e linha
- **Gravidade**: grave, média ou leve
- **Problema**: o que está errado ou sem justificativa
- **Dica**: pergunta ou pista
- **Situação**: aberto, aceito, recusado ou resolvido

## Conferido

Linhas refeitas, com o método usado, em que não apareceu problema.

## Gramática e escrita

### 2. Título curto do problema
- **Local**: arquivo e linha
- **Gravidade**: grave, média ou leve
- **Original**: trecho atual
- **Proposta**: trecho reescrito
- **Motivo**: o que melhora
- **Atenção**: risco de mudar o sentido físico, se houver
- **Situação**: aberto, aceito, recusado ou resolvido

## Referências e LaTeX

Itens no formato de Lógica e matemática.
```

A numeração é única em toda a revisão.

## Formato de `uso-de-ia.md`

```markdown
# Uso de IA na v01

| Data | Ferramenta | Capítulo | O que fez | O que John decidiu |
|---|---|---|---|---|
```
