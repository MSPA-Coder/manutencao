# Persistência na frota

Estado: vigente. Decisão de 15/12/2026.

## Escolha pelo custo total

Preferir PostgreSQL para dados operacionais. Manter o isolamento de dados,
papéis e permissões por aplicação. Consolidar bancos físicos ou adicionar
outro mecanismo exige comparar a recuperação de falhas, o custo operacional,
a segurança e o benefício medido. Registrar o motivo, o responsável pela
migração e como voltar atrás. Uma biblioteca de acesso a dados pode mudar
sem trocar o banco.

| Serviço | Escolha atual | Motivo para manter |
|---|---|---|
| Controle Bancário | Django ORM e Psycopg | Modelos e migrações já integrados ao Django |
| Renda Variável | Flask-SQLAlchemy, Alembic e Psycopg | Transações financeiras, concorrência e auditoria |
| Mega-Sena | Flask-SQLAlchemy, Alembic e Psycopg | Confirmações idempotentes, importações e vínculos entre registros |
| Villa Rica | Flask-SQLAlchemy, Alembic e Psycopg | Perfis, matriz de acesso, relacionamentos e auditoria |
| Conforto Térmico | SQLAlchemy Engine, Psycopg e Alembic | SQL explícito, pool de conexões e controles de sessão compartilhados pelo coletor e pelo serviço web |
| FinancasMCP | Psycopg direto | Consultas delimitadas com acesso de leitura |

SharedAuth deixa a persistência com cada consumidor. No BackupRestore o
catálogo SQLite local permite consultar backups mesmo com o PostgreSQL
indisponível. O SQLite descartável dos testes do Villa Rica cobre a aplicação
e suas migrações, mas não prova os contratos específicos do PostgreSQL. Validar
esses contratos no mesmo mecanismo da produção quando forem alterados.

## Quando reavaliar o Conforto Térmico

O protótipo de Psycopg com psycopg_pool acelerou a leitura sintética em lotes,
mas continuou precisando de conversão de parâmetros, normalização de linhas,
identificação do registro inserido e controle de esquema. O cancelamento por
tempo excedido muda a classe de exceção. Ao perder a conexão, o fechamento
experimental pode gerar outro erro durante o rollback.

Manter o Engine por enquanto. Se a leitura de lotes limitar o serviço,
medir primeiro o fluxo completo com volumes e índices representativos.
Comparar também uma otimização do caminho atual. Uma substituição precisa
preservar o erro original, os limites de sessão, UTC, a recusa de superusuário,
o isolamento dos esquemas e o uso limitado de memória. Incluir os testes que
impedem conexão real na suíte unitária. Alembic ainda usa SQLAlchemy nas
migrações mesmo que o serviço troque o pool.

## Verificação antes de mudar

Testar em banco descartável, com dados sintéticos. Verificar migrações a
partir de banco vazio, atualização de cópia isolada quando houver alteração
de esquema, rollback de transações, concorrência, reconexão e permissões.
Repetir operações idempotentes com o mesmo identificador e operações
independentes com identificadores distintos. Comparar as dependências
resolvidas na imagem de testes e na servida. Rever os limites de versão em
cada mudança principal. Preservar o piso compatível já comprovado.
