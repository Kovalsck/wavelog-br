# wavelog-br — Arquitetura do fork

Documento de referência para o desenvolvimento do wavelog-br. Descreve como o
Wavelog está organizado, onde o código do fork entra e como a feature de
repetidoras será implementada.

Base analisada: branch `br`, criada a partir de `upstream/dev`
(commit `bf36987fad`, migration `314`).

---

## 1. Como o Wavelog está organizado

O Wavelog é uma aplicação **CodeIgniter 3** clássica (sem HMVC, sem Composer na
aplicação). Tudo fica dentro de `application/`, com o framework em `system/`.

### 1.1 Controllers — `application/controllers/`

- 92 controllers, um arquivo por área (`Qso.php`, `Awards.php`, `Notes.php`...).
- URL padrão do CI3: `/index.php/<controller>/<método>/<args>`.
- Não há subpastas hoje, mas o roteador do CI3 aceita **um nível** de
  subdiretório (`controllers/br/Repeaters.php` → `/br/repeaters`).
- Autorização no construtor, sempre com o mesmo padrão:

  ```php
  if (!$this->user_model->authorize(2)) {
      $this->session->set_flashdata('error', __("You're not allowed to do that!"));
      redirect('dashboard');
      exit;
  }
  ```

  Níveis em uso: `2` (usuário comum, 121 ocorrências), `3` (21) e `99`
  (administrador, 45).
- Endpoints AJAX ficam no próprio controller (ex.: `Qso::get_sota()`,
  `Qso::get_station_power()`) e devolvem JSON com `echo json_encode(...)`.

### 1.2 Models — `application/models/`

- 97 models, `CI_Model`, com Query Builder (`$this->db->...`).
- Autoload global (`application/config/autoload.php`): `user_model`,
  `user_options_model`, `logbooks_model`, `stations`, `oqrs_model`.
- QSOs ficam na tabela `TABLE_HRD_CONTACTS_V01` (colunas `COL_*`, padrão ADIF).
  A gravação passa por `Logbook_model::create_qso()`
  (`application/models/Logbook_model.php:136`).
- Frequências são gravadas em **Hz** (`Logbook_model::parse_frequency()`).
- Já existem models de diplomas nacionais no upstream (`Award_pl_polska.php`,
  `Helvetia_model.php`, `Jcc_model.php`, `Waja.php`, `Rac.php`), o que serve de
  modelo para diplomas brasileiros e mostra que o upstream aceita esse tipo de
  contribuição.

### 1.3 Views e assets

- Views em `application/views/<área>/`. Layout comum em
  `application/views/interface_assets/header.php` (menu) e `footer.php`.
- O `footer.php` (~3000 linhas) carrega o JavaScript de cada página com blocos
  `if ($this->uri->segment(1) == "qso") { ... }`. Não existe mecanismo genérico
  para um módulo registrar scripts.
- JS por página em `assets/js/sections/*.js`, carregado com
  `$this->paths->cache_buster(...)`.
- Strings para JS são injetadas no `footer.php` como variáveis globais
  (`var lang_general_edit_qso = "<?= __("Edit QSO"); ?>";`).
- Mapas usam Leaflet (já incluso em `assets/`).
- O formulário de QSO (`application/views/qso/index.php`) usa um campo visível
  `#freq_calculated` (na unidade preferida do usuário) e um oculto `#frequency`
  (Hz). A conversão é feita por `assets/js/sections/qrg_handler.js`.

### 1.4 Migrations — `application/migrations/`

- Migrations **sequenciais** do CI3 (`NNN_nome.php`, classe `Migration_nome`),
  hoje até `314_wwff_boundaries.php`.
- Versão alvo em `application/config/migration.php`
  (`$config['migration_version'] = 314`), registrada na tabela `migrations`.
- Rodam automaticamente em **toda requisição**: `OptionsLib::__construct()`
  chama `$this->migration->current()`.
- Estilo: `dbforge->add_field()` / `create_table()` com `table_exists()` antes;
  `down()` desfaz tudo; tarefas agendadas são inseridas na tabela `cron`.
- Consequência para o fork: **não podemos numerar migrations na mesma pasta**.
  Se o fork criar a `315`, a próxima migration do upstream com o número 315
  colide. Ver a seção 2.3.

