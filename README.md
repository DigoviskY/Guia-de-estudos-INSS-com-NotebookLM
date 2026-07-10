# Concurso INSS 2026: Caderno de Estudos Inteligente com NotebookLM 🧠🚀

## 🎯 Contexto e Objetivos
Este repositório foi criado como parte de um desafio prático na plataforma [DIO](https://www.dio.me/). O objetivo principal é construir um **Caderno Temático Automatizado no NotebookLM** voltado para a preparação do concurso do **INSS 2026**, focando especificamente no cargo de **Técnico do Seguro Social (Nível Médio)**.

O material foi estruturado para servir como uma ferramenta de aprendizagem ativa, utilizando Inteligência Artificial para gerar insights, resumos direcionados e sanar dúvidas com base em fontes oficiais.

---

## 📚 Curadoria de Fontes (Os Pilares do Caderno)
Para alimentar o NotebookLM com informações 100% confiáveis e evitar "alucinações" da IA, foram selecionadas as seguintes fontes abertas em formato de texto e PDF:

1. **Constituição Federal de 1988 (Artigos 194 a 204):** A base jurídica da Seguridade Social no Brasil (Saúde, Assistência Social e Previdência Social).
2. **Lei nº 8.212/1991:** Dispõe sobre a organização da Seguridade Social e institui o Plano de Custeio (Financiamento).
3. **Lei nº 8.213/1991:** Dispõe sobre os Planos de Benefícios da Previdência Social (Regras de aposentadorias, auxílios, pensões e carência).
4. **Decreto nº 3.048/1999 (Atualizado):** Regulamento da Previdência Social, essencial para entender os detalhes procedimentais cobrados pela banca.
5. **Último Edital do Concurso INSS (Técnico):** Utilizado como guia de escopo para delimitar as matérias obrigatórias (Português, Raciocínio Lógico, Informática, Ética, Direito Administrativo e Constitucional).

---

## 🛠️ Engenharia de Prompts e "Cicatrizes" (Troubleshooting)

Um dos maiores desafios ao usar IAs para o estudo de leis é garantir o nível de detalhamento técnico necessário para concursos de nível federal. Abaixo estão documentados os testes efetuados:

### Prompt 1 (Abordagem Superficial)
* **O que perguntei:** *"Me explique o que é o auxílio-doença (benefício por incapacidade temporária)."*
* **Resultado da IA:** Explicou de forma genérica, citando que o trabalhador recebe quando fica doente por mais de 15 dias.
* **Problema encontrado (Cicatriz):** A resposta foi muito simplista para fins de concurso. Faltou citar o prazo de carência (12 contribuições), o segurado facultativo e as exceções de isenção de carência (acidentes/doenças graves).

### Prompt 2 (Engenharia de Prompt Avançada - Sucesso)
* **O que perguntei (Ajustado):** *"Agindo como um professor especialista em Direito Previdenciário para o concurso do INSS, analise as fontes anexadas e estruture um resumo técnico sobre o Benefício por Incapacidade Temporária. O resumo deve obrigatoriamente detalhar: 1) Prazo de carência e exceções; 2) Diferença entre o segurado empregado e os demais quanto ao início do benefício; 3) Renda Mensal Inicial (RMI). Use listas e destaque os prazos em negrito."*
* **Resultado da IA:** Resposta perfeita, precisa e baseada estritamente no Decreto 3.048/99.
* **Lição aprendida:** Para Direito, a IA precisa de restrições claras e delimitadores de tópicos para não omitir pegadinhas de prova.

---

## 📖 Miniguia de Estudo (Entrega Final)

### 1. Resumos Estruturados do Assunto

#### O Princípio da Solidariedade e Financiamento
A Seguridade Social é financiada por toda a sociedade, de forma direta e indireta, mediante recursos provenientes dos orçamentos da União, dos Estados, do Distrito Federal, dos Municípios e de contribuições sociais (do empregador, do trabalhador e sobre receitas de concursos de prognósticos).

#### Qualidade de Segurado e Período de Graça
* **Qualidade de Segurado:** Condição de quem está inscrito no INSS e realiza contribuições mensais.
* **Período de Graça:** Prazo em que o cidadão mantém o direito aos benefícios previdenciários, mesmo sem contribuir. O prazo geral é de **12 meses**, podendo ser prorrogado por mais **12 meses** se o trabalhador já tiver pago mais de 120 contribuições sem interrupção, e mais **12 meses** se comprovar situação de desemprego involuntário (podendo chegar a até **36 meses** de proteção gratuita).

### 2. Glossário de Conceitos-Chave
* **Seguridade Social:** Conjunto integrado de ações de iniciativa dos Poderes Públicos e da sociedade, destinadas a assegurar os direitos relativos à Saúde, à Previdência e à Assistência Social (mnemônico: PAS).
* **Carência:** Número mínimo de contribuições mensais indispensáveis para que o beneficiário faça jus ao benefício.
* **RMI (Renda Mensal Inicial):** O valor real que o segurado vai receber mensalmente quando o benefício for concedido, calculado com base no Salário de Benefício.
* **Fator Previdenciário:** Fórmula matemática (idade, tempo de contribuição e expectativa de vida) aplicada opcionalmente em regras de transição pós-Reforma da Previdência (EC 103/1919).

### 3. Prompts Reutilizáveis para Revisões Futuras
Guarde estes comandos prontos para usar no chat do NotebookLM sempre que precisar revisar a matéria:

*   **Prompt para Flashcards:** *"Com base no capítulo de 'Dependentes da Previdência Social', crie 5 perguntas e respostas curtas em formato de flashcard para testar minha memória sobre as classes de dependentes e a dependência presumida."*
*   **Prompt de Simulado:** *"Gere 3 questões inéditas no formato 'Certo ou Errado' (estilo Cebraspe) focando em Crimes contra a Previdência Social. Após eu responder, apresente o gabarito comentado indicando em qual artigo da lei está a resposta."*
*   **Prompt de Resumo Visual:** *"Crie uma tabela comparativa listando todos os benefícios previdenciários das fontes fornecidas. A tabela deve conter as colunas: Nome do Benefício, Quem tem direito, Carência Necessária e Alíquota/Cálculo."*
