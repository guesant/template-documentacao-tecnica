# Como aplicar a metodologia a um repositório

Use este guia para transformar uma documentação extensa ou fragmentada
em uma entrada concisa com destinos especializados.

```mermaid
flowchart TD
    A[Inventariar] --> B[Mapear intenções]
    B --> C[Classificar conteúdo]
    C --> D[Reescrever entrada]
    D --> E[Validar]
    E --> F[Manter]
```

## Processo

1. Identifique públicos, tarefas, dúvidas, páginas existentes e lacunas.
2. Mapeie cada intenção para um destino e defina a fonte canônica.
3. Classifique os textos segundo [Diátaxis](diataxis.md). Preserve fatos,
   exemplos, limitações e avisos durante a migração.
4. Reescreva o [README](readme.md) com proposta de valor, primeiro
   resultado, exemplo e links por intenção.
5. Atualize a navegação do site e os links que apontavam para conteúdo
   movido. Preserve redirecionamentos quando aplicável.
6. Execute os [quality gates](qualidade.md) e teste tarefas com leitores
   que não conhecem o projeto.

## Revisão de conteúdo

- O visitante entende o projeto sem conhecer a implementação?
- O primeiro exemplo tem requisitos, comando e resultado esperado?
- Cada link antecipa o destino e funciona?
- Os detalhes possuem fonte canônica e estão atualizados?
- Uma página acessada diretamente tem contexto suficiente?
- Alertas, acessibilidade e limitações foram preservados?

## Avalie o resultado

Observe tempo até o primeiro resultado útil, sucesso das tarefas, buscas
sem resultado, links quebrados e dúvidas recorrentes. Compare antes e
depois com tarefas equivalentes. Não use contagem de palavras como única
métrica. Teste também navegação por teclado e leitura em tela pequena.

## Continue por aqui

- [Arquitetura da informação](arquitetura-da-informacao.md)
- [Engenharia da documentação](engenharia-da-documentacao.md)
- [Bibliografia temática](bibliografia.md)
