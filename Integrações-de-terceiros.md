# Integrações de terceiros

Os sistemas externos com que o projeto se comunica, como, e com que proteções.

## Resumo

| Integração | Direção | Como | Dado pessoal? |
|---|---|---|---|
| Banco do PEC e-SUS APS | Leitura | PostgreSQL, `psycopg`, somente leitura | Sim, lido e nunca gravado fora do necessário |
| SIGTAP (DATASUS) | Download | FTP público | Não |
| BDSIA (DATASUS) | Consulta de versões | FTP público | Não |
| CNES (DATASUS) | Download mensal | FTP público, arquivo ZIP | CNS de profissionais, guardado fora do Git |
| RAAS3 e BPA-Mag | Arquivo | O sistema gera; a pessoa importa | Sim, nos arquivos de produção |
| Navegador (Edge ou Chrome) | Local | Janela `--app` em 127.0.0.1 | Nomes só em memória |
| GitHub | Código | Git, Actions e Dependabot | Não: bloqueado pelo verificador |

## Banco do PEC

- **Driver:** `psycopg` 3, versão fixa 3.3.9.
- **Conexão:** variáveis `PG*` do `.env` ou do ambiente ([Variáveis de ambiente](Variáveis-de-ambiente)).
- **Proteções:** sessão `default_transaction_read_only=on`, conferida a cada conexão; 120 segundos por consulta; 10 segundos para conectar; mensagens sem detalhes do driver.
- **Consultas:** 15 arquivos em `src/pec_bpa_raas/sql/` ([Mapeamento do PEC](Mapeamento-do-PEC)).

## FTP do DATASUS

Todos os downloads usam o FTP público do DATASUS, com a biblioteca padrão do Python (`ftplib`, `zipfile`).

| Base | Endereço | Destino | Quando |
|---|---|---|---|
| SIGTAP | `ftp://ftp2.datasus.gov.br/pub/sistemas/tup/downloads/` | `dados/sigtap/AAAAMM.json` | A cada execução, com `sigtap_automatico: true`; ou `python -m pec_bpa_raas sigtap` |
| BDSIA | `ftp://arpoador.datasus.gov.br/siasus/sia/` | `dados/bdsia.json` | A cada execução, com `versao_bdsia: auto` |
| CNES | `ftp.datasus.gov.br`, pasta `cnes`, arquivo `BASE_DE_DADOS_CNES_AAAAMM.ZIP` | `dados/cnes/` (fora do Git) | Uma vez por mês, pelo comando `cnes` ou pela tela |

Comportamento sem acesso:

| Base | Sem internet |
|---|---|
| SIGTAP | Usa a tabela salva, com o aviso `SIGTAP_SEM_ACESSO` |
| BDSIA | Usa a última lista salva, com o aviso `BDSIA_LISTA_ANTIGA`; se a competência não tem versão publicada, erro `BDSIA_INDISPONIVEL` |
| CNES | Usa a última base salva; sem nenhuma, aviso `CNES_SEM_BASE` |

**Restrição:** o projeto **não usa os endpoints internos do site do CNES**, só a base oficial publicada no FTP ([D71](https://github.com/otaviofranca/hermes-producao-ambulatorial/blob/main/docs/decisoes.md#d71-conferência-com-o-cnes)).

## Programas oficiais: RAAS3 e BPA-Mag

A integração é **por arquivo**, sem ligação direta entre os programas:

1. O sistema gera `AAxxxxxx.mmm` e o protocolo, `PAxxxxxx.mmm` e o `RELEXP.PRN`, no formato que os programas gravam.
2. A pessoa importa no RAAS3 e no BPA-Mag e, no BPA-Mag, roda a consistência.
3. Os programas exportam a remessa, que é entregue à FMS.

Regras: o sistema **não altera o arquivo para contornar erro** desses programas, **não mexe na base deles** e **não reproduz o código interno** que eles gravam nas posições reservadas ([D07](https://github.com/otaviofranca/hermes-producao-ambulatorial/blob/main/docs/decisoes.md#d07-não-contornar-erro-dos-sistemas-oficiais), [D12](https://github.com/otaviofranca/hermes-producao-ambulatorial/blob/main/docs/decisoes.md#d12-origem-ext-e-versão-própria-no-cabeçalho)).

## Navegador

A tela abre em janela própria do Microsoft Edge (procurado nas pastas de programas) ou do Google Chrome, com `--app` e tamanho 1280×900. Sem nenhum dos dois, abre no navegador padrão. A página não carrega nada de fora do próprio servidor local ([Autenticação na API](Autenticação-na-API)).

## GitHub

| Serviço | Uso |
|---|---|
| Repositório público | Código, documentação e esta wiki |
| GitHub Actions | CI a cada pull request e a cada envio à `main` ([Pipeline de CI/CD](Pipeline-de-CI∕CD)) |
| Dependabot | Pedido mensal de atualização de dependências e ações |

Nenhum dado pessoal vai ao GitHub: o gancho de commit e a CI bloqueiam ([Segurança e autenticação](Segurança-e-autenticação)).

## Assistentes de IA

O projeto é mantido também com a ajuda de assistentes de IA, como o Claude Code, que seguem as regras de [CLAUDE.md](https://github.com/otaviofranca/hermes-producao-ambulatorial/blob/main/CLAUDE.md). A regra central vale para qualquer assistente: **nenhum dado real de paciente entra na conversa**; dúvidas se descrevem pela estrutura.

## Leia também

- [Sistemas de informação do SUS](Sistemas-de-informação-do-SUS)
- [Webhooks e eventos](Webhooks-e-eventos)
- [Configuração de banco de dados](Configuração-de-banco-de-dados)

<!-- navegação: gerada por tools/gera_navegacao_wiki.py a partir de _Sidebar.md; não edite à mão -->

---

[← Webhooks e eventos](Webhooks-e-eventos) · [Início](Home) · [Índice](Índice-da-wiki) · [7. Desenvolvimento →](7.-Desenvolvimento)

<sub>Wiki do PEC → BPA e RAAS · sem dados de pacientes (LGPD) · em caso de divergência, valem os documentos de docs/</sub>
<!-- fim da navegação -->
