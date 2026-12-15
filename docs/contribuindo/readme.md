# README como página de entrada

O README deve explicar o valor do projeto, permitir uma primeira experiência
e encaminhar o leitor para o recurso que resolve sua necessidade.

## Escolha a abordagem

README as a Landing Page descreve a função de apresentação. Minimalist README
enfatiza concisão. Documentation Gateway enfatiza acesso à documentação.
Navigation-first README prioriza destinos. Pitch-first README prioriza a
proposta de valor. São descrições complementares, não normas universais.

A proposta deste template combina essas abordagens com Progressive Disclosure:
revele detalhes quando o leitor precisar deles. Preserve informações críticas
de segurança e requisitos indispensáveis antes da ação.

```mermaid
flowchart TD
    A[README] --> B[Experimentar]
    A --> C[Documentação]
    A --> D[Distribuição]
    A --> E[Comunidade]
    A --> F[Governança]
```

## Estrutura recomendada

Comece com nome, banner opcional, descrição e badges úteis. Explique o
problema, público e benefício em poucas frases. Apresente um Quick Start
testável e um exemplo representativo. Depois, ofereça destinos por intenção.

| Intenção | Destino |
| --- | --- |
| Quero instalar | Instalação ou Downloads |
| Quero experimentar | Quick Start e exemplos |
| Quero aprender | Tutoriais e documentação |
| Quero atualizar | Releases e changelog |
| Quero entender o código | Código-fonte e arquitetura |
| Quero contribuir | Contributing, issues e pull requests |
| Quero discutir | Discussions ou canal oficial |
| Quero reportar vulnerabilidade | Política de segurança |
| Quero apoiar | Sponsors, quando disponível |
| Quero reutilizar | Licença |

Não invente destinos indisponíveis. O banner não deve substituir a descrição.
Badges devem informar estado, versão ou licença, não decorar.

## Exemplo de transformação

Antes: um README contém vinte comandos de instalação para sistemas
diferentes, todas as opções de configuração e a história do projeto.

Depois: mantenha um caminho de instalação representativo, indique os
requisitos e mova as demais plataformas para um guia de instalação. Mova
opções para referência e decisões históricas para explicações. Preserve
links diretos para essas páginas.

Exemplo fictício de estrutura Markdown:

```markdown
# Atlas

Organize arquivos locais por projeto sem alterar os originais.

[Documentação](docs/index.md) | [Downloads](downloads.md)

## Quick Start

Instale o Atlas pelo guia de instalação e execute atlas scan ./projetos.

## Examples

O comando lista os projetos encontrados sem modificar arquivos.

## Explore

- [Instalar em outras plataformas](docs/install.md)
- [Consultar opções](docs/reference.md)
- [Entender a arquitetura](docs/architecture.md)
- [Contribuir](CONTRIBUTING.md)

## License

Consulte LICENSE.
```

Os caminhos e comandos desse exemplo são ilustrativos. Substitua-os por
recursos reais e verifique os resultados antes de publicar.

## Critérios de aceitação

O leitor deve conseguir identificar o benefício, escolher um caminho e
obter o primeiro resultado sem ler um manual completo. Não imponha um
limite arbitrário de linhas. Meça a utilidade, não apenas o comprimento.

## Continue por aqui

- [Arquitetura da informação](arquitetura-da-informacao.md)
- [Como aplicar a metodologia](aplicar-metodologia.md)
- [Bibliografia temática](bibliografia.md)
