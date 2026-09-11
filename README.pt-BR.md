<p align="center">
  <img src="images/mascote.png" alt="mascote do dbSlice" width="120">
</p>

<h1 align="center">dbSlice — Exemplos de Jobs - 2.3</h1>

<p align="center">
  Arquivos de job prontos para adaptar, para o <a href="https://dbslice.net"><b>dbSlice</b></a> —
  a ferramenta desktop de replicação, migração e sincronização de tabelas entre bancos de dados.
</p>

<p align="center">
  <a href="https://dbslice.net">Site</a> ·
  <a href="mailto:suporte@dbslice.com.br">Suporte</a> ·
  <a href="README.md">Read in English</a>
</p>

---

## O que é o dbSlice?

O **dbSlice** replica, migra e sincroniza tabelas **entre bancos de dados** — do
mesmo motor ou não (SQL Server, PostgreSQL, MySQL/MariaDB, SQLite, Oracle,
Firebird, InterSystems IRIS/Caché) — a partir de um app desktop leve para Windows,
com **modo CLI headless** para rodar por agendador/automação. Sem servidor, sem
agente, sem privilégio elevado.

## O que é este repositório

Uma coleção pública de **arquivos `job.json` de exemplo** — o formato que o CLI do
dbSlice lê para rodar uma tarefa sem abrir a interface — mais algum material de
apoio, para quem já comprou o dbSlice ou está avaliando. Copie um exemplo, aponte
para os seus próprios perfis de conexão e rode:

```
dbSlice examples/04-sync-insert-new-only.json
```

