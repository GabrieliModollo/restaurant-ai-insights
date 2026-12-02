# Evidências de produto para o simulador

Síntese dos rascunhos de 5 de novembro a 1º de dezembro de 2026. As fontes ajudam a justificar hipóteses de
produto. Os exemplos do simulador continuam fictícios, e a facilidade de uso permanece a validar.

| Tema | Evidência e alcance | Decisão no simulador |
| --- | --- | --- |
| **Ficha técnica e padronização** | O estudo Sebrae/Abrasel trata do uso de fichas em bares e restaurantes brasileiros. O portfólio Sebraetec detalha medidas, insumos e rendimento como escopo de consultoria. São fontes de tipos diferentes. [Estudo Sebrae/Abrasel](https://agenciasebrae.com.br/economia-e-politica/estudo-inedito-mapeia-caracteristicas-que-influenciam-a-produtividade-dos-bares-e-restaurantes-no-pais/) · [Sebraetec](https://portfolio-sebraetec.sebrae.com.br/fichas/14062-9--elaboracao-de-cardapio-e-ou-fichas-tecnicas-para-segmentos-de-alimentacao) | RAI-009 · custo teórico por porção, conversão de unidade e data do preço. Usar um teste fictício com compra em kg e consumo em g. |
| **Preço de compra e porcionamento** | Relatos individuais levantam hipóteses sobre conferir preço por tamanho de embalagem e padronizar porções no pico. País e porte dos autores nem sempre são verificáveis. [Relato sobre fornecedores](https://www.reddit.com/r/FoodService/comments/1xnxjun/restaurant_owners_how_do_you_track_supplier_price/) · [Relato sobre porções](https://www.reddit.com/r/restaurantowners/comments/1e6lomz) | Mostrar a data e calcular o custo na unidade da receita. Tratar consumo real, rendimento e atualização por histórico de compra como hipóteses posteriores. |
| **Contribuição, lucro e caixa** | A National Restaurant Association descreve pressões simultâneas de despesas e insumos em operações dos EUA. O levantamento Sebrae repercutido pela Abrasel aborda contas pessoais e empresariais em pequenos negócios de vários setores. [Análise setorial dos EUA](https://www.restaurant.org/research-and-media/research/restaurant-economic-insights/analysis-commentary/elevated-costs-continue-to-pressure-restaurant-profitability/) · [Levantamento multissetorial](https://nlrj.abrasel.com.br/noticias/noticias/61-pequenos-empreendedores-misturam-contas-pessoais-empresariais-sebrae260327095547/) | RAI-013 · explicar quais custos entram na contribuição e deixar explícitas as despesas excluídas, inclusive ao simular uma mudança de equipe. |
| **Promoção e capacidade de atendimento** | Há material sobre percepção de valor em promoções e orientação prática sobre escalas. São referências contextuais: o efeito de desconto na demanda e o efeito de escala no tempo de preparo dependem de dados da própria operação. [Promoções e valor percebido](https://bonito.abrasel.com.br/noticias/noticias/black-friday-data-cliente-bares-restaurantes-mais-satisfeito-aponta-estudo261119054757/) · [Guia de escalas](https://uniaooestemg.abrasel.com.br/noticias/noticias/abrasel-lanca-guia-para-bares-e-restaurantes-montarem-as-escalas-do-fim-da-6x1261119054819/) | RAI-008 · comparar a meta financeira com pedidos concluídos. O volume recebido é uma hipótese fornecida na demonstração. |

## Como as prioridades foram escolhidas

1. **Ficha técnica e promoção.** A pessoa consegue seguir a mesma história da compra do ingrediente à
   decisão sobre desconto. Os critérios podem ser verificados com uma receita e um turno fictícios.
2. **Explicação dos resultados.** A próxima verificação é entender se a pessoa distingue contribuição
   de lucro e pedidos recebidos de concluídos. O teste do portfólio pode usar casos reproduzíveis,
   enquanto a validação com operadores fica registrada como etapa futura.
3. **Hipóteses de expansão.** Estoque, perdas, caixa, tributos, escalas e sistemas contábeis ficaram
   como temas de pesquisa. Seria necessário entender decisões, dados de entrada e custos de cada
   fluxo antes de incluí-los.

## Rastreabilidade

Foram agrupadas URLs repetidas, reposts e observações sobre o mesmo tema. Estudos setoriais,
consultorias, indicadores agregados e relatos têm alcances diferentes. Um relato esclarece uma
possível situação de uso, sem estimar sua frequência. Consulte os materiais originais para os
recortes e os identificadores provisórios.

- Base e primeiras rodadas. [#9](https://github.com/GabrieliModollo/restaurant-ai-insights/pull/9) · [#11](https://github.com/GabrieliModollo/restaurant-ai-insights/pull/11) · [#12](https://github.com/GabrieliModollo/restaurant-ai-insights/pull/12) · [#13](https://github.com/GabrieliModollo/restaurant-ai-insights/pull/13) · [#14](https://github.com/GabrieliModollo/restaurant-ai-insights/pull/14)
- Compras, rendimento e operação. [#15](https://github.com/GabrieliModollo/restaurant-ai-insights/pull/15) · [#16](https://github.com/GabrieliModollo/restaurant-ai-insights/pull/16) · [#17](https://github.com/GabrieliModollo/restaurant-ai-insights/pull/17) · [#18](https://github.com/GabrieliModollo/restaurant-ai-insights/pull/18) · [#19](https://github.com/GabrieliModollo/restaurant-ai-insights/pull/19)
- Limites, percepção de valor e despesas. [#20](https://github.com/GabrieliModollo/restaurant-ai-insights/pull/20) · [#21](https://github.com/GabrieliModollo/restaurant-ai-insights/pull/21) · [#22](https://github.com/GabrieliModollo/restaurant-ai-insights/pull/22) · [#23](https://github.com/GabrieliModollo/restaurant-ai-insights/pull/23) · [#24](https://github.com/GabrieliModollo/restaurant-ai-insights/pull/24)

## Atualização 01/12/2026 — segmento marmitaria, delivery e gestão do tempo

Esta atualização acrescenta evidências novas e atualiza pesquisas já registradas. Não transforma relatos ou percentuais de outras populações em prevalência de pequenos restaurantes brasileiros.

| Tema | Evidência e alcance | Decisão no produto |
| --- | --- | --- |
| **Marmitarias e MEIs** | Sebrae-SP, matéria de 10/08/2026, pesquisa por e-mail com 1.080 MEIs do CNAE 5620-1/04 em SP (campo 18–31/05/2026): 42% citaram controle de custos, 38% concorrência, 29% logística de entrega; 61% dizem procurar reduzir desperdício. Não é amostra nacional de restaurantes de salão. [Sebrae-SP](https://sp.agenciasebrae.com.br/cultura-empreendedora/pesquisa-sebrae-sp-investimento-do-mei-para-comecar-a-vender-marmita-e-de-r-3-mil-3/) | Testar a marmitaria como segmento de discovery usando ficha por porção e comparação por canal já implementadas. Não declarar ICP validado nem desenvolver ERP. |
| **Margem de delivery** | National Restaurant Association, resultados preliminares de 14/05/2026, N=830 respostas: entre quem oferece delivery de terceiros, 45% no total, 47% full-service e 43% limited-service disseram não ter lucro nesses pedidos; 66% reportaram taxa média de 15%–29,9%. Amostra dos EUA, sem recorte de porte; manifestação da associação à FTC. [NRA/FTC (PDF)](https://www.restaurant.org/getmedia/f925bcf1-9195-401d-9a1f-341e0e1e5b31/National-Restaurant-Association-Comments-FTC-Online-Food-Delivery-05182026.pdf) | Comparar custo modelado com repasse recebido apenas após discovery de extratos reais. PR #31 já simula custos por canal; PR #34 importa CSV de referência sintético. |
| **Reclamações de plataforma** | Quaest/Folha, publicação 14/03/2026, 14 restaurantes de SP e Goiânia ouvidos em nov.–dez./2025: entrevistados relataram taxas variáveis, suporte e relatórios problemáticos em iFood/99Food/Keeta. Casos de custo acima de 30%/35% são relatos qualitativos, não médias auditadas nem frequência setorial. [Folha/Quaest](https://www1.folha.uol.com.br/amp/colunas/painelsa/2026/03/restaurantes-criticam-ifood-99food-e-keeta-por-taxas-e-suporte-precario-diz-pesquisa.shtml) | Investigar conciliação de repasses, sem acusar plataforma, construir integração ou duplicar a simulação existente. |
| **Tempo para acompanhar finanças** | Proprietário de restaurante italiano recém-aberto com dois operadores, país não confirmado, disse no Reddit (29/10/2026) que o trabalho diário impede análise de rentabilidade. Um proprietário de restaurante mexicano de 26 assentos no Bronx relatou vendas e caixa apertado com custos de folha, aluguel e delivery (23/06/2026). São relatos individuais, não prevalência. [Reddit — tempo financeiro](https://www.reddit.com/r/restaurantowners/comments/1xidw46/need_help_cafe_owner/) · [Reddit — caixa e delivery](https://www.reddit.com/r/restaurant/comments/1udmsdt/considering_switching_my_small_restaurant_from/) | Testar resumo semanal sobre CSV e n8n já existentes; não presumir que automação atual resolve a tarefa. |

### Atualização de evidências existentes

- **C-20261128-01 / Abrasel:** a fonte primária publicada em 27/11/2026 descreve a mesma pesquisa de 2.049 empresas (18–25/11), não uma nova amostra. Diferenciar 87% que consideram necessário reajustar preços de 49% que planejam fazê-lo. Também reporta 66% reorganizando turnos, 33% reduzindo horários/dias, 30% investindo em tecnologia; em outubro, 40% tiveram lucro, 38% equilíbrio e 22% prejuízo. [Abrasel](https://vrdmg.abrasel.com.br/noticias/noticias/fim-da-6x1-87-dos-bares-e-restaurantes-preveem-reajuste-de-precos-aponta-abrasel261127020033/)
- **C-20261126-02 / James Beard Foundation + Deloitte:** página do relatório 2026 informa 49% dos operadores com algum grau de insuficiência de pessoal e queda reportada de 13% na escassez em relação a 2024. A associação entre adoção tecnológica moderada e desempenho é correlacional, não causal. Manter o ID existente. [Relatório](https://www.jamesbeard.org/impact/research-and-reports/2026-independent-restaurant-industry-report)

As fontes estão classificadas por método e recorte; frequências só são atribuídas às pesquisas que as mediram. País desconhecido nos relatos é mantido como não confirmado. Validação de produto com operadores segue pendente.


## Atualização 02/12/2026 — adaptação de turnos e carga administrativa

Esta rodada acrescenta dois relatos individuais e uma pesquisa multissetorial, atualiza C-20261128-01 e registra a fonte regulatória separadamente. A pesquisa multissetorial não foi tratada como evidência específica de restaurantes.

| Tema | Evidência e alcance | Decisão no produto |
| --- | --- | --- |
| **Adaptação de turnos (C-20261128-01)** | Abrasel, N=2.049 empresas, campo 18–25/11/2026. 21% já definiram plano, 58% avaliam, 14% não começaram e 29% dizem conhecer bem as mudanças. 66% pretendem reorganizar turnos, 33% reduzir dias/horários, 30% investir em tecnologia. 87% consideram necessário reajustar preços, mas 49% planejam fazê-lo; 68% destes estimam 5%–15%. Não há recorte de porte publicado. [Abrasel](https://abrasel.com.br/noticias/noticias/fim-da-6x1-87-dos-bares-e-restaurantes-preveem-reajuste-de-precos-aponta-abrasel/) | Discovery com PRs #30/#33 para comparar cobertura, horários, capacidade e custo informado. Não criar planejador de escala nem compliance trabalhista automaticamente. |
| **Tempo administrativo em pequenos negócios (C-20261202-01)** | Pesquisa Nu Empresas/Bridge Research reportada pela Folha, N=1.200 pequenos negócios de vários setores: média de 9 h/semana; 41% citam controle de entradas/saídas. Sem corte específico de restaurantes. [Folha](https://c-level.folha.uol.com.br/negocios/2026/10/empresarios-brasileiros-perdem-3-meses-de-trabalho-por-ano-com-burocracia-financeira-diz-pesquisa.shtml) | Testar CSV + n8n existentes e medir tempo/correções; não assumir economia de tempo. |
| **Visibilidade gerencial (C-20261202-02)** | Gerente de operação muito pequena relata acesso apenas às vendas diárias, sem relatórios de mão de obra ou livros. Um caso individual, país e data exata não confirmados. [Reddit](https://www.reddit.com/r/KitchenConfidential/comments/1uoj93l/what_is_wrong_with_business_owners/) | Pergunta de discovery sobre quem recebe cada indicador e com que frequência. |
| **Margem em pequeno fast-casual (C-20261202-03)** | Proprietário autodeclarado nos EUA descreve alimentos, mão de obra e utilidades consumindo vendas mesmo sem aluguel. Um relato individual, sem demonstrações. [Reddit](https://www.reddit.com/r/restaurantowners/comments/1rqa1o3/how_many_more_years_do_you_think_indie/) | Testar compreensão de contribuição e custos incrementais com os cenários já implementados. |
| **Contexto regulatório** | MTE informa mudança para 42 h e dois repousos semanais em 16/12/2026, com etapa de 40 h em 16/12/2027. É fonte regulatória, não pesquisa de prevalência. [MTE](https://www.gov.br/trabalho-e-emprego/pt-br/noticias-e-conteudo/2026/novembro/governo-federal-publica-portaria-com-regras-complementares-para-aplicacao-da-escala-5x2) | Usar somente como contexto; não apresentar orientação legal, escala automática ou cálculo de folha. |

### Atualização de séries existentes

- **M002 / National Restaurant Association:** outubro de 2026, PPI de alimentos no atacado +1,2% ante setembro; +35% ante fevereiro de 2020 e -0,5% ante outubro de 2025. É índice dos EUA e não deve ser aplicado a custos brasileiros. [NRA](https://restaurant.org/research-and-media/research/restaurant-economic-insights/economic-indicators/food-costs/)
- **E035 / National Restaurant Association:** a análise de julho de 2026 estima despesas totais do restaurante médio 36% acima de 2019 e reporta 42% dos operadores sem lucro em 2025. Manter o recorte norte-americano e não extrapolar para pequenos restaurantes brasileiros. [NRA](https://restaurant.org/research-and-media/research/restaurant-economic-insights/analysis-commentary/elevated-costs-continue-to-pressure-restaurant-profitability/)

Os registros de Reddit permanecem como relatos individuais sem frequência mensurada. Nenhuma nova reclamação específica de plataforma ou validação com proprietários foi confirmada nesta rodada.
