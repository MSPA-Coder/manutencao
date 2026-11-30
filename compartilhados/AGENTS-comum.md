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
