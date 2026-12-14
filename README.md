# Cuped Explicado: Experimento A/B com Redes Sociais, Cluster Randomization e CUPED

## 1. Objetivo

<p align="justify">Este experimento simula um ambiente de experimentação A/B no qual os usuários estão conectados por uma rede social. O objetivo é avaliar como a interferência entre usuários (spillover) pode afetar a estimativa do efeito de um tratamento e comparar diferentes estratégias de randomização e redução de variância. São analisadas três abordagens: randomização individual convencional (A/B ingênuo), randomização por clusters (Cluster Randomization) e randomização por clusters combinada com CUPED (Controlled-experiment Using Pre-Experiment Data).</p>

<p align="justify">A simulação também estima a quantidade de clusters e o tempo necessários para alcançar um poder estatístico de 80%, utilizando nível de significância de 5%. Por fim, uma simulação Monte Carlo com 300 reatribuições avalia o comportamento dos p-valores e o poder empírico dos desenhos por clusters.</p>

## 2. Configuração da Simulação

<p align="justify">A rede social é construída com o modelo Stochastic Block Model, por meio da biblioteca NetworkX. São simulados 10.000 usuários distribuídos inicialmente em 30 comunidades, com maior probabilidade de conexão entre usuários da mesma comunidade do que entre usuários de comunidades diferentes. Em seguida, as comunidades são identificadas pelo algoritmo Louvain, que fornece os clusters utilizados na randomização.</p>

| Parâmetro | Valor |
|---|---:|
| Semente aleatória | 42 |
| Número de usuários | 10.000 |
| Número inicial de comunidades | 30 |
| Probabilidade de conexão dentro da comunidade (`P_IN`) | 0,05 |
| Probabilidade de conexão entre comunidades (`P_OUT`) | 0,002 |
| Efeito verdadeiro do tratamento | 5,00 |
| Efeito de spillover | 3,00 |
| Capacidade diária de randomização | 15 clusters |
| Nível de significância (`alpha`) | 0,05 |
| Poder estatístico desejado | 0,80 |
| Referência de duração do A/B ingênuo | 7 dias |
| Simulações Monte Carlo | 300 |

<p align="justify">A rede gerada contém 10.000 nós, 180.068 arestas e 30 clusters identificados. Cada nó representa um usuário e cada aresta representa uma conexão entre dois usuários. Essa estrutura permite simular a possibilidade de que o tratamento recebido por um usuário influencie também os resultados de seus amigos.</p>

## 3. Metodologia Experimental

### 3.1. A/B Ingênuo — Randomização Individual

<p align="justify">No primeiro desenho, cada usuário é alocado individualmente ao grupo de tratamento ou controle, com probabilidade de 50%. O resultado observado considera o efeito direto do tratamento, definido como 5,00, e também o efeito de spillover, definido como 3,00, ponderado pela proporção de amigos tratados de cada usuário.</p>

<p align="justify">Esse desenho representa uma situação na qual a hipótese de ausência de interferência entre unidades experimentais (SUTVA) é violada. Um usuário do grupo de controle pode ser influenciado por amigos que receberam o tratamento. Consequentemente, a diferença entre os grupos pode deixar de representar exclusivamente o efeito direto da intervenção.</p>

### 3.2. Cluster Randomization

<p align="justify">No segundo desenho, a unidade de randomização deixa de ser o usuário individual e passa a ser o cluster. Todos os usuários pertencentes a um mesmo cluster recebem a mesma atribuição: tratamento ou controle. Essa estratégia busca reduzir a contaminação entre grupos causada pelas conexões sociais, pois usuários mais próximos na rede tendem a permanecer na mesma condição experimental.</p>

<p align="justify">Na implementação deste notebook, o resultado desse desenho considera o efeito direto do tratamento, sem adicionar explicitamente o termo de spillover à variável de resposta. A estratégia é comparada ao A/B individual para avaliar a diferença entre os desenhos experimentais.</p>

### 3.3. Cluster Randomization + CUPED

<p align="justify">O terceiro desenho combina a randomização por clusters com o método CUPED. A técnica utiliza uma variável anterior ao experimento (`x_pre`) como covariável para explicar parte da variação dos resultados. O parâmetro de ajuste, representado por theta, é estimado a partir dos dados do grupo de controle, evitando utilizar diretamente os resultados do grupo tratado para essa estimação.</p>

