# 🧮 Análise Exploratória de Dados – Performance dos Estudantes

### 🎯 **Objetivo do Projeto**

Este projeto realiza uma análise exploratória dos dados de desempenho estudantil disponibilizados no [Kaggle](https://www.kaggle.com).
O objetivo principal é compreender os fatores que influenciam o desempenho dos alunos, com foco em **avaliar o impacto do curso preparatório**, **diferenças entre gêneros**, **influência da escolaridade dos pais** e **correlações entre as disciplinas**.

---

### 📂 **Descrição do Conjunto de Dados**

O dataset contém informações sobre:

* **Gênero** dos alunos
* **Raça/etnia**
* **Nível de escolaridade dos pais**
* **Tipo de almoço**
* **Participação em curso preparatório**
* **Notas em Matemática, Leitura e Escrita**

---

### 🧠 **Etapas da Análise**

#### 1️⃣ Entendimento e limpeza dos dados

* Verificação de tipos de dados e valores ausentes
* Estatísticas descritivas e estrutura do dataset

#### 2️⃣ Perguntas investigadas

1. O curso preparatório influencia o desempenho dos alunos?
2. Existem diferenças de desempenho entre gêneros?
3. O nível educacional dos pais impacta as notas dos filhos?
4. Há correlação entre as notas de matemática, leitura e escrita?

---

### 📊 **Principais Resultados e Interpretações**

#### 🔹 **1. Impacto do curso preparatório**

Alunos que participaram do curso apresentaram média de **69,7 pontos**, contra **64,1** dos que não participaram.

> ✅ **Conclusão:** o curso preparatório contribui positivamente para o desempenho geral.

#### 🔹 **2. Diferenças de desempenho entre gêneros**

* Matemática: meninos ~**78–79**, meninas ~**61–62**
* Leitura: meninas ~**80**, meninos ~**60**

> ✅ **Conclusão:** tendência de domínio masculino em exatas e feminino em linguagens, refletindo aspectos socioculturais e pedagógicos.

#### 🔹 **3. Escolaridade dos pais**

Há um **padrão crescente** de desempenho conforme aumenta o nível de educação dos pais.

> ✅ **Conclusão:** o ambiente familiar e o capital educacional exercem forte influência nas notas.

#### 🔹 **4. Correlação entre disciplinas**

| Comparação           | Correlação |
| -------------------- | ---------- |
| Matemática x Leitura | 0.82       |
| Matemática x Escrita | 0.80       |
| Leitura x Escrita    | 0.95       |

> ✅ **Conclusão:** alunos com bom desempenho em uma disciplina tendem a se sair bem nas demais.

---

### 💡 **Insights e Recomendações**

* Investir em **cursos preparatórios acessíveis** para ampliar o desempenho geral.
* Adotar **estratégias pedagógicas integradas por gênero**, equilibrando habilidades linguísticas e lógico-matemáticas.
* Desenvolver programas que **envolvam os pais na vida escolar**.
* Reforçar **competências básicas transversais**, já que o desempenho está fortemente correlacionado entre as disciplinas.

---

### 🧰 **Tecnologias Utilizadas**

* Python (pandas, matplotlib, seaborn)
* Jupyter Notebook
* Dataset: [StudentsPerformance.csv](https://www.kaggle.com/spscientist/students-performance-in-exams)

---

### 👨‍💻 **Autor**

**Renan Caio Cardoso**
Analista de Dados | Pós-Graduação em Análise de Dados
📎 [LinkedIn](https://www.linkedin.com/in/renan-cardoso-analista/)

---