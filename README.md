# Pratica_Python_Para_Dados7_Alura

# 📘 Exercícios de Python — Listas, Funções e Programação Funcional

Este repositório reúne exercícios desenvolvidos em Python com foco em:

- Manipulação de listas
- Funções
- Estruturas de repetição
- Operações matemáticas
- Programação funcional com `lambda` e `map()`

Os programas foram criados com o objetivo de praticar lógica de programação e recursos fundamentais da linguagem Python.

---

# 🚀 Tecnologias Utilizadas

- Python 3

---

# 📂 Programas Desenvolvidos

## 1️⃣ Análise de Lista Numérica

### 📌 Objetivo

Ler uma lista de números inteiros e exibir:

- Quantidade de elementos
- Maior valor
- Menor valor
- Soma total dos elementos

### 🧠 Conceitos praticados

- Listas
- Funções embutidas do Python:
  - `len()`
  - `max()`
  - `min()`
  - `sum()`

### 📄 Código

```python
lista = [16, 14, 63, 65, 17, 99, 70, 11, 20, 48, 79, 32, 17, 89, 12, 25, 66]

tam = len(lista)
maior = max(lista)
menor = min(lista)
soma = sum(lista)

print(
    f"A lista possui {tam} números em que o maior número é {maior} "
    f"e o menor número é {menor}."
)

print(f"A soma dos valores presentes nela é igual a {soma}")
```

### ▶️ Exemplo de saída

```text
A lista possui 17 números em que o maior número é 99 e o menor número é 11.
A soma dos valores presentes nela é igual a 823
```

---

## 2️⃣ Gerador de Tabuada

### 📌 Objetivo

Criar uma função que gere a tabuada de um número inteiro de 0 a 10.

### 🧠 Conceitos praticados

- Funções
- Laço `for`
- Entrada de dados com `input()`

### 📄 Código

```python
def tabuada(numero):
    print(f"Tabuada do {numero}:")

    for i in range(11):
        print(f"{numero} x {i} = {numero * i}")


num = int(input("Digite um número: "))
tabuada(num)
```

### ▶️ Exemplo de saída

```text
Tabuada do 7:
7 x 0 = 0
7 x 1 = 7
7 x 2 = 14
...
7 x 10 = 70
```

---

## 3️⃣ Lista de Múltiplos de 3

### 📌 Objetivo

Criar uma função que retorne apenas os números múltiplos de 3 de uma lista.

### 🧠 Conceitos praticados

- Funções
- Condicionais
- Operador módulo `%`
- Listas

### 📄 Código

```python
def multiplos_de_3(lista):
    return [numero for numero in lista if numero % 3 == 0]


numeros = [97, 80, 94, 88, 80, 1, 16, 53, 62, 32, 24, 99]

mult_3 = multiplos_de_3(numeros)

print(mult_3)
```

### ▶️ Exemplo de saída

```text
[24, 99]
```

---

## 4️⃣ Quadrado de Números com Lambda e Map

### 📌 Objetivo

Criar uma lista contendo os quadrados dos números de 1 a 10 utilizando `lambda` e `map()`.

### 🧠 Conceitos praticados

- Programação funcional
- `lambda`
- `map()`
- Conversão de listas

### 📄 Código

```python
numeros = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]

quadrados = list(map(lambda x: x ** 2, numeros))

print(quadrados)
```

### ▶️ Exemplo de saída

```text
[1, 4, 9, 16, 25, 36, 49, 64, 81, 100]
```

---

# 🎯 Objetivos de Aprendizagem

Com estes exercícios foi possível praticar:

- Manipulação de listas
- Criação de funções
- Estruturas de repetição
- Operações matemáticas
- Uso de funções nativas do Python
- Programação funcional

---

# ▶️ Como Executar os Programas

1. Instale o Python 3 em sua máquina.
2. Clone este repositório:

```bash
git clone https://github.com/seu-usuario/seu-repositorio.git
```

3. Acesse a pasta do projeto:

```bash
cd seu-repositorio
```

4. Execute os arquivos `.py`:

```bash
python nome_do_arquivo.py
```

---

# 👨‍💻 Autor

Desenvolvido por **Weydison Andrade** como parte de aulas práticas da trilha de Especialista em IA da Alura🚀