<p align="justify">O resultado ajustado é calculado pela expressão:</p>

$$Y_{CUPED} = Y - \theta(X_{pre} - \bar{X}_{pre})$$

<p align="justify">Em que `Y` representa o resultado observado, `X_pre` é a métrica anterior ao experimento, `X̄_pre` é a média dessa covariável e `theta` representa o coeficiente de ajuste calculado pela razão entre a covariância de `Y` e `X_pre` e a variância de `X_pre`, considerando o grupo de controle.</p>

<p align="justify">O ajuste procura remover da variável de resposta a parcela de variação explicada pelo comportamento anterior dos usuários. Com isso, a comparação entre tratamento e controle pode apresentar menor variância, aumentando a precisão estatística sem exigir necessariamente mais observações.</p>

## 4. Resultados de Efeito, Variância e Spillover

A execução produziu os seguintes resultados:

| Desenho experimental | Efeito estimado | Variância de Y | Correlação com spillover | Redução de variância vs. Cluster |
|---|---:|---:|---:|---:|
| A/B Ingênuo (Usuário) | 5,238 | 362,77 | 0,0182 | 0,2% |
| Cluster Randomization | 5,592 | 363,42 | 0,1399 | 0,0% |
| Cluster + CUPED | 5,436 | 107,81 | 0,2501 | 70,3% |

<p align="justify">O efeito verdadeiro definido na simulação foi de 5,00. Os três desenhos produziram estimativas relativamente próximas desse valor: 5,238 no A/B ingênuo, 5,592 na randomização por clusters e 5,436 na combinação de clusters com CUPED. Portanto, nesta execução, os três resultados ficaram acima do efeito verdadeiro, embora com diferenças de magnitude.</p>

<p align="justify">O A/B ingênuo apresentou efeito estimado de 5,238. Entretanto, a presença do termo de spillover na variável de resposta significa que a estimativa não deve ser interpretada automaticamente como uma medida isolada do efeito direto. A atribuição individual permite que usuários de condições diferentes interajam, tornando a interpretação causal dependente da estrutura de interferência considerada na simulação.</p>

<p align="justify">A randomização por clusters apresentou efeito estimado de 5,592 e variância de 363,42. O desenho mantém os integrantes de cada cluster na mesma condição experimental, mas a variância observada permaneceu praticamente igual à do A/B ingênuo. Isso mostra que a mudança da unidade de randomização, isoladamente, não produziu redução relevante da variância global de Y nesta execução. A principal motivação desse desenho é lidar com a interferência entre usuários, e não garantir, por si só, uma redução da variância.</p>

<p align="justify">O resultado mais expressivo foi obtido com Cluster + CUPED. A variância caiu de 363,42 para 107,81, correspondendo a uma redução de aproximadamente 70,3% em relação ao desenho Cluster Randomization. O parâmetro estimado para o ajuste foi theta = 0,7924. A redução indica que a métrica pré-experimento explicou uma parcela importante da variabilidade dos resultados, permitindo uma comparação mais precisa entre os grupos.</p>

<p align="justify">É importante distinguir redução de variância de redução do efeito estimado. O CUPED não aumentou o efeito verdadeiro do tratamento: ele ajustou a variável de resposta para reduzir a dispersão dos resultados. O efeito estimado passou de 5,592 para 5,436, permanecendo próximo do valor verdadeiro de 5,00. O ganho principal está na precisão estatística, e não em produzir um efeito maior.</p>

## 5. Análise da Distribuição dos Resultados

<p align="justify">A primeira figura compara as distribuições de Y antes e depois do ajuste CUPED. A distribuição do resultado ajustado deve apresentar menor dispersão, coerentemente com a redução da variância observada na tabela. Essa visualização permite avaliar como a covariável pré-experimento contribui para concentrar os resultados em torno de sua região central.</p>

![Distribuição de Y: Cluster versus Cluster + CUPED](fig1.png)

**Figura 1 — Distribuição de Y antes e depois do CUPED**

