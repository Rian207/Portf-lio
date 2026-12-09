# Case de análise de acidentes no trânsito em 2026

<https://drive.google.com/file/d/1A3IirNm0AzRaSosA1IS94DOVmvKsn0Ol/view>

## Contexto da base de dados

A base reúne os acidentes registrados pela Polícia Rodoviária Federal (PRF) nas rodovias federais brasileiras (as BRs, como a BR-116 e a BR-101), a partir dos Boletins de Acidente de Trânsito publicados no portal de Dados Abertos.

| **Item**                  | **Descrição**                                                                                             |
|---------------------------|-----------------------------------------------------------------------------------------------------------|
| **Fonte**                 | PRF, Dados Abertos: <https://www.gov.br/prf/pt-br/acesso-a-informacao/dados-abertos/dados-abertos-da-prf> |
| **Data de acesso**        | 02/11/2026                                                                                                |
| **Período**               | Janeiro a setembro de 2026 (dados disponíveis na data do acesso)                                          |
| **Unidade de observação** | Cada linha representa uma ocorrência de acidente de trânsito                                              |
| **Dicionário de dados**   | <https://www.gov.br/prf/pt-br/acesso-a-informacao/dados-abertos/dicionario-acidentes>                     |

## Problema de negócio

Nas rodovias federais, parte dos acidentes resulta em mortes, e os recursos de fiscalização e prevenção são limitados. Saber em quais momentos e condições os acidentes tendem a ser mais graves ajuda a priorizar onde atuar, em vez de distribuir os esforços de forma uniforme.

## Perguntas analíticas

- Em 2026, os acidentes que ocorrem aos finais de semana (sábado e domingo) possuem uma letalidade (em relação a quantidade de ocorrências) proporcionalmente maior do que os acidentes registrados na rotina de tráfego pesado dos dias úteis (segunda a sexta)?

- Nos finais de semana, a letalidade dos acidentes é maior sob clima adverso (chuva, garoa, neblina, granizo e neve) do que sob clima normal?

# Limpeza e pré-processamento

## Valores nulos e linhas duplicadas:

Foram verificadas valores ausentes e linhas duplicadas, mas não foi encontrado nenhum caso.

# Tratamento

## Consistência dos dados: acidentes com vítimas

Uma linha com mortos registrados não estava classificada como "Com Vítimas Fatais" (coluna classificacao_acidente) e foi corrigida.

## Criação de colunas

### Coluna "tipo_dia":

Classifica cada acidente de acordo com o dia da ocorrência, em três categorias:

- Dias úteis: segunda a sexta-feira, exceto feriados

- Fim de semana: sábados e domingos

- Feriado: feriados nacionais ocorridos no período

### Coluna "Classificação do acidente"

Com o objetivo de identificar a proporção de acidentes causados por imprudência do condutor, foi criada esta coluna, que classifica a causa do acidente com base na coluna "causa_acidente". Os acidentes marcados como "Fator humano" foram considerados como causados por imprudência humana.

# Regras de negócio

## Feriados

Feriados nacionais que ocorreram entre segunda a sexta, foram retirados do cálculo de dias úteis (01/01, 17/02, 03/04, 21/04, 01/05, 04/06 e 07/09).

Lista de feriados: <https://www.instagram.com/p/DS9sSCJgUKn/> (perfil do Senado Federal).

Em feriados de dia de semana, o padrão de deslocamento tende a se aproximar ao de um dia não útil (menos trajetos de trabalho e mais viagens de lazer).

## Taxa de letalidade

Taxa de letalidade (%) = (acidentes com vítimas fatais do grupo ÷ total de acidentes do grupo) × 100. A taxa mede a gravidade dos acidentes ocorridos, e não a probabilidade de ocorrerem (a base não traz o fluxo de veículos). Ela conta acidentes fatais, não mortes.

# Análises

## Pergunta 1: Em 2026, os acidentes que ocorrem aos finais de semana (sábado e domingo) possuem uma letalidade (em relação a quantidade de ocorrências) proporcionalmente maior do que os acidentes registrados na rotina de tráfego pesado dos dias úteis (segunda a sexta)?

![Cartões de indicadores: total de acidentes, acidentes com mortes e taxa de letalidade](images/01-pergunta1-cartoes-indicadores.png)

Entre janeiro e setembro de 2026, as rodovias federais registraram 54.895 acidentes, dos quais 3.928 tiveram vítimas fatais, o que resulta em uma taxa de letalidade de 7%.

**Justificativa da visualização:** os cartões numéricos no topo funcionam como âncora de contexto, destacando o tamanho do problema de negócio.

