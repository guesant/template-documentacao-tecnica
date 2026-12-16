# Engenharia da documentação

Mantenha cada informação em um lugar responsável por sua atualização.
A documentação deve evoluir com o software e ser fácil de revisar.

| Princípio | Aplicação |
| --- | --- |
| Separation of Concerns (SoC) | Separe apresentação, instrução, referência e contribuição. |
| Single Source of Truth (SSOT) | Defina a fonte canônica de cada informação. |
| Don't Repeat Yourself (DRY) | Evite manter cópias independentes do mesmo fato. |
| Keep It Simple (KISS) | Escolha a estrutura suficiente mais simples. |
| Modularity | Divida o conteúdo em unidades independentes. |
| Information Hiding | Por analogia com software, delegue detalhes internos a páginas apropriadas. |
| Docs as Code | Versione, revise e valide documentos junto ao código. |
| Living Documentation | Atualize conteúdo quando o comportamento mudar. |
| Consistency | Use terminologia, formatos e estruturas previsíveis. |

Uma descrição curta pode reaparecer em uma entrada sem violar DRY. Evite
duplicar procedimentos que precisam ser mantidos em sincronia.

## Metodologias complementares

Topic-based Authoring organiza páginas por assunto. Structured Authoring
adota estruturas previsíveis por tipo. Every Page Is Page One (EPPO),
de Mark Baker, favorece páginas contextualizadas que funcionam mesmo
quando acessadas diretamente por busca. Minimalist Instruction, de John
Carroll, enfatiza tarefas significativas e recuperação de erros, não a
mera redução de texto.

Content Design começa por necessidades dos usuários. Task-based
Documentation organiza instruções por resultado. Diátaxis distingue
aprendizado, tarefas, consulta e compreensão. Docs as Code acrescenta
processos de revisão, versionamento e automação.

```mermaid
flowchart TD
    A[Mudança de software] --> B[Atualizar fonte canônica]
    B --> C[Revisar links e exemplos]
    C --> D[Validação automatizada]
    D --> E[Revisão humana]
```

## Exemplo

Mantenha a lista completa de opções em uma referência. O README mostra
um comando representativo. O tutorial ensina o fluxo básico. O guia
explica uma configuração específica. Cada página aponta para a referência
quando necessário.

## Fundamentos em detalhe

Os exemplos a seguir são aplicações propostas pelo template. As fontes
sustentam os conceitos, não necessariamente cada decisão de implementação.

### Separation of Concerns (SoC)

Dijkstra propôs tratar aspectos de um problema separadamente para organizar o pensamento. Na documentação, separe objetivos de leitura e responsabilidades de atualização, sem isolar páginas que precisam se conectar.

**Evite:** Misturar tutorial, história, referência e política de contribuição numa página.

**Prefira:** Separar instruções de explicações e conectar conteúdos relacionados.

**Como avaliar:** Verifique se cada página tem uma finalidade dominante.