<p align="justify">A comparação visual deve ser interpretada em conjunto com as variâncias calculadas: 363,42 para Cluster Randomization e 107,81 para Cluster + CUPED. A diferença confirma quantitativamente que o ajuste reduziu a dispersão dos resultados nesta simulação.</p>

## 6. Análise de Poder Estatístico e Duração

<p align="justify">A análise de poder utiliza nível de significância de 5%, poder desejado de 80% e efeito de referência igual a 5,00. Para os desenhos por clusters, o cálculo considera o desvio-padrão das médias agregadas por cluster e estima o número total de clusters necessário para detectar o efeito definido.</p>

| Desenho | Desvio-padrão entre clusters | Clusters necessários | Duração estimada |
|---|---:|---:|---:|
| A/B Ingênuo (referência) | — | — | 7,0 dias |
| Cluster sem CUPED | 2,98 | 12 | 0,8 dia |
| Cluster + CUPED | 2,80 | 10 | 0,7 dia |

<p align="justify">O A/B ingênuo foi utilizado como referência de duração fixa de 7 dias, definida diretamente no código. Portanto, esse valor não foi calculado pelo mesmo procedimento estatístico aplicado aos desenhos por clusters. Para estes últimos, o cálculo indicou a necessidade de 12 clusters sem CUPED e 10 clusters com CUPED.</p>

<p align="justify">Considerando a capacidade de alocação de 15 clusters por dia, a duração estimada foi de 0,8 dia para Cluster sem CUPED e 0,7 dia para Cluster + CUPED. A combinação com CUPED reduziu a necessidade estimada de 12 para 10 clusters, uma diminuição de aproximadamente 16,7% no número de clusters requerido. Em termos de duração estimada, a diferença foi de 0,1 dia.</p>

<p align="justify">A segunda figura apresenta a comparação entre as durações estimadas. O resultado evidencia a diferença entre a referência fixa de 7 dias do A/B ingênuo e as estimativas obtidas pela análise de poder para os desenhos por clusters.</p>

![Dias necessários por desenho experimental](fig2.png)

**Figura 2 — Estimativa de duração dos experimentos**

<p align="justify">Os valores inferiores a um dia devem ser entendidos como estimativas matemáticas baseadas na capacidade diária configurada, e não como garantia de que um experimento real possa ser concluído nesse intervalo. Na prática, também devem ser considerados o tempo de exposição ao tratamento, ciclos de comportamento dos usuários, coleta de dados, dependências operacionais e quantidade efetiva de unidades independentes.</p>

## 7. Simulação Monte Carlo e Poder Empírico

<p align="justify">A etapa Monte Carlo executa 300 reatribuições aleatórias dos clusters entre tratamento e controle. Em cada repetição, são calculados os p-valores para Cluster puro e Cluster + CUPED. O nível de significância utilizado é 0,05; assim, uma repetição é considerada estatisticamente significativa quando seu p-valor é inferior a esse limite.</p>

Os resultados foram:

| Desenho | Poder empírico |
|---|---:|
| Cluster puro | 1,000 (100%) |
| Cluster + CUPED | 1,000 (100%) |

<p align="justify">Ambos os desenhos apresentaram poder empírico de 100% nas 300 reatribuições simuladas. Isso significa que todas as repetições produziram p-valores inferiores a 0,05. Nesse cenário, os dois desenhos detectaram o efeito definido na simulação em todas as reatribuições realizadas.</p>

<p align="justify">O resultado não demonstra que os dois métodos tenham desempenho idêntico em qualquer experimento. Ele indica que, nas condições específicas desta simulação, ambos já apresentaram poder empírico máximo. Como o efeito simulado é expressivo em relação à dispersão das médias dos clusters e há 30 clusters disponíveis, o experimento pode estar em uma situação na qual a detecção do efeito é relativamente fácil. Nesse contexto, a redução de variância do CUPED aparece principalmente na diminuição da variância e da quantidade estimada de clusters necessários, e não em um aumento observável do poder empírico, que já atingiu 100% nos dois casos.</p>

<p align="justify">A terceira figura apresenta a distribuição dos valores de -log10(p-valor). A linha vertical representa o nível de significância de 5%, convertido para a escala logarítmica. Valores posicionados à direita dessa linha correspondem a p-valores inferiores a 0,05 e, portanto, a resultados estatisticamente significativos.</p>