![Gráficos de barras com a quantidade de acidentes e a taxa de letalidade em dias úteis e fins de semana](images/02-pergunta1-quantidade-e-taxa-de-letalidade.png)

Ao segmentar esse volume por perfil de dia, observa-se uma inversão clara entre frequência e gravidade: enquanto os dias úteis apresentam maior volume de ocorrências, a taxa de letalidade salta de aproximadamente 7% para 8% aos sábados e domingos.

**Justificativa da visualização:** Colocar barras verticais lado a lado — uma com o volume absoluto e outra com a taxa proporcional — evidencia visualmente a inversão entre Dias úteis e Fim de semana, com cores distintas ajudando a destacar o grupo de maior severidade.

![Gráficos com o peso das 5 causas de maior risco e a distribuição dos acidentes por fase do dia (pleno dia e plena noite)](images/03-pergunta1-causas-de-risco-e-fase-do-dia.png)

Nos fins de semana, o peso de cinco infrações comportamentais (ingestão de álcool, velocidade incompatível, condutor dormindo, trânsito na contramão e ultrapassagem indevida) sobe de 15% para 25%. A base da PRF registra outras causas ligadas à imprudência humana; ao considerá-las, a representatividade aos fins de semana também é maior. Apesar disso, essas 5 causas foram destacadas por serem infrações comportamentais mais críticas.

Já os acidentes em plena noite passam de 31% para 42% do total, embora o pleno dia continue sendo a fase mais frequente (48%).

**Justificativa da visualização:** O gráfico de colunas isola o peso percentual das cinco infrações comportamentais críticas, enquanto a barra empilhada compara a distribuição relativa entre *Pleno dia* e *Plena noite*. Juntos, esses formatos tornam imediata a leitura de como comportamento e luminosidade mudam.

### Notas metodológicas

- Fase do dia: na metodologia da PRF, ela não é definida pelo relógio, e sim pela condição real de luminosidade atestada pelo policial no boletim. Por isso há acidentes no mesmo horário (por exemplo, às 17h) com classificações diferentes.

- As barras de fase do dia não somam 100% porque as demais fases não foram exibidas.

- Os gráficos de causas de maior risco e fase do dia têm como denominador o total de acidentes de cada grupo (dias úteis ou fins de semana), contemplando todas as ocorrências registradas no período — com ou sem vítimas fatais.

### Resultados encontrados

Embora os finais de semana registrem um volume menor de acidentes, eles apresentam uma taxa de letalidade superior. Isso indica que as colisões ocorridas aos sábados e domingos são, na proporção, mais severas e fatais do que as da rotina dos dias úteis.

- **Fator Humano:** Aos finais de semana, as cinco infrações comportamentais mais críticas (Álcool, Velocidade, Sono, Contramão e Ultrapassagem) sofrem um salto, passando a ser a causa de 1 a cada 4 acidentes.

- **Fator Ambiente:** Ocorre uma mudança drástica no perfil de horário. A "Plena Noite" aumenta a representatividade das ocorrências. Esse aumento pode estar associado ao deslocamento de lazer, combinando infrações graves com a baixa visibilidade.

Os dados indicam que o maior risco nas rodovias federais não reside no tráfego pesado dos dias comerciais, mas sim na mudança de dinâmica aos finais de semana, onde a escuridão da via se soma à imprudência do motorista.

## Pergunta 2: Nos finais de semana, a letalidade dos acidentes é maior sob clima adverso (chuva, garoa, neblina, granizo e neve) do que sob clima normal?

A Pergunta 1 mostrou que os fins de semana são proporcionalmente mais letais. Para avançar na explicação, esta pergunta testa se o clima adverso contribui para esse resultado, comparando a letalidade sob clima adverso e sob clima normal nos fins de semana.

As dez categorias identificadas foram organizadas em três grupos: Normal, Adverso e Excluir. O clima normal reuniu condições de céu claro, sol e tempo nublado, enquanto o clima adverso contemplou chuva, garoa, neblina, granizo e neve.

Os registros classificados como Ignorado e Vento foram desconsiderados na comparação, por não atenderem aos critérios definidos.

- Ignorado: não define qual era a condição climática

- Vento: não se pode presumir que representa clima normal.

| **Classificação** | **Total fim de semana** |
|-------------------|-------------------------|
| Céu Claro         | 10851                   |
| Nublado           | 2802                    |
| Sol               | 785                     |
| Chuva             | 1785                    |
| Garoa/Chuvisco    | 699                     |
| Nevoeiro/Neblina  | 247                     |
| Granizo           | 2                       |
| Neve              | 0                       |

