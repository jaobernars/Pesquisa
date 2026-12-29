# The Problem of Time in Quantum Gravity

**Título**: Problema do Tempo na Gravitação Quântica

> **Objetivo de Pesquisa**: Pesquisa teórica em Gravitação sobre a formulação canônica da Relatividade Geral, a equação de Wheeler-DeWitt e a escolha de variáveis temporais por meio de folheações em espaços pré-simpléticos.

**Trabalho de Conclusão de Curso** em Física, Universidade Estadual de Londrina (UEL)  
**Autor**: João Henrique Camargo Bernardi Miranda  
**Orientador**: a definir até março de 2027  
**Entrega do texto**: setembro de 2027

---

## Sumário

- [Introdução](#introdução)
- [Motivação](#motivação)
- [Objetivos](#objetivos)
- [Fundamentação Teórica](#fundamentação-teórica)
  - [Sistemas com Vínculos e o Algoritmo de Dirac](#1-sistemas-com-vínculos-e-o-algoritmo-de-dirac)
  - [A Decomposição 3+1 do Espaço-Tempo](#2-a-decomposição-31-do-espaço-tempo)
  - [O Formalismo ADM e os Vínculos da Gravitação](#3-o-formalismo-adm-e-os-vínculos-da-gravitação)
  - [A Equação de Wheeler-DeWitt e o Problema do Tempo](#4-a-equação-de-wheeler-dewitt-e-o-problema-do-tempo)
  - [Folheações Pré-simpléticas e a Escolha do Tempo](#5-folheações-pré-simpléticas-e-a-escolha-do-tempo)
- [Capítulos do TCC](#capítulos-do-tcc)
- [Organização do Projeto](#organização-do-projeto)
- [Situação Atual](#situação-atual)

---

## Introdução

A Mecânica Quântica e a Relatividade Geral tratam o tempo de maneiras diferentes. Na Mecânica Quântica, o tempo é um parâmetro externo: não corresponde a um operador e ordena a evolução do estado pela equação de Schrödinger. Na Relatividade Geral, o tempo faz parte da geometria do espaço-tempo, que é dinâmica, e a coordenada usada para descrevê-lo pode ser trocada sem alterar a física.

A formulação canônica da Relatividade Geral descreve o espaço-tempo como a evolução de uma geometria espacial. Desenvolvida a partir dos trabalhos de Dirac e de Arnowitt, Deser e Misner (ADM), ela põe a teoria na forma hamiltoniana, que é o ponto de partida da quantização canônica. Para seções espaciais fechadas, a hamiltoniana obtida é uma combinação de vínculos e se anula sobre as soluções. Ao impor esses vínculos ao estado quântico, chega-se à **equação de Wheeler-DeWitt**, na qual não aparece um parâmetro de tempo externo.

Este projeto propõe um estudo analítico e teórico da questão que surge daí: **como descrever a evolução em uma teoria quântica da gravitação cuja equação fundamental não contém um tempo externo?** Essa é a questão central do Problema do Tempo. O trabalho deduz a formulação canônica, apresenta o problema na quantização e examina a escolha de variáveis temporais em linguagem geométrica.

## Motivação

Nas teorias quânticas usuais, um tempo definido de antemão permite dizer o que é um estado inicial, o que significa conservar probabilidade e em que ordem as medidas acontecem. Quando a própria geometria do espaço-tempo é quantizada, essa estrutura deixa de estar disponível desde o início. O Problema do Tempo é, por isso, uma dificuldade conceitual com consequências técnicas: afeta a definição do produto interno, dos observáveis e da evolução.

A origem do problema já está na teoria clássica. A Relatividade Geral é invariante por difeomorfismos e nenhuma folheação do espaço-tempo em fatias espaciais é privilegiada. Na forma hamiltoniana, essa liberdade aparece como vínculos, e a evolução de uma fatia para a seguinte é gerada por eles. Entender com cuidado a estrutura clássica é, portanto, uma condição para entender o que acontece na quantização.

Há diferentes propostas para recuperar uma noção de tempo. Algumas escolhem uma variável temporal antes de quantizar, outras a procuram depois da quantização, e outras ainda formulam a teoria sem um tempo fundamental. Nenhuma delas é aceita como solução geral. A geometria dos espaços pré-simpléticos oferece uma linguagem comum para examinar a primeira dessas estratégias, porque separa duas coisas que costumam se confundir: a dinâmica, que é dada pela teoria, e a variável temporal, que é uma escolha. É essa separação que motiva a parte final do projeto.

## Objetivos

**Objetivo geral:** apresentar a dedução matemática da formulação canônica da Relatividade Geral e a sua quantização, com ênfase na equação de Wheeler-DeWitt e no Problema do Tempo, e examinar a escolha de variáveis temporais por meio de folheações em espaços pré-simpléticos.

**Objetivos específicos:**

1. Estudar a mecânica dos sistemas com vínculos e o algoritmo de Dirac, incluindo a classificação dos vínculos em primeira e segunda classe.
2. Deduzir a decomposição 3+1 do espaço-tempo e escrever a ação de Einstein-Hilbert em termos da 3-métrica, do lapso, do deslocamento e da curvatura extrínseca.
3. Obter a hamiltoniana ADM e os vínculos hamiltoniano e de difeomorfismo, e interpretar a condição $H \approx 0$ para seções espaciais fechadas.
4. Formular a equação de Wheeler-DeWitt a partir da quantização canônica e discutir como ela leva ao Problema do Tempo.
5. Descrever a superfície de vínculo como um espaço pré-simplético e analisar a escolha de variáveis temporais a partir da sua folheação característica.
6. Revisar criticamente a literatura sobre o tema, distinguindo resultados estabelecidos de propostas ainda em discussão.

## Fundamentação Teórica

As convenções de sinal e a notação estão em [GLOSSARIO.md](GLOSSARIO.md). As obras citadas estão em [Referências Bibliográficas](Referências%20Bibliográficas/README.md).

### 1. Sistemas com Vínculos e o Algoritmo de Dirac

A passagem da lagrangiana para a hamiltoniana exige escrever as velocidades em termos dos momentos. Quando a matriz hessiana da lagrangiana em relação às velocidades é singular, isso não é possível para todas elas, e surgem relações entre as variáveis canônicas, os **vínculos primários**:

$$\phi_m(q, p) \approx 0$$

O símbolo $\approx$ indica uma igualdade fraca, que só pode ser usada depois de calculados os parênteses de Poisson. O algoritmo de Dirac exige que os vínculos sejam preservados na evolução gerada pela **hamiltoniana total**:

$$H_T = H_c + \lambda^m \phi_m, \qquad \dot\phi_m = \lbrace \phi_m, H_T \rbrace \approx 0$$

Essa exigência pode fixar multiplicadores $\lambda^m$ ou gerar novos vínculos, os **secundários**. Ao final, os vínculos se dividem em dois tipos. Os de primeira classe têm parênteses de Poisson fracamente nulos com todos os outros e estão associados à liberdade de calibre. Os demais são de segunda classe (Dirac, 1950, 1964; Henneaux e Teitelboim, 1992).

### 2. A Decomposição 3+1 do Espaço-Tempo

Para escrever a Relatividade Geral em forma hamiltoniana, o espaço-tempo é dividido em fatias espaciais $\Sigma_t$, com 3-métrica $h_{ij}$. O lapso $N$ mede o tempo próprio entre fatias vizinhas ao longo da normal, e o deslocamento $N^i$ indica como as coordenadas espaciais se movem em relação a ela:

$$ds^2 = -N^2 dt^2 + h_{ij}\left(dx^i + N^i dt\right)\left(dx^j + N^j dt\right)$$

A curvatura extrínseca descreve como cada fatia se curva dentro do espaço-tempo e contém a velocidade da 3-métrica:

$$K_{ij} = \frac{1}{2N}\left(\dot h_{ij} - D_i N_j - D_j N_i\right)$$

Com a equação de Gauss-Codazzi e o cancelamento dos termos de bordo, a ação de Einstein-Hilbert assume a forma ADM, em que ${}^{(3)}R$ é a curvatura escalar da fatia:

$$S_{ADM} = \frac{1}{16\pi G}\int dt\, d^3x\, N\sqrt{h}\left(K_{ij}K^{ij} - K^2 + {}^{(3)}R\right)$$

### 3. O Formalismo ADM e os Vínculos da Gravitação

O momento conjugado à 3-métrica é

$$\pi^{ij} = \frac{\sqrt{h}}{16\pi G}\left(K^{ij} - h^{ij}K\right)$$

O lapso e o deslocamento não têm velocidades na ação. Os seus momentos são os vínculos primários da teoria, e a preservação desses vínculos leva aos secundários: o **vínculo hamiltoniano** e o **vínculo de difeomorfismo**,

$$\mathcal{H} = 16\pi G\, G_{ijkl}\,\pi^{ij}\pi^{kl} - \frac{\sqrt{h}}{16\pi G}\,{}^{(3)}R \approx 0, \qquad \mathcal{H}_i = -2h_{ik}D_j\pi^{jk} \approx 0$$

em que $G_{ijkl}$ é a supermétrica de DeWitt:

$$G_{ijkl} = \frac{1}{2\sqrt{h}}\left(h_{ik}h_{jl} + h_{il}h_{jk} - h_{ij}h_{kl}\right)$$

Para $\Sigma$ fechada, a hamiltoniana é uma combinação desses vínculos:

$$H = \int_\Sigma d^3x\left(N\mathcal{H} + N^i\mathcal{H}_i\right) \approx 0$$

Isso não quer dizer que nada evolui. Quer dizer que a evolução entre fatias é gerada pelos próprios vínculos e que o lapso, que é arbitrário, apenas determina qual folheação da mesma solução é usada. Se $\Sigma$ for assintoticamente plana, é preciso acrescentar um termo de superfície ligado à energia ADM, e a hamiltoniana em geral deixa de se anular (Regge e Teitelboim, 1974).

### 4. A Equação de Wheeler-DeWitt e o Problema do Tempo

Na quantização canônica à maneira de Dirac, a 3-métrica e o seu momento tornam-se operadores que atuam sobre um funcional de onda $\Psi[h_{ij}]$, com

$$\hat\pi^{ij} = -i\hbar\frac{\delta}{\delta h_{ij}}$$

e os vínculos passam a ser condições sobre o estado. O vínculo de difeomorfismo exige que $\Psi$ não mude sob difeomorfismos espaciais ligados à identidade. O vínculo hamiltoniano dá a equação de Wheeler-DeWitt (DeWitt, 1967):

$$\left(-16\pi G\hbar^2\, G_{ijkl}\frac{\delta^2}{\delta h_{ij}\,\delta h_{kl}} - \frac{\sqrt{h}}{16\pi G}\,{}^{(3)}R\right)\Psi[h_{ij}] = 0$$

A expressão é formal: falta escolher a ordenação dos operadores e dar sentido ao produto de duas derivadas funcionais no mesmo ponto. Mesmo assim, ela mostra a dificuldade central. Na equação de Schrödinger, a hamiltoniana gera a evolução em um tempo $t$ dado de fora. Aqui, o estado físico é anulado pelos vínculos e nenhum $t$ aparece. O Problema do Tempo reúne várias questões ligadas a esse fato:

1. **Escolha do tempo:** que variável, se alguma, pode fazer o papel de tempo, e se escolhas diferentes levam à mesma teoria quântica.
2. **Produto interno:** a supermétrica tem assinatura $(-,+,+,+,+,+)$ em cada ponto, o que aproxima a equação de uma equação de Klein-Gordon e dificulta a definição de probabilidades positivas.
3. **Observáveis:** se um observável deve comutar com todos os vínculos, ele não muda ao longo da evolução, e é preciso explicar de onde vem a mudança que observamos.

### 5. Folheações Pré-simpléticas e a Escolha do Tempo

O espaço de fase tem uma forma simplética $\Omega$, que é fechada e não degenerada. A sua restrição $\omega$ à superfície de vínculo $\mathcal{C}$ continua fechada, mas pode ser degenerada. Quando o posto é constante, $(\mathcal{C}, \omega)$ é um **espaço pré-simplético**, e as direções degeneradas formam o núcleo

$$\ker\omega = \left\lbrace X \in T\mathcal{C} \;:\; \iota_X\omega = 0 \right\rbrace$$

Como $d\omega = 0$, esse núcleo é integrável, e as suas folhas formam a **folheação característica** de $\mathcal{C}$. Se todos os vínculos são de primeira classe, as folhas são as órbitas geradas por eles.

A partícula relativística mostra a ideia em um caso simples. O vínculo $p_\mu p^\mu + m^2 \approx 0$ define a superfície $\mathcal{C}$, e as folhas são curvas que, projetadas no espaço-tempo, dão as linhas de mundo. A dinâmica está na folheação, sem que se tenha escolhido um tempo. Escolher uma variável temporal é escolher uma função $T$ em $\mathcal{C}$ cujas superfícies de nível cortem cada folha uma única vez. Quando isso é possível, ao menos localmente, existem coordenadas em que

$$\omega = dp_a \wedge dq^a - dH_T^{\mathrm{red}} \wedge dT$$

e a condição $\iota_X\omega = 0$ reproduz as equações de Hamilton no tempo $T$, com hamiltoniana reduzida $H_T^{\mathrm{red}}$. Outra escolha de $T$ leva, em geral, a outra hamiltoniana para a mesma folheação.

Na Relatividade Geral, a situação é mais delicada. O espaço de fase tem dimensão infinita, há um vínculo hamiltoniano em cada ponto de $\Sigma$ e uma função $T$ adequada pode não existir globalmente. Um candidato conhecido é o tempo de York, proporcional ao traço $K$ da curvatura extrínseca (York, 1972). O projeto usa essa linguagem para examinar o que uma escolha de tempo supõe e até onde ela vale, sem pressupor que ela resolva o problema.

---

## Capítulos do TCC

1. Introdução
2. Formalismo Matemático (com sistemas com vínculos e o algoritmo de Dirac)
3. Formalismo Canônico da Relatividade Geral
4. Formalismo ADM
5. Equação de DeWitt e o Problema do Tempo
6. Folheações de Espaços Pré-simpléticos e Escolha de Variáveis Temporais
7. Conclusão

## Organização do Projeto

| Local | Conteúdo |
|---|---|
| [CRONOGRAMA.md](CRONOGRAMA.md) | Etapas, datas e pendências |
| [GLOSSARIO.md](GLOSSARIO.md) | Termos, notação e convenções de sinal |
| [AGENTS.md](AGENTS.md) | Regras comuns às IAs e instruções do Codex, o revisor |
| [CLAUDE.md](CLAUDE.md) | Instruções do Claude, o tutor |
| `.claude/skills` e `.agents/skills` | Skills do Claude e do Codex, nessa ordem |
| [Workspace](Workspace/README.md) | O trabalho de cada etapa |
| [Versões](Versões/README.md) | Versões do texto, revisões e registro do uso de IA |
| [Referências Bibliográficas](Referências%20Bibliográficas/README.md) | Arquivo `.bib`, artigos, livros e fichas |
| [Estudo](Estudo/README.md) | Fotos e notas do caderno físico |
| [Apoio](Apoio/README.md) | Artigo que serve de apoio aos capítulos 2 a 4 |

## Situação Atual

Etapa em andamento: [ 1 ] - Preparação.
