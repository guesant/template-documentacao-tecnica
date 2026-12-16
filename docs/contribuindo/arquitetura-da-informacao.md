# Arquitetura da informação e navegação por intenção

Organize o conteúdo pelo resultado que o leitor deseja alcançar, não pelo
organograma da equipe ou pela estrutura interna do código.

## Princípios de navegação

| Conceito | Aplicação |
| --- | --- |
| Information Architecture | Classifique e conecte conteúdos segundo necessidades reais. |
| Hub-and-Spoke Model | Use uma entrada central e páginas especializadas interligadas. |
| Progressive Disclosure | Apresente o essencial e ofereça aprofundamento sob demanda. |
| Information Scent | Use rótulos que antecipem o conteúdo de destino. |
| Findability | Permita localizar algo conhecido por busca ou navegação. |
| Discoverability | Torne visíveis recursos que o leitor ainda não conhece. |
| Task-oriented Navigation | Nomeie caminhos pela tarefa ou resultado desejado. |
| Recognition Rather Than Recall | Exponha opções em vez de exigir memorização. |
| Wayfinding | Mostre contexto, localização e próximos passos. |

Information Foraging Theory explica a busca como uma decisão sobre custo
e benefício de seguir pistas. Um link chamado "Instalar no Linux" oferece
uma pista melhor do que "Saiba mais". Jakob's Law sugere aproveitar
convenções conhecidas. Least Astonishment recomenda evitar surpresas.

## Navegação baseada em valor

Mapeie intenções antes de criar categorias. Um visitante pode querer
avaliar o produto, instalar, resolver um erro, aprender, consultar uma
opção ou colaborar. Cada destino deve entregar o resultado prometido.

```mermaid
flowchart TD
    A[O que você quer fazer?] --> B[Aprender]
    A --> C[Resolver uma tarefa]
    A --> D[Consultar detalhes]
    A --> E[Compreender decisões]
    B --> T[Tutorial]
    C --> G[Guia prático]
    D --> R[Referência]
    E --> X[Explicação]
```

Essa organização complementa [Diátaxis](diataxis.md). A página de entrada
não precisa ser um quinto tipo de documentação. Ela facilita a escolha
entre tipos e recursos externos.

User Journey Mapping identifica etapas, dúvidas, obstáculos e resultados.
Time to First Value (TTFV) mede o intervalo até um resultado útil. Para
este template, o primeiro valor pode ser visualizar o site localmente.

## Exemplo

Evite "Módulo A", "Módulo B" e "Mais informações" quando o visitante não
conhece a implementação. Prefira "Instalar", "Configurar autenticação" e
"Resolver erros de conexão". Preserve nomes técnicos na referência.

## Fundamentos em detalhe

Os exemplos a seguir são aplicações propostas pelo template. As fontes
sustentam os conceitos, não necessariamente cada decisão de implementação.

### Information Architecture

Arquitetura da informação combina organização, rótulos, navegação e busca. A estrutura deve refletir como os leitores formulam problemas, não somente a hierarquia dos arquivos.

**Evite:** Separar páginas em pacotes internos desconhecidos do público.

**Prefira:** Organizar por instalação, uso, configuração e manutenção, preservando nomes de módulos na referência.

**Como avaliar:** Use tarefas reais para avaliar se as categorias são compreensíveis.

