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

## Continue por aqui

- [Diátaxis](diataxis.md)
- [Quality gates](qualidade.md)
- [Como aplicar a metodologia](aplicar-metodologia.md)
