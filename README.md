# 🚛 DRE Frota - Demonstração de Resultado do Exercício para Gestão de Frotas

## 📋 Sobre o Projeto

O **DRE Frota** é um projeto de Business Intelligence desenvolvido em Power BI que oferece uma análise completa e detalhada da Demonstração de Resultado do Exercício (DRE) voltada para a gestão de frotas de veículos. O projeto fornece insights estratégicos sobre receitas, custos e rentabilidade por veículo, permitindo uma tomada de decisão mais assertiva na gestão operacional e financeira da frota.

## 🎯 Objetivos

- Analisar a rentabilidade individual e coletiva dos veículos da frota
- Acompanhar a evolução de receitas e custos ao longo do tempo
- Identificar veículos mais e menos rentáveis através de análise Pareto
- Monitorar variações mensais e anuais dos principais indicadores
- Fornecer visibilidade detalhada sobre custos operacionais por conta contábil

## 📊 Estrutura do Modelo de Dados

### Tabelas Fato (Fact Tables)

1. **fRealizados** (9 colunas)
   - Registros financeiros realizados da frota
   - Conectada ao calendário e dimensões de veículos e contas

2. **fViagens** (10 colunas)
   - Informações sobre viagens realizadas pelos veículos
   - Inclui hierarquia de data

3. **fViagensRealizado** (64 colunas)
   - Dados detalhados de viagens e realizações financeiras consolidadas
   - Tabela mais granular com informações operacionais e financeiras

### Tabelas Dimensão (Dimension Tables)

1. **dVeiculos** (2 colunas)
   - Cadastro de veículos da frota
   - Chave: placa

2. **dGrupos** (4 colunas)
   - Agrupamento de contas contábeis
   - Organização hierárquica das contas

3. **dContas** (11 colunas)
   - Plano de contas contábil
   - Relacionado com grupos através do campo GRUPO

4. **dCalendario** (8 colunas)
   - Dimensão temporal customizada
   - Hierarquias de data para análises temporais

5. **dFotos** (3 colunas)
   - Imagens dos veículos para visualização
   - Relacionamento bidirecional com dVeiculos

6. **dMedidas** (44 medidas DAX)
   - Tabela de medidas centralizada (sem colunas)
   - Todas as métricas calculadas do projeto

### Tabelas Auxiliares

- **DateTableTemplate** e **LocalDateTables**: Tabelas automáticas do Power BI para inteligência de tempo

## 📈 Principais Medidas e KPIs

### Medidas de Receita
- `ReceitaBruta`: Receita bruta total do período
- `ReceitaLiquida`: Receita líquida após deduções
- `ReceitaBrutaMOM%`: Variação percentual mês a mês da receita bruta
- `ReceitaLiquidaMOM%`: Variação percentual mês a mês da receita líquida

### Medidas de Custo
- `CustosViagem`: Custos diretamente relacionados às viagens
- `CustosFrota`: Custos operacionais da frota
- `CustosFrotaReal`: Custos realizados da frota
- `CustoFrotaMOM%`: Variação percentual mês a mês dos custos

### Medidas de DRE
- `DRE Realizado`: Resultado líquido do exercício
- `DRE Realizado ABS`: Valor absoluto do DRE
- `DRERealizadoMOM%`: Variação do DRE mês a mês
- `VariaçãoMesAnterior (%)`: Comparativo com mês anterior
- `VariaçãoAnoAnterior (%)`: Comparativo com mesmo período do ano anterior

### Análise de Rentabilidade por Veículo
- `PercentualResultadoVeiculo`: Margem de resultado por veículo
- `PercentualResultadoVeiculoMOM%`: Variação da margem mês a mês
- `Top Veiculo`: Identificação do veículo mais rentável
- `ReceitaBruta Top Veiculo`: Receita do veículo líder
- `Custo Top Veiculo`: Custo do veículo líder
- `Percentual Top Veiculo`: Margem do veículo líder

### Análise Pareto ABC
- `ParetoRanking`: Ranking dos veículos por importância
- `ParetoAcumulado`: Valor acumulado para análise Pareto
- `Pareto%Acumulado`: Percentual acumulado
- `ParetoABC`: Classificação ABC dos veículos
- `ParetoABCCor`: Cores condicionais para visualização

