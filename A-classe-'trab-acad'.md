O arquivo `trab-acad.cls` define todos os elementos e configuração da aparência exigidos pela Norma ABNT NBR 14724, descrito em [Norma para trabalhos acadêmicos](https://github.com/bitsforchange/latex/wiki/Norma-para-trabalhos-acad%C3%AAmicos).

A classe `trab-acad` foi desenvolvida em cima da classe de livro do LaTeX (`book.cls`).
Assim, muitas definições foram mantidas, alterando-se somente a aparência para o formato desejado.
Isto foi feito para que o propósito de se aprender LaTeX vá além de se utilizar o modelo `trab-acad.cls`.

## Funções "nativas"

A seguinte tabela informa quanto aos comandos reutilizados, tanto mantidos (:heavy_check_mark:) quanto remodelados (:heavy_plus_sign:), e os descartados (:x:) do modelo de livro padrão.

| opção | comando "nativo" | descrição | informações obrigatórias | informações opcionais |
|---|---|---|---|---|
|:heavy_check_mark:| `\title{}` | Define o título do documento. | Deve estar no preâmbulo. | Um subtítulo pode ser definido criando-se um parágrafo (escrevendo `\\`). |
|:x:| `\author{}` | Define pelo menos um autor. | Deve estar no preâmbulo. | Utiliza-se `\and` para identificar mais de um autor. |
|:heavy_plus_sign:| `\author{}{}{}` | Define somente um autor. :disappointed: | Deve estar no preâmbulo. Os campos se referem ao primeiro nome, sobrenome e abreviação para citação. |  |
|:x:| `\date{}` | Define a data do documento. Não é utilizada pela nova classe. | Deve estar no preâmbulo. Qualquer formato de data é aceito. | Para separar em dia, mês e ano necessita de pacote adicional, por isso optou-se por criar um comando personalizado. |
|:heavy_plus_sign:| `\data{}{}{}` | Substitui a função `\date{}`. | Deve estar no preâmbulo. Os campos se referem ao dia, mês e ano. |  |
|:heavy_check_mark:| `\maketitle` | Cria a capa do documento. | Deve estar na parte textual, após as informações de autoria. |  |
|:heavy_check_mark:| `\frontmatter` | Define o formato das páginas pré-textuais. | Deve estar após `\maketitle` e antes dos textos pré-textuais. |  |
|:heavy_check_mark:| `\mainmatter` | Define o formato das páginas textuais. | Deve estar após os textos pré-textuais e antes dos textos textuais. |  |
|:heavy_check_mark:| `\backmatter` | Define o formato das páginas pós-textuais. | Deve estar após os textos textuais e antes dos textos pós-textuais. |  |
|:heavy_check_mark:| `\tableofcontents` | Cria o sumário. | Elemento pré-textual. |  |
|:heavy_check_mark:| `\listoffigures` | Cria a lista de figuras. | Elemento pré-textual. |  |
|:heavy_check_mark:| `\listoftables` | Cria a lista de tabelas. | Elemento pré-textual. |  |
|:heavy_plus_sign:| `\begin{abstract}...\end{abstract}` | Cria o resumo na inglês estrangeira definida nas opções da classe. | Elemento pré-textual. | Uma das alternativas: alemão, espanhol, inglês, italiano e francês. |
|:heavy_check_mark:| `\bibliography{}` | Cria a bibliografia. | Elemento pós-textual. Deve-se indicar em qual(is) arquivo(s) estão as referências (arquivo `.bib`). | Para utilizar mais de um arquivo, deve-se separá-los por vírgula, sem espaços. |
|:heavy_check_mark:| `\appendix` | Inicia o ambiente de apêndice. Cada capítulo após este comando será um novo apêndice. | Elemento pós-textual. Deve-se informar o(s) apêndice(s) pelo comando `\chapter{}`. |  |
|:heavy_check_mark:| `\chapter{}` | Inicia um novo capítulo textual ou pós-textual (apêndices e anexos). | Informar o título do capítulo. |  |
|:heavy_plus_sign:| `\chapter*{}` | Inicia um novo capítulo não numerado e não incluído no sumário. Está sendo utilizado somente para criar os elementos pré e pós-textuais. |  | Não deve ser utilizado na parte textual. |
|:heavy_check_mark:| `\section{}` | Inicia uma nova seção de um capítulo. | Informar o título da seção. |  |
|:heavy_check_mark:| `\section*{}` | Inicia uma nova seção de um capítulo, porém não numerada e não incluída no sumário. | Informar o título da seção. |  |
|:heavy_check_mark:| `\subsection{}` | Inicia uma nova subseção de um capítulo. | Informar o título da subseção. |  |
|:heavy_check_mark:| `\subsection{}*` | Inicia uma nova subseção de um capítulo, porém não numerada e não incluída no sumário. | Informar o título da subseção. |  |
|:heavy_check_mark:| `\subsubsection{}` | Inicia uma nova sub-subseção de um capítulo. | Informar o título da sub-subseção. |  |
|:heavy_check_mark:| `\subsubsection*{}` | Inicia uma nova sub-subseção de um capítulo, porém não numerada e não incluída no sumário. | Informar o título da sub-subseção. |  |
|:interrobang:| `\begin{figure}[]...\end{figure}` | Permite inserir figuras. |  | `\caption{}`, `\label{}`, `\source{}`, informações de posição na página informadas dentro dos colchetes. |
|:interrobang:| `\begin{table}[]...\end{table}` | Permite inserir tabelas. |  | `\caption{}`, `\label{}`, `\source{}`, informações de posição na página informadas dentro dos colchetes. |
|:interrobang:| `\begin{equation}[]...\end{equation}` | Permite inserir equações. |  | `\label{}` |
|:interrobang:| `\caption{}` | Legenda de alguma coisa. Texto sucinto e descritivo do assunto em questão. | Deve estar dentro dos ambientes de figura ou tabela. |  |
|:heavy_check_mark:| `\label{}` | Cria o link para referência cruzada com alguma coisa. | Deve ser identificado de forma única ao longo do documento. Deve estar dentro dos ambientes de figura, tabela ou equação.|  |
|:interrobang:| `\source{}` | Indica de onde foi retirada a informação. | Deve estar dentro dos ambientes de figura ou tabela. |  |
|:heavy_check_mark:| `\footnote[]{}` | Cria uma nota de rodapé. | Deve ser inserido junto ao texto onde se quer que o indicador apareça. O conteúdo dentro das chaves aparecerá como nota de rodapé. | O conteúdo entre colchetes pode ser o indicador sobre-escrito da nota, numeral ou alfabético. Pode-se utilizar também o comando `\footnotemark[]` para marcar o indicador no texto. |

## Pacotes adicionados

A lista de pacotes utilizados e já disponibilizados para uso de seus recursos encontra-se a seguir.
Providenciar estes pacotes "pré-instalados" é uma forma de abstrair as dificuldades de os utilizar posteriormente, permitindo que os usuários se dediquem ao conteúdo do trabalho ao invés de assuntos meramente técnicos do LaTeX.
Além de permitir criar as seguintes funções adicionais.

## Funções adicionais

A Norma informa quanto aos demais elementos essenciais para um documento de trabalho acadêmico.
Os que não puderam ser ajustados a partir das funções já existentes foram criados.
Diferente daqueles, estes estão em português (na maioria dos casos).

### Disponibilizadas por pacotes

| comando adicionais | descrição | informações obrigatórias | informações opcionais | pacote |
|---|---|---|---|---|
| `\begin{equation*}[]...\end{equation*}` | Permite inserir equações não numeradas. *não aparece na lista de equações?* |  |  | `asmath`? |
| `\printglossary` |  |  |  |  |
| `\printsymbols` |  |  |  |  |
| `\printindex` |  |  |  |  |
| `\href{}{}` |  |  |  |  |

### Criadas para atender a norma

| comando adicionais | descrição | informações obrigatórias | informações opcionais |
|---|---|---|---|
| `\logoimg{}` |  |  |  |
| `\cidade{}` |  |  |  |
| `\IES{}{}{}{}` |  |  |  |
| `\advisor{}` |  |  |  |
| `\coadvisor{}` |  |  |  |
| `\folhaderosto` |  |  |  |
| `\fichacatalografica{}` |  |  |  |
| `\begin{folhadeaprovacao}...\end{folhadeaprovacao}` |  |  |  |
| `\begin{errata}...\end{errata}` |  |  |  |
| `\begin{dedicatoria}...\end{dedicatoria}` |  |  |  |
| `\begin{agradecimentos}...\end{agradecimentos}` |  |  |  |
| `\begin{epigrafe}...\end{epigrafe}` |  |  |  |
| `\begin{resumo}...\end{resumo}` |  |  |  |
| `\annex` |  |  |  |


# Estrutura do código

Segue a seguinte ordenação.

## Identificação da classe

Informações sobre licença, nome da classe, localização da classe no diretório e versão necessária do LaTeX.

## Declarações preliminares

Define-se:
- as variáveis utilizadas pela classe,
- as mensagens de erro e avisos,
- a configuração da fonte do texto (caso não se utilize a determinada por outra classe),
- a classe base do documento e suas configurações de papel e estrutura textual,
- os pacotes necessários e suas respectivas configurações.

## Opções

Declara-se as opções disponíveis para a classe desenvolvida.

## Mais declarações

Define-se a configuração dos idiomas e as demais configurações de aparência do documento que necessitam dos pacotes definidos anteriormente.
Assim como os comandos disponibilizados pela classe, tanto os novos, quanto os subscritos.

# Referências

- BRAAMS, J. **Standard Document Classes for LATEX version 2e**. Ago, 2019. The LaTeX Project: Core Documentation. Disponível em: <https://www.latex-project.org/help/documentation/>. Acesso em 20 de nov de 2019.
- The LaTeX Project. **LATEX 2ε for class and package writers**. Fev, 2006. Core Documentation. Disponível em: <https://www.latex-project.org/help/documentation/>. Acesso em 20 de nov de 2019.