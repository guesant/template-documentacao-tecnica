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

## Continue por aqui

- [README como página de entrada](readme.md)
- [Redação e design](redacao-e-design.md)
- [Bibliografia temática](bibliografia.md)
