# Otimização de Custos de Frete com Solver
Projeto prático de Pesquisa Operacional aplicada à Logística, desenvolvido no **LibreOffice Calc** (exportado para `.xlsx`), com foco em **alocação de malha logística ao menor custo possível** respeitando capacidade dos centros de distribuição e demanda das filiais.

## Problema
Definir quanto enviar de cada um dos **3 Centros de Distribuição (CDs)** para cada uma das **4 Filiais**, minimizando o custo total de transporte sem estourar a capacidade de envio de nenhum CD e garantindo o atendimento integral dos pedidos.

## Ferramentas
* **LibreOffice Calc** (Solver linear)
* **Formato de entrega:** `.xlsx` (e `.ods` original)

## Estrutura da Planilha
1. **`Premissas_e_Custos`** — Custos unitários de frete (R$/unidade), capacidade máxima dos CDs e demanda das filiais (dados fictícios gerados e fixados como valores).
2. **`Modelo_Solver`** — Matriz de decisão (variáveis), totais enviados/recebidos, função objetivo (`SOMARPRODUTO`) e restrições do modelo.
3. **`Resumo_Executivo`** — Consolidação dos KPIs principais e leitura estratégica do resultado.

## Resultado Encontrado
* **Custo total mínimo:** **R$ 8.810,00**
* **Total de unidades entregues:** **948 un**

| Origem | Filial A | Filial B | Filial C | Filial D | Enviado | Capacidade | Uso (%) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **CD 1 (Sul)** | 272 | 0 | 119 | 0 | 391 | 442 | 88,5% |
| **CD 2 (Leste)** | 0 | 0 | 0 | 0 | 0 | 450 | 0,0% |
| **CD 3 (Oeste)** | 0 | 281 | 0 | 276 | 557 | 641 | 86,9% |
| **Total Recebido** | **272** | **281** | **119** | **276** | **948** | — | — |

## Principal Insight de Negócio
O modelo concentrou 100% da operação no **CD 1 (Sul)** e no **CD 3 (Oeste)**, zerando o **CD 2 (Leste)**. Isso acontece porque a soma da capacidade dos outros dois CDs (1.083 un) já cobre a demanda total (948 un) com custos unitários mais competitivos.
Na prática, esse resultado aponta duas frentes de análise:
* **Redução de custo fixo:** avaliar o papel do CD 2 na malha atual (renegociação de frete ou redimensionamento de estrutura).
* **Risco operacional:** depender de apenas dois CDs reduz o custo hoje, mas aumenta a exposição caso um deles tenha parada ou pico de demanda.

## Limitações do Modelo
Como se trata de um modelo linear simplificado com dados fictícios, não foram incluídos pedágio, cubagem, janela de descarga, frete mínimo por rota ou custo fixo de operação de cada CD.
