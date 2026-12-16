# Desafio 03 — O Mistério do Festival Ilha do Som

## Apresentação
Este repositório reúne os dados e a análise da planilha do Festival Ilha do Som. O objetivo é relacionar as vendas com os relatos do público para identificar problemas operacionais por setor e faixa horária.

## Integrantes do squad

| Integrante | Trilha |
|---|---|
| Maria Rita Cruz Gonçalves | [ciência de dados] |
| Nívea Prates Medrado | [ciência de dados] |
| Marcos Vinycius Santos Cunha | [ciência de dados] |
| Frans Richardes Sousa Rabelo Junior | [Informar trilha] |
| Wanderson Eduardo Pacheco | [ciência de dados] |
| Akhla dos Santos Carvalho | [ciência de dados] |

## Ferramentas
- Google Sheets: organização e análise da planilha.
- GitHub: armazenamento e documentação do projeto.

**Link da planilha compartilhada:** [Inserir link público de visualização]

## Estrutura do repositório
- `dados/vendas_base_planilha.csv`: dados preenchidos da aba Vendas, exportados da planilha recebida.
- `dados/vendas_tratada.csv`: exportação com campos numéricos convertidos e textos padronizados.
- `dados/relatos.csv`: dados preenchidos da aba Relatos.
- `analise/planilha_squad.ods`: versão mais recente da planilha completa enviada pelo squad, no formato ODS, preservando suas abas.
- `imagens/`: mapas de calor gerados a partir dos dados preenchidos.

> Observação: a planilha recebida já contém campos de tratamento na aba Vendas. Por isso, o arquivo `vendas_base_planilha.csv` representa a base disponível na planilha, e não uma extração original anterior ao tratamento.

## Resumo dos dados
- Registros preenchidos na aba Vendas: **128**.
- Relatos preenchidos na aba Relatos: **49**.
- Setores de venda: **4**.
- Faixas horárias de venda: **4**.
- Valor total somado na coluna numérica de vendas: **R$ 225,993.47**.
- Transações recusadas somadas: **339**.
- Média de estrelas dos relatos: **2.33**.

### Relatos por categoria
- Fila: 14
- Pagamento: 13
- Estoque: 12
- Elogio: 8
- Outro: 2

## Mapas de calor

### Vendas por setor e faixa horária
O mapa mostra a soma dos valores vendidos por setor e faixa horária.

![Mapa de calor das vendas](imagens/mapa_vendas.png)

### Relatos por local e faixa horária
O mapa mostra a quantidade de relatos registrados por local e faixa horária.

![Mapa de calor dos relatos](imagens/mapa_relatos.png)

## Cruzamento e ponto crítico indicado na aba Resumo
A aba `Resumo` da planilha aponta como ponto crítico **Praça de Alimentação, 20h–22h**, com **Estoque** como principal motivo, **10 relatos** e variação de vendas informada de **-18,5%**. A aba Resumo também já contém três recomendações preenchidas.

## Recomendações

As recomendações registradas na aba `Resumo` da planilha são:

1. Reforçar o planejamento e a reposição de estoque na Praça de Alimentação, principalmente no período das 20h às 22h.
2. Avaliar o dimensionamento das equipes e dos caixas nos horários de maior movimento para reduzir filas.
3. Verificar a estabilidade dos meios de pagamento e disponibilizar alternativas quando houver falhas.

## Conclusão
Os dados mostram a importância de analisar conjuntamente o desempenho das vendas e a experiência do público. O ponto crítico indicado na aba Resumo deve orientar a priorização de ações operacionais, especialmente em relação ao estoque da Praça de Alimentação.

## Pendências antes da entrega
- Preencher a trilha de cada integrante (Ciência de Dados ou Automação).
- Inserir o link da planilha compartilhada com permissão “qualquer pessoa com o link: leitor”.
- Incluir no README as respostas às três perguntas oficiais do desafio, quando disponíveis.
- Conferir se os arquivos e imagens aparecem corretamente no GitHub.