### 1.5 Traduções (i18n)

- gettext via `php-gettext`, inicializado pelo hook `pre_controller`
  `application/hooks/gettext/Gettext.php`. Domínio único: `messages`.
- Funções usadas no código: `__()`, `_pgettext()`, `_ngettext()`.
- Arquivos:
  - modelo: `assets/lang_src/messages.pot` (4.538 strings);
  - traduções: `application/locale/<locale>/LC_MESSAGES/messages.po|.mo`;
  - instalador: domínio separado em `install/includes/gettext/`.
- `po_gen.sh` (raiz) varre `application assets src system`, regenera o `.pot`,
  faz merge em todos os `.po` e compila os `.mo`.
- Idiomas declarados em `application/config/gettext.php`.
- **Não existe pt-BR.** Só `pt_PT` (Portugal), com 223 das 4.538 strings sem
  tradução, mantido por um tradutor português.
- As traduções do upstream são geridas no Weblate
  (`translate.wavelog.org`). O `po_gen.sh` avisa para não mandar `.mo` em PR.
- O pacote `php-gettext` já tem funções por domínio (`_dgettext()`,
  `_dpgettext()`, `_dngettext()`), o que permite ao fork ter um domínio próprio.

### 1.6 Configurações

Há três níveis:

| Nível | Onde | Uso |
|---|---|---|
| Arquivo | `application/config/config.php` (gerado pelo instalador; no Docker fica em `application/config/docker/`) | Itens de infraestrutura (`$this->config->item(...)`) |
| Global (admin) | tabela `options` via `OptionsLib` (`$this->optionslib->get_option()` / `update()`) | Telas em `Options.php` / `views/options/tabs.php` |
| Por usuário | tabela `user_options` via `User_options_model` (`set_option($tipo, $nome, [$chave => $valor])`) | Preferências individuais |

### 1.7 Dados brasileiros que já existem no upstream

- As 27 UFs estão na tabela `primary_subdivisions` (DXCC `108`), criadas pela
  migration `173_primary_subdivisions.php`.
- Fronteiras das UFs existem em GeoJSON (`application/libraries/Geojson.php:32`).
- O modo de propagação ADIF `RPT` (repetidora) já existe em
  `application/config/adif_propmodes.php`.
- Modos digitais de voz: `DIGITALVOICE` com submodos `C4FM`, `DMR`, `DSTAR`,
  `FREEDV`, `M17`.
- Existe a tabela `bandedges` (limites de banda por modo, com padrão global
  `userid = -1` e personalização por usuário), que pode servir de base para a
  feature 3.

### 1.8 Docker no upstream

- `Dockerfile` na raiz (PHP 8.5 + Apache) e `docker/entrypoint.sh`.
- O ambiente roda com `CI_ENV=docker`; o instalador grava `config.php` e
  `database.php` em `application/config/docker/` (e não cria essa pasta).
- `DOCKER_DEVELOPMENT=true` liga a exibição de erros PHP.
- `PUID`/`PGID` remapeiam o usuário `www-data`, o que permite montar o código do
  host sem problemas de permissão.
- `docker-compose.yml` está no `.gitignore` do upstream; por isso o fork usa
  `docker-compose.dev.yml`.

---

## 2. Estrutura proposta para o fork

### 2.1 Princípios

1. Código do fork em arquivos novos, identificados por prefixo `br`/`Br_`
   ou pela subpasta `br/`.
2. Arquivos do upstream só recebem **pontos de extensão de uma linha**
   (um `load->view()` ou similar), todos registrados em
   `docs/UPSTREAM_CHANGES.md`.
3. Tabelas novas sempre com prefixo `br_`. Nenhuma migration altera tabela do
   upstream (nem coluna, nem índice, nem chave estrangeira apontando para ela).
4. Toda feature começa desligada.
5. O que for útil para todos (ex.: pt-BR, devolver `qso_id` no salvamento) vai
   como PR separado para o Wavelog, e o fork remove o próprio desvio quando o PR
   for aceito.

### 2.2 Pastas

