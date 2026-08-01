# Descrição do Conjunto de Dados Sintético

Este conjunto de dados sintético é baseado em uma máquina de fresagem existente e é composto por **10.000 registros**, armazenados em linhas, com **14 atributos** distribuídos em colunas.

## 1. Atributos do conjunto de dados

1. **UID**
   - Identificador único variando de **1 a 10.000**.

2. **Product ID**
   - Identificador do produto composto por:
     - Uma letra **L**, **M** ou **H**, representando a qualidade do produto:
       - **L (Low)**: baixa qualidade (50% dos produtos);
       - **M (Medium)**: qualidade média (30%);
       - **H (High)**: alta qualidade (20%).
     - Um número de série específico para cada variante.

3. **Type**
   - Tipo do produto (**L**, **M** ou **H**), correspondente ao identificador da coluna _Product ID_.

4. **Air Temperature [K]**
   - Temperatura do ar (em Kelvin), gerada por um processo de caminhada aleatória (_random walk_) e posteriormente normalizada para um desvio padrão de **2 K** em torno de **300 K**.

5. **Process Temperature [K]**
   - Temperatura do processo (em Kelvin), gerada por um processo de caminhada aleatória, normalizada para um desvio padrão de **1 K**, e calculada como a temperatura do ar acrescida de **10 K**.

6. **Rotational Speed [rpm]**
   - Velocidade de rotação (em rpm), calculada a partir de uma potência de **2860 W**, acrescida de um ruído com distribuição normal.

7. **Torque [Nm]**
   - Torque (em Newton-metro), distribuído normalmente em torno de **40 Nm**, com desvio padrão de **10 Nm**, sem valores negativos.

8. **Tool Wear [min]**
   - Desgaste da ferramenta (em minutos).
   - As variantes de qualidade adicionam desgaste ao processo conforme:
     - **H:** +5 minutos;
     - **M:** +3 minutos;
     - **L:** +2 minutos.

9. **Machine Failure**
   - Rótulo que indica se ocorreu falha da máquina naquele registro.
   - O valor é definido com base na ocorrência de pelo menos um dos modos de falha descritos a seguir.

---

## 2. Modos de falha da máquina

A falha da máquina é composta por **cinco modos independentes de falha**.

### 2.1. Tool Wear Failure (TWF)

- A ferramenta é substituída ou falha quando o desgaste atinge um valor aleatório entre **200 e 240 minutos**.
- Esse evento ocorre **120 vezes** no conjunto de dados.
- Desses casos:
  - **69** resultam na substituição da ferramenta;
  - **51** resultam em falha da ferramenta.
- A escolha entre substituição e falha é feita aleatoriamente.

### 2.2. Heat Dissipation Failure (HDF)

O processo falha por dissipação de calor quando:

- A diferença entre a temperatura do processo e a temperatura do ar é inferior a **8,6 K**; **e**
- A velocidade de rotação da ferramenta é inferior a **1380 rpm**.

Esse modo de falha ocorre em **115 registros**.

### 2.3. Power Failure (PWF)

- A potência do processo é calculada pelo produto entre o torque e a velocidade de rotação (convertida para **rad/s**).
- O processo falha quando:
  - a potência é inferior a **3500 W**, ou
  - superior a **9000 W**.

Esse modo de falha ocorre **95 vezes** no conjunto de dados.

### 2.4. Overstrain Failure (OSF)

O processo falha por sobrecarga quando o produto entre o desgaste da ferramenta e o torque excede:

- **11.000 min·Nm** para produtos do tipo **L**;
- **12.000 min·Nm** para produtos do tipo **M**;
- **13.000 min·Nm** para produtos do tipo **H**.

Esse modo de falha ocorre em **98 registros**.

### 2.5. Random Failures (RNF)

- Cada processo possui **0,1%** de probabilidade de falhar independentemente dos seus parâmetros.
- Esse modo de falha ocorre em apenas **5 registros**, número inferior ao esperado para um conjunto de 10.000 observações.

---

## 3. Critério para falha da máquina

A variável **Machine Failure** recebe valor **1** quando **pelo menos um** dos cinco modos de falha ocorre.

Consequentemente, o algoritmo de aprendizado de máquina identifica apenas que houve falha, **sem saber qual dos modos de falha foi responsável** pelo evento.