**Fundamento:** [Rosenfeld, Morville e Arango](https://www.oreilly.com/library/view/information-architecture-4th/9781491913529/).

### Hub-and-Spoke Model

Uma página central distribui acesso a páginas especializadas. O centro fornece visão geral e os destinos oferecem profundidade e ligações entre si. Não exija retorno ao centro para avançar.

**Evite:** Uma única página com todos os procedimentos ou uma rede sem entrada reconhecível.

**Prefira:** README como entrada, páginas por tarefa e links entre assuntos relacionados.

**Como avaliar:** Abra uma página por busca e confirme que ela oferece contexto e próximos passos.

**Fundamento:** [Baker, Every Page Is Page One](https://xmlpress.net/publications/eppo/).

### Progressive Disclosure

Apresente primeiro opções relevantes ao contexto atual. O leitor escolhe quando aprofundar. É uma técnica de interação adaptada à documentação, não uma obrigação de esconder conteúdo.

**Evite:** Exigir leitura da arquitetura antes de instalar.

**Prefira:** Apresentar requisitos e instalação, com arquitetura disponível por link.

**Como avaliar:** Verifique que avisos críticos não foram adiados.

**Fundamento:** [Nielsen Norman Group](https://www.nngroup.com/articles/progressive-disclosure/).

### Information Scent

A pista de informação é a evidência que permite estimar o valor de um destino antes de segui-lo. Rótulo, contexto e descrição ajudam a formar essa expectativa.

**Evite:** Clique aqui.

**Prefira:** Configurar autenticação por chave SSH.

**Como avaliar:** Pergunte o que o leitor espera encontrar antes de abrir o link.

**Fundamento:** [Pirolli e Card, Information Foraging](https://doi.org/10.1037/0033-295X.106.4.643).

### Findability

É a possibilidade de localizar algo que o leitor procura. Depende de nomes, sinônimos, busca e caminhos coerentes.

**Evite:** Nomear uma página de instalação como Introdução II.

**Prefira:** Usar Instalar no Linux e incluir os termos que o público procura.

**Como avaliar:** Teste buscas com as palavras dos leitores, não somente as da equipe.

**Fundamento:** [Morville, Ambient Findability](https://www.oreilly.com/library/view/ambient-findability/0596007655/).

### Discoverability

É a possibilidade de perceber recursos cuja existência ainda não era conhecida. Diferencia-se da busca por um item conhecido.

**Evite:** Documentar exportação somente em uma referência escondida.

**Prefira:** Mencionar exportação no guia de resultados e ligar à referência.

**Como avaliar:** Observe se visitantes identificam possibilidades relevantes sem serem instruídos.

**Fundamento:** [Norman, The Design of Everyday Things](https://mitpress.mit.edu/9780262525671/the-design-of-everyday-things/).

### Task-oriented Navigation

Organize links pela ação ou objetivo do leitor. Uma mesma tarefa pode envolver vários componentes. O caminho deve refletir o resultado esperado.

**Evite:** Menu com Backend, Worker e Storage para um leitor que quer salvar dados.

**Prefira:** Menu com Criar projeto, Exportar dados e Restaurar cópia.

**Como avaliar:** Verifique se cada rótulo corresponde a um resultado e não apenas a uma equipe.

**Fundamento:** [GOV.UK Content Design](https://www.gov.uk/guidance/content-design).

### Recognition Rather Than Recall

Reconhecer uma opção apresentada exige menos recuperação de memória que lembrar de um nome sem pistas. Mostre escolhas relevantes, exemplos e contexto.

**Evite:** Exigir que o leitor lembre o nome de uma opção apresentada em outro capítulo.

**Prefira:** Mostrar as opções aplicáveis junto da tarefa e ligar à referência.

**Como avaliar:** Teste o procedimento sem pedir memorização entre páginas.

**Fundamento:** [Nielsen, heurística de reconhecimento](https://www.nngroup.com/articles/ten-usability-heuristics/).

### Wayfinding

O leitor precisa saber onde está, como chegou e como continuar. Títulos, hierarquia e links relacionados oferecem orientação mesmo quando a entrada ocorre por busca.

**Evite:** Uma página chamada Configuração sem contexto, sem seção e sem próximos passos.

**Prefira:** Configurar o servidor local, dentro de Guias práticos, com links para requisitos e validação.

**Como avaliar:** Abra a página diretamente e tente localizar a seção relacionada.

**Fundamento:** [Krug, Don't Make Me Think](https://www.stevekrug.com/dont-make-me-think/).

### Information Foraging Theory

Pirolli e Card modelam a busca como seleção de caminhos conforme o valor esperado da informação e o custo de obtê-la. No README, o texto do link funciona como pista. O modelo não garante que um clique seja sempre melhor que dois.

**Evite:** Enviar o visitante a vários índices sem explicar os destinos.

**Prefira:** Apresentar links para tarefas com descrições suficientes para comparar caminhos.

**Como avaliar:** Observe desistências e retornos após escolhas incorretas.

**Fundamento:** [Pirolli e Card (1999)](https://doi.org/10.1037/0033-295X.106.4.643).

### Jakob's Law

Pessoas formam expectativas com experiências anteriores. Reaproveitar convenções conhecidas reduz o esforço de aprender a navegação. É uma orientação de UX, não uma lei física.

**Evite:** Renomear Releases para Cápsulas sem explicar.

**Prefira:** Usar Releases, documentação e contribuição com nomes reconhecíveis.

**Como avaliar:** Teste se novos visitantes entendem os rótulos sem ajuda.

**Fundamento:** [Laws of UX](https://lawsofux.com/jakobs-law/).

### Least Astonishment

Por analogia com projeto de software, evite quebrar expectativas razoáveis. Um link deve levar ao conteúdo anunciado e ações não devem produzir efeitos inesperados.

**Evite:** Um link Instalar leva a uma página de cadastro sem aviso.

**Prefira:** Instalar leva às instruções e explicita se uma conta é necessária.

**Como avaliar:** Compare a expectativa antes do clique com o destino real.

**Fundamento:** [Nielsen, consistência e padrões](https://www.nngroup.com/articles/ten-usability-heuristics/).

### User Journey Mapping

Mapeie a sequência de etapas, dúvidas e obstáculos do leitor, desde a descoberta até a conclusão. Inclua caminhos de erro, não apenas o percurso ideal.

**Evite:** Planejar só a instalação bem-sucedida.

**Prefira:** Mapear descoberta, requisitos, instalação, confirmação e solução de falhas.

**Como avaliar:** Observe usuários executando a tarefa e revise o mapa com evidências.

**Fundamento:** [Nielsen Norman Group](https://www.nngroup.com/articles/journey-mapping-101/).

### Time to First Value (TTFV)

É uma métrica de produto adaptada à documentação. Defina um evento de valor observável e um ponto de início. Neste template, o evento é visualizar o site localmente, não apenas baixar o repositório.

**Evite:** Contar como sucesso o clique em Downloads.

**Prefira:** Medir o tempo da abertura do README até a visualização do site.

**Como avaliar:** Registre também quem não conclui, para não esconder desistências.

**Fundamento:** [Docs for Developers](https://docsfordevelopers.com/).

## Continue por aqui

- [README como página de entrada](readme.md)
- [Redação e design](redacao-e-design.md)
- [Bibliografia temática](bibliografia.md)