```
application/
  controllers/br/
    Repeaters.php          /br/repeaters (lista, cadastro, edição, mapa, JSON)
    Repeaters_import.php   /br/repeaters_import (upload, prévia, confirmação)
    Settings.php           /br/settings (liga/desliga features)
  models/br/
    Br_repeaters_model.php
    Br_repeater_qso_model.php
    Br_settings_model.php
  libraries/br/
    Br_features.php        consulta se uma feature está ligada (global + usuário)
    Br_migration.php       roda as migrations do fork (ver 2.3)
    Br_csv_reader.php      leitura de CSV (delimitador, decimal com vírgula, encoding)
  helpers/
    br_i18n_helper.php     _br(), _brp(), _brn() — domínio gettext "wavelog_br"
  migrations_br/
    001_br_create_repeaters.php
    002_br_create_repeater_modes.php
    ...
  locale_br/
    pt_BR/LC_MESSAGES/wavelog_br.po / .mo
  views/br/
    footer_scripts.php     incluído pelo footer do upstream (1 linha)
    menu_items.php         incluído pelo header do upstream (1 linha)
    repeaters/ index.php, form.php, map.php, view.php
    repeaters_import/ upload.php, preview.php, result.php
    settings/ index.php
assets/
  js/sections/br/  repeaters.js, repeaters_map.js, repeaters_qso.js
  css/br/          br.css (só se for necessário)
  lang_src/br/     wavelog_br.pot
docs/
  UPSTREAM_CHANGES.md
  br/ ARQUITETURA.md, DESENVOLVIMENTO.md, formato CSV de repetidoras
po_gen_br.sh               igual ao po_gen.sh, só para o domínio wavelog_br
docker-compose.dev.yml
```

### 2.3 Migrations do fork (sem colidir com o upstream)

- Pasta própria `application/migrations_br/`, numeração própria (`001`, `002`...).
- Tabela de controle própria `br_migrations` (o CI3 permite trocar
  `migration_table` e `migration_path` passando um array ao carregar a
  biblioteca):

  ```php
  $this->load->library('migration', [
      'migration_enabled'  => TRUE,
      'migration_type'     => 'sequential',
      'migration_path'     => APPPATH . 'migrations_br/',
      'migration_table'    => 'br_migrations',
      'migration_version'  => 2,
      'migration_lockfile' => sys_get_temp_dir() . '/.br_migration_running',
  ], 'br_migration');
  $this->br_migration->current();
  ```

- Classes com prefixo (`Migration_br_create_repeaters`) para nunca colidir com
  nomes de classe do upstream no mesmo request.
- Quem dispara: `Br_migration`, chamada no construtor dos controllers `br/*`.
  Assim nenhum arquivo do upstream precisa mudar para as tabelas existirem. As
  tabelas são criadas na primeira vez que alguém abre `/br/settings` para ligar
  uma feature; enquanto nada estiver ligado, o banco fica idêntico ao do
  upstream.

### 2.4 Tabelas do fork

| Tabela | Feature | Conteúdo |
|---|---|---|
| `br_migrations` | infraestrutura | versão das migrations do fork |
| `br_repeaters` | 1 | cadastro de repetidoras |
| `br_repeater_modes` | 1 | modos de cada repetidora (1:N) |
| `br_repeater_qsos` | 1 | vínculo QSO ↔ repetidora |
| `br_repeater_history` | 1 | histórico de alterações (quem mudou o quê) |
| `br_bandplan` | 3 | faixas do plano brasileiro por classe (A/B/C), modo e status |
| `br_awards` / `br_award_rules` | 4 | definição de diplomas e concursos nacionais |
| `br_callsign_prefixes` | 5 | prefixos brasileiros → UF |

As tabelas das features 3 a 5 são apenas indicativas e serão detalhadas quando
chegarem.

### 2.5 Liga/desliga das features

- **Global (administrador)**: chaves com prefixo na tabela `options`, via
  `OptionsLib`. Ex.: `br_feature_repeaters`, `br_feature_bandplan`. Sem linha =
  desligado. Isso grava **dados** numa tabela do upstream, sem alterar a
  estrutura. (Ver pergunta P2.)
- **Por usuário**: `user_options` com `option_type = 'br'`. Ex.: classe do
  operador (A/B/C), usar autopreenchimento de repetidora, raio do mapa.
