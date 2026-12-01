<div align="center">

# OASIS · Banco de Dados

**Observação Agroambiental Sensorizada, Inteligente e Sustentável**

Modelo de dados, scripts SQL, visões analíticas e consultas da plataforma OASIS<br>
Projeto Integrador **“Inteligência de Dados no Vale do São Francisco”**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16+-4169E1?logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.4-4479A1?logo=mysql&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-10.11-003545?logo=mariadb&logoColor=white)
![Supabase](https://img.shields.io/badge/Produção-Supabase-3FCF8E?logo=supabase&logoColor=white)
![Docker](https://img.shields.io/badge/Docker_Compose-ready-2496ED?logo=docker&logoColor=white)

[**Sistema publicado**](https://oasis-painel-lilac.vercel.app) ·
[API (backend e IA)](https://github.com/Antonio-avsp/oasis-api) ·
[Painel (frontend)](https://github.com/Antonio-avsp/oasis-painel) ·
[Modelo de dados completo](docs/modelo-de-dados.md)

</div>

---

## Sobre

Este repositório é a **camada de dados** da OASIS: guarda exportadoras (organizações), usuários e perfis, sensores IoT, imagens analisadas pela inteligência artificial, detecções de cachos, medições ambientais, importações e a trilha de auditoria.

O esquema espelha os modelos da [API OASIS](https://github.com/Antonio-avsp/oasis-api) (`app/models.py`). A API funciona tanto com um banco criado por estes scripts quanto criando as tabelas sozinha — é assim que o banco de **produção**, um PostgreSQL gerenciado no **Supabase**, foi criado.

| Opção | Pasta | Situação |
| --- | --- | --- |
| **PostgreSQL** (recomendado) | [`postgres/`](postgres) | Validado no PostgreSQL 16: scripts aplicados e suíte de testes da API executada sobre o banco criado. Produção no Supabase (PostgreSQL 17) |
| **MySQL / MariaDB** | [`mysql/`](mysql) | Validado no MySQL 8.4 e no MariaDB 10.11 (MySQL 8.0.19 ou mais recente) |
| **Firebase** (Firestore + Storage) | [`firebase/`](firebase) | Apenas proposta de estrutura; a API atual não usa Firebase |

## Sumário

- [Modelo de dados](#modelo-de-dados)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Como executar](#como-executar)
- [Conectando a API](#conectando-a-api)
- [Perguntas que os dados respondem](#perguntas-que-os-dados-respondem)
- [Dados de demonstração](#dados-de-demonstração)
- [Segurança e LGPD](#segurança-e-lgpd)
- [Equipe](#equipe)

## Modelo de dados

```mermaid
erDiagram
    ORGANIZATIONS ||--o{ USERS : "emprega"
    ORGANIZATIONS ||--o{ SENSORS : "possui"
    ORGANIZATIONS ||--o{ IMPORT_JOBS : "recebe"
    VARIETIES ||--o{ SENSORS : "cultivada no talhão de"
    VARIETIES ||--o{ READINGS : "identificada em"
    SENSORS   ||--o{ READINGS : "captura"
    SENSORS   ||--o{ SENSOR_TELEMETRY : "envia"
    SENSORS   ||--o{ ENVIRONMENT_READINGS : "mede"
    READINGS  ||--o{ DETECTIONS : "contém"
    USERS     ||--o{ READINGS : "enviou / importou"
    USERS     ||--o{ IMPORT_JOBS : "executou"
```

| Tabela | Conteúdo |
| --- | --- |
| `organizations` | Exportadoras; base do isolamento entre os dados de cada empresa |
| `users` | Usuários, perfil (`admin`, `gestor`, `operador`) e senha com hash PBKDF2 |
| `varieties` | Catálogo de variedades de uva (único dado inicial) |
| `sensors` | Câmeras e sensores IoT: talhão, coordenadas, variedade, intervalo de captura e hash do token |
| `readings` | Cada imagem analisada ou registro importado: qualidade, classificação, maturação, variedade prevista pela IA, versão do modelo |
| `detections` | Caixas detectadas na imagem (cachos e anomalias), com tipo, rótulo e confiança |
| `sensor_telemetry` | Bateria, sinal e firmware dos dispositivos |
| `environment_readings` | Temperatura, umidade, luminosidade e umidade do solo |
| `import_jobs` | Importações de arquivos com o resultado e os erros por linha |
| `audit_log` | Logins, alterações, importações e acessos negados |

Diagrama completo com todos os campos, dicionário de dados, visões e índices: **[`docs/modelo-de-dados.md`](docs/modelo-de-dados.md)**.

## Estrutura do repositório

```
oasis-banco/
├── postgres/
│   ├── 01_schema.sql                 # tabelas, restrições e índices
│   ├── 02_views.sql                  # visões analíticas
│   ├── 03_seed.sql                   # catálogo de variedades (único dado inicial)
│   ├── 04_demo_data.sql              # funções OPCIONAIS de dados de demonstração
│   ├── 05_variedade_prevista.sql     # migração: variedade prevista pela foto
│   ├── 06_seguranca.sql              # migração: organizações e isolamento dos dados
│   └── 07_remove_clientes.sql        # migração: remove o antigo cadastro de clientes
├── mysql/                            # equivalentes para MySQL/MariaDB (01–03, 05, 06 e 07)
├── firebase/                         # proposta de coleções, regras e índices
├── consultas/                        # consultas que respondem às perguntas-chave
├── docs/modelo-de-dados.md           # diagrama ER, dicionário de dados, visões e índices
├── docker-compose.yml                # PostgreSQL, MySQL e Adminer para desenvolvimento
└── .env.example                      # senhas usadas pelo Docker Compose (sem valores)
```

As migrações (05, 06 e 07) são **idempotentes**: num banco novo não alteram nada e, num banco antigo, acrescentam o que falta e colocam os dados existentes numa organização padrão. Também podem ser dispensadas, porque a API faz as mesmas alterações ao iniciar.

Nenhum usuário, sensor ou leitura é criado pelos scripts. O primeiro administrador é criado pela API na primeira inicialização; sensores são cadastrados no painel ou importados; leituras vêm dos dispositivos, de envios manuais ou de importação de arquivos.

## Como executar

### Com Docker

```bash
cp .env.example .env                      # defina POSTGRES_PASSWORD (e as do MySQL, se usar)
docker compose up -d postgres adminer     # PostgreSQL 127.0.0.1:5432 · Adminer 127.0.0.1:8080
```

Com MySQL: `docker compose up -d mysql`. Os scripts de cada pasta são aplicados automaticamente na criação do contêiner, e as portas ficam expostas só em `127.0.0.1`.

### Manualmente

```bash
createdb oasis
for f in postgres/0*.sql; do psql -d oasis -f "$f"; done
psql -d oasis -f consultas/postgres.sql
```

### Produção (Supabase)

Em produção, as tabelas são criadas pela própria API ao iniciar. A API e o backup usam papéis de banco com privilégio mínimo — `oasis_api`, que só altera as próprias tabelas, e `oasis_backup`, somente leitura —, criados por [`oasis-api/deploy/supabase/papeis.sql`](https://github.com/Antonio-avsp/oasis-api/blob/main/deploy/supabase/papeis.sql). Passo a passo em [`oasis-api/docs/nuvem.md`](https://github.com/Antonio-avsp/oasis-api/blob/main/docs/nuvem.md).

## Conectando a API

```bash
# oasis-api/.env
DATABASE_URL=postgresql+psycopg://oasis:SENHA@localhost:5432/oasis
# ou
DATABASE_URL=mysql+pymysql://oasis:SENHA@localhost:3306/oasis
```

## Perguntas que os dados respondem

| Pergunta | Visão ou tabela |
| --- | --- |
| Onde estão os sensores e como estão? | `v_sensor_status`, `v_sensor_activity` |
| Quantas análises foram feitas e de onde vieram? | `v_readings`, `v_dashboard_7d` |
| Quais uvas foram identificadas? | `v_quality_by_variety` |
| Como está a qualidade das uvas? | `v_dashboard_7d`, `v_quality_by_variety` |
| Quais análises precisam de atenção? | `v_alerts` |
| Como os resultados estão evoluindo? | `v_quality_by_day` |
| O que o modelo detectou em cada imagem? | `v_detections` |
| Como está o clima do talhão? | `v_environment_daily` |
| O que foi importado e por quem? | `v_import_jobs` |
| Quem tentou acessar o que não podia? | `audit_log` (`action = 'acesso_negado'`) |
| As senhas estão protegidas? | `users.password_hash` (consultas em `consultas/`) |

As consultas prontas estão em [`consultas/postgres.sql`](consultas/postgres.sql) e [`consultas/mysql.sql`](consultas/mysql.sql).

## Dados de demonstração

Para apresentar o painel sem hardware, há funções que geram dados **sintéticos e identificados**: sensores `DEMO-01..03` sem coordenadas e leituras com `source = 'demonstracao'`, que o painel marca com um selo e a página pública ignora.

```sql
SELECT oasis_generate_demo(30);   -- PostgreSQL: 30 dias de dados
SELECT oasis_clear_demo();        -- remove tudo
```

Na API, o equivalente é `python -m app.cli seed-demo` / `clear-demo`, que funciona com qualquer banco.

## Segurança e LGPD

- Senhas com **PBKDF2-SHA256** (240 mil iterações); tokens de dispositivo (aleatórios de 192 bits) guardados como **SHA-256**. Nenhum segredo em texto.
- **Isolamento por organização:** `organization_id` em usuários, sensores e importações.
- **Dados pessoais mínimos:** nome, e-mail, último acesso e IP na auditoria. As imagens têm os metadados EXIF, inclusive GPS, removidos antes de serem gravadas.
- **Em produção:** papéis com privilégio mínimo, TLS entre API e banco, Data API do Supabase desligada para as tabelas da OASIS e backup diário criptografado.

## Equipe

| Integrante |
| --- |
| Antonio Vinícius |
| Renan Souza |
| Lucas Vinícius |
| Vitória Barboza |
