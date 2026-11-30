# Análise de Dados de Obras

![Estado: experimental](https://img.shields.io/badge/Estado-Experimental-8250df?style=flat-square)
![Conteúdo atual: Markdown](https://img.shields.io/badge/Conte%C3%BAdo_atual-Markdown-57606a?style=flat-square)
![Implementação: a definir](https://img.shields.io/badge/Implementa%C3%A7%C3%A3o-A_definir-9a6700?style=flat-square)

**Estudos de limpeza, análise e consolidação de dados de execução de obras.** A intenção é usar Python e Pandas para transformar bases de operação em informações úteis ao planejamento.

> [!IMPORTANT]
> Este repositório contém a concepção dos estudos em um README. Os scripts, notebooks, dados de exemplo e dependências ainda não foram adicionados. Não há uma aplicação para instalar ou executar.

## 1. Para que serve e para quem

Dados de obra podem chegar com medições duplicadas, campos vazios, datas inconsistentes e formatos diferentes entre planilhas. O objetivo documentado é estudar soluções práticas para tratar esses problemas e permitir análises comparáveis.

O material se destina a profissionais de planejamento de obras e a pessoas que estão aprendendo análise de dados aplicada à construção civil. **Pandas** é uma biblioteca de Python para trabalhar com dados tabulares; a sua adoção está prevista, mas ainda não foi implementada aqui.

## 2. Estado atual

| Aspecto | Situação | O que isso significa para o leitor |
| --- | --- | --- |
| Contexto e casos de estudo | 🟢 Documentados | Os três problemas estão descritos abaixo. |
| Implementação | 🟡 A definir | Não há arquivos Python ou notebooks no repositório. |
| Base de exemplo | 🟡 A definir | A intenção é trabalhar com dados simulados; nenhum conjunto foi publicado. |
| Prioridade e continuidade | 🟡 A definir | Não existe calendário ou ordem de execução aprovada. |

**Legenda comum:** 🟢 implementado ou evidenciado · 🔵 em andamento documentado · 🟡 pendente ou a definir · 🟣 experimental · 🔴 bloqueio ou cuidado concreto. O texto acompanha a cor; “documentado” não significa “implementado”.

## 3. Comece por aqui

1. Escolha na tabela seguinte o problema mais próximo da sua necessidade.
2. Observe a distinção entre a proposta e o que já está disponível.
3. Para sugerir uma melhoria, descreva os dados de entrada e o resultado esperado em uma [issue](https://github.com/OsvaldoSantana/analise-dados-obras/issues).

Não é necessário instalar ferramentas para consultar o conteúdo atual. A estrutura do repositório é o próprio [README.md](README.md).

## 4. Casos de estudo previstos

| Caso | Problema que se pretende estudar | Tratamento descrito na proposta | Artefato pretendido | Estado |
| --- | --- | --- | --- | --- |
| **01 — Limpeza de medições** | Exportações de ERP com duplicatas e campos vazios | Identificar duplicatas, tratar valores nulos e padronizar formatos | `01_limpeza_medicoes.py` | 🟡 Ausente; implementação a definir |
| **02 — Desvio de cronograma** | Comparar datas previstas e realizadas | Calcular desvio em dias, classificar criticidade e resumir por fase | `02_desvio_cronograma.py` | 🟡 Ausente; implementação a definir |
| **03 — Consolidação de obras** | Planilhas separadas com formatos diferentes | Ler, padronizar e reunir os dados em uma tabela única | `03_consolidacao_obras.py` | 🟡 Ausente; implementação a definir |

Os nomes acima foram preservados da proposta original para identificar os estudos. Eles não são links para arquivos existentes. **ERP** é o sistema de gestão que pode originar as exportações; não há integração com um ERP neste repositório.

### Tecnologias pretendidas

| Tecnologia | Papel previsto | Situação |
| --- | --- | --- |
| Python 3.x | Escrever os tratamentos e análises | 🟡 Versão e ambiente a definir |
| Pandas | Manipular tabelas de dados | 🟡 Dependência ainda não adicionada |
| Jupyter Notebook | Explorar e explicar resultados passo a passo | 🟡 Nenhum notebook publicado |

## 5. Visão e planejamento

A visão registrada é reunir soluções práticas de análise de dados de obras. O planejamento atual corresponde aos três casos descritos; os detalhes necessários para executá-los ainda precisam ser definidos.

| Etapa | Evidência atual | Definição necessária |
| --- | --- | --- |
| 🟢 Identificar problemas | Duplicatas, datas e consolidação descritas neste README | — |
| 🟡 Escolher o primeiro estudo | Três possibilidades documentadas | Qual caso iniciar e qual resultado ele deverá produzir |
| 🟡 Definir os dados | Intenção de usar cenários simulados | Colunas, exemplos, unidades e regras de qualidade |
| 🟡 Implementar e demonstrar | Scripts propostos, ainda ausentes | Ambiente, implementação e forma de verificar o resultado |

Não há prazo de entrega estabelecido. A classificação **experimental** descreve o estágio do conteúdo, e não uma confirmação de que o projeto está ativo ou em pausa.

## 6. Como contribuir

Correções de texto e sugestões de casos podem ser apresentadas em [issues](https://github.com/OsvaldoSantana/analise-dados-obras/issues) ou pull requests. Explique o problema de obra, forneça uma pequena amostra **fictícia** e descreva a saída esperada. Uma pull request é uma proposta de alteração que pode ser revisada antes de entrar no repositório.

Para propor uma implementação, identifique primeiro qual dos casos ela atende. Não inclua dados de clientes, credenciais ou exportações reais de sistemas.

## 7. Licença e autoria

**Licença: a definir.** Não há arquivo `LICENSE` neste repositório.

Osvaldo Santana — Engenheiro Civil estudando análise de dados para aplicar inteligência operacional ao planejamento de obras. [LinkedIn](https://linkedin.com/in/osvaldo-santana-334792267).