- `Br_features::enabled('repeaters')` responde se a feature está ativa para o
  usuário logado. Controllers `br/*` devolvem 404 quando a feature está
  desligada; `menu_items.php` e `footer_scripts.php` não imprimem nada.

### 2.6 Traduções do fork

Duas frentes, com tratamentos diferentes:

1. **Interface do Wavelog em pt-BR (feature 2)** — strings do upstream.
   Caminho recomendado: pedir ao upstream o idioma `pt_BR` no Weblate e traduzir
   lá. Assim a tradução não gera conflito de merge nos `.po` e beneficia todo
   usuário brasileiro do Wavelog. No fork, a única mudança seria a entrada
   `portuguese_brazilian` em `application/config/gettext.php`, enquanto o
   upstream não a tiver.
2. **Strings dos módulos do fork** — domínio gettext próprio `wavelog_br`,
   arquivos em `application/locale_br/`, funções `_br()` / `_brp()` / `_brn()`
   (wrappers de `_dgettext()` etc.). Mesma tecnologia, mesmo formato `.po`, mas
   sem tocar no `messages.pot` do upstream, que é regenerado a cada release. O
   `po_gen_br.sh` varre só os arquivos do fork. Quando uma feature for enviada
   ao upstream, as chamadas `_br()` viram `__()`.

   As strings-fonte continuam em inglês (padrão do projeto). Antes de criar uma
   string nova, usar `__()` se a frase já existir no `messages.pot`
   (ex.: "Save", "Delete", "Frequency", "Mode").

### 2.7 Pontos de alteração no upstream (previstos)

| # | Arquivo | Alteração | Feature | Vira PR? |
|---|---|---|---|---|
| U1 | `application/views/interface_assets/header.php` | 1 linha: `load->view('br/menu_items')` | todas | não |
| U2 | `application/views/interface_assets/footer.php` | 1 linha: `load->view('br/footer_scripts')` | 1, 3 | não |
| U3 | `application/controllers/Qso.php` | incluir `qso_id` no JSON de resposta do salvamento | 1 | sim |
| U4 | `application/config/gettext.php` | entrada `portuguese_brazilian` (`pt_BR`) | 2 | sim |

O campo de repetidora no formulário de QSO é injetado por JavaScript, sem
alterar `views/qso/index.php`.

---

## 3. Feature 1 — Repetidoras brasileiras

### 3.1 Banco de dados

**`br_repeaters`**

| Coluna | Tipo | Observação |
|---|---|---|
| `id` | INT UNSIGNED AUTO_INCREMENT PK | |
| `callsign` | VARCHAR(20) NOT NULL | indicativo da repetidora, maiúsculo |
| `name` | VARCHAR(100) NULL | nome/apelido ("Pico do Jaraguá") |
| `city` | VARCHAR(100) NOT NULL | |
| `state` | CHAR(2) NOT NULL | UF; validada contra `primary_subdivisions` (DXCC 108) |
| `locator` | VARCHAR(10) NULL | Maidenhead (4, 6 ou 8 caracteres) |
| `latitude` | DECIMAL(9,6) NULL | calculada do locator se não informada |
| `longitude` | DECIMAL(9,6) NULL | idem |
| `output_freq` | BIGINT UNSIGNED NOT NULL | Hz — o que o operador escuta |
| `offset_hz` | BIGINT NOT NULL DEFAULT 0 | Hz com sinal; entrada = saída + offset |
| `tone_mode` | VARCHAR(5) NOT NULL DEFAULT 'NONE' | `NONE`, `CTCSS`, `DCS` |
| `ctcss_tx` | DECIMAL(4,1) NULL | tom de acesso (Hz) |
| `ctcss_rx` | DECIMAL(4,1) NULL | tom de saída, se houver |
| `dcs_code` | VARCHAR(5) NULL | ex.: `023N` |
| `status` | VARCHAR(12) NOT NULL DEFAULT 'unverified' | `active`, `inactive`, `unverified` |
| `last_verified` | DATE NULL | data da última verificação |
| `network` | VARCHAR(100) NULL | EchoLink, BrandMeister, rede regional etc. |
| `notes` | TEXT NULL | |
| `source` | VARCHAR(20) NOT NULL DEFAULT 'manual' | `manual`, `csv` |
| `created_by` / `updated_by` | INT NULL | `users.user_id` (sem FK) |
| `created_at` / `updated_at` | DATETIME | |

