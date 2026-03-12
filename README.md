# Desafio de Análise de Dados - Diagnóstico Operacional: Alura Store

## Sumário
* [Sobre o Desafio](#-sobre-o-desafio)
* [Análise Exploratória e Insights](#-análise-exploratória-e-insights)
* [Diagnóstico Final e Recomendação](#-diagnóstico-final-e-recomendação)
* [Como Executar o Projeto](#-como-executar-o-projeto)
* [Estrutura do Repositório](#-estrutura-do-repositório)

---

## 🎯 Sobre o Desafio

Este projeto foi desenvolvido como solução para um desafio de inteligência de negócios. O objetivo é atuar como um analista de dados para a rede varejista **Alura Store**, que possui quatro filiais. O proprietário, Senhor João, deseja investir em um novo empreendimento e precisa decidir **qual das quatro lojas atuais deve ser vendida**, baseando-se estritamente no desempenho operacional e financeiro.

A análise abrange a ingestão de dados, tratamento, exploração de métricas-chave (como faturamento, satisfação do cliente e custos logísticos) e a geração de insights visuais para embasar a decisão de negócio.

---

## 🔎 Análise Exploratória e Insights

A análise exploratória dos dados (EDA), detalhada no notebook `AluraStoreBrasil.ipynb`, revelou insights cruciais sobre a saúde de cada filial:

1.  **Geração de Receita (Faturamento):**
    * A **Loja 1** é a líder isolada de faturamento, ultrapassando os R$ 4,5 milhões no período analisado. Em contrapartida, a **Loja 4** apresenta a menor captação de receita, ficando na casa dos R$ 4,1 milhões.
    
2.  **O Peso da Logística (Frete Médio):**
    * O frete é um fator decisivo para a conversão de vendas. Ironicamente, a Loja 4 possui o *menor* frete médio (R$ 31,27). Isso sugere que o baixo faturamento desta unidade não se deve a um frete abusivo, mas possivelmente a problemas de gestão, baixo fluxo de clientes ou conversão ruim.

3.  **Perfil de Produtos e Avaliações:**
    * A categoria de "Móveis" e "Eletrônicos" domina as vendas da rede. O produto mais vendido ("Micro-ondas") e o menos vendido ("Headset") mostram uma forte inclinação do público para linha branca e grandes eletrodomésticos.
    * A avaliação média das lojas flutua em torno de 4.0 (de 5.0), mas a Loja 4 é a única, ao lado da Loja 1, a ficar abaixo da marca de 4.0.

---

## 📊 Diagnóstico Final e Recomendação

Ao cruzar todos os indicadores operacionais, o veredito se torna claro através dos dados:

* **Unidade Recomendada para Venda:** **Loja 4**.
* **Justificativa:** A Loja 4 consolida os piores resultados financeiros da rede. Ela apresenta o **menor faturamento global**, a **menor média de avaliação de satisfação** dos clientes (3.99) e, mesmo tendo o menor frete médio (o que deveria atrair mais vendas), não consegue converter isso em volume de negócios. Vender esta unidade eliminará o gargalo operacional da rede, liberando capital para o novo empreendimento do Senhor João.

---

## 🚀 Como Executar o Projeto

Para executar este projeto em sua máquina local, siga os passos abaixo.

### 1. Pré-requisitos
- Python 3.x instalado
- Jupyter Notebook ou Google Colab

### 2. Instalação (Local)

**a. Clone o repositório:**
```bash
git clone [https://github.com/SEU_USUARIO/Desafio-AluraStore-Gustavo.git](https://github.com/SEU_USUARIO/Desafio-AluraStore-Gustavo.git)
cd Desafio-AluraStore-Gustavo

```

**b. Instale as dependências:**

```bash
pip install pandas matplotlib seaborn

```

### 3. Execução

Inicie o Jupyter Notebook para visualizar o código e as análises:

```bash
jupyter notebook

```

Abra o arquivo `AluraStoreBrasil.ipynb` e execute as células sequencialmente.

---

## 📁 Estrutura do Repositório

O repositório está organizado da seguinte forma:

```text
├── AluraStoreBrasil.ipynb                 # Notebook completo com ETL, EDA e visualizações.
├── README.md                              # Documentação do projeto (Este arquivo).

```

*Projeto desenvolvido por **Gustavo Gabriel**.*