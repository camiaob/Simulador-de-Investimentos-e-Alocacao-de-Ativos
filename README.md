# 💰 Simulador de Planejamento Financeiro e Alocação de Ativos

![Dashboard do Simulador](img/Print%20Simulador%20de%20Investimentos.png)

Este projeto é uma ferramenta avançada desenvolvida no Excel para auxiliar no planejamento financeiro pessoal, desde a análise do salário até a sugestão de uma carteira de investimentos diversificada.

## 🚀 Funcionalidades Principais

* **Calculadora de Aporte Sugerido:** Com base no salário mensal informado, a ferramenta sugere um valor ideal para investimento.
* **Projeção de Patrimônio e Dividendos:** O usuário define o aporte, tempo (anos) e taxa de rendimento para visualizar o patrimônio acumulado e a renda passiva gerada.
* **Análise Multicenários:** Cálculo automático de projeções para **2, 5, 10, 20 e 30 anos**, permitindo visão de curto, médio e longo prazo.
* **Perfil de Investidor Dinâmico:** Através de uma lista suspensa, o usuário escolhe entre os perfis **Conservador, Moderado ou Agressivo**.
* **Sugestão de Alocação (FIIs):** O sistema utiliza lógica de busca para sugerir a distribuição percentual entre diferentes tipos de Fundos Imobiliários (Papel, Tijolo, Híbridos, FOFs, Desenvolvimento e Hotelaria).
* **Visualização de Dados:** Gráfico de pizza interativo apresentando a divisão da carteira.

## 🛠️ Tecnologias e Lógica Aplicada

Para este projeto, utilizei conceitos avançados de Excel:

1.  **`=VF()`**: Para as projeções de juros compostos em múltiplos cenários temporais.
2.  **`=PROCV()`**: Para buscar as porcentagens de alocação de ativos baseadas no perfil de risco selecionado.
3.  **Validação de Dados**: Criação de listas suspensas para garantir uma interface amigável e evitar erros de digitação.
4.  **Lógica Condicional e Aritmética**: Fórmulas para sugestão de aportes baseadas em regras de finanças pessoais e cálculo de dividendos estimados.
5.  **Dashboards**: Gráficos dinâmicos que se adaptam conforme os inputs do usuário.

## 📂 Como utilizar
1. Baixe o arquivo `.xlsx` deste repositório.
2. Insira seu salário e defina suas metas de aporte.
3. Selecione seu perfil de investidor para ver a sugestão de carteira.
4. Analise os cenários de tempo para planejar sua independência financeira.

---
**Dica:** Este projeto demonstra habilidades em Modelagem Financeira, Estruturação de Dados e Design de Dashboards no Excel.