Índices: `UNIQUE (callsign, output_freq)` (evita duplicatas e é a chave de
atualização na importação), `(state)`, `(status)`, `(latitude, longitude)`.

**`br_repeater_modes`** — uma repetidora pode ter mais de um modo
(FM + C4FM, FM + DMR).

| Coluna | Tipo | Observação |
|---|---|---|
| `id` | INT UNSIGNED AUTO_INCREMENT PK | |
| `repeater_id` | INT UNSIGNED NOT NULL | FK → `br_repeaters.id` ON DELETE CASCADE |
| `mode` | VARCHAR(10) NOT NULL | `FM`, `DMR`, `DSTAR`, `C4FM`, `M17`, `NXDN`, `P25` |
| `color_code` | TINYINT NULL | DMR |
| `dstar_module` | CHAR(1) NULL | D-STAR (A/B/C) |
| `dg_id` | TINYINT NULL | C4FM |

Mapeamento para os modos do Wavelog (em arquivo de config do fork):
`FM → FM`, `DMR → DIGITALVOICE/DMR`, `DSTAR → DIGITALVOICE/DSTAR`,
`C4FM → DIGITALVOICE/C4FM`, `M17 → DIGITALVOICE/M17`. NXDN e P25 não têm
submodo ADIF; ficam só informativos (ver pergunta P7).

**`br_repeater_qsos`** — vínculo do QSO com a repetidora.

| Coluna | Tipo | Observação |
|---|---|---|
| `qso_id` | INT UNSIGNED PK | `TABLE_HRD_CONTACTS_V01.COL_PRIMARY_KEY` (sem FK) |
| `repeater_id` | INT UNSIGNED NOT NULL | FK → `br_repeaters.id` |
| `created_at` | DATETIME | |

Sem chave estrangeira para a tabela de QSOs, para não interferir em migrations
futuras do upstream. Vínculos órfãos (QSO apagado) são removidos por uma tarefa
na tabela `cron` e ignorados nas consultas (`JOIN`).

**`br_repeater_history`** — `id`, `repeater_id`, `user_id`, `action`
(`create`, `update`, `delete`, `import`), `changes` (JSON com antes/depois),
`created_at`. Permite saber quem alterou um cadastro compartilhado e desfazer
erros.

### 3.2 Telas

Todas sob `/br/...`, visíveis só com a feature ligada.

1. **Lista** (`/br/repeaters`) — tabela com o mesmo componente de tabelas que o
   Wavelog já usa; filtros por UF, modo, banda (2 m, 70 cm), status e texto
   livre; coluna de distância até a estação ativa; ações editar/ver.
2. **Cadastro / edição** (`/br/repeaters/add`, `/br/repeaters/edit/{id}`) —
   campos da seção 3.1; frequência digitada em MHz (aceita vírgula ou ponto);
   offset com atalhos (−600 kHz em 2 m, +5 MHz em 70 cm); tom só aparece conforme
   `tone_mode`; lista de modos com campos extras por modo; UF em lista; locator
   validado e prévia num mini-mapa.
3. **Detalhe** (`/br/repeaters/view/{id}`) — dados, mapa, QSOs feitos por ela
   (do usuário logado) e histórico de alterações.
4. **Mapa** (`/br/repeaters/map`) — Leaflet centrado no locator da estação
   ativa, filtro de raio (padrão 100 km) e de modo/status; marcadores por
   status; popup com frequência, offset, tom e link para edição.
5. **Importação** (`/br/repeaters_import`) — ver 3.3.
6. **Configurações** (`/br/settings`) — liga/desliga global (admin) e
   preferências do usuário.

Menu: um item "Repetidoras" no menu já existente (ver pergunta P5) via
`views/br/menu_items.php`.

### 3.3 Fluxo de importação CSV

1. **Upload** — arquivo `.csv` até 5 MB. Validação com `Upload_guard`
   (espaço em disco) e checagem de extensão/MIME. O arquivo fica em
   `application/cache/` com nome aleatório e é apagado ao fim (ou após 1 h).