**Fundamento:** [Dijkstra, On the Role of Scientific Thought](https://www.cs.utexas.edu/~EWD/transcriptions/EWD04xx/EWD447.html).

### Single Source of Truth (SSOT)

Defina a fonte responsável por uma informação. Outras páginas podem resumir, ligar ou gerar conteúdo a partir dela. O princípio não proíbe repetir contexto mínimo.

**Evite:** Manter uma tabela de opções diferente em três páginas.

**Prefira:** Manter a tabela na referência e ligar a ela a partir de guias.

**Como avaliar:** Altere uma opção e identifique quantas fontes precisam mudar.

**Fundamento:** [Thomas e Hunt, The Pragmatic Programmer](https://www.pragprog.com/titles/tpp20/).

### Don't Repeat Yourself (DRY)

Evite duplicar conhecimento que precisa evoluir em conjunto. A repetição de uma frase introdutória pode ser útil, enquanto duas instruções independentes sobre a mesma configuração criam risco de inconsistência.

**Evite:** Copiar todas as opções para o README e para a referência.

**Prefira:** Exibir uma opção representativa e ligar à lista canônica.

**Como avaliar:** Verifique se alterações de comportamento exigem correções redundantes.

**Fundamento:** [Thomas e Hunt](https://www.pragprog.com/titles/tpp20/).

### Keep It Simple (KISS)

Escolha a solução suficiente com menor complexidade de manutenção. A simplicidade é contextual. Uma página extensa pode ser adequada se atender uma tarefa única.

**Evite:** Criar uma hierarquia de cinco níveis para três guias.

**Prefira:** Usar uma seção com três guias nomeados pela tarefa.

**Como avaliar:** Teste se uma estrutura menor continua atendendo todas as intenções.

**Fundamento:** [Nielsen, design minimalista](https://www.nngroup.com/articles/ten-usability-heuristics/).

### Modularity

Divida conteúdo conforme responsabilidades e motivos de mudança. A modularidade de Parnas é uma inspiração, não um método originalmente criado para documentação.

**Evite:** Dividir um procedimento arbitrariamente a cada cinco linhas.

**Prefira:** Separar instalação e configuração avançada porque mudam por razões diferentes.

**Como avaliar:** Verifique se cada página pode ser revisada com contexto suficiente.

**Fundamento:** [Parnas (1972)](https://doi.org/10.1145/361598.361623).

### Information Hiding

Em software, o princípio encapsula decisões de projeto que podem mudar. Em documentação, delegue detalhes internos à referência ou explicação apropriada. Não esconda condições necessárias à segurança.

**Evite:** Exigir que o usuário conheça classes internas para configurar a ferramenta.

**Prefira:** Documentar a interface pública no guia e ligar à arquitetura.

**Como avaliar:** Confirme que mudanças internas não invalidam instruções públicas sem motivo.

**Fundamento:** [Parnas (1972)](https://doi.org/10.1145/361598.361623).

### Docs as Code

A documentação participa do fluxo de desenvolvimento com controle de versão, revisão e validação. Isso facilita mudanças coordenadas e rastreabilidade. Não substitui revisão editorial.

**Evite:** Atualizar uma página fora do repositório sem histórico.

**Prefira:** Alterar comportamento e documentação no mesmo pull request, com CI.

**Como avaliar:** Confirme que o build e os links continuam válidos.

**Fundamento:** [Write the Docs](https://www.writethedocs.org/guide/docs-as-code/).

### Living Documentation

Documentação viva é mantida à medida que o sistema evolui. Defina responsáveis e eventos de atualização, evitando depender de uma revisão futura indefinida.

**Evite:** Manter instruções de versões removidas sem identificação.

**Prefira:** Atualizar o guia quando a interface mudar e indicar compatibilidade.

**Como avaliar:** Execute exemplos e revise páginas afetadas a cada mudança.

**Fundamento:** [Docs for Developers](https://docsfordevelopers.com/).

### Consistency

Consistência reduz reaprendizado. Use termos e padrões equivalentes para conceitos equivalentes. Não force uniformidade quando os objetivos das páginas forem distintos.

**Evite:** Alternar projeto, espaço e coleção para a mesma entidade sem explicação.

**Prefira:** Escolher um termo canônico e explicitar sinônimos quando necessário.

**Como avaliar:** Revise títulos, rótulos e termos em páginas relacionadas.

**Fundamento:** [Nielsen, consistência e padrões](https://www.nngroup.com/articles/ten-usability-heuristics/).

### Topic-based Authoring

Organize páginas por assuntos delimitados que possam ser encontrados e reutilizados. Um tópico deve ter propósito e contexto próprio, não ser um fragmento arbitrário.

**Evite:** Dividir um manual em Parte 1, Parte 2 e Parte 3.

**Prefira:** Criar páginas Instalar, Configurar e Solucionar erros.

**Como avaliar:** Abra um tópico diretamente e confirme que seu propósito é claro.

**Fundamento:** [Baker](https://xmlpress.net/publications/eppo/).

### Structured Authoring

Adote uma estrutura previsível de acordo com o tipo de conteúdo. Um guia pode incluir requisitos, ações e confirmação, enquanto uma referência descreve opções. Não imponha um formulário idêntico para tudo.

**Evite:** Obrigar uma referência de opções a contar uma história de aprendizado.

**Prefira:** Definir modelos distintos para guias e referência.

**Como avaliar:** Revise se cada seção tem uma função no tipo escolhido.

**Fundamento:** [The Good Docs Project](https://www.thegooddocsproject.dev/).

### Every Page Is Page One (EPPO)

Baker trata a entrada direta por busca e hipertexto como parte fundamental da documentação. Cada página deve situar o leitor e permitir que avance sem ler um livro linear.

**Evite:** Começar um guia com Como vimos anteriormente, sem indicar o contexto.

**Prefira:** Nomear o produto, a tarefa e os requisitos e ligar a páginas relacionadas.

**Como avaliar:** Teste acesso direto de uma busca.

**Fundamento:** [Mark Baker](https://xmlpress.net/publications/eppo/).

### Minimalist Instruction

Carroll propõe aprendizagem por atividades significativas e apoio à recuperação de erros. Não se limita a instruções curtas. O objetivo é facilitar ação e aprendizagem.

**Evite:** Dar um manual completo antes de permitir a primeira atividade.

**Prefira:** Oferecer uma tarefa pequena e segura, com feedback e recuperação de falhas.

**Como avaliar:** Teste se o aprendiz consegue agir e entender o resultado.

**Fundamento:** [John Carroll](https://mitpress.mit.edu/9780262031639/the-nurnberg-funnel/).

### Content Design

Comece pela necessidade do usuário e escolha o formato adequado. Nem toda necessidade exige um artigo novo. Às vezes um link, mensagem de erro ou exemplo resolve melhor.

**Evite:** Criar uma página porque uma equipe quer divulgar uma funcionalidade.

**Prefira:** Identificar a tarefa e criar um conteúdo que permita concluí-la.

**Como avaliar:** Valide a necessidade com pesquisa ou evidência de uso.

**Fundamento:** [GOV.UK](https://www.gov.uk/guidance/content-design).

### Task-based Documentation

Um guia prático orienta uma tarefa específica que o leitor já deseja executar. Deve incluir condições, sequência e resultado, sem virar referência enciclopédica.

**Evite:** Um guia de publicação que enumera todas as opções do MkDocs.

**Prefira:** Um guia que explica como publicar e confirmar o site no GitHub Pages.

**Como avaliar:** Execute o procedimento em condições equivalentes às do leitor.

**Fundamento:** [Diátaxis, How-to guides](https://diataxis.fr/how-to-guides/).

### Diátaxis

O framework distingue tutoriais de aprendizagem, guias orientados a tarefas, referência para consulta e explicação para entendimento. A escolha depende da necessidade e do contexto, não apenas do formato Markdown.

**Evite:** Misturar a descrição de todas as opções em um tutorial introdutório.

**Prefira:** Mostrar opções necessárias ao exercício e ligar à referência completa.

**Como avaliar:** Pergunte qual necessidade dominante a página atende.

**Fundamento:** [Daniele Procida](https://diataxis.fr/).

## Continue por aqui

- [Diátaxis](diataxis.md)
- [Quality gates](qualidade.md)
- [Como aplicar a metodologia](aplicar-metodologia.md)
