O arquivo `trab-acad.cls` define todos os elementos e configuração da aparência exigidos pela Norma ABNT NBR 14724, descrito em [Norma para trabalhos acadêmicos](https://github.com/bitsforchange/latex/wiki/Norma-para-trabalhos-acad%C3%AAmicos).

A classe `trab-acad` foi desenvolvida em cima da classe de livro do LaTeX (`book.cls`).
Assim, muitas definições foram mantidas, alterando-se somente a aparência para o formato desejado.
Isto foi feito para que o propósito de se aprender LaTeX vá além de se utilizar o modelo `trab-acad.cls`.

## Funções "nativas"

A seguinte tabela informa quanto aos comandos reutilizados e os descartados do modelo de livro padrão.

| opção | comando "nativo" | descrição | informações obrigatórias | informações opcionais |
|---|---|---|---|---|
|:heavy_check_mark:| `\title{}` |  |  |  |
|:x:| `\author{}` |  |  |  |
|:heavy_plus_sign:| `\author{}{}{}` |  |  |  |
|:x:| `\date{}` |  |  |  |
|:heavy_plus_sign:| `\data{}{}{}` |  |  |  |
|:heavy_check_mark:| `\maketitle` |  |  |  |
|:heavy_check_mark:| `\frontmatter` |  |  |  |
|:heavy_check_mark:| `\mainmatter` |  |  |  |
|:heavy_check_mark:| `\backmatter` |  |  |  |
|:heavy_check_mark:| `\tableofcontents` |  |  |  |
|:heavy_check_mark:| `\listoffigures` |  |  |  |
|:heavy_check_mark:| `\listoftables` |  |  |  |
|:heavy_check_mark:| `\begin{abstract}...\end{abstract}` |  |  |  |
|:heavy_check_mark:| `\bibliography{}` |  |  |  |
|:heavy_check_mark:| `\appendix` |  |  |  |
|:heavy_check_mark:| `\chapter{}` |  |  |  |
|:heavy_plus_sign:| `\chapter*{}` |  |  |  |
|:heavy_check_mark:| `\section{}` |  |  |  |
|:heavy_check_mark:| `\section*{}` |  |  |  |
|:heavy_check_mark:| `\subsection{}` |  |  |  |
|:heavy_check_mark:| `\subsection{}*` |  |  |  |
|:heavy_check_mark:| `\subsubsection{}` |  |  |  |
|:heavy_check_mark:| `\subsubsection*{}` |  |  |  |
|:interrobang:| `\begin{figure}[]...\end{figure}` |  |  |  |
|:interrobang:| `\begin{table}[]...\end{table}` |  |  |  |
|:interrobang:| `\begin{equation}[]...\end{equation}` |  |  |  |
|:interrobang:| `\caption{}` |  |  |  |
|:heavy_check_mark:| `\label{}` |  |  |  |
|:interrobang:| `\source{}` |  |  |  |
|:heavy_check_mark:| `\footnote{}` |  |  |  |

## Pacotes adicionados

A lista de pacotes utilizados e já disponibilizados para uso de seus recursos encontra-se a seguir.
Providenciar estes pacotes "pré-instalados" é uma forma de abstrair as dificuldades de os utilizar posteriormente, permitindo que os usuários se dediquem ao conteúdo do trabalho ao invés de assuntos meramente técnicos do LaTeX.
Além de permitir criar as seguintes funções adicionais.

## Funções adicionais

A Norma informa quanto aos demais elementos essenciais para um documento de trabalho acadêmico.
Os que não puderam ser ajustados a partir das funções já existentes foram criados.
Diferente daqueles, estes estão em português (na maioria dos casos).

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
| `\printglossary` |  |  |  |
| `\printsymbols` |  |  |  |
| `\annex` |  |  |  |
| `\printindex` |  |  |  |

# Referências

- BRAAMS, J. **Standard Document Classes for LATEX version 2e**. Ago, 2019. The LaTeX Project: Core Documentation. Disponível em: <https://www.latex-project.org/help/documentation/>. Acesso em 20 de nov de 2019.
- The LaTeX Project. **LATEX 2ε for class and package writers**. Fev, 2006. Core Documentation. Disponível em: <https://www.latex-project.org/help/documentation/>. Acesso em 20 de nov de 2019.