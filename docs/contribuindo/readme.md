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

## Fundamentos em detalhe

Os exemplos a seguir são aplicações propostas pelo template. As fontes
sustentam os conceitos, não necessariamente cada decisão de implementação.

### README as a Landing Page

É a página inicial do repositório. Precisa acolher quem chega sem contexto, oferecer uma visão do produto e apontar os caminhos seguintes. Não substitui o manual.

**Evite:** Abrir com a história de todas as versões.

**Prefira:** Abrir com o problema resolvido, um exemplo e links de instalação e documentação.

**Como avaliar:** Verifique se alguém consegue explicar o projeto após ler somente o início.

**Fundamento:** [The Turing Way](https://book.the-turing-way.org/project-design/pd-overview/project-repo/project-repo-readme/).

### Minimalist README

O minimalismo reduz a quantidade de conteúdo sem reduzir o valor entregue. O critério é a relevância para a primeira visita, não a quantidade de linhas.

**Evite:** Retirar requisitos essenciais para deixar a página curta.

**Prefira:** Manter requisitos do primeiro comando e delegar opções avançadas ao manual.

**Como avaliar:** Teste se o primeiro uso continua possível e seguro.

**Fundamento:** [Nielsen, Be Succinct](https://www.nngroup.com/articles/be-succinct-writing-for-the-web/).

### Documentation Gateway

Uma porta de entrada conecta informações mantidas em locais especializados. O README deve ajudar a escolher o destino, mesmo quando a documentação tem busca própria.

**Evite:** Disponibilizar somente um link genérico para o site.

**Prefira:** Oferecer links específicos para instalação, configuração, referência e solução de problemas.

**Como avaliar:** Cada caminho deve levar a conteúdo que realmente responde à intenção.

**Fundamento:** [GitHub Docs](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes).

### Navigation-first README

A organização prioriza o percurso do visitante. A expressão é uma síntese deste template, não o nome de uma norma. Mostre destinos no vocabulário do leitor e preserve contexto suficiente para escolher.

**Evite:** Ordenar seções pelo nome dos pacotes internos.

**Prefira:** Agrupar ações em experimentar, instalar, aprender e colaborar.

**Como avaliar:** Peça a um leitor que encontre a instalação sem explicar a estrutura do código.

**Fundamento:** [Rosenfeld, Morville e Arango](https://www.oreilly.com/library/view/information-architecture-4th/9781491913529/).

### Pitch-first README

O início esclarece por que o projeto merece atenção. O resumo funciona como uma proposta de valor verificável, não como publicidade. Explique o benefício e o limite real do software.

**Evite:** A melhor ferramenta revolucionária do mercado.

**Prefira:** Organize arquivos locais por projeto sem mover os originais.

**Como avaliar:** Compare a promessa com um exemplo executável.

**Fundamento:** [The Art of README](https://github.com/hackergrrl/art-of-readme).

### Progressive Disclosure no README

A primeira camada fornece a informação para decidir ou agir. A próxima camada contém alternativas e detalhes. Não obrigue todos a ler todas as opções, mas nunca adie riscos necessários à decisão.

**Evite:** Mostrar cinquenta opções de configuração antes do primeiro comando.

**Prefira:** Mostrar um comando seguro e um link para a referência completa.

**Como avaliar:** Teste o fluxo básico e o caminho avançado separadamente.

**Fundamento:** [Nielsen Norman Group](https://www.nngroup.com/articles/progressive-disclosure/).

## Continue por aqui

- [Arquitetura da informação](arquitetura-da-informacao.md)
- [Como aplicar a metodologia](aplicar-metodologia.md)
- [Bibliografia temática](bibliografia.md)
