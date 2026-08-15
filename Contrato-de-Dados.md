## Contrato de Dados
### Schema de Entrada
Entrada: Imagens dicom de tomografias (imagens.dcm), pastas com conteúdo e o treinamento pronto do modelo.
Tipo e faixas: Imagens pré processadas por um pipeline com um padrão pré estabelecido, por exemplo 1280x720 em 720p, e os pesos e valores de um modelo já treinado.
### Threshold de confiança
A implementação de IA na saúde exige limiares de confiança (confidence thresholds) rigorosos para garantir a segurança do paciente. Em sistemas de diagnóstico por imagem, a zona de revisão humana obrigatória geralmente situa-se entre 0,70 e 0,90; resultados abaixo de 0,70 são classificados como inconclusivos, enquanto apenas valores acima de 0,95 permitem automações de triagem ou priorização crítica  .

O rigor elevado no setor de saúde fundamenta-se na assimetria de custos do erro: um falso negativo pode impedir o tratamento de uma patologia grave, tornando a alta sensibilidade uma prioridade clínica . Além disso, a variabilidade biológica e os ruídos técnicos das imagens exigem que o médico atue como o filtro final, garantindo a responsabilidade ética e legal do diagnóstico . Esse controle é reforçado por diretrizes regulatórias (como as da FDA e ANVISA), que classificam esses sistemas como dispositivos médicos de alto impacto, exigindo transparência total sobre os limites de incerteza do modelo .

### Contrato de unidades / skew:
O training-serving skew, pode surgir quando as imagens utilizadas durante o treinamento do modelo são processadas de forma diferente das imagens recebidas quando o sistema está em produção.
Um exemplo seria o modelo ser treinado com imagens 512x512, normalizadas e com determinado ajuste de contraste, enquanto as imagens enviadas podem passar por um processamento diferente.
Por causa dessa diferença pode prejudicar a precisão das previsões. O problema pode ser evitado garantindo que o mesmo pipeline de pré-processamento utilizado no treinamento seja o mesmo aplicado durante a inferência em produção.

### SLA de latência
Um exame real de TC de tórax tem 150–250 MB (a premissa de 1 MB errava por 100–500×) e 300–1.500 cortes; os 30 s valem só para a inferência — o ciclo completo realista é de 2–4 min por exame, o que exige rede e armazenamento ~200× maiores que o imaginado.

Uma GPU de 24 GB processa ~1.200–1.900 exames/dia: 100/dia é trivial (nuvem, US$ 200–600/mês), 1.000/dia pede 2–3 GPUs, 10.000/dia um cluster de 15–18. O gargalo real não é GPU, e sim I/O, decode DICOM e integração com o PACS — e o custo de longo prazo é pessoal + storage (a retenção legal de ~20 anos leva a conta de TB para PB).

O sistema deve operar como triagem/segunda leitura (CADe), nunca laudo automático — com ANVISA, LGPD e validação em dados brasileiros; o risco central é o modelo (falsos positivos), não a infra. Sobre o tempo máximo aceitável: não há norma fixando um número — o critério operacional é o resultado chegar antes da leitura humana. Na prática, o SLA razoável é ≤5 min para urgência/pronto-socorro e ≤15–30 min para rotina; os 2–4 min do sistema atendem os dois com folga.

### Observabilidade
* Acuracia do modelo
* Falso positivos 
* Falos negativos 
* Baseline 

