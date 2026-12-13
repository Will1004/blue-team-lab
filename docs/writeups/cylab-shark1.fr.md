# Writeup — Shark1, analyse d'une capture PCAP

<div class="scope">
<strong>Contexte</strong> : challenge de forensics réseau, learning path « The Gauntlet »
(CyLab Security Academy). Difficulté : facile/moyenne. Périmètre : fichier fourni
par la plateforme, aucun système réel. <strong>Flag volontairement masqué.</strong>
</div>

## Énoncé

Une capture `shark1.pcapng` est fournie. L'objectif est de retrouver une chaîne de type
`academy{...}` qui traverse le trafic ; le challenge est classé « analyse réseau ».

## Démarche

### 1. Cartographier avant de chercher

```bash
capinfos shark1.pcapng                 # durée, nb paquets, protocoles
tshark -r shark1.pcapng -q -z io,phs   # hiérarchie des protocoles
```

Résultat typique de ce genre de capture : peu de protocoles, un flux HTTP ou un
transfert de fichier qui concentre l'information utile.

### 2. Suivre les conversations

```bash
tshark -r shark1.pcapng -q -z conv,tcp
tshark -r shark1.pcapng -Y "http.request" -T fields -e http.host -e http.request.uri
```

Les flux les plus volumineux sont rarement les plus intéressants : un petit POST vers
un hôte inconnu raconte souvent plus qu'un gros téléchargement.

### 3. Chercher la donnée, pas le mot « flag »

```bash
tshark -r shark1.pcapng -Y "http" -T fields -e http.file_data | head
strings -n 6 shark1.pcapng | grep -iE "academy|flag|ctf" | head
```

La chaîne apparaissait dans le corps d'une requête HTTP, en clair, non encodée.

### 4. Vérifier avant de conclure

```bash
tshark -r shark1.pcapng -Y 'http contains "academy"' -V | head -60
```

La vérification sert à éliminer un faux positif : un motif qui ressemble à un flag
peut venir d'un exemple dans une page, d'un cache, ou d'un doublon de capture.

## Résultat

Chaîne identifiée : `academy{…}` — **valeur masquée**, conformément à la règle de
publication. Le challenge est résolu côté plateforme, pas dans ce writeup.

## Côté défense

Ce que cette capture illustre pour une équipe blue team :

1. **Le clair dans le réseau existe encore.** HTTP en clair, identifiants ou secrets
   dans les URI : la capture est votre dernière chance de le prouver.
2. **Conservez les PCAP, mais pas que.** Un PCAP sans contexte (DHCP, DNS, inventaire)
   coûte des heures à réinterpréter trois semaines plus tard.
3. **Journalisez les métadonnées.** Flux, volumes, domaines : suffisant pour prioriser
   une investigation sans stocker tout le trafic.
4. **Détection réutilisable.** Une requête `http contains "<motif>"` sur le proxy ou
   l'IDS transforme un exercice forensics en règle de surveillance.

## Limites

- Une seule capture, donc aucune vision de la durée ni de la répétition du comportement.
- Aucun chiffrement rencontré : la méthode ne s'applique pas telle quelle à TLS sans
  clés de session.
- Le challenge est conçu pour être résolu : un trafic réel est beaucoup plus bruité.
