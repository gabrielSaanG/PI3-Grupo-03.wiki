<html>
<body>
<!--StartFragment--><h1>1. Contexto</h1>
<p>A Inteligência Artificial aplicada ao ramo médico vem sendo visualizada como o próximo grande avanço da tecnologia para a detecção precoce de doenças. Apesar do otimismo de profissionais da área, destacam-se dilemas complexos como autoria científica, direito de patente, integridade acadêmica, entre outros.</p>
<p>Um dos pontos levados em consideração é a possível incompreensibilidade da lógica interna de algoritmos, que ameaça a explicabilidade e a reprodutibilidade de estudos científicos.</p>
<p>Relacionando-se com o diagnóstico precoce do câncer, tem-se como grande benefício a detecção precoce de tipos de tumores que, caso não diagnosticados, podem aumentar consideravelmente o risco de vida. Atualmente, as principais abordagens médicas incluem:</p>
<ul>
<li>Triagem de pacientes assintomáticos que apresentam risco</li>
<li>Investigação rápida e adequada daqueles que apresentam sintomas</li>
</ul>
<p>O câncer de pulmão, se diagnosticado precocemente, é uma prioridade fundamental da Organização Mundial da Saúde, apesar de representar um grande desafio.</p>
<p>Atualmente, as taxas estimadas de sobrevida do câncer de pulmão são:</p>
<ul>
<li><strong>Estágio I:</strong> variam de 70 a 90%; no entanto, a taxa de diagnósticos neste estágio é de 19% para mulheres e 13,8% para homens.</li>
</ul>
<p>O vigente trabalho busca trazer mais visibilidade para os modelos de Inteligência Artificial que identificam nódulos em imagens pulmonares de Tomografia Computadorizada, através de Visão Computacional. Para que este objetivo seja concluído, apresenta-se o uso de mapas de calor que acompanham as camadas das redes neurais para evidenciar, nas imagens, os pontos de interesse destacados.</p>
<h1>2. O que já existe</h1>
<p>Nesta seção, foram reunidas as principais abordagens que a literatura já utiliza para identificar nódulos pulmonares em imagens de tomografia computadorizada (TC) com Inteligência Artificial. Para isso, foram analisados 3 artigos científicos publicados em revistas da área, todos avaliados em bases públicas de imagens (LIDC-IDRI e LUNA16).</p>

Aspecto | Artigo 1 — Gruetzemacher (2018) | Artigo 2 — Xie (2019) | Artigo 3 — Agnes e Anitha (2022)
-- | -- | -- | --
Tarefa | Detectar (localizar) nódulos | Detectar (localizar) nódulos | Segmentar (desenhar o contorno)
Arquitetura | 2 redes CNN 3D em sequência | CNN 2D (Faster R-CNN) + boosting | U-Net 3D multiescala
Base de dados | LIDC-IDRI / LUNA16 | LUNA16 | LIDC-IDRI
Resultado principal | 89,29% de detecção; 1,79 FP/exame | 86,42% de sensibilidade | Dice médio de 0,83 ± 0,05
Vantagem principal | Aproveita o contexto 3D; código aberto | Mais leve e rápido; robusto à espessura de corte | Contorno preciso e totalmente automático
Limitação principal | Muitos falsos positivos; testado só em dataset público | Sensibilidade menor que métodos 3D; validado só no LUNA16 | Custo alto de memória; não classifica malignidade


