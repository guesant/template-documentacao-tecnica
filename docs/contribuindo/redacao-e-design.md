# Redação, design e carga cognitiva

Escreva para que uma pessoa ocupada consiga localizar, compreender e usar
a informação correta. Concisão não significa omitir requisitos ou riscos.

## Princípios de redação

| Conceito | Aplicação |
| --- | --- |
| Inverted Pyramid | Comece pela conclusão ou resultado, depois explique detalhes. |
| Front-loading | Coloque a informação distintiva no início do título ou frase. |
| Plain Language | Use linguagem familiar, precisa e direta. |
| Content Minimalism | Retire conteúdo que não ajuda a alcançar o objetivo. |
| Conciseness | Elimine redundância sem perder significado. |
| Chunking | Agrupe informações em unidades temáticas coerentes. |
| Scannable Content | Use títulos informativos e parágrafos legíveis. |
| Audience-centered Writing | Ajuste linguagem e contexto ao público. |
| User-centered Documentation | Escolha conteúdos a partir de necessidades e testes. |
| Value Proposition | Explique o benefício, o público e o problema resolvido. |
| Show, Don't Tell | Demonstre o resultado com exemplos concretos. |
| Accessibility | Use texto alternativo, links claros e estrutura semântica. |

## Psicologia cognitiva e design

| Conceito | Aplicação |
| --- | --- |
| Cognitive Load Theory | Evite exigir conhecimento irrelevante para a tarefa atual. |
| Cognitive Load Reduction | Divida tarefas complexas e forneça contexto no momento certo. |
| Occam's Razor | Prefira a estrutura suficiente com menos hipóteses e complexidade. |
| Hick-Hyman Law | Agrupe escolhas para reduzir esforço de decisão, sem ocultar destinos úteis. |
| Gestalt: Proximity | Aproxime elementos relacionados. |
| Gestalt: Similarity | Apresente funções equivalentes de modo consistente. |
| Gestalt: Common Region | Delimite grupos relacionados visualmente. |
| Visual Hierarchy | Diferencie títulos, conteúdo, ações e informações secundárias. |
| Signal-to-Noise Ratio | Remova elementos que competem com informações relevantes. |
| Aesthetic and Minimalist Design | Evite conteúdo e decoração sem função. |
| Serial Position Effect | Considere a posição de informações importantes, sem presumir efeito universal. |

Esses conceitos orientam escolhas, não constituem fórmulas universais.
Valide a organização com leitores reais. Não esconda alertas relevantes
para obter uma aparência minimalista.

```mermaid
flowchart LR
    A[Resultado] --> B[Contexto essencial]
    B --> C[Exemplo]
    C --> D[Detalhes sob demanda]
```

## Antes e depois

Antes: "O processo de inicialização do mecanismo de publicação poderá ser
realizado mediante a execução do comando apresentado a seguir."

Depois: "Execute mkdocs serve para visualizar o site localmente."

Antes: "Clique aqui."

Depois: "Consulte o guia de publicação no GitHub Pages."

Prefira links descritivos e não dependa apenas de cor ou imagens. Ofereça
equivalente textual para diagramas e mantenha a ordem de títulos lógica.

## Fundamentos em detalhe

Os exemplos a seguir são aplicações propostas pelo template. As fontes
sustentam os conceitos, não necessariamente cada decisão de implementação.

### Inverted Pyramid

A pirâmide invertida organiza o texto pela relevância. Comece pela resposta principal, depois apresente contexto e detalhes. Não inverta etapas que precisam ocorrer em ordem.

**Evite:** Começar pela história do servidor antes de explicar como iniciá-lo.

**Prefira:** Dizer primeiro como iniciar e depois explicar como o servidor funciona.

**Como avaliar:** Leia somente o primeiro parágrafo e verifique se responde ao título.

