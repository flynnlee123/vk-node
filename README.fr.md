<p align="center">
  <a href="https://vibekanban.com">
    <picture>
      <source srcset="frontend/public/vibe-kanban-logo-dark.svg" media="(prefers-color-scheme: dark)">
      <source srcset="frontend/public/vibe-kanban-logo.svg" media="(prefers-color-scheme: light)">
      <img src="frontend/public/vibe-kanban-logo.svg" alt="Logo Vibe Kanban">
    </picture>
  </a>
</p>

<p align="center">
  Exploitez 10× plus Claude Code, Gemini CLI, Codex, Amp et d’autres agents de codage...
</p>
<p align="center">
  <a href="https://www.npmjs.com/package/vibe-kanban"><img alt="npm" src="https://img.shields.io/npm/v/vibe-kanban?style=flat-square" /></a>
  <a href="https://github.com/BloopAI/vibe-kanban/blob/main/.github/workflows/publish.yml"><img alt="Statut du build" src="https://img.shields.io/github/actions/workflow/status/BloopAI/vibe-kanban/.github%2Fworkflows%2Fpublish.yml" /></a>
  <a href="https://deepwiki.com/BloopAI/vibe-kanban"><img src="https://deepwiki.com/badge.svg" alt="Demander à DeepWiki"></a>
</p>

<p align="center">
  <a href="./README.md">English</a> · <strong>Français</strong>
</p>

<h1 align="center">
  <a href="https://jobs.polymer.co/vibe-kanban?source=github"><strong>Nous recrutons !</strong></a>
</h1>

![](frontend/public/vibe-kanban-screenshot-overview.png)

## Aperçu

Les agents de codage IA écrivent de plus en plus le code du monde, et les ingénieurs humains passent désormais la majorité de leur temps à planifier, relire et orchestrer des tâches. Vibe Kanban simplifie ce processus et vous permet de :

- Passer facilement d’un agent de codage à un autre
- Orchestrer l’exécution de plusieurs agents, en parallèle ou en séquence
- Relire rapidement le travail et démarrer des serveurs de dev
- Suivre l’état des tâches sur lesquelles vos agents travaillent
- Centraliser la configuration des MCP pour vos agents
- Ouvrir des projets à distance via SSH lorsque Vibe Kanban s’exécute sur un serveur distant

Vous pouvez regarder une vidéo de présentation [ici](https://youtu.be/TFT3KnZOOAk).

## Installation

Assurez-vous d’être authentifié avec votre agent de codage préféré. La liste complète des agents compatibles se trouve dans la [documentation](https://vibekanban.com/docs). Ensuite, dans votre terminal :

```bash
npx vibe-kanban
```

## Documentation

Rendez-vous sur le [site](https://vibekanban.com/docs) pour la documentation et les guides utilisateurs à jour.

## Support

Nous utilisons [GitHub Discussions](https://github.com/BloopAI/vibe-kanban/discussions) pour les demandes de fonctionnalités. Ouvrez une discussion pour proposer une fonctionnalité. Pour les bugs, ouvrez une issue sur ce dépôt.

## Contribuer

Nous préférons que les idées et changements soient d’abord discutés avec l’équipe core via [GitHub Discussions](https://github.com/BloopAI/vibe-kanban/discussions) ou [Discord](https://discord.gg/AC4nwVtJM3), afin de parler des détails d’implémentation et de l’alignement avec la feuille de route. Merci de ne pas ouvrir de PR sans avoir d’abord discuté de votre proposition avec l’équipe.

## Développement

### Prérequis

- [Rust](https://rustup.rs/) (dernière version stable)
- [Node.js](https://nodejs.org/) (>=18)
- [pnpm](https://pnpm.io/) (>=8)

Outils de développement supplémentaires :
```bash
cargo install cargo-watch
cargo install sqlx-cli
```

Installer les dépendances :
```bash
pnpm i
```

### Lancer le serveur de dev

```bash
pnpm run dev
```

Cela démarre le backend. Une base de données vierge est copiée depuis le dossier `dev_assets_seed`.

### Compiler le frontend

Pour compiler uniquement le frontend :

```bash
cd frontend
pnpm build
```

### Compiler depuis les sources (macOS)

1. Exécutez `./local-build.sh`
2. Testez avec `cd npx-cli && node bin/cli.js`

### Variables d’environnement

Les variables d’environnement suivantes peuvent être configurées au build ou à l’exécution :

| Variable | Type | Défaut | Description |
|----------|------|--------|-------------|
| `POSTHOG_API_KEY` | Build | Vide | Clé API PostHog (désactive l’analytics si vide) |
| `POSTHOG_API_ENDPOINT` | Build | Vide | Endpoint PostHog (désactive l’analytics si vide) |
| `PORT` | Exécution | Auto-attribué | **Production** : port du serveur. **Dev** : port du frontend (le backend utilise `PORT+1`) |
| `BACKEND_PORT` | Exécution | `0` (auto-attribué) | Port du backend (mode dev uniquement, remplace `PORT+1`) |
| `FRONTEND_PORT` | Exécution | `3000` | Port du serveur de dev frontend (mode dev uniquement, remplace `PORT`) |
| `HOST` | Exécution | `127.0.0.1` | Hôte du serveur backend |
| `MCP_HOST` | Exécution | Valeur de `HOST` | Hôte de connexion du serveur MCP (utilisez `127.0.0.1` quand `HOST=0.0.0.0` sous Windows) |
| `MCP_PORT` | Exécution | Valeur de `BACKEND_PORT` | Port de connexion du serveur MCP |
| `DISABLE_WORKTREE_ORPHAN_CLEANUP` | Exécution | Non défini | Désactive le nettoyage des worktrees git (debug) |

Les variables **build-time** doivent être définies lors de `pnpm run build`. Les variables **runtime** sont lues au démarrage de l’application.

### Déploiement à distance

Lorsque vous exécutez Vibe Kanban sur un serveur distant (par ex. via systemctl, Docker ou un hébergement cloud), vous pouvez configurer votre éditeur pour ouvrir les projets via SSH :

1. **Accès via tunnel** : utilisez Cloudflare Tunnel, ngrok, ou équivalent pour exposer l’interface web
2. **Configurer le SSH distant** dans Settings → Editor Integration :
   - Définissez **Remote SSH Host** sur le nom de domaine ou l’IP de votre serveur
   - Définissez **Remote SSH User** sur votre utilisateur SSH (optionnel)
3. **Prérequis** :
   - Accès SSH depuis votre machine locale vers le serveur
   - Clés SSH configurées (sans mot de passe)
   - Extension VSCode Remote-SSH

Une fois configurés, les boutons "Open in VSCode" génèrent des URL du type `vscode://vscode-remote/ssh-remote+user@host/path` qui ouvrent votre éditeur local et se connectent au serveur distant.

Consultez la [documentation](https://vibekanban.com/docs/configuration-customisation/global-settings#remote-ssh-configuration) pour une configuration détaillée.