### Medidas de Formatação Condicional
- `DRERealizadoTexto`, `DRERealizadoCor`: Formatação visual do DRE
- `ReceitaBrutaMOMTexto`, `ReceitaBrutaMOMCor`: Formatação de variação de receita
- `CustosViagemTexto`, `CustosViagemMOMCor`: Formatação de custos
- `PercentualResultadoVeiculoTexto`, `PercentualResultadoVeiculoMOMCor`: Formatação de margens

## 🔗 Relacionamentos

O modelo possui **15 relacionamentos** principais:

### Relacionamentos Star Schema
- fRealizados → dCalendario (por Data)
- fRealizados → dVeiculos (por placa)
- fRealizados → dContas (por ID_SM)
- fViagens → dVeiculos (por Placa)
- fViagensRealizado → dVeiculos (por PLACA)
- dContas → dGrupos (por GRUPO)

### Relacionamentos Especiais
- dCalendario ↔ fViagens: Relacionamento bidirecional para análises temporais avançadas
- dFotos ↔ dVeiculos: Relacionamento 1:1 bidirecional para exibição de imagens

### Relacionamentos com Tabelas Locais de Data
- Múltiplos relacionamentos automáticos com LocalDateTables para suporte a inteligência de tempo

## 🛠️ Tecnologias Utilizadas

- **Power BI Desktop** (formato PBIP - Power BI Project)
- **DAX** (Data Analysis Expressions) para medidas calculadas
- **Power Query** (M Language) para transformação de dados
- **Modelo Star Schema** para otimização de performance
- **TMDL** (Tabular Model Definition Language) como formato de armazenamento

## 📁 Estrutura do Projeto

```
DRE_Frota/
├── DRE Frota.SemanticModel/
│   ├── definition/
│   │   ├── database.tmdl
│   │   ├── tables/
│   │   ├── relationships/
│   │   └── measures/
│   └── ...
└── DRE Frota.Report/
    └── definition/
        └── pages/
```

## 🎨 Funcionalidades de Visualização

- **Análise Temporal**: Comparativos MoM (Month over Month) e YoY (Year over Year)
- **Análise ABC/Pareto**: Identificação dos veículos mais importantes (regra 80/20)
- **Drill-down Hierárquico**: Navegação de grupos de contas até contas individuais
- **Indicadores Condicionais**: Cores e ícones baseados em performance
- **Top Performers**: Destaque automático dos veículos mais rentáveis
- **Integração de Imagens**: Visualização de fotos dos veículos

## 📊 Insights Disponíveis

1. **Lucratividade por Veículo**: Qual veículo está gerando mais resultado?
2. **Tendências Temporais**: As receitas e custos estão aumentando ou diminuindo?
3. **Análise de Eficiência**: Quais veículos têm melhor relação custo-benefício?
4. **Identificação de Outliers**: Veículos com performance muito acima ou abaixo da média
5. **Estrutura de Custos**: Onde o dinheiro está sendo gasto?
6. **Oportunidades de Melhoria**: Veículos que precisam de atenção

## 🚀 Como Utilizar

### Pré-requisitos
- Power BI Desktop (versão que suporte PBIP)
- Dados de frota organizados conforme estrutura do modelo

### Passos
1. Clone ou baixe o projeto
2. Abra a pasta do projeto no Power BI Desktop
3. Configure as fontes de dados conforme sua realidade
4. Atualize os dados
5. Explore os dashboards e relatórios

## 📌 Configurações do Modelo

- **Cultura**: pt-BR (Português do Brasil)
- **Modo Padrão**: Import
- **Número de Tabelas**: 17
- **Número de Medidas**: 44
- **Número de Relacionamentos**: 15

## 🎯 Casos de Uso

- **Gestores de Frota**: Acompanhamento de performance operacional
- **Controladoria**: Análise financeira e DRE detalhado
- **Diretoria**: Visão executiva e tomada de decisão estratégica
- **Operacional**: Identificação de problemas e oportunidades

## 📝 Observações Técnicas

- O modelo utiliza inteligência de tempo ativada (`__PBI_TimeIntelligenceEnabled`)
- Modo de desenvolvimento ativo (`DevMode`)
- Suporte a DirectLake com comportamento automático
- Filtros de valor com comportamento automático
- Configurado para cultura brasileira (pt-BR)

## 👤 Autor

**Daniel**

## 📄 Licença

Este é um projeto de portfólio para demonstração de habilidades em Business Intelligence e Power BI.

---

**Desenvolvido com 💙 usando Power BI**