2. **Leitura** (`Br_csv_reader`):
   - detecta o delimitador (`;` ou `,`); o Excel em português salva com `;`;
   - detecta o encoding (UTF-8, com ou sem BOM, ou Windows-1252) e converte
     para UTF-8;
   - aceita decimal com vírgula (`146,730`) ou ponto;
   - cabeçalho obrigatório; colunas por nome, em qualquer ordem.
3. **Colunas** (formato documentado em `docs/br/`):
   `callsign, city, state, locator, output_mhz, offset_khz, tone_mode, ctcss,
   dcs, modes, status, last_verified, network, notes`
   (`modes` separado por `|`, ex.: `FM|C4FM`; `last_verified` em
   `AAAA-MM-DD` ou `DD/MM/AAAA`).
4. **Validação por linha** — indicativo, UF existente, locator válido,
   frequência dentro das faixas de 2 m / 70 cm / 6 m / 23 cm, offset numérico,
   tom CTCSS dentro da lista padrão, código DCS válido, modo conhecido.
5. **Prévia** — nada é gravado ainda. Cada linha é classificada como
   *nova*, *atualização* (mesmo `callsign + output_freq`, com as diferenças
   destacadas), *sem mudança* ou *erro* (com o motivo). O usuário escolhe se
   atualiza as existentes ou só insere novas.
6. **Confirmação** — grava em transação; `source = 'csv'`; cada linha gera um
   registro em `br_repeater_history` com `action = 'import'`.
7. **Resultado** — totais e um CSV para baixar com as linhas rejeitadas.

Exportação no mesmo formato (`/br/repeaters/export`), para que a base possa
circular entre usuários e voltar a ser importada.

### 3.4 Integração com o formulário de QSO

O Wavelog salva o QSO por AJAX (`POST /qso`, tratado em
`Qso::index()` → `Qso::saveqso()` → `Logbook_model::create_qso()`).

**Carregamento** — `views/br/footer_scripts.php` (incluída pelo `footer.php`)
carrega `assets/js/sections/br/repeaters_qso.js` na página `qso`, só com a
feature ligada.

**Campo de repetidora** — o script insere um campo "Repetidora" ao lado da
frequência, com busca por indicativo ou cidade. A lista vem de
`GET /br/repeaters/nearby?q=...` e é ordenada pela distância até o locator da
estação ativa.

**Ao escolher uma repetidora**, o script preenche:

| Campo do formulário | Valor |
|---|---|
| Frequência TX (`#freq_calculated` / `#frequency`) | saída + offset (entrada da repetidora), na unidade do usuário, usando as funções do `qrg_handler.js` |
| Frequência RX (`#frequency_rx`) | saída da repetidora |
| Banda | derivada da frequência (mecanismo já existente) |
| Modo / submodo | modo escolhido (se a repetidora tiver mais de um, o usuário escolhe) |
| Propagação (`prop_mode`) | `RPT` |
| Comentário | opcional: `RPT PY2XXX 147.000 -600 CTCSS 67.0` (ver pergunta P6) |

CTCSS/DCS não têm campo no ADIF, então ficam no cadastro da repetidora e,
opcionalmente, no comentário.

`RPT` está em `lotw_unsupported_prop_modes` (`application/config/lotw.php:23`):
o Wavelog já marca esses QSOs para **não** irem ao LoTW, o que segue a regra da
ARRL para contatos via repetidora. O autopreenchimento deve deixar isso visível
ao usuário.

**Vínculo após salvar** — hoje a resposta de `Qso::index()` não traz o ID do
QSO criado (`saveqso()` o tem em `$result['qso_id']`, mas não o repassa).
Proposta:

- **U3 (PR para o upstream)**: incluir `qso_id` no JSON de resposta. Mudança de
  uma linha e útil para qualquer integração.
- Com o `qso_id`, o script chama `POST /br/repeaters/link_qso`
  (`qso_id`, `repeater_id`). O servidor confere se o QSO pertence a uma estação
  do usuário antes de gravar em `br_repeater_qsos`.
- Alternativa sem alterar o upstream: o script guarda a repetidora escolhida e o
  servidor localiza o QSO depois por estação + indicativo + data/hora. Funciona,
  mas é frágil com QSOs duplicados ou muito próximos.

**Edição de QSO** — numa etapa seguinte, o modal de edição pode mostrar e trocar
a repetidora vinculada pelo mesmo mecanismo de injeção via JS.

