# 📘 Projeto DIO — Fundamentos de Java: Do Zero ao Clean Code

## 🎯 Contexto e Objetivos

**Por que escolhi esse tema?**

A escolha deste tema baseia-se na importância e onipresença da linguagem Java no mercado de tecnologia. O Java possui cerca de 9 milhões de desenvolvedores no mundo todo e roda em mais de 3 bilhões de dispositivos — de smartphones a sistemas corporativos de grande escala. Aprender Java significa dominar uma linguagem poderosa e independente de plataforma, o que abre inúmeras oportunidades profissionais.

**O que quero aprender?**

- Entender a anatomia de um programa Java e como ocorre o processo de compilação em *bytecode* e a execução pela Java Virtual Machine (JVM).
- Dominar a declaração e manipulação de variáveis, compreendendo as diferenças entre **Tipos Primitivos** (armazenam valores simples) e **Tipos de Referência** (armazenam endereços de memória).
- Controlar o fluxo do programa através de condicionais (`if`, `switch`) e estruturas de repetição (`for`, `while`, `do-while`, `for-each`).
- Aplicar os princípios de **Clean Code** para escrever algoritmos expressivos, legíveis e fáceis de manter.
- Construir um projeto prático: uma **Calculadora de Hipoteca** via terminal, com validação de entradas e tratamento de erros usando `while(true)`.

---

## 📚 Curadoria de Fontes