<p>Vendo os três juntos, é possível perceber um padrão na área: a maioria dos sistemas utiliza o formato de duas etapas (primeiro encontrando candidatos e depois filtrando os falsos positivos), trabalha com redes neurais convolucionais (2D, 3D ou U-Net) e é validada nos datasets públicos LIDC-IDRI e LUNA16.</p>
<p>As limitações que aparecem em quase todos são semelhantes:</p>
<ul>
<li>O modelo geralmente apresenta melhor desempenho no dataset em que foi treinado</li>
<li>Existe falta de generalização para dados de outros hospitais</li>
<li>As redes 3D são pesadas computacionalmente</li>
<li>Os modelos não explicam como chegaram à decisão</li>
</ul>
<p>Esses são justamente os pontos que serão explorados nas seções de gap e pergunta de pesquisa.</p>
<h2>Referências dos artigos</h2>
<ul>
<li>Artigo 1 — Gruetzemacher (2018): <a href="https://doi.org/10.1093/jamia/ocy098">https://doi.org/10.1093/jamia/ocy098</a></li>
<li>Artigo 2 — Xie (2019): <a href="https://doi.org/10.1016/j.patcog.2018.07.031">https://doi.org/10.1016/j.patcog.2018.07.031</a></li>
<li>Artigo 3 — Agnes e Anitha (2022): <a href="https://doi.org/10.1117/1.JMI.9.5.052402">https://doi.org/10.1117/1.JMI.9.5.052402</a></li>
</ul>
<h1>3. GAP</h1>
<p>Os estudos NLST e NELSON demonstraram que o rastreamento do câncer de pulmão por tomografia computadorizada de baixa dose pode reduzir a mortalidade, estabelecendo evidências importantes sobre a eficácia do rastreamento (NATIONAL LUNG SCREENING TRIAL RESEARCH TEAM, 2011; DE KONING et al., 2020).</p>
<p>Apesar desses resultados, permanecem lacunas importantes relacionadas à aplicação do rastreamento em condições reais. Entre elas estão:</p>
<ul>
<li>A validade dos resultados em populações mais diversas e em sistemas de saúde distintos</li>
<li>A definição da população que mais se beneficia do rastreamento</li>
<li>A periodicidade e duração ideais dos exames</li>
<li>O controle do sobrediagnóstico</li>
</ul>
<p>Além disso, ainda existe incerteza sobre como identificar de forma mais precisa quais lesões apresentam risco real de progressão e quais são indolentes. Nesse contexto, estratégias baseadas em análise automatizada de imagens e inteligência artificial podem representar uma oportunidade para auxiliar na caracterização e avaliação dos nódulos pulmonares.</p>
<p>Assim, o principal gap está em aprimorar a capacidade de diferenciar lesões clinicamente relevantes de lesões indolentes, reduzindo possíveis danos do rastreamento e tornando sua aplicação mais eficiente e precisa.</p>
<h1>4. Pergunta de Pesquisa</h1>
<h2>S — Specific (Específica)</h2>
<p>Delimita o problema para modelos de Inteligência Artificial aplicados à detecção de nódulos pulmonares em imagens de TC e para o uso de mapas de calor como método de explicabilidade.</p>
<h2>M — Measurable (Mensurável)</h2>
<p>Permite avaliar o desempenho do modelo de detecção e verificar se as regiões destacadas pelos mapas de calor correspondem às regiões relevantes para a identificação dos nódulos.</p>
<h2>A — Achievable (Atingível)</h2>
<p>Pode ser investigada utilizando modelos de visão computacional e bases públicas de imagens de TC disponíveis para pesquisa.</p>
<h2>R — Relevant (Relevante)</h2>
<p>Aborda diretamente a limitação identificada nos trabalhos analisados, relacionada à dificuldade de interpretar as decisões dos modelos de Inteligência Artificial.</p>
<h2>T — Time-bound (Temporal)</h2>
<p>A investigação será delimitada ao período de desenvolvimento e avaliação estabelecido para o projeto.</p>
<h2>Pergunta de pesquisa final</h2>
<p>Em que medida a utilização de mapas de calor em modelos de Inteligência Artificial para detecção de nódulos pulmonares em imagens de Tomografia Computadorizada pode aumentar a interpretabilidade das decisões do modelo sem comprometer seu desempenho de detecção?</p>
<h1>5. Métrica de Sucesso</h1>
<p>Para avaliar o desempenho do modelo de Inteligência Artificial na detecção de câncer de pulmão, serão utilizadas três métricas principais: <strong>Recall</strong>, <strong>F1-score</strong> e <strong>AUC-ROC</strong>.</p>
<ul>
<li>O <strong>Recall</strong> será a principal métrica, pois mede a capacidade do modelo de identificar corretamente os casos positivos e, consequentemente, reduzir a ocorrência de falsos negativos, aspecto especialmente importante em aplicações médicas.</li>
<li>O <strong>F1-score</strong> será utilizado como complemento ao Recall, avaliando o equilíbrio entre Precisão e Sensibilidade e permitindo verificar se uma alta capacidade de detecção não está sendo obtida às custas de um número excessivo de falsos positivos.</li>
<li>A <strong>AUC-ROC</strong> será utilizada para avaliar a capacidade geral do modelo de diferenciar as classes em diferentes limiares de decisão.</li>
</ul>
<p>Assim, o sucesso será avaliado considerando principalmente a capacidade de identificar corretamente os casos positivos, mantendo um equilíbrio adequado entre sensibilidade e precisão e apresentando boa capacidade de discriminação entre as classes.</p>
<!-- notionvc: abe74bcc-b339-4131-b3b1-9fa7784a7be9 --><!--EndFragment-->
</body>
</html>