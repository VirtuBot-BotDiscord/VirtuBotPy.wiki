## 🚀 Installation

### Prérequis

- **Python 3.14+** ([Télécharger](https://www.python.org/downloads/))
- **Git** ([Télécharger](https://git-scm.com/))
- **Un token Discord Bot** ([Guide](https://discord.com/developers/applications))

### Installation rapide

```bash
# 1. Cloner le repository
git clone https://github.com/Falous-dev/VirtuBot.git
cd VirtuBot

# 2. Installer les dépendances
pip install -r requirements.txt

# 3. Créer le fichier .env
echo DISCORD_TOKEN=votre_token_ici > .env

# 4. Lancer le bot
python main.py
```

### Configuration du Token Discord

1. Allez sur le [Discord Developer Portal](https://discord.com/developers/applications)
2. Créez une nouvelle application
3. Allez dans l'onglet **Bot**
4. Cliquez sur **Reset Token** et copiez-le
5. Collez le token dans votre fichier `.env`

**Important :** Activez les **Privileged Gateway Intents** :

- ✅ Presence Intent
- ✅ Server Members Intent
- ✅ Message Content Intent