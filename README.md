# Fluxo — Controle financeiro pessoal

**Fluxo** é uma fintech de controle de gastos e despesas pessoais. A ideia é que a pessoa veja para onde o dinheiro está indo e receba avisos antes de estourar o orçamento de cada categoria.

Projeto acadêmico da FIAP

## Sobre a fintech

No Fluxo, a pessoa registra entradas e saídas, define um limite mensal para cada categoria (moradia, alimentação, transporte, lazer, saúde e outros) e acompanha o consumo em tempo real. O sistema destaca o que está perto do limite ou acima dele.

As telas projetadas no Figma (Fase 2) foram:

1. **Dashboard de controle financeiro:** saldo, entradas e saídas do mês, gastos por categoria, alertas de limite e últimas transações.
2. **Registro de nova despesa:** cadastro do valor, categoria, data, descrição e comprovante, com o impacto no limite mensal.
3. **Orçamentos e limites por categoria:** limite estipulado, total consumido e quanto resta em cada categoria.
4. **Extrato e histórico:** busca e filtros por período e categoria, com exportação de relatório.
5. **Relatórios e orçado vs. realizado:** comparação entre o planejado e o gasto, maiores despesas e média diária.

## Tela desta entrega

Esta atividade recria em HTML, CSS e Tailwind CSS a tela **Dashboard de controle financeiro**.

Nela aparecem:

- Resumo do mês, com saldo disponível, entradas e saídas.
- Gráfico de rosca com a distribuição de gastos por categoria.
- Alertas de limite, em cores: verde abaixo de 70%, amarelo entre 70% e 100% e vermelho acima de 100%.
- Tabela com as últimas 5 transações registradas.

A tela é responsiva: no computador o menu fica na lateral, e no celular ele vira uma barra horizontal e os cards passam a ficar em coluna.

## Como abrir

Baixe o repositório (**Code → Download ZIP**), extraia a pasta e abra o arquivo `index.html` no navegador. O CSS já está compilado, então não precisa instalar nada.

## Tecnologias

- HTML5
- CSS3 com Tailwind CSS
- Fonte Inter (Google Fonts)
- Sem JavaScript

## Estrutura do projeto

```
├── index.html            # estrutura da tela
├── css/styles.css        # CSS gerado pelo Tailwind (usado pela página)
├── src/input.css         # código-fonte do CSS e classes de identidade visual
├── tailwind.config.js    # cores e fonte do projeto
└── package.json
```

## Identidade visual

- Cor principal: azul `#2563EB`
- Fonte: Inter
- Cards com bordas arredondadas e sombra leve
- Badges de categoria e barras de progresso padronizados