**Fundamento:** [Nielsen](https://www.nngroup.com/articles/inverted-pyramids-in-cyberspace/).

### Front-loading

Coloque a informação distintiva no início de títulos e frases para facilitar leitura seletiva. Títulos semelhantes devem revelar a diferença sem depender da última palavra.

**Evite:** Informações adicionais sobre a configuração do servidor.

**Prefira:** Configurar o servidor.

**Como avaliar:** Leia apenas os títulos para localizar uma tarefa.

**Fundamento:** [GOV.UK](https://www.gov.uk/guidance/content-design).

### Plain Language

Linguagem simples reduz obstáculos sem sacrificar precisão. Use palavras familiares, voz ativa e defina termos técnicos quando necessários.

**Evite:** Proceda à efetivação da inicialização.

**Prefira:** Inicie o servidor.

**Como avaliar:** Peça ao público pretendido que explique a instrução com suas palavras.

**Fundamento:** [Plain Language Guidelines](https://www.plainlanguage.gov/guidelines/).

### Content Minimalism

Selecione conteúdo conforme a necessidade atual. Remova introduções repetidas e detalhes fora de contexto, mas preserve pré-requisitos, recuperação e riscos.

**Evite:** Repetir a história do produto em todos os guias.

**Prefira:** Manter uma explicação histórica e ligar a ela quando relevante.

**Como avaliar:** Pergunte se a remoção impede a execução segura da tarefa.

**Fundamento:** [Carroll, The Nurnberg Funnel](https://mitpress.mit.edu/9780262031639/the-nurnberg-funnel/).

### Conciseness

Concisão reduz palavras e repetições mantendo o significado. É uma propriedade da redação, diferente do escopo do conteúdo.

**Evite:** Para que seja possível realizar a publicação, é necessário executar o comando.

**Prefira:** Execute o comando para publicar.

**Como avaliar:** Compare se as duas versões preservam condições e resultado.

**Fundamento:** [Morkes e Nielsen](https://www.nngroup.com/articles/concise-scannable-and-objective-how-to-write-for-the-web/).

### Chunking

Agrupe elementos relacionados em unidades significativas. O trabalho de Miller sobre memória distingue a organização em unidades da mera quantidade de itens. Não transforma sete em limite universal de navegação.

**Evite:** Uma sequência de instalação, configuração, backup e recuperação sem divisões.

**Prefira:** Seções independentes por etapa, com contexto e transições.

**Como avaliar:** Verifique se cada unidade pode ser entendida sem memorizar informações distantes.

**Fundamento:** [Miller (1956)](https://doi.org/10.1037/h0043158).

### Scannable Content

Leitura seletiva permite localizar informações sem ler toda a página. Títulos descritivos, parágrafos temáticos e exemplos ajudam. Estudos de leitura na web apoiam essa prática, mas padrões variam conforme tarefa.

**Evite:** Um bloco longo sem títulos que mistura requisitos e comandos.

**Prefira:** Títulos Requisitos, Instalação e Verificação, com comandos isolados.

**Como avaliar:** Peça a um leitor que encontre um requisito sem ler todo o texto.

**Fundamento:** [Morkes e Nielsen](https://www.nngroup.com/articles/concise-scannable-and-objective-how-to-write-for-the-web/).

### Audience-centered Writing

Adapte a linguagem ao conhecimento e aos objetivos de um público específico. Um iniciante precisa de contexto que um mantenedor pode dispensar.

**Evite:** Pressupor que todo visitante conhece o sistema de build.

**Prefira:** Explicar os requisitos no tutorial e reservar os detalhes internos para manutenção.

**Como avaliar:** Valide o vocabulário com leitores representativos.

**Fundamento:** [Google Technical Writing](https://developers.google.com/tech-writing).

### User-centered Documentation

Priorize necessidades observadas e teste se os documentos permitem atingir objetivos. A orientação inclui escolha de páginas, não apenas o estilo das frases.

**Evite:** Documentar tudo que a equipe implementou, mas ignorar dúvidas de instalação.

**Prefira:** Criar um guia de instalação a partir de erros recorrentes e testar com novos usuários.

**Como avaliar:** Registre tarefas concluídas e dificuldades, não somente visitas.

**Fundamento:** [GOV.UK Content Design](https://www.gov.uk/guidance/content-design).

### Value Proposition

Uma proposta de valor comunica a quem o produto serve, o problema e o benefício. Deve ser específica e demonstrável, sem promessas absolutas.

**Evite:** Uma solução poderosa e inovadora para todos.

**Prefira:** Publique documentação versionada com validação automática.

**Como avaliar:** Confirme que o exemplo demonstra o benefício prometido.

**Fundamento:** [The Turing Way](https://book.the-turing-way.org/project-design/pd-overview/project-repo/project-repo-readme/).

### Show, Don't Tell

Demonstre uma afirmação por resultado observável. Exemplos devem indicar contexto, entrada e saída esperada. Evite afirmar facilidade sem mostrar como agir.

**Evite:** O programa é extremamente simples de usar.

**Prefira:** Mostre um comando mínimo e o resultado que deve aparecer.

**Como avaliar:** Execute o exemplo a partir de um ambiente limpo.

**Fundamento:** [Google Technical Writing](https://developers.google.com/tech-writing).

### Accessibility

Acessibilidade permite uso por pessoas com diferentes capacidades e tecnologias assistivas. A estrutura semântica, texto alternativo e rótulos claros são essenciais. Não dependa de cor para comunicar estado.

**Evite:** Um diagrama sem alternativa textual e links chamados aqui.

**Prefira:** Descrever o fluxo em texto e usar links que nomeiam destinos.

**Como avaliar:** Teste navegação por teclado e leitura sem imagens.

**Fundamento:** [W3C, WCAG](https://www.w3.org/WAI/standards-guidelines/wcag/).

### Cognitive Load Theory

Sweller estudou como as exigências do processo de resolução podem interferir na aprendizagem. Na documentação, diferencie a dificuldade inerente da tarefa do esforço evitável causado pela apresentação. A aplicação à web é uma adaptação.

**Evite:** Exigir que o iniciante descubra dependências e sintaxe ao mesmo tempo.

**Prefira:** Mostrar um exemplo resolvido com dependências declaradas e depois oferecer variações.

**Como avaliar:** Observe erros e esforço na execução, não apenas tempo de leitura.

**Fundamento:** [Sweller (1988)](https://doi.org/10.1207/s15516709cog1202_4).

### Cognitive Load Reduction

Reduzir carga evitável significa eliminar navegação desnecessária, ambiguidade e dependências de memória. Não significa eliminar conteúdo que a tarefa exige.

**Evite:** Dividir um comando e seus requisitos em páginas distantes.

**Prefira:** Apresentar requisitos e comando juntos, com detalhes opcionais por link.

**Como avaliar:** Teste a tarefa sem fornecer instruções adicionais verbalmente.

**Fundamento:** [Sweller (1988)](https://doi.org/10.1207/s15516709cog1202_4).

### Occam's Razor

A parcimônia recomenda não multiplicar hipóteses ou entidades sem necessidade. Em documentação é uma analogia de projeto, não uma prova de que menos páginas sempre são melhores.

**Evite:** Criar três categorias para o mesmo tipo de instalação.

**Prefira:** Usar uma categoria clara com variantes quando necessárias.

**Como avaliar:** Verifique se cada categoria atende uma necessidade distinta.

**Fundamento:** [Stanford Encyclopedia of Philosophy, Simplicity](https://plato.stanford.edu/entries/simplicity/).

### Hick-Hyman Law

Hick e Hyman estudaram o tempo de reação diante da incerteza entre respostas. Em navegação, agrupar opções pode facilitar a decisão, mas busca, familiaridade e rótulos alteram o resultado. Não há número máximo universal de links.

**Evite:** Uma lista de quarenta destinos com nomes semelhantes.

**Prefira:** Agrupar instalação, uso e contribuição sem esconder opções frequentes.

**Como avaliar:** Compare tempo e acerto na primeira escolha.

**Fundamento:** [Hick (1952) e Hyman (1953)](https://doi.org/10.1080/17470215208416600).

### Gestalt: Proximity

Elementos próximos tendem a ser percebidos como relacionados. Use espaço para indicar relação sem depender apenas de cor.

**Evite:** Separar um título dos links que pertencem a ele e aproximá-lo de outro grupo.

**Prefira:** Manter os links de instalação próximos do título Instalação.

**Como avaliar:** Observe a organização sem ler os rótulos e confirme os grupos.

**Fundamento:** [Wagemans e outros (2012)](https://doi.org/10.1037/a0029333).

### Gestalt: Similarity

Elementos semelhantes tendem a ser agrupados perceptivamente. Use a mesma apresentação para funções equivalentes e distinções significativas para funções diferentes.

**Evite:** Apresentar cada link de documentação com um estilo visual arbitrário.

**Prefira:** Usar o mesmo estilo de link para todos os destinos equivalentes.

**Como avaliar:** Verifique se a aparência não sugere diferenças inexistentes.

**Fundamento:** [Wagemans e outros (2012)](https://doi.org/10.1037/a0029333).

### Gestalt: Common Region

Palmer demonstrou que elementos dentro de uma região comum podem ser percebidos como grupo. Na documentação, um bloco ou seção pode delimitar uma tarefa. Evite regiões decorativas sem significado.

**Evite:** Colocar links de segurança e apoio na mesma caixa sem relação.

**Prefira:** Agrupar requisitos, comando e resultado dentro da seção Quick Start.

**Como avaliar:** Confirme que o agrupamento visual corresponde ao semântico.

**Fundamento:** [Palmer (1992)](https://doi.org/10.1016/0010-0285(92)90014-S).

### Visual Hierarchy

Tamanho, peso, posição e espaçamento indicam prioridade e relação. Em Markdown, use títulos semânticos na ordem correta, não apenas negrito para simular níveis.

**Evite:** Usar títulos do mesmo nível para seções e subtarefas.

**Prefira:** Usar um título principal, seções e subtítulos coerentes.

**Como avaliar:** Confira a estrutura gerada no índice e em leitura assistiva.

**Fundamento:** [Garrett, The Elements of User Experience](https://www.oreilly.com/library/view/the-elements-of/9780321688651/).

### Signal-to-Noise Ratio

A relação sinal e ruído vem da teoria de comunicação. Em design é uma analogia qualitativa entre informação útil e distração, não uma medida física do README.

**Evite:** Vinte badges promocionais antes de qualquer descrição.

**Prefira:** Badges de build e licença com um resumo claro.

**Como avaliar:** Retire elementos sem função e teste se alguma informação relevante foi perdida.

**Fundamento:** [Lidwell e outros, Universal Principles of Design](https://universalprinciplesofdesign.com/books).

### Aesthetic and Minimalist Design

A heurística de Nielsen recomenda evitar informação irrelevante que compete com a necessária. Não exige uma estética específica ou ausência de ilustrações.

**Evite:** Inserir um banner gigantesco que desloca a descrição e o primeiro comando.

**Prefira:** Usar banner opcional e manter o resumo imediatamente visível.

**Como avaliar:** Verifique a página em uma tela pequena.

**Fundamento:** [Nielsen](https://www.nngroup.com/articles/ten-usability-heuristics/).

### Serial Position Effect

Experimentos de recordação livre mostram diferenças de recordação conforme a posição dos itens. Aplicar isso à navegação é uma hipótese de projeto, não garantia de que links finais serão lembrados.

**Evite:** Esconder a ação principal no meio de uma lista extensa.

**Prefira:** Colocar a primeira ação relevante no início e próximos passos ao final.

**Como avaliar:** Teste localização e recordação em tarefas reais.

**Fundamento:** [Murdock (1962)](https://doi.org/10.1037/h0045106).

## Continue por aqui

- [Voz e tom](voz-e-tom.md)
- [Convenções de escrita](convencoes-de-escrita.md)
- [Bibliografia temática](bibliografia.md)
