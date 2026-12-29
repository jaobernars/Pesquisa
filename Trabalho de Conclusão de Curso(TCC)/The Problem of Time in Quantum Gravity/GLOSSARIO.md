# Glossário e notação

As convenções vêm do artigo em `Apoio/artigo.tex` e valem para o TCC inteiro. Os termos marcados com * ainda não aparecem no artigo e devem ser confirmados no estudo dos capítulos 5 e 6.

## Convenções

| Item | Convenção |
|---|---|
| Assinatura | $(-,+,+,+)$ |
| Índices | Gregos de 0 a 3 e latinos de 1 a 3. Na mecânica com vínculos, $i, j, k$ numeram as coordenadas generalizadas |
| Riemann | $`R^\rho{}_{\sigma\mu\nu} = \partial_\mu\Gamma^\rho{}_{\nu\sigma} - \partial_\nu\Gamma^\rho{}_{\mu\sigma} + \Gamma^\rho{}_{\mu\lambda}\Gamma^\lambda{}_{\nu\sigma} - \Gamma^\rho{}_{\nu\lambda}\Gamma^\lambda{}_{\mu\sigma}`$ |
| Ricci | $R_{\mu\nu} = R^\lambda{}_{\mu\lambda\nu}$ |
| Curvatura extrínseca | Sinal de Wald, oposto ao de Misner, Thorne e Wheeler: $`K_{ij} = \frac{1}{2}\mathcal{L}_n h_{ij}`$ |
| Momento conjugado | $\pi^{ij} = \frac{\sqrt h}{16\pi G}(K^{ij} - h^{ij}K)$ |
| Parêntese de Poisson | $\lbrace h_{ij}(\mathbf{x}), \pi^{kl}(\mathbf{y})\rbrace = \delta^{(k}_i\delta^{l)}_j \delta^3(\mathbf{x} - \mathbf{y})$ |
| Unidades | $c = 1$ na gravitação, com $G$ explícito. SI no eletromagnetismo |
| Seção espacial | $\Sigma$ fechada, isto é, compacta e sem bordo, salvo indicação contrária |

## Símbolos

| Símbolo | Significado |
|---|---|
| $h_{ij}$, $h$ | 3-métrica e seu determinante |
| $\pi^{ij}$, $\pi$ | Momento conjugado à 3-métrica e seu traço |
| $K_{ij}$, $K$ | Curvatura extrínseca e seu traço |
| $N$, $N^i$ | Lapso e deslocamento |
| $n^\mu$ | Normal unitária às fatias, orientada para o futuro |
| $D_i$ | Derivada covariante de Levi-Civita de $h_{ij}$ |
| $\mathcal{H}$, $\mathcal{H}_i$ | Vínculo hamiltoniano e vínculo de difeomorfismo |
| $G_{ijkl}$ | Supermétrica de DeWitt |
| $\approx$ | Igualdade fraca, válida sobre a superfície de vínculo |
| $\mathcal{L}$ | Derivada de Lie, quando o índice é um campo vetorial. Densidade lagrangiana nos demais casos |

## Termos

| Português | Inglês | Significado |
|---|---|---|
| Vínculo | *constraint* | Relação entre variáveis canônicas que restringe o espaço de fase |
| Vínculo primário | *primary constraint* | Vínculo que surge da definição dos momentos |
| Vínculo secundário | *secondary constraint* | Vínculo que surge ao exigir que outro seja preservado na evolução |
| Vínculo de primeira classe | *first-class constraint* | Tem parêntese de Poisson fracamente nulo com todos os vínculos |
| Vínculo de segunda classe | *second-class constraint* | Tem parêntese de Poisson não nulo com algum vínculo |
| Igualdade fraca | *weak equality* | Igualdade imposta só depois de calcular os parênteses de Poisson |
| Superfície de vínculo | *constraint surface* | Região do espaço de fase em que todos os vínculos valem |
| Hamiltoniana total | *total Hamiltonian* | Hamiltoniana canônica somada aos vínculos primários com multiplicadores |
| Folheação | *foliation* | Divisão de uma variedade em subvariedades disjuntas, as folhas |
| Lapso | *lapse* | Tempo próprio entre fatias vizinhas, por unidade de $t$, ao longo da normal |
| Deslocamento | *shift* | Afastamento das coordenadas espaciais em relação à normal entre fatias |
| Curvatura extrínseca | *extrinsic curvature* | Como a fatia se curva dentro do espaço-tempo |
| Equação de Wheeler-DeWitt | *Wheeler-DeWitt equation* | Vínculo hamiltoniano imposto ao estado quântico |
| Problema do tempo | *problem of time* | Dificuldade de descrever a evolução quando não há parâmetro de tempo externo |
| Superespaço * | *superspace* | Espaço das 3-métricas, identificadas as que diferem por um difeomorfismo |
| Forma pré-simplética * | *presymplectic form* | 2-forma fechada que pode ser degenerada, em geral com posto constante |
| Folheação característica * | *characteristic foliation* | Folheação cujas folhas são tangentes ao núcleo da forma pré-simplética |
