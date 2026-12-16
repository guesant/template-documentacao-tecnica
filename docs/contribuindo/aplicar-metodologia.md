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

## Estudo de caso: reorganize um README

Considere o Atlas, projeto fictício de organização de arquivos. Seu README
original apresenta histórico, dependências, instalação para várias
plataformas, todos os parâmetros, arquitetura e contribuição em ordem
cronológica. Um visitante precisa ler grande parte do conteúdo para
encontrar o primeiro comando.

### Inventário e destinos

| Conteúdo original | Destino canônico | O que preservar na entrada |
| --- | --- | --- |
| Problema resolvido | README | Proposta de valor verificável |
| Instalações por plataforma | Guia de instalação | Caminho representativo e requisitos |
| Primeiro uso | Tutorial | Exemplo com resultado esperado |
| Opções de linha de comando | Referência | Link para consultar opções |
| Decisões de implementação | Explicação | Link para arquitetura |
| Fluxo de colaboração | Contributing | Link para contribuir |
| Versões e compatibilidade | Releases | Link e restrições essenciais |

### Reescreva pela intenção

Antes, o visitante escolhe entre nomes de módulos. Depois, escolhe entre
instalar, experimentar, aprender, consultar ou contribuir. Essa mudança
aplica [arquitetura da informação](arquitetura-da-informacao.md) e
[Progressive Disclosure](readme.md).

```mermaid
flowchart LR
    A[Entrada do Atlas] --> B[Primeiro resultado]
    A --> C[Instalação]
    A --> D[Referência]
    A --> E[Arquitetura]
    A --> F[Colaboração]
    B --> C
    C --> D
```

O exemplo da entrada precisa indicar um requisito, um comando e o
resultado observável. Como o Atlas é fictício, não publique seus
comandos como instruções reais.

### Teste comparativo

Use as mesmas tarefas antes e depois da reorganização, sem indicar os
caminhos corretos ao participante. Registre o contexto, o resultado
e as dificuldades. Não faça afirmações de melhoria sem observação.

| Tarefa | Critério de sucesso |
| --- | --- |
| Identificar o valor | Explicar problema e benefício com as próprias palavras |
| Instalar | Localizar requisitos e seguir o procedimento correto |
| Experimentar | Obter o resultado previsto |
| Consultar uma opção | Localizar sua definição e restrições |
| Contribuir | Encontrar o fluxo de colaboração |

Registre tempo, conclusão, erros de navegação e solicitações de ajuda.
Compare a proporção de tarefas concluídas e o tempo até o primeiro
resultado entre condições equivalentes. Não ignore desistências.

## Continue por aqui

- [Arquitetura da informação](arquitetura-da-informacao.md)
- [Engenharia da documentação](engenharia-da-documentacao.md)
- [Bibliografia temática](bibliografia.md)