> **Este repositório não contém credenciais, strings de conexão nem dados reais —
> e nunca deve conter.** Um job do dbSlice referencia um perfil de conexão **pelo
> nome** (o mesmo perfil configurado uma vez no app, com a senha protegida por
> DPAPI). Se você adaptar estes arquivos para uso próprio, **não commite** aqui
> hosts, portas, usuários, senhas ou nomes reais de tabela/coluna de produção. Veja
> [Notas de segurança](#notas-de-segurança) abaixo.

## Começando

1. No app, crie o(s) perfil(is) de conexão referenciado(s) pelo exemplo
   (**Ferramentas → Preferências**, ou a árvore de conexões), casando com a dupla
   `environment` + `db` usada no JSON — ou simplesmente edite esses dois campos
   para apontar para os seus próprios perfis.
2. Rode:
   ```
   dbSlice examples\01-export-json.json examples\01-export-json.log
   ```
   Código de saída `0` = sucesso, `1` = falha, `2` = o próprio arquivo de job é
   inválido (ou não há licença ativa).
3. Prefere um assistente visual? Abra **Ferramentas → Tarefas CLI** no app para
   montar, testar e rodar o mesmo arquivo pela tela, depois **Copiar comando CLI**.

![Editor de tarefas CLI](images/jobs-editor.png)

## Exemplos

| Arquivo | Tipo de job | O que mostra |
|---|---|---|
| [`01-export-json.json`](examples/01-export-json.json) | Export | Uma tabela → um arquivo JSON |
| [`02-export-csv-from-query.json`](examples/02-export-csv-from-query.json) | Export | Um `SELECT` livre → CSV, com e-mail de report ao final |
| [`03-export-excel-report.json`](examples/03-export-excel-report.json) | Export | Uma tabela filtrada (`where`) → relatório `.xlsx`, enviado para uma lista |
| [`04-sync-insert-new-only.json`](examples/04-sync-insert-new-only.json) | Insert | Só as linhas ausentes no destino são inseridas; as existentes não são tocadas |
| [`05-sync-clone-upsert.json`](examples/05-sync-clone-upsert.json) | Clone | Insere as novas **e** atualiza as que mudaram (`Upsert`) |
| [`06-sync-force-reload-migration.json`](examples/06-sync-force-reload-migration.json) | Sync (`ForceLoad`) | Trunca e recarrega uma réplica de relatório todo dia |
| [`07-status-reconciliation.json`](examples/07-status-reconciliation.json) | Status | Diff somente-leitura: o que falta de cada lado, sem gravar nada |
| [`08-sync-mask-sensitive-columns.json`](examples/08-sync-mask-sensitive-columns.json) | Clone + `ofuscar` | Atualiza um ambiente de QA/treinamento a partir da produção **mascarando as colunas não-chave** |
| [`09-big-transfer-sqlite-to-cloud.json`](examples/09-big-transfer-sqlite-to-cloud.json) | Clone | Uma tabela SQLite local grande (páginas de 100 mil linhas) clonada para um destino SQL Server na nuvem |

## Formato do arquivo de job (resumo)

```jsonc
{
  "nome": "rótulo que aparece no log/e-mail",
  "tipo": "Export | Sync | Insert | Clone | Status",
  "mode": "Upsert",                 // só para Sync — Upsert | InsertNew | InsertOnly | UpdateOnly | ForceLoad

  "origem": {
    "environment": "DEV",           // ambiente do perfil de conexão (igual na tela)
    "db": "userapp",                // nome do perfil de conexão
    "type": "TABLE | VIEW | QUERY",
    "object": "customers",          // tabela/view (quando type != QUERY)
    "query": "SELECT ...",          // comando livre (quando type = QUERY)
    "key": "id",                    // coluna-chave (keyset pagination)
    "where": "active = 1"           // filtro opcional, só na leitura
  },

  "destino": { "...": "mesma forma de origem — obrigatório para Sync/Insert/Clone/Status" },

  "diretory": "./out/",             "file": "saida.json",  "format": "JSON",   // só Export
  "pageSize": 20000,
  "createTargetIfMissing": false,   // Sync/Insert/Clone
  "ofuscar": false,                 // mascara toda coluna não-chave/não-FK na gravação
  "alertemail": false,  "email": ["ops@example.com"]
}
```

`Insert` e `Clone` são atalhos de `Sync` com `mode: "InsertNew"` e
`mode: "Upsert"`. Formatos de export: `JSON`, `CSV`, `XML`, `MARKDOWN`, `EXCEL`,
`SQL INSERT`, `SQL UPDATE`, `SQL MERGE`, `SQL DDL`, `SQL IN ID`, `CSV ID LIST`,
`C# DTO`, `C# MODEL`, `C# MAPPER`.

O próprio app gera um template comentado, pronto para editar, de qualquer tipo:

```
dbSlice --new export   meu-export.json
dbSlice --new sync     meu-sync.json
dbSlice --help
```

## Notas de segurança

- Um job **nunca** contém string de conexão nem senha — só a dupla
  `(environment, db)` que nomeia um perfil já configurado. As credenciais ficam no
  `connections.json` local do app, protegidas por DPAPI.
- `ofuscar: true` mascara toda coluna exceto a chave primária e as chaves
  estrangeiras (texto → `ab****`, número → `0`, data → `1900-01-01`) — útil para
  levar dados a um ambiente que não é produção.
- Antes de mandar um pull request aqui: confira que o exemplo não vaza host, IP
  ou nome de empresa reais, nome de tabela/coluna de produção, ou e-mail que não
  seja um placeholder (`@example.com`).

## Contribuindo

Pull requests com exemplos novos e **genéricos** são bem-vindos — uma combinação
de tipo de job diferente, um `where`/`query` mais elaborado, um trecho de
integração com agendador (Agendador de Tarefas do Windows, cron, CI). Mantenha os
exemplos autocontidos e livres de qualquer detalhe real de infraestrutura.

## Sobre o dbSlice

Feito pela **Thinwork Tecnologia da Informação**. Roda como usuário Windows
padrão — sem serviço, sem tarefa agendada, sem privilégio elevado, sem
telemetria. Interface em inglês, Português (Brasil), Español e Deutsch.

- Site: <https://dbslice.net> / <https://dbslice.com.br>
- Suporte: <suporte@dbslice.com.br> · Internacional: <support@dbslice.net>
- X: [@dbsliceapp](https://x.com/dbsliceapp) · [LinkedIn](https://www.linkedin.com/company/thinwork-tecnologia) · [YouTube](https://www.youtube.com/@dbslice)

## Licença

Os **arquivos de exemplo e o conteúdo  deste repositório** são distribuídos sob a
[licença MIT](LICENSE) — copie, adapte e reuse livremente. **O dbSlice em si é
software proprietário**, licenciado separadamente; veja o EULA em
<https://dbslice.net> ou dentro do app (**Ajuda → Sobre**).
