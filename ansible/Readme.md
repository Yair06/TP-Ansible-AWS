# 1. Génération de la clé moderne ed25519 sur la machine hôte
ssh-keygen -t ed25519 -N "" -f ~/.ssh/id_ed25519

# 2. Affichage de la clé publique pour la copier
cat ~/.ssh/id_ed25519.pub

# 3. Connexion initiale au VPS avec la clé d'origine (.pem)
ssh -i ~/.ssh/aws-ec2-key.pem admin@<IP_DU_VPS>

# 4. Ajout de la clé hôte dans les clés autorisées du VPS
mkdir -p ~/.ssh
echo "ssh-ed25519 VOTRE_CLE_PUBLIQUE_ICI" >> ~/.ssh/authorized_keys
chmod 700 ~/.ssh && chmod 600 ~/.ssh/authorized_keys
