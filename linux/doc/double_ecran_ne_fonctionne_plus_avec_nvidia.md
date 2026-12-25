# Dépannage ecran externe ubuntu

### tester si la clé nividia est activer et non rejeter par les service

```ps
sudo modprobe nvidia

# si cette erreur
# modprobe: ERROR: could not insert 'nvidia': Key was rejected by service
```

### Étape 1 – Enregistrer la clé MOK

Dans le terminal, exécutez :

```ps
sudo mokutil --import /var/lib/shim-signed/mok/MOK.der
```

Le système vous demandera de créer un mot de passe temporaire.

Choisissez un mot de passe simple que vous pourrez saisir au prochain démarrage. Il ne s'agit pas de votre mot de passe Ubuntu.


### Étape 2 – Redémarrer Ubuntu

```ps
sudo reboot
```

Au redémarrage, un écran bleu MOK Manager devrait apparaître.


Effectuez les opérations suivantes :

1. Sélectionnez Enroll MOK.
2. Sélectionnez Continue.
3. Sélectionnez Yes.
4. Saisissez le mot de passe temporaire créé précédemment.
5. Sélectionnez Reboot.

Attention : ne choisissez pas « Change Secure Boot state ».

### Étape 3 – Vérifier que la clé est enregistrée

Une fois Ubuntu redémarré, ouvrez le terminal :

```ps
sudo mokutil --test-key /var/lib/shim-signed/mok/MOK.der

# Le résultat attendu est :
# /var/lib/shim-signed/mok/MOK.der is already enrolled
```

### Étape 4 – Tester NVIDIA

Exécutez :

```ps
sudo modprobe nvidia
```


Puis :

```ps
nvidia-smi
```


Si tout fonctionne, vous devriez voir votre GeForce GTX 1650 Ti dans le tableau NVIDIA-SMI.

Enfin :

```ps
xrandr
```


Nous vérifierons si HDMI-1 est de nouveau détecté.