![Distribuição de -log10 dos p-valores](fig3.png)

**Figura 3 — Distribuição dos p-valores em escala logarítmica**

<p align="justify">A interpretação da simulação Monte Carlo deve considerar uma particularidade da implementação: as reatribuições reutilizam os resultados-base simulados, adicionando o efeito do tratamento a cada nova atribuição. Portanto, o poder empírico apresentado descreve o comportamento desse procedimento de reatribuição sobre os dados construídos, não uma validação universal do poder do método em diferentes populações, tamanhos de efeito ou estruturas de rede.</p>

## 8. Considerações e Limitações

<p align="justify">Os resultados mostram que a randomização por clusters é uma estratégia adequada quando existe risco de interferência entre usuários conectados. Ao atribuir a mesma condição experimental aos integrantes de um cluster, o desenho procura reduzir a contaminação entre tratamento e controle. Entretanto, a formação de clusters não elimina necessariamente toda a interferência: conexões entre clusters ainda podem existir, e a efetividade da estratégia depende da qualidade da segmentação da rede.</p>

<p align="justify">O CUPED apresentou o maior ganho quantitativo de precisão nesta execução, reduzindo a variância de 363,42 para 107,81, ou aproximadamente 70,3%. Esse resultado mostra a utilidade de incorporar informações anteriores ao experimento quando elas apresentam relação com a métrica de interesse. A redução da variância pode diminuir a quantidade de unidades experimentais necessária para detectar um efeito e tornar os resultados mais precisos.</p>

<p align="justify">Há limitações importantes na interpretação dos números. Primeiro, o A/B ingênuo utiliza uma referência de duração de 7 dias definida manualmente, enquanto as durações dos desenhos por clusters são calculadas por análise de poder. Segundo, a estimativa de clusters necessários depende das hipóteses do cálculo de poder e da utilização do desvio-padrão das médias agregadas por cluster. Terceiro, a capacidade de 15 clusters por dia é uma premissa operacional da simulação. Por fim, a simulação Monte Carlo mantém a estrutura dos resultados-base e não representa, por si só, todas as fontes de incerteza que poderiam surgir em experimentos reais.</p>

<p align="justify">Também é importante observar que a métrica de correlação com spillover apresentada na tabela é uma correlação descritiva entre a variável de resposta de cada desenho e a proporção de amigos tratados correspondente. Ela não deve ser interpretada isoladamente como uma estimativa causal do efeito de spillover. Além disso, a variável de resposta do desenho Cluster Randomization não adiciona explicitamente o efeito de spillover, diferentemente da variável utilizada no A/B ingênuo.</p>

## 9. Conclusão

<p align="justify">O experimento demonstra a importância de considerar a estrutura de relacionamento entre usuários no planejamento de testes A/B. Quando existe interferência social, a randomização individual pode violar a hipótese de ausência de interferência entre unidades experimentais. A randomização por clusters oferece uma alternativa ao manter usuários do mesmo grupo de relacionamento na mesma condição experimental.</p>

<p align="justify">A combinação de Cluster Randomization com CUPED apresentou o melhor resultado em termos de redução de variância. A variância passou de 363,42 para 107,81, uma redução de 70,3%, enquanto o efeito estimado permaneceu próximo do efeito verdadeiro de 5,00. A análise de poder também indicou uma redução de 12 para 10 clusters necessários e de 0,8 para 0,7 dia na duração matemática estimada.</p>

<p align="justify">Na simulação Monte Carlo, Cluster puro e Cluster + CUPED alcançaram poder empírico de 100%. Como ambos atingiram o limite máximo observado, não foi possível identificar uma vantagem adicional do CUPED em termos de poder empírico nesta configuração. Sua contribuição ficou evidenciada principalmente na redução da variância e da quantidade estimada de clusters necessários.</p>

<p align="justify">Assim, a estratégia combinada de randomização por clusters e CUPED se destaca neste experimento por conciliar o tratamento da interferência social com o aproveitamento de informações pré-experimento para aumentar a precisão estatística. Em aplicações reais, a escolha do desenho deve considerar a estrutura da rede, a existência de conexões entre clusters, a disponibilidade de covariáveis anteriores ao tratamento e as condições operacionais de execução.</p>