**Justificativa da visualização:** a tabela foi usada no lugar de um gráfico porque as dez categorias têm volumes muito diferentes. Assegura a rastreabilidade da contagem.

![Cartão de indicadores: 17.171 acidentes analisados, 2.733 sob clima adverso e 14.438 sob clima normal nos fins de semana](images/04-pergunta2-cartao-acidentes-comparaveis.png)

Após a classificação climática e a seleção dos acidentes ocorridos aos sábados e domingos, foram identificadas 17.171 ocorrências com condições meteorológicas comparáveis.

**Justificativa da visualização:** o cartão apresenta em números grandes os acidentes comparáveis para colaborar na interpretação a seguir.

<img src="images/05-pergunta2-taxa-de-letalidade-por-clima.png" alt="Gráfico de barras com a taxa de letalidade nos fins de semana: clima adverso (6,7%) e clima normal (8,5%)" width="420">

A taxa de acidentes fatais sob clima normal foi de 8,5%, enquanto sob clima adverso foi de 6,7%.

**Justificativa da visualização:** as barras lado a lado, com escala ajustada, permitem comparar diretamente as duas taxas. O vermelho identifica o grupo investigado (clima adverso), e o azul-acinzentado, o grupo de referência, na mesma paleta usada em todo o trabalho.

![Gráfico de barras agrupadas com a taxa de letalidade por dia (sábado e domingo) e condição climática](images/06-pergunta2-taxa-de-letalidade-por-dia-e-clima.png)

Para verificar se o resultado era consistente, a análise foi aprofundada com a separação dos acidentes entre sábados e domingos.

Aos sábados, a taxa de acidentes fatais foi de 7,9% sob clima normal, contra 6% sob clima adverso. Aos domingos, os percentuais foram de 9,2% e 7,5%, respectivamente. Os resultados demonstram que a maior letalidade observada sob clima normal se mantém nos dois dias, reforçando a tendência identificada na análise geral.

**Justificativa da visualização:** as barras agrupadas por dia verificam se a comparação se repete no sábado e no domingo, com as mesmas cores e escala.

### Resultados encontrados

A análise demonstrou que, nos finais de semana, os acidentes registrados sob clima normal apresentaram maior taxa de resultados fatais do que aqueles ocorridos sob clima adverso.

O resultado não permite afirmar que o clima normal seja a causa da maior letalidade ou que dirigir sob condições adversas seja mais seguro. Outros fatores, como velocidade, comportamento dos condutores e características das rodovias, podem influenciar os resultados.

# Conclusão analítica

A pergunta 1 mostrou que os fins de semana são proporcionalmente mais letais, e a Pergunta 2 mostrou que, dentro deles, o clima adverso não aumenta essa letalidade.

Uma leitura compatível com esse conjunto é que o risco se concentra em situações em que a condução parece mais segura, o que apontaria para um papel maior do comportamento. Trata-se de uma hipótese: o estudo não cruza comportamento ou luminosidade com a letalidade e não controla outros fatores.

Para a prevenção, isso sugere que a atenção aos fins de semana não deveria se limitar aos dias de mau tempo. O passo seguinte é testar, em uma análise que combine os fatores de comportamento e período em relação à letalidade.

# Aprendizados

Ao me deparar com uma base com a qualidade encontrada, o primeiro desafio foi definir as perguntas analíticas, escolhendo duas que se complementassem, selecionar as variáveis certas e reduzir o escopo para ser objetivo e evitar a maldição da dimensionalidade.

Outra decisão relevante foi optar por visualizações estáticas em vez de interativas. Em grupo, definimos que o objetivo era defender um ponto de vista na apresentação, o que tornou os gráficos estáticos mais adequados. Nessa etapa, aplicamos técnicas vistas em sala — como destaque visual e ajustes de escala — para deixar mais explícitas as diferenças entre os períodos analisados.

Com os dados, a construção da narrativa e as visualizações, conseguimos estabelecer uma comunicação clara e bem fundamentada. Nesse percurso, a tecnologia atuou como apoio, enquanto as discussões em grupo e em sala foram o principal motor do projeto, somadas à técnica de Show and Tell para dar destaque às respostas das perguntas.

Por fim, o projeto foi importante para sair da zona de conforto ao trabalhar com um tema fora do mercado financeiro e da prevenção a fraudes. Analisar dados de acidentes de trânsito ampliou meu conhecimento sobre o domínio, despertou interesse para projetos futuros e ajudou a identificar novas regras de negócio adequadas ao contexto do problema.
