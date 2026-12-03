# Processo de implantação

Como o sistema chega a uma unidade e como é atualizado. Não há servidor nem implantação automática: o sistema roda no computador da unidade, e cada atualização é decidida pelo responsável ([Pipeline de CI/CD](Pipeline-de-CI∕CD#entrega-contínua-cd-por-que-não-há)).

## Primeira implantação numa unidade

| Passo | Quem | Como |
|---|---|---|
| 1. Autorização e acesso ao banco | TI da FMS | Usuário somente leitura, de preferência numa cópia ou réplica ([Configuração de banco de dados](Configuração-de-banco-de-dados)) |
| 2. Instalação | Responsável | Baixar o projeto e rodar `Instalar sistema.bat` ([Instalação local](Instalação-local)) |
| 3. Configuração | Responsável | `.env` com o acesso e `config/<unidade>.yml` ([Configuração da unidade](Configuração-da-unidade)) |
| 4. Verificação do banco real | Responsável e TI | `tools/inspeciona_banco.py`, `diagnostico` e a lista de [verificar_banco_real.md](https://github.com/otaviofranca/hermes-producao-ambulatorial/blob/main/docs/operacao/verificar_banco_real.md) |
| 5. Teste de importação | Responsável e TI | Com backup, nos dois programas oficiais ([tutorial 5](Tutoriais-passo-a-passo#tutorial-5-testar-a-importação-no-bpa-mag-e-no-raas3)) |
| 6. Primeira competência real | Responsável | Validar, corrigir no PEC, gerar, importar e entregar |

## Atualizar a versão numa unidade

1. **Leia as [notas de versão](Notas-de-versão)** da versão nova. Mudança no formato do arquivo, nas regras ou nas consultas pede teste de importação antes de usar com a produção real.
2. **Faça cópia** de `dados/complementos/` e confira que o `.env` está guardado ([Backup e recuperação](Backup-e-recuperação)).
3. **Atualize o código:**
   - com Git: `git switch main` e `git pull`;
   - sem Git: baixe o ZIP novo e substitua os arquivos, **preservando** `.env`, `config/`, `dados/` e `saida/`.
4. **Rode `Instalar sistema.bat`** para alinhar as dependências às versões fixas.
5. **Confira:**

   ```bat
   .venv\Scripts\python -m pec_bpa_raas --version
   .venv\Scripts\python -m pec_bpa_raas raas --unidade caps_ad --competencia AAAAMM --validar-apenas
   .venv\Scripts\python -m pec_bpa_raas bpa  --unidade caps_ad --competencia AAAAMM --validar-apenas
   ```

   Use uma competência já entregue e compare o relatório com o da versão anterior.
6. Se algo der errado, volte à versão anterior ([Reversão](Reversão-rollback)).

## Quando atualizar

- **Fora do fechamento do mês.** Atualize depois de entregar a produção, não no meio dela.
- **Depois da CI verde** na `main`.
- **Com teste de importação**, quando a versão mexe no arquivo gerado.

## Lançar uma versão

Quem mantém o código, quando o responsável decidir:

1. No [CHANGELOG](https://github.com/otaviofranca/hermes-producao-ambulatorial/blob/main/CHANGELOG.md), mova o conteúdo de "Não lançado" para a nova versão, com a data.
2. Atualize `__version__` em `src/pec_bpa_raas/__init__.py`. O `pyproject.toml` lê de lá.
3. Faça o commit, o pull request e o merge, com a CI verde.
4. Crie a marca no Git: `git tag v0.5.0` e `git push origin v0.5.0`.

Versionamento semântico: a versão fica em `0.x` enquanto o sistema não estiver em uso real. A primeira competência real aceita abre caminho para a **1.0.0** ([Roadmap](Roadmap#fase-2-consolidação-e-versão-10)).

> Até 01/12/2026 nenhuma marca foi criada. A versão em uso é a 0.4.0; criar a marca `v0.4.0` no commit de merge da reorganização deixaria o histórico de versões completo.

## Leia também

- [Reversão (rollback)](Reversão-rollback)
- [Ambientes](Ambientes)
- [Instalação local](Instalação-local)

<!-- navegação: gerada por tools/gera_navegacao_wiki.py a partir de _Sidebar.md; não edite à mão -->

---

[← Pipeline de CI/CD](Pipeline-de-CI∕CD) · [Início](Home) · [Índice](Índice-da-wiki) · [Reversão (rollback) →](Reversão-rollback)

<sub>Wiki do PEC → BPA e RAAS · sem dados de pacientes (LGPD) · em caso de divergência, valem os documentos de docs/</sub>
<!-- fim da navegação -->
