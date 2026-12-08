<h1 align="center">
  📬 parro
</h1>

<p align="center">
  <em>A CLI and Python SDK for Parro, the Dutch school communication platform.</em><br>
  Mededelingen lezen, chatrooms volgen en bijlages openen — zonder de app te openen.
</p>

<p align="center">
  <a href="https://github.com/anneschuth/parro-cli/actions"><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/anneschuth/parro-cli/ci.yml?branch=main&label=CI"></a>
  <a href="https://pypi.org/project/parro/"><img alt="PyPI" src="https://img.shields.io/pypi/v/parro"></a>
  <a href="https://pypi.org/project/parro/"><img alt="Python" src="https://img.shields.io/pypi/pyversions/parro"></a>
  <a href="LICENSE"><img alt="License" src="https://img.shields.io/github/license/anneschuth/parro-cli"></a>
</p>

---

## Wat doet het?

`parro` geeft je toegang tot het [Parro](https://www.parro.com) schoolplatform vanuit de terminal:

- **Mededelingen** lezen met bijlages, direct openen in Preview
- **Chatrooms** bekijken en berichten lezen
- **Ongelezen** aantallen checken
- **Kalender** iCal URLs ophalen
- **JSON output** voor scripting en automatisering

Authenticatie gaat via een headless OAuth2 flow — geen browser nodig.

## Geen officiële koppeling

`parro` is een eigen project en heeft niets met Parro of ParnaSys te maken. Het gebruikt dezelfde inlogroute en API als de Parro-app. Die API is niet bedoeld voor externe toepassingen. ParnaSys heeft laten weten dat ze deze manier van koppelen niet wenselijk vinden en dat ze het technisch lastiger gaan maken. Reken er dus op dat `parro` op een gegeven moment niet meer werkt.

Alles draait op je eigen computer, met je eigen account. Er zit geen server tussen en er gaat niets naar mij of naar anderen.

### Gegevens van anderen

Wat je via Parro binnenkrijgt, gaat niet alleen over jou. Berichten bevatten namen van leerkrachten, andere ouders en kinderen, en bijlages zijn vaak foto's van kinderen. Die mensen hebben er niet voor gekozen dat hun gegevens buiten Parro terechtkomen. Gebruik `parro` dus zoals je de app gebruikt: om zelf te lezen. Zet de uitvoer niet op een server, in een gedeelde chat of in een externe dienst, en bewaar niet meer dan je nodig hebt. Wat jij met die gegevens doet, is jouw verantwoordelijkheid.

### Wat er op je computer blijft staan

| Bestand | Inhoud | Opruimen |
|---|---|---|
| `~/.config/parro/tokens.json` | Inlogtokens (mode `0600`) | `parro logout` |
| `~/.config/parro/.env` | Gebruikersnaam en wachtwoord, alleen na `parro login --store` (mode `0600`) | Zelf verwijderen |
| `~/.config/parro/.last_attachments` | Links naar de bijlages uit de laatste `parro announcements` | Zelf verwijderen |
| `$TMPDIR/parro-<bestandsnaam>` | Bijlages die je met `parro open` hebt geopend | Zelf verwijderen, of wachten tot je systeem de tijdelijke map opruimt |

## Installatie

```bash
# CLI (met pip)
pip install parro[cli]

# CLI (met uv, aanbevolen)
uv tool install parro[cli]

# CLI (met Homebrew)
brew install anneschuth/tap/parro

# Alleen SDK (geen rich/click)
pip install parro

# Vanuit source
git clone https://github.com/anneschuth/parro-cli.git
cd parro-cli
uv tool install .[cli]
```

## Snel aan de slag

```bash
# Inloggen
parro login

# Mededelingen bekijken
parro announcements

# Bijlage openen (nummer uit de output)
parro open 3

# Chatrooms
parro chatrooms
parro messages 12345

# Ongelezen berichten
parro unread
```

## Alle commando's

| Commando | Wat het doet |
|---|---|
| `parro login` | Inloggen via headless OAuth2 |
| `parro logout` | Tokens verwijderen |
| `parro account` | Account info tonen |
| `parro announcements` | Mededelingen ophalen (`--limit N`, `--group ID`) |
| `parro chatrooms` | Chatrooms tonen, gesorteerd op activiteit |
| `parro messages <id>` | Berichten in een chatroom (`--limit N`) |
| `parro open <ref>` | Bijlage openen op nummer of URL |
| `parro children` | Kinderen tonen |
| `parro groups` | Groepen tonen |
| `parro unread` | Ongelezen aantallen |
| `parro calendar` | iCal URLs tonen |
| `parro completion <shell>` | Shell completion script genereren |

### JSON output

Elke data-commando ondersteunt `--json` voor machine-leesbare output:

```bash
parro --json announcements --limit 5
parro --json chatrooms | jq '.[0].title'
```

## Configuratie

### Credentials

Drie manieren om in te loggen:

```bash
# 1. Interactief (prompts)
parro login

# 2. Command-line opties
parro login -u je@email.nl -p geheim

# 3. Environment variabelen of .env bestand
export PARRO_USERNAME=je@email.nl
export PARRO_PASSWORD=geheim
parro login
```

Voor `.env` bestanden: plaats ze in `~/.config/parro/.env` of in je huidige directory.

### Meerdere accounts op één login

Als je e-mailadres aan meerdere identiteiten gekoppeld is (bijvoorbeeld twee
verzorgers die hetzelfde adres delen), toont ParnaSys na het wachtwoord een
"Account kiezen"-pagina. Standaard wordt het eerste account gekozen; kies zelf met:

```bash
parro login --account "Jan"          # deel van de getoonde naam (of rol)
export PARRO_ACCOUNT=Jan             # of via env
```

### Tokens

Na het inloggen worden tokens opgeslagen in `~/.config/parro/tokens.json` (mode `0600`). De CLI refresht automatisch verlopen tokens.

## Shell completion

```bash
# bash — toevoegen aan ~/.bashrc
eval "$(parro completion bash)"

# zsh — toevoegen aan ~/.zshrc
eval "$(parro completion zsh)"

# fish
parro completion fish > ~/.config/fish/completions/parro.fish
```

## SDK gebruik

Het `parro` package kan ook als Python SDK gebruikt worden, zonder CLI-afhankelijkheden:

```python
from parro import ParroClient, ParroAuth, link_id, identity_name

# Inloggen (eenmalig)
tokens = ParroAuth.login("je@email.nl", "geheim")

# API gebruiken
with ParroClient(tokens["access_token"]) as client:
    for ann in client.get_all_announcements(limit=5):
        print(ann["title"], ann.get("_group_name", ""))

    for child in client.get_children():
        print(identity_name(child))
```

## Development

```bash
git clone https://github.com/anneschuth/parro-cli.git
cd parro-cli
uv sync --extra dev
uv run pre-commit install
uv run pytest
uv run parro --help
```

See [CONTRIBUTING.md](CONTRIBUTING.md) for more details.

## Bijdragen

Pull requests zijn welkom. Draai `uv run pytest`, `uv run ruff check .` en `uv run ty check` voordat je een PR opent; de CI doet hetzelfde.

Met dank aan [@mingoes](https://github.com/mingoes) (login-fix na de IDP-wijziging en de accountkeuze) en [@wienke](https://github.com/wienke) (paginering via Range-headers, Rich-escaping en de afkapbug in mededelingen).

## Licentie

MIT — see [LICENSE](LICENSE).
