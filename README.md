# Consumo-energia
Protótipo de aplicação para controle e redução no consumo de energia, através conhecimento e do uso conciente.
# ⚡ Calculadora de Consumo de Energia Residencial

![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![GitHub](https://img.shields.io/badge/github-%23121011.svg?style=for-the-badge&logo=github&logoColor=white)
![Status](https://img.shields.io/badge/Status-Concluído-brightgreen?style=for-the-badge)

## 📋 Sobre o Projeto
Este é um script simples em **Python** desenvolvido para ajudar no controle doméstico, calculando o consumo mensal de aparelhos eletrônicos em kWh e o seu respectivo custo em Reais (R$).

O objetivo é fornecer uma estimativa rápida de quanto cada eletrodoméstico impacta na conta de luz ao final do mês.

## 🧮 Fórmula Utilizada
O cálculo é baseado na potência nominal do aparelho e no tempo de uso diário, considerando um mês padrão de 30 dias:

$$Consumo_{mensal} = \frac{Potência(W) \cdot Horas_{dia} \cdot 30}{1000}$$

Para o cálculo financeiro:
$$Custo = Consumo_{mensal} \cdot Valor_{kWh}$$

## 🚀 Como Executar
1. Certifique-se de ter o **Python 3.x** instalado em sua máquina.
2. Clone este repositório ou baixe o arquivo `.py`.
3. Abra o terminal ou prompt de comando na pasta do arquivo.
4. Execute o comando:
   ```bash
   python nome_do_seu_arquivo.py
