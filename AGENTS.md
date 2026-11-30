# Manutenção VPS — guia de trabalho

<!-- comum: início. Cópia de _manutencao/compartilhados/AGENTS-comum.md; mude lá e rode sincronizar.py --aplicar. -->
## Regras comuns aos repositórios

**Escopo.** Confirme o checkout e leia a seção de validação deste projeto.
Em tarefas que cruzam repositórios, confira o guia de cada lado do contrato.
Use a documentação do assunto e o código que implementa a regra para resolver
divergências. Relatórios datados registram o estado observado naquela data.

**Autorização.** Deploy, publicação, qualquer ação no VPS e exclusão de dados,
volumes ou backups (inclusive `docker compose down -v`) exigem o sim do
mantenedor. Decida os detalhes técnicos reversíveis dentro do pedido.

**Entrega.** Valide o bloco de trabalho pela seção “Validação”. O fluxo habitual
é commit no `main` e push direto quando o repositório tem remoto autorizado.
Respeite pedidos de revisão local e a distribuição definida pelo projeto.
Preserve o histórico publicado, sem push forçado nem rebase do `main` publicado.
Onde houver CI, ela informa o resultado após o push. Investigue falhas.
Onde houver Dependabot, as propostas seguem por PR com
merge manual. Informe o comando executado, o resultado e o que ficou sem validar.

**Dados e dependências.** Identifique a origem dos dados e o alvo da operação.
Só trate como descartável o ambiente de teste identificado pelo projeto.
Guarde segredos fora do Git. Preserve o sigilo em documentos, código, imagens,
logs, diffs e relatórios.
Ao ampliar a faixa de uma dependência, preserve o piso verificado até haver
evidência de incompatibilidade.
Diante de alerta, confira a versão efetivamente resolvida no lock ou nas
constraints. Atualize e valide no ambiente do projeto. Registre motivo e data
de qualquer exceção.

**Testes.** Consulte `docs/TESTES.md` onde existir. Se um teste falhar, confronte
o resultado com o contrato e corrija o código, o teste ou o ambiente conforme a
causa. Execute em sequência as verificações que recriam o mesmo banco ou serviço.

**Manutenção dos guias.** Edite a fonte canônica dos arquivos compartilhados e
use o procedimento de conferência e aplicação em
`_manutencao/compartilhados/README.md`. No guia local, registre limites,
armadilhas, comandos e decisões próprias. Uma decisão com alternativas cabe
em ADR com a linha `Estado:`. O sincronizador limita a parte local a 900 palavras.

**Deploy no VPS1.** Com autorização específica, `~/deploy.sh <app>` atualiza
o checkout por fast-forward e verifica `/health`. Sites estáticos usam o checkout
diretamente. Nos apps com contêineres, o script monta as imagens ou usa a imagem
validada do Wealthfolio quando disponível. Se a nova versão falhar na sonda,
o script tenta voltar à anterior. A reversão de código não desfaz migrações
nem dados. Edite o código no repositório de origem. Em apps com imagem,
valide as bases novas localmente antes de executar `--refresh` a pedido do
mantenedor. A opção reconstrói a versão que já está no ar.

**Dados de produção.** Antes de mudança destrutiva, migração que transforma
dados ou conversão, faça um dump novo com `~/backup-db.sh --forcar` no VPS e
confira-o no catálogo do BackupRestore. O agente de sincronização exige o
checksum produzido pelo procedimento oficial.
<!-- comum: fim -->

## Escopo

Este repositório é a fonte única dos scripts, unidades e runbooks do VPS. Leia
`README.md` e o script afetado em `vps/` antes de alterar deploy, backup,
monitoramento ou instalação. Teste os scripts exclusivamente pela suíte Docker
em `vps/tests/`; nunca teste contra o VPS durante desenvolvimento.

## Invariantes operacionais

- `deploy.sh` é o único caminho para atualizar aplicações
  (`atualizar-stacks.service` só o chama para vários apps, quando acionado à
  mão). Um lock por aplicação exclui deploy e snapshot de volume simultâneos.
- Uma mudança de schema precisa de compatibilidade retroativa ou de um
  procedimento explícito de retorno, porque o rollback não a desfaz.
- O backup diário de produção é a recuperação normal; o dump extra do bloco
  comum vale também para alteração de backup ou criptografia. Só conta como
  backup o nome que o `backup-db.sh` produz: dump feito à mão mora em
  `~/backups-arquivados/`, nunca em `~/backups`.
- Segredos, chaves privadas e conteúdo de backups não entram no Git nem nos
  logs de testes.

## Validação

```powershell
.\scripts\quality.ps1
```

Schema do contrato, `nginx -t`, sintaxe, todas as suítes de `vps/tests/` e o
sincronizador, antes de todo commit; o ShellCheck roda só na CI. A tabela diz o
que cada mudança pede a mais.

| Mudança | Validação mínima |
| --- | --- |
| Documento ou unidade systemd | `git diff --check` e conferência de caminhos/comandos. |
| Script de deploy, backup ou vigia | A suíte Docker específica em `vps/tests/`. |
| Instalação ou inventário | Testes de `instalar.sh` e `--check` no ambiente de teste. |
| Mudança que altera dados/volumes | Teste de backup e restauração no sandbox; não use o VPS como laboratório. |
| Bloco comum, diretrizes de teste ou outra cópia | Siga a conferência e a aplicação em Docker de `compartilhados/README.md`. A conferência final precisa sair 0. |

Não adicione retries, locks,
backups ou serviços sem descrever a falha concreta que eles evitam e como a
suíte a reproduz.
