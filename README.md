# Tributos e Regimes Fiscais do Brasil

Leis, regulamentos e instruções sobre tributos federais, Simples Nacional, MEI, lucro presumido, lucro real e a reforma do consumo.

## Onde está cada coisa

| Caminho | Conteúdo |
|---|---|
| [llms.txt](llms.txt) | Índice de todas as normas, por tema. Comece por aqui. |
| `textos/markdown/` | Texto completo de cada norma, com metadados no cabeçalho |
| `textos/jsonl/` | Um trecho por linha (artigo, item, súmula ou anexo), para busca semântica e RAG |
| `catalogo/` | Fichas das normas, com o link oficial |
| [organizacao/](organizacao/) | [Qualidade](organizacao/QUALIDADE.md) de cada texto, [pendências](organizacao/PENDENCIAS.md) e [ligações](organizacao/LIGACOES.md) entre as normas |
| [relatorio-coleta.json](relatorio-coleta.json) | Última verificação e falhas |

## Como usar com uma IA

- **Uma norma inteira:** envie o arquivo de `textos/markdown/`.
- **Busca por assunto:** indexe os arquivos de `textos/jsonl/`. Cada linha traz o texto, a hierarquia, a fonte e se o dispositivo está revogado. Veja os [campos](https://github.com/Ep3rii/br-legislacao-nucleo#campos-do-jsonl).
- **Acervo inteiro:** aponte a IA para o `llms.txt`.

Confira o campo `fonte` antes de usar um trecho em documento oficial.

## Atualização

O GitHub Actions verifica as fontes toda semana. Um arquivo só muda quando o texto oficial muda, então o histórico do Git mostra o que foi alterado em cada norma. Falhas ficam em `relatorio-coleta.json`, e o último texto bom é mantido.

## Catálogo

| Arquivo | Normas |
|---|---|
| `catalogo/reforma-consumo.toml` | 2 |
| `catalogo/regimes.toml` | 3 |
| `catalogo/renda.toml` | 6 |
| `catalogo/contribuicoes.toml` | 6 |
| `catalogo/producao-comercio-exterior.toml` | 4 |
| `catalogo/estados-municipios.toml` | 4 |
| `catalogo/processo.toml` | 2 |

Para incluir uma norma, acrescente uma ficha em `catalogo/` e envie. Os campos estão descritos no [br-legislacao-nucleo](https://github.com/Ep3rii/br-legislacao-nucleo).

## Limites

Os regulamentos aprovados por decreto (IR, IPI, IOF, aduaneiro, previdência e processo fiscal) entram só com link: a única cópia disponível para programas é a original, sem as alterações posteriores. As instruções normativas da Receita e a Resolução CGSN nº 140 também entram só com link, porque o sistema de normas da Receita não entrega o texto a programas. Soluções de consulta e convênios de ICMS não são copiados, pelo volume; use o Sijut e o CONFAZ. O Código Tributário Nacional está em [br-leis-federais-codigos](https://github.com/Ep3rii/br-leis-federais-codigos).

A conversão é automática e pode conter erros. Estes textos não substituem a publicação oficial.

## Fontes oficiais

- [Normas da Receita Federal (Sijut)](https://normas.receita.fazenda.gov.br/)
- [Portal do Simples Nacional](https://www8.receita.fazenda.gov.br/SimplesNacional/)
- [CONFAZ](https://www.confaz.fazenda.gov.br/)
- [Ministério da Fazenda](https://www.gov.br/fazenda/)

## Licença

Código e catálogo sob a licença [MIT](LICENSE). Textos de leis, regulamentos e decisões judiciais não são protegidos por direito autoral (Lei nº 9.610/1998, art. 8º, IV).
