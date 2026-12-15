# Contribuindo com esta documentação

Esta aba é para quem escreve ou revisa documentação, não para quem só está
consultando. Aqui ficam as regras: por que a estrutura é assim, qual voz e
tom usar, quais convenções de escrita seguir e como escrever uma página
nova.

Esta aba faz parte permanente do template. É o guia de estilo vivo do seu
projeto de documentação. Ao adotar o template, **edite este conteúdo para o
seu contexto** (adicione, remova ou reescreva regras conforme a sua equipe
decidir), em vez de apagá-lo. `docs/documentacao/tutoriais/`, `docs/documentacao/guias-como-fazer/`,
`docs/documentacao/referencia/` e `docs/documentacao/explicacoes/` são onde o conteúdo do seu projeto
vive. Esta aba é onde ficam as regras de como escrevê-lo.

## Como este guia foi construído

Nada aqui foi inventado do zero. Assim como um artigo acadêmico revisa e
credita a literatura em que se apoia, este guia sintetiza, em português e
com paráfrase própria, nunca cópia, frameworks e guias de estilo já
publicados e amplamente adotados: [Diátaxis](referencias.md#diataxis), os
guias de estilo de [Google](referencias.md#google-style),
[Microsoft](referencias.md#microsoft-style), [GitLab](referencias.md#gitlab-style),
[Kubernetes](referencias.md#k8s-style) e [GOV.UK](referencias.md#gov-uk), as
[Plain Language Guidelines](referencias.md#plain-language), o vocabulário de
obrigatoriedade de [RFC 2119](referencias.md#rfc2119), as práticas
coletivas do [Write the Docs](referencias.md#write-the-docs) e do
[The Good Docs Project](referencias.md#good-docs-project), e o
[manual de estilo da Wikipédia sobre links](referencias.md#wikipedia-linking)
para a convenção de hipertexto liberal usada em toda esta seção. Cada
regra prática nas páginas a seguir cita de onde vem. A lista completa e as
fontes primárias estão em [Referências](referencias.md).

## Como as páginas se encaixam

```mermaid
flowchart TD
    A[Por que Diátaxis] --> B[Voz e tom]
    B --> C[Convenções de escrita]
    C --> D[Como escrever documentação]
    D --> E[Quality gates]
    E --> F[Referências]

    click A "diataxis/" "Por que a documentação é organizada em quatro tipos"
    click B "voz-e-tom/" "Voz e tom"
    click C "convencoes-de-escrita/" "Convenções de escrita"
    click D "como-escrever-documentacao/" "Como escrever documentação"
    click E "qualidade/" "Quality gates"
    click F "referencias/" "Referências"
```

## Páginas

- [Por que a documentação é organizada em quatro tipos](diataxis.md): o
  raciocínio estrutural (Diátaxis).
- [Voz e tom](voz-e-tom.md): a personalidade da escrita, com exemplos de
  antes e depois.
- [Convenções de escrita](convencoes-de-escrita.md): regras objetivas,
  com níveis de obrigatoriedade (DEVE, DEVERIA, PODE).
- [Como escrever uma página de documentação](como-escrever-documentacao.md):
  passo a passo prático, com checklist de autorrevisão.
- [Quality gates](qualidade.md): como as regras acima são verificadas
  automaticamente (lint, ortografia, tipografia).
- [Referências](referencias.md): bibliografia completa desta seção.

## Escolha pelo que você quer fazer

| Intenção | Destino |
| --- | --- |
| Criar um README conciso | [README como página de entrada](readme.md) |
| Melhorar a navegação | [Arquitetura da informação](arquitetura-da-informacao.md) |
| Melhorar a legibilidade | [Redação e design](redacao-e-design.md) |
| Reduzir duplicação | [Engenharia da documentação](engenharia-da-documentacao.md) |
| Reorganizar um repositório | [Como aplicar a metodologia](aplicar-metodologia.md) |
| Estudar livros e guias | [Bibliografia temática](bibliografia.md) |

## Continue por aqui

- Comece por [Por que a documentação é organizada em quatro tipos](diataxis.md).
- [Voltar ao início](../index.md).