### 3.5 Permissões (proposta)

| Ação | Nível |
|---|---|
| Ver lista, mapa, usar no QSO | `authorize(2)` |
| Cadastrar e editar | `authorize(2)` (com histórico) |
| Excluir, importar CSV | `authorize(99)` |
| Ligar/desligar a feature | `authorize(99)` |

---

## 4. O que não foi possível confirmar no código

1. Nenhum teste foi executado: a máquina de análise não tem PHP nem Docker
   instalados. O `docker-compose.dev.yml` foi validado só na sintaxe.
2. Se carregar a biblioteca `migration` uma segunda vez com outro nome de
   objeto (`br_migration`) e outra configuração funciona sem efeitos colaterais
   no mesmo request em que `OptionsLib` já a carregou. O código do `Loader`
   indica que sim, mas precisa de teste.
3. Se o roteamento de controllers em subpasta (`controllers/br/`) funciona com
   o `.htaccess` e as rotas atuais. É comportamento padrão do CI3, mas nenhum
   controller do Wavelog usa subpasta hoje.
4. Como o JS do formulário de QSO trata a resposta do salvamento e em que ponto
   é seguro chamar `link_qso` (o fluxo em `assets/js/sections/qso.js` tem debounce
   e reset do formulário).
5. Qual função de `qrg_handler.js` é a forma certa de definir a frequência por
   script sem disparar efeitos colaterais (troca de banda, CAT).
6. Se o upstream tem interesse em `pt_BR` no Weblate e quem seria o tradutor
   responsável.
7. Como a tabela `bandedges` é usada hoje (só DX cluster/bandmap ou também no
   formulário de QSO), o que define se a feature 3 estende ela ou usa
   `br_bandplan` separada.

---

## 5. Perguntas antes de implementar

- **P1 — Base de repetidoras:** a base é compartilhada por todos os usuários da
  instalação (uma lista só, editada em conjunto) ou cada usuário tem a sua?
  A proposta assume compartilhada.
- **P2 — Configurações:** gravar as chaves `br_*` como *linhas* nas tabelas
  `options` e `user_options` do upstream é aceitável para a regra "não alterar
  tabelas do upstream"? A alternativa é uma tabela `br_settings` própria.
- **P3 — Fonte de dados:** existe uma lista de repetidoras de onde partir
  (LABRE, grupos regionais, planilha própria)? Se sim, preciso de um arquivo de
  exemplo para fechar o formato do CSV e saber se a licença permite distribuir
  os dados junto com o fork.
- **P4 — Alteração U3:** posso propor ao upstream o PR que devolve `qso_id` no
  salvamento? Ou prefere a alternativa sem alterar o upstream (localizar o QSO
  depois)?
- **P5 — Menu:** onde o item "Repetidoras" deve aparecer (menu "Logbook",
  "Ferramentas", ou um menu "Brasil" próprio para todas as features do fork)?
- **P6 — Comentário do QSO:** ao logar via repetidora, escrever indicativo e tom
  no campo de comentário do QSO é desejado, opcional (preferência do usuário) ou
  indesejado?
- **P7 — Modos:** quais modos entram na lista (FM, DMR, D-STAR, C4FM, M17, NXDN,
  P25, TETRA, analógico com EchoLink)? Os que não têm modo ADIF devem ser logados
  como quê?
- **P8 — Permissões:** a tabela da seção 3.5 está boa? Usuário comum pode excluir
  repetidora ou só marcar como inativa?
- **P9 — Tradução pt-BR (feature 2):** prefere traduzir no Weblate do upstream
  (recomendado) ou manter o `messages.po` pt-BR só no fork?
- **P10 — Plano de bandas (feature 3):** qual documento da Anatel é a referência
  dos limites por classe (A, B, C)? Preciso da versão exata para não codificar
  faixas desatualizadas.
- **P11 — Docker:** o compose de desenvolvimento deve ficar versionado no
  repositório (como está agora) ou só no seu ambiente?
- **P12 — Público:** o fork vai rodar só para você/sua estação ou como serviço
  para outros radioamadores (por exemplo, um site para um radioclube)? Isso muda
  as prioridades de permissões e de moderação dos cadastros.
