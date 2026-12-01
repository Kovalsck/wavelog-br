# Alterações em arquivos do upstream

Registro de toda alteração feita pelo wavelog-br em arquivos que vêm do
[Wavelog](https://github.com/wavelog/wavelog). O objetivo é facilitar o merge
de `upstream/dev` e saber o que reaplicar em caso de conflito.

Regras:

- Uma linha por alteração, com o motivo e o commit.
- Preferir pontos de extensão de uma linha (`$this->load->view('br/...')`).
- Quando a alteração for aceita no upstream, mover para "Integradas ao upstream".

## Ativas

| Arquivo | Alteração | Motivo | Feature | Commit | PR no upstream |
|---|---|---|---|---|---|
| — | — | — | — | — | — |

## Previstas

Ver `docs/br/ARQUITETURA.md`, seção 2.7.

| ID | Arquivo | Alteração |
|---|---|---|
| U1 | `application/views/interface_assets/header.php` | incluir `views/br/menu_items.php` |
| U2 | `application/views/interface_assets/footer.php` | incluir `views/br/footer_scripts.php` |
| U3 | `application/controllers/Qso.php` | devolver `qso_id` na resposta do salvamento |
| U4 | `application/config/gettext.php` | idioma `pt_BR` |

## Integradas ao upstream

| Arquivo | Alteração | PR |
|---|---|---|
| — | — | — |