| # | Fonte | Tipo | Descrição |
|---|-------|------|-----------|
| 1 | [Java Full Course for Beginners — Programming with Mosh](https://www.youtube.com/watch?v=eIrMbAQSU34) | Vídeo | Curso completo ministrado por Mosh Hamedani (20+ anos de experiência). Cobre desde a instalação do JDK e IntelliJ IDEA até boas práticas de Clean Code e projeto final. |
| 2 | [Apostila Java e Orientação a Objetos — Caelum](https://www.ispsn.org/sites/default/files/documentos-virtuais/pdf/apostila-java-orientacao-objetos_1.pdf) | PDF gratuito | Referência clássica de Java em português, usada em cursos técnicos e faculdades no Brasil. Cobre JVM, bytecode, tipos primitivos, casting e controle de fluxo. |
| 3 | [Clean Code Explained for Beginners — freeCodeCamp](https://www.freecodecamp.org/news/clean-coding-for-beginners/) | Artigo gratuito | Guia prático de Clean Code com exemplos de código reais. Aborda nomes descritivos, funções com responsabilidade única e como evitar números mágicos. |

---

## 🤖 Engenharia de Prompts e Aprendizados

Aqui está o histórico das interações com a IA para acelerar o aprendizado, incluindo o que funcionou e o que precisou de ajuste.

---

### 🔹 Prompt 1 — Mapeamento do Conteúdo

**Pergunta:**
> *"Leia as fontes e me dê um resumo estruturado do que o curso aborda, em ordem lógica de aprendizado."*

**Resposta obtida:**
A IA gerou um roadmap completo do curso: configuração do ambiente → anatomia do código → JVM e bytecode → tipos de dados → strings → loops → projeto da Calculadora de Hipoteca.

**O que funcionou:**
Criar uma visão panorâmica antes de mergulhar nos detalhes facilitou a navegação mental pelo conteúdo e ajudou a priorizar o que estudar primeiro.

**Dificuldade encontrada:**
O primeiro prompt foi vago demais ("leia de novo as fontes") e a IA retornou um resumo genérico. Foi necessário refinar pedindo "em ordem lógica de aprendizado" para obter uma resposta realmente útil.

---

### 🔹 Prompt 2 — Geração de Quiz Estratégico

**Pergunta:**
> *"Com base no material estudado, crie perguntas estratégicas divididas em: (1) Conceituais, (2) Cenários práticos, (3) Boas práticas de Clean Code e (4) Comparativas. O objetivo é me avaliar como um tutor faria."*

**Resposta obtida:**
A IA gerou perguntas como:
- *"Qual a diferença entre casting implícito e explícito? Dê um exemplo de cada."*
- *"Por que usar constantes `final` em vez de números mágicos diretamente no código?"*
- *"Em que situação você usaria `while(true)` com `break` em vez de um `for` convencional?"*

**O que funcionou:**
Inverter o papel da IA — de "provedora de respostas" para "tutora avaliadora" — criou um quiz altamente focado nos conceitos mais importantes e difíceis de diferenciar.

**Dificuldade encontrada:**
Sem especificar os 4 quadrantes, a IA gerava apenas perguntas superficiais de definição. A estruturação explícita da pergunta foi decisiva para a qualidade da resposta.

---

### 🔹 Prompt 3 — Revisão de Código com Foco em Clean Code

**Pergunta:**
> *"Analise o trecho de código abaixo e reescreva-o aplicando os princípios de Clean Code. Explique cada mudança feita e o motivo."*

**Resposta obtida:**
A IA identificou números mágicos, nomes de variáveis sem semântica (`x`, `y`) e métodos longos, reescrevendo o código com constantes nomeadas, variáveis descritivas e funções menores com responsabilidade única.

**O que funcionou:**
Pedir a explicação de *cada mudança* forçou a IA a justificar as decisões, transformando a revisão em uma aula sobre boas práticas.

**Dificuldade encontrada:**
Quando o código de exemplo era muito simples, a IA tinha pouco para refatorar. Usar trechos com pelo menos 15–20 linhas e mistura de problemas gerou respostas muito mais ricas.

---

## 📖 Miniguia Final

### 📝 Resumo Estruturado

Java é uma linguagem compilada e orientada a objetos onde o código-fonte é transformado em **bytecode** (arquivo `.class`) pelo compilador. Esse bytecode é então interpretado pela **JVM (Java Virtual Machine)**, que o traduz para o código nativo de qualquer sistema operacional — garantindo o famoso princípio *"write once, run anywhere"*.

Os dados em Java se dividem em duas categorias:

- **Tipos Primitivos** (`byte`, `short`, `int`, `long`, `float`, `double`, `char`, `boolean`): armazenam o valor diretamente na memória de forma eficiente.
- **Tipos de Referência** (`String`, objetos, arrays): armazenam o endereço de memória onde o dado real está alocado, criados geralmente com a palavra-chave `new`.

O controle de fluxo é feito com condicionais (`if/else`, `switch`) e laços de repetição (`for`, `while`, `do-while`). A aplicação de **Clean Code** garante que esse fluxo seja legível por qualquer desenvolvedor: nomes de variáveis descritivos, ausência de números mágicos e funções com responsabilidade única são os pilares mais importantes.

---

### 📚 Glossário de Conceitos

| Termo | Definição |
|-------|-----------|
| **JDK** | Java Development Kit — ambiente completo com compilador e bibliotecas para desenvolver em Java. |
| **JVM** | Java Virtual Machine — máquina virtual que executa o bytecode e o traduz para o sistema operacional atual. |
| **Bytecode** | Arquivo `.class` gerado pela compilação; intermediário entre o código Java e o sistema operacional. |
| **Tipos Primitivos** | Dados simples sem métodos próprios, passados por valor (`int`, `double`, `boolean`, etc.). |
| **Tipos de Referência** | Variáveis que apontam para objetos na memória; passadas por referência (`String`, arrays, objetos). |
| **Casting** | Conversão de tipo. *Implícito*: automático quando não há perda de dados (`int` → `double`). *Explícito*: forçado pelo desenvolvedor (`(int) 3.14`). |
| **Magic Numbers** | Valores numéricos inseridos diretamente no código sem nome explicativo. Considerada uma má prática de Clean Code. |
| **Constante (`final`)** | Variável cujo valor não pode ser alterado após a atribuição inicial. Substitui números mágicos com nomes descritivos. |
| **Clean Code** | Conjunto de boas práticas de escrita de código para torná-lo legível, manutenível e expressivo. |

---

### 🔄 Prompts Reutilizáveis para Revisão

Use estes templates para continuar estudando o tema com IA:

**1. Explicação por metáfora**
> *"Explique o conceito de [TÓPICO, ex: JVM e Bytecode] de forma simples, usando uma metáfora do mundo real."*

**2. Aplicação prática**
> *"Estou construindo um [PROJETO, ex: sistema de cadastro] em Java. Quais tipos de dados são mais apropriados para armazenar [DADO, ex: o saldo do usuário] e por quê?"*

**3. Revisão de código**
> *"Analise o trecho de código abaixo e reescreva-o aplicando Clean Code. Explique cada mudança feita."*

**4. Quiz de fixação**
> *"Crie 5 perguntas de múltipla escolha sobre [TÓPICO] com gabarito comentado ao final."*

**5. Comparação de conceitos**
> *"Qual a diferença entre [CONCEITO A] e [CONCEITO B] em Java? Use uma tabela comparativa e um exemplo de código para cada."*

---

## 🚀 Conclusão

Este caderno temático demonstra que a IA, quando usada com intencionalidade — prompts bem estruturados, refinamento iterativo e pensamento crítico sobre as respostas — se torna uma poderosa ferramenta de aprendizado ativo. Mais do que obter respostas, o valor está em saber **fazer as perguntas certas**.

---

*Projeto desenvolvido como parte do desafio prático da [DIO]*