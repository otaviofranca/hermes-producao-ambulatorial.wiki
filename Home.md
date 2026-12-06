# Wiki do Hermes

Bem-vindo à wiki do **Hermes - Produção Ambulatorial**, o sistema que gera, direto do Prontuário Eletrônico do Cidadão (**PEC e-SUS APS**), os arquivos de produção que o SUS exige das unidades de saúde. Hoje ele gera a **RAAS-PSI** e o **BPA** de um Centro de Atenção Psicossocial (CAPS) de Teresina (PI). A ambição é maior: fazer do PEC o **prontuário único** do cidadão, em que o que é registrado no atendimento basta para informar e financiar a produção, sem digitar tudo de novo em outro sistema.

Sou estudante de Ciência da Computação e criei o Hermes para o CAPS AD II Dr. Clidenor, em Teresina, como projeto pessoal ([quem sou](Equipe-e-mantenedores)). Nesta wiki conto a história do projeto, explico o contexto do SUS, ensino a instalar, usar, manter e estender o sistema e registro o que vem pela frente.

> **Fonte da verdade.** As regras que o sistema segue (layouts oficiais, decisões, mapeamentos) estão nos documentos de [`docs/`](https://github.com/otaviofranca/hermes-producao-ambulatorial/blob/main/docs/README.md). A wiki resume e explica; se as duas divergirem, valem os documentos de `docs/`, e a wiki deve ser corrigida.
>
> **LGPD.** Nada nesta wiki contém dado de paciente. Exemplos usam só dados fictícios.

## Comece por aqui

| Se você quer... | Leia |
|---|---|
| Entender o projeto em poucos minutos | [Visão geral](Visão-geral) |
| Saber por que ele existe e aonde quer chegar | [Problema e solução](Problema-e-solução) e [A visão do prontuário único](A-visão-do-prontuário-único) |
| Conhecer a história, do primeiro dia até hoje | [História do projeto](História-do-projeto) |
| Ver em que pé está e o que vem depois | [Status](Status-do-projeto) e [Roadmap](Roadmap) |
| Gerar a produção do mês | [Guia do usuário](Guia-do-usuário) e [Tutoriais](Tutoriais-passo-a-passo) |
| Instalar numa unidade | [Pré-requisitos](Pré‐requisitos-do-sistema) e [Instalação local](Instalação-local) |
| Liberar o acesso ao banco do PEC (TI) | [Configuração de banco de dados](Configuração-de-banco-de-dados) |
| Resolver um problema | [Solução de problemas](Solução-de-problemas) e [Perguntas frequentes](Perguntas-frequentes) |
| Entender um termo (SIA, SIGTAP, competência...) | [Glossário](Glossário) |
| Programar no projeto | [Guia de contribuição](Guia-de-contribuição) e [Arquitetura](Arquitetura-do-sistema) |
| Acrescentar um instrumento novo (APAC, AIH) | [Como estender o sistema](Como-estender-o-sistema) |

## Seções

| Seção | O que tem |
|---|---|
| [1. O projeto](1.-O-projeto) | Visão geral, problema e solução, visão do prontuário único, história, personas, status, roadmap, glossário e lições aprendidas |
| [2. Contexto do SUS](2.-Contexto-do-SUS) | Sistemas de informação do SUS, instrumentos de registro da produção, o PEC e-SUS APS e o caminho do atendimento até o faturamento |
| [3. Instalação e configuração](3.-Instalação-e-configuração) | Pré-requisitos, instalação, Docker, variáveis de ambiente, banco de dados, configuração da unidade e solução de problemas |
| [4. Uso](4.-Uso) | Guia do usuário, tutoriais, funcionalidades, telas, exemplos, comandos, relatório de validação, glosas e perguntas frequentes |
| [5. Técnico](5.-Técnico) | Arquitetura, diagramas, estrutura de pastas, tecnologias, decisões de arquitetura, regras de negócio, layouts, mapeamento do PEC, segurança e como estender |
| [6. API local](6.-API-local) | A API da tela: autenticação, endpoints, exemplos, códigos de erro, eventos e integrações externas |
| [7. Desenvolvimento](7.-Desenvolvimento) | Contribuição, padrões de código, fluxo de Git, revisão de código e testes automatizados |
| [8. Operação](8.-Operação) | Ambientes, CI/CD, implantação, reversão, monitoramento e cópias de segurança |
| [9. Comunidade](9.-Comunidade) | Notas de versão, equipe, canais de comunicação, código de conduta, licença e créditos |

Índice completo, página por página: [_Sidebar.md](Índice-da-wiki).

## O projeto em números (01/12/2026)

| | |
|---|---|
| Versão | 0.4.0 ([notas de versão](Notas-de-versão)) |
| Instrumentos gerados | RAAS-PSI (RAAS3) e BPA consolidado e individualizado (BPA-Mag) |
| Unidade em uso | CAPS AD II Dr. Clidenor, Teresina (PI), CNES 3788032 |
| Procedimentos da unidade | 18 (10 da RAAS, 7 do BPA-C e 1 do BPA-I) |
| Consultas ao PEC | 15 arquivos SQL, 26 tabelas, somente leitura |
| Conferências antes de gerar | 53 códigos de erro e aviso no relatório |
| Testes automatizados | 375, com cobertura de 85% |
| Situação | Formato aceito pelo RAAS3 e pelo BPA-Mag com dados fictícios; **ainda sem rodar no PEC real** ([status](Status-do-projeto)) |

## Como esta wiki é mantida

- As páginas ficam na pasta `wiki/` do repositório, entram por pull request e passam pela mesma verificação de LGPD da CI que o código.
- Cada página termina com um rodapé de navegação (anterior, início, índice, próxima), gerado por `python tools/gera_navegacao_wiki.py` a partir do [_Sidebar.md](Índice-da-wiki). O texto comum do rodapé fica em [_Footer.md](https://raw.githubusercontent.com/wiki/otaviofranca/hermes-producao-ambulatorial/_Footer.md).
- `tests/test_documentacao.py` confere todos os links, que toda página está no índice e que a navegação está em dia.
- Página nova: crie o arquivo na seção, inclua no `_Sidebar.md` e no `README.md` da seção, rode o gerador da navegação e os testes. Veja o [Guia de contribuição](Guia-de-contribuição#documentação-e-wiki).

<!-- navegação: gerada por tools/gera_navegacao_wiki.py a partir de _Sidebar.md; não edite à mão -->

---

[Início](Home) · [Índice](Índice-da-wiki) · [1. O projeto →](1.-O-projeto)

<sub>Wiki do Hermes · sem dados de pacientes (LGPD) · em caso de divergência, valem os documentos de docs/</sub>
<!-- fim da navegação -->
