# Arquivos compartilhados entre repositórios

O sincronizador compara o conteúdo dos arquivos depois de normalizar CRLF para LF. Até 02/11/2026
eles eram mantidos iguais à mão: cada mudança virava uma edição e um commit em
cada repositório, e uma cópia já tinha divergido. Agora cada um tem uma cópia
canônica aqui, e `sincronizar.py` a leva aos demais.

| Canônica | Cópias |
|---|---|
| `compartilhados/AGENTS-comum.md` | bloco entre os marcadores `<!-- comum: ... -->` nos guias dos repositórios de `COM_BLOCO`, incluindo os simuladores locais |
| `compartilhados/AGENTS-comum-vps.md` | fim do mesmo bloco, só no que o `deploy.sh` implanta (os quatro apps, o WealthfolioTeste, o VivaPasso e o VillaRica) e no `_manutencao`: deploy e dados de produção |
| `docs/TESTES.md` | `docs/TESTES.md` em oito repositórios |
| `docs/CONCEITOS_FINANCEIROS.md` | vocabulário do CB, CRV e WealthfolioTeste |
| `docs/contratos/patrimonio-v4.schema.json` | CB, CRV e WealthfolioTeste (ver `docs/contratos/README.md`) |
| `docs/contratos/crv-fechamento-1.schema.json` e `docs/contratos/exemplos/cb-snapshot-vinculo.json` | CB e CRV, com os destinos definidos em `COPIAS` |
| `compartilhados/Dockerfile.browser` | os quatro apps (CB, CRV, ConfortoTermico, MegaSena) |
| `compartilhados/provision-db-runtime.sh` | `scripts/` dos quatro apps |
| `compartilhados/gerar_relatorio.py` | `docs/security-audit/` dos quatro apps |
| `compartilhados/quality.ps1` | `scripts/quality.ps1` em dez repositórios: a verificação completa num comando, com os passos de cada um em `scripts/quality.passos` |

A lista exata está no início de `sincronizar.py`.

## Como mudar um desses arquivos

Na raiz de `_manutencao`, execute a conferência pelo PowerShell. O contêiner
usa a mesma imagem Python da suíte do projeto. A montagem somente leitura
preserva a relação entre os checkouts que o sincronizador procura.

```powershell
$frota = (Resolve-Path ..).Path
$leitura = @('run', '--rm', '--network', 'none', '--mount',
    "type=bind,source=$frota,target=/frota,readonly", '-w', '/frota/_manutencao')
docker @leitura python:3-alpine python compartilhados/sincronizar.py
```

Saída 0 indica conformidade. Ao editar uma canônica, rode a conferência
primeiro e leia os destinos marcados como diferentes. Antes de aplicar,
confira o diff desses arquivos nos checkouts de destino: o sincronizador
substitui cópias divergentes, inclusive se houver uma edição local. Monte
com escrita apenas os checkouts que devem receber as cópias. Exemplo para uma
alteração limitada ao contrato entre CB e CRV, na mesma sessão PowerShell:

```powershell
$destinos = 'ControleBancario', 'ControleRendaVariavel'
$escrita = foreach ($nome in $destinos) {
    '--mount'
    "type=bind,source=$(Join-Path $frota $nome),target=/frota/$nome"
}
docker @leitura @escrita python:3-alpine python compartilhados/sincronizar.py --aplicar
if ($LASTEXITCODE -ne 0) { throw 'Falha ao aplicar as cópias' }
docker @leitura python:3-alpine python compartilhados/sincronizar.py
```

Ajuste `$destinos` à lista da conferência. A mudança do bloco comum atinge
também o próprio `_manutencao`. O argumento `--pular=Repo` exclui um checkout
ocupado daquela execução. Revise o diff e valide cada projeto afetado.

## O que mais o script reprova (desde 03/11/2026)

A orientação para agentes cresceu de 5 mil para 25 mil palavras em dois meses
no CB, por acúmulo: cada resposta a uma pergunta virava mais um parágrafo,
repetido em cada repositório, e regras velhas ficavam convivendo com as novas.
O script agora barra a volta disso:

- `AGENTS.md` com mais de 900 palavras fora do bloco comum: para acrescentar,
  retire ou funda outra regra;
- caminho citado entre crases (com pasta) que não existe;
- frase do modelo de entrega anterior a 20/10/2026 em `AGENTS.md`, `README.md`
  ou `docs/` (CI que reprova, "abra um PR", checks antes do merge,
  auto-merge). ADRs, `docs/historico/` e relatórios datados ficam de fora;
- menção a dois VPS (só existe o VPS1 desde 05/11/2026);
- seção "Validação proporcional": a validação por tipo de mudança mora na
  seção "Validação" do `AGENTS.md`, e a cópia em `docs/` já tinha divergido
  dela em dois apps;
- ADR (`docs/adr/*.md`) sem a linha `Estado:` logo depois do título, ou cujo
  estado cita um ADR que não existe.

## Onde mora cada regra

| Lugar | Guarda |
|---|---|
| Instruções pessoais do cliente (por exemplo, `~/.codex/AGENTS.md` ou `~/.claude/CLAUDE.md`) | preferências da máquina e do mantenedor |
| Bloco comum | o processo igual em todos: quando perguntar, ciclo, dados, dependências, testes |
| Resto do `AGENTS.md` | o que é do repositório, nesta ordem: o sistema, "Validação", limites, armadilhas |
| `docs/` | referência do assunto e ADRs; todo ADR abre com a linha `Estado:` |

Uma regra aparece num lugar só, e os outros apontam para ele.

Os nomes dos arquivos de `docs/` não são padronizados entre repositórios
(`operations.md`, `deployment-vps.md`, `RUNBOOK.md`, `operacao.md`), por decisão
de 10/11/2026: quem os lê chega pelo índice do `AGENTS.md` de cada um, e
renomear quebraria as citações em relatórios datados, no histórico e em
mensagens da aplicação, sem mudar o que o leitor encontra. Revisitar se um
script passar a depender do nome.

Ficaram de fora, de propósito, arquivos com o mesmo nome e conteúdo parecido,
mas diferenças legítimas: `.github/dependabot.yml` (`pip` no ConfortoTermico,
`uv` nos outros), `.github/docker-compose.yml` (CI com ou sem testes de
navegador), os testes de segurança de cada app (cada um testa a integração do
próprio app) e `docker/sandbox-postgres/Dockerfile`.
