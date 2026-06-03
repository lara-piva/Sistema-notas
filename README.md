# 📊 Sistema de Notas v4.1

![C++](https://img.shields.io/badge/C++11+-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)

O **Sistema de Notas v4.1** é uma aplicação de console desenvolvida em C++ projetada para auxiliar professores e instituições de ensino no gerenciamento de notas escolares. O programa permite cadastrar alunos, inserir notas de múltiplas disciplinas, calcular médias automaticamente, classificar a situação do aluno e salvar os resultados em um arquivo de texto para consultas futuras.

---

## 🚀 Funcionalidades

- Cadastro de alunos e notas por disciplina
- Cálculo de médias por aluno
- Classificação: Aprovado, Recuperação ou Reprovado
- Relatório salvo em arquivo.txt com data e hora
- Leitura de relatório salvo
- Menu "Sobre o sistema"

---

## 📂 Linha do Tempo do Desenvolvimento (Commits)

O projeto foi construído de forma incremental seguindo as etapas abaixo mapeadas no código:

1. **Commit 1 (Leitura de Alunos):** Estrutura inicial do menu e captura dos nomes dos alunos com limite de segurança.
2. **Commit 2 (Notas e Médias):** Implementação da matriz de notas bidimensional, validação de limites e cálculo das médias aritméticas.
3. **Commit 3 (Classificação e Relatório):** Lógica de definição de status (Aprovado / Recuperação / Reprovado) e exibição do resumo estatístico no console.
4. **Commit 4 (Salvar em Arquivo):** Integração com a biblioteca `fstream` (`ofstream`) para exportar os dados estruturados de forma permanente para o arquivo `relatorio.txt`.
5. **Commit 5 (Leitura de Arquivo):** Adicionado recurso de fluxo de entrada (`ifstream`) para carregar e exibir relatórios passados diretamente na tela sem sobrescrever dados vigentes.

---

## 🛠️ Como Executar o Projeto

### Pré-requisitos
Antes de começar, você precisará ter um compilador C++ instalado em sua máquina (como o `GCC` / `MinGW` para Windows, ou ferramentas nativas do seu ambiente de desenvolvimento).

### Passos para Compilação e Execução

1. Clone este repositório ou baixe o arquivo de código fonte:
   ```bash
   git clone https://github.com/seu-usuario/nome-do-repositorio.git