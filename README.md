# 🏗️ Simulador de Betoneira

## 📌 Descrição

Este projeto é um programa simples em Java que simula o controle de peso de uma betoneira durante a adição de material (Brita 1).

O sistema permite inserir pesos em ciclos até atingir uma meta definida, informando ao final se o peso está dentro do limite aceitável ou acima do esperado.

---

## 🎯 Objetivo

* Simular o processo de adição de material em uma betoneira
* Controlar o peso total acumulado
* Verificar se a meta foi atingida
* Alertar caso o peso ultrapasse 5% da meta

---

## ⚙️ Funcionalidades

* Entrada de dados via teclado
* Soma progressiva do peso
* Contagem de ciclos
* Validação de meta atingida
* Verificação de excesso de carga

---

## 🧠 Lógica do Programa

1. Define uma meta de peso (500 kg)
2. Solicita ao usuário o peso adicionado em cada ciclo
3. Soma o peso ao total acumulado
4. Repete o processo até atingir ou ultrapassar a meta
5. Após finalizar:

   * Se ultrapassar mais de 5% → exibe alerta ⚠️
   * Caso contrário → informa que está dentro do limite ✅

---

## 💻 Tecnologias Utilizadas

* Java
* Classe `Scanner` para entrada de dados

---

## ▶️ Como Executar

1. Certifique-se de ter o Java instalado
2. Compile o arquivo:

```bash
javac SimuladorBetoneira.java
```

3. Execute o programa:

```bash
java SimuladorBetoneira
```

---

## 📷 Exemplo de Execução

```
Simulador de Peso
Meta: 500.0kg de Brita 1.

Digite o peso da Brita 1 adicionada (kg):
100
Peso atual: 100.0 kg

Digite o peso da Brita 1 adicionada (kg):
200
Peso atual: 300.0 kg

Digite o peso da Brita 1 adicionada (kg):
250
Peso atual: 550.0 kg

Meta atingida em 3 ciclos!
Cuidado! Você ultrapassou a meta em mais de 5%.
Pode estar com problemas de estabilidade.
```

---

## 📌 Observações

* O programa utiliza um loop infinito (`do while(true)`) que só para quando a meta é atingida.
* O uso do `break` é essencial para sair do loop.

---
