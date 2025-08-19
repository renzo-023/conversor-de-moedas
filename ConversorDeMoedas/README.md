
---

# 💱 Currency Converter CLI - Java Edition

<div align="center">
  <img src="https://d335luupugsy2.cloudfront.net/cms/files/10224/1662417840/$p28qj3ehjl" width="400" />
  <img src="https://d335luupugsy2.cloudfront.net/cms/files/10224/1662417840/$u07pzwncrr" width="400" />
</div>

## 📘 Sobre o Projeto

Este é um conversor de moedas em linha de comando desenvolvido em Java como parte do Challenge Back-End ONE. O aplicativo permite ao usuário selecionar diferentes pares de moedas para conversão, utilizando **valores atualizados em tempo real** por meio da [Exchange Rate API](https://www.exchangerate-api.com/).

Além das conversões, o sistema mantém um **histórico das operações** e registra logs com as ações realizadas, tornando a aplicação útil também para fins de consulta posterior ou auditoria.

---

## 📑 Conteúdo

* [💱 Currency Converter CLI - Java Edition](#-currency-converter-cli---java-edition)
* [📘 Sobre o Projeto](#-sobre-o-projeto)
* [🛠️ Tecnologias e Bibliotecas](#-tecnologias-e-bibliotecas)
* [⚙️ Instalação e Configuração](#️-instalação-e-configuração)

  * [🔧 Pré-requisitos](#-pré-requisitos)
  * [🚀 Etapas para Rodar o Projeto](#-etapas-para-rodar-o-projeto)
* [🧪 Como Utilizar](#-como-utilizar)
* [📸 Exemplos Visuais](#-exemplos-visuais)

---

## 🛠️ Tecnologias e Bibliotecas

* Java 21
* Biblioteca [Gson](https://github.com/google/gson) para manipulação de JSON
* IDE recomendada: IntelliJ IDEA
* API utilizada: [Exchange Rate API](https://www.exchangerate-api.com/)

---

## ⚙️ Instalação e Configuração

### 🔧 Pré-requisitos

Antes de iniciar, garanta que você tem os seguintes componentes instalados e configurados:

* Java JDK 21 instalado
* Biblioteca Gson adicionada ao projeto
* Variável de ambiente `API_KEY_EXCHANGE_RATE` configurada com sua chave de API da Exchange Rate API

### 🚀 Etapas para Rodar o Projeto

1. **Clone o repositório** (se aplicável) ou abra o projeto no IntelliJ IDEA.
2. **Adicione a biblioteca Gson**:

   * Pode ser via Maven, Gradle ou adicionando manualmente o `.jar`.
3. **Configure a variável de ambiente**:

   * Crie a variável `API_KEY_EXCHANGE_RATE` com sua chave de API obtida no site da Exchange Rate API.
4. **Execute o projeto**:

   * Navegue até a classe principal (`Main.java`) e execute com Shift + F10 ou pelo botão de run na IDE.

---

## 🧪 Como Utilizar

Após iniciar o programa, um menu interativo será exibido no console. Você poderá:

* Escolher a moeda de origem e destino
* Inserir o valor a ser convertido
* Ver o valor convertido com base nas taxas em tempo real
* Consultar o histórico de conversões realizadas

Tudo é feito via linha de comando, com um fluxo simples e direto.

---

## 📸 Exemplos Visuais

Veja abaixo algumas capturas de tela do funcionamento do programa:

![Conversão 1](./screenshots/image.png)
![Conversão 2](./screenshots/image-2.png)
![Menu Principal](./screenshots/image-1.png)

---
