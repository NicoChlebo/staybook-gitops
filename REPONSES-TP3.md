# TP 3 — StayBook sécurisé : DevSecOps avec Trivy, Kyverno et Argo CD

**Étudiant :** Nicolas Chlebowski  
**Formation :** EFFICOM TECH 5 — Module Kubernetes · GitOps avec Argo CD  
**Dépôt GitOps :** `https://github.com/NicoChlebo/staybook-gitops`  
**Dépôt Sources :** `https://github.com/NicoChlebo/staybook-src`  
**Périmètre :** Parties 0 à 5 (cœur complet du TP) avec preuves visuelles annotées.

---

## Partie 0 — Le cluster revient, pas les secrets

### Question 1
- **État de `staybook-dev` et `staybook-prod`** : les deux applications sont en statut **`OutOfSync`** et santé **`Degraded`**. Les pods PostgreSQL (`postgres-hotels-0` et `postgres-reservations-0`) restent bloqués en `CreateContainerConfigError` (en attente de leurs Secrets) et les Deployments de la vague suivante (`front`, `gateway`, `hotels-service`, `reservations-service`) restent `Missing`.
- **Message porté par chaque `SealedSecret`** (`SYNCED: False`) :
  - `postgres-hotels` : `no key could decrypt secret (POSTGRES_USER, POSTGRES_DB, POSTGRES_PASSWORD)`
  - `postgres-reservations` : `no key could decrypt secret (POSTGRES_PASSWORD, POSTGRES_USER, POSTGRES_DB)`
- **Ce qui manque et pourquoi personne ne peut le recréer** : il manque la **clé privée asymétrique** (`tls.key`) du Secret `sealed-secrets-key-*` générée par le contrôleur Sealed Secrets de l'ancien cluster du TP 2. Le nouveau cluster a généré une nouvelle paire de clés RSA aléatoire ; comme l'ancienne clé privée n'avait pas été sauvegardée hors du cluster avant sa suppression et qu'elle n'est (volontairement) pas dans Git, il est cryptographiquement impossible de la recalculer ou de déchiffrer les anciens `SealedSecret`.

#### Preuves visuelles (Partie 0.1)

![Argo CD OutOfSync Degraded après reconstruction du cluster](captures-tp3/01a-argocd-outofsync-degraded.png)
> **Explication :** Après reconstruction complète du cluster `argocd-tp`, `root`, `sealed-secrets` et `concierge` sont `Synced / Healthy`, mais `staybook-dev` et `staybook-prod` restent bloquées en **`OutOfSync / Degraded`** car la vague 0 (PostgreSQL) ne devient jamais `Healthy`.

![Erreur SealedSecret no key could decrypt secret et pods en CreateContainerConfigError](captures-tp3/01b-sealedsecrets-no-key-decrypt.png)
> **Explication :** Les deux `SealedSecret` affichent **`SYNCED: False`** avec le message **`no key could decrypt secret`** (la nouvelle clé du contrôleur ne correspond pas aux secrets chiffrés au TP 2). Les pods PostgreSQL échouent donc en **`CreateContainerConfigError`** faute de Secret Kubernetes.

### Question 2
- **Ce que fait la dernière partie du script `scripts/reseal-secrets.sh`** : après avoir rechiffré les 4 mots de passe avec le nouveau certificat public, elle exporte le Secret Kubernetes contenant la clé privée du contrôleur (`kubectl -n kube-system get secret -l sealedsecrets.bitnami.com/sealed-secrets-key -o yaml`) dans un fichier local avec des droits restreints (`chmod 600`).
- **Où le fichier est écrit et pourquoi surtout pas dans le dépôt** : il est écrit dans le répertoire personnel **hors dépôt** (`~/sealed-secrets-cle-privee-YYYYMMDD-HHMM.yaml`). Il ne faut jamais le commiter dans Git car quiconque ayant accès en lecture au dépôt pourrait alors déchiffrer tous les `SealedSecret`, annulant totalement l'intérêt du chiffrement.
- **En entreprise** : on stocke cette clé de sauvegarde dans un coffre-fort de secrets sécurisé, chiffré et audité (HashiCorp Vault, AWS Secrets Manager, Azure Key Vault, GCP Secret Manager ou un KMS avec accès restreint aux administrateurs plateforme).

### Question 3
- **Sur quoi la synchronisation était bloquée** : l'opération de sync en cours affichait `Running | waiting for healthy state of apps/StatefulSet/postgres-hotels and 1 more resources`. À cause des **sync waves** (`sync-wave: "0"` sur PostgreSQL, avant les microservices sur les vagues suivantes), Argo CD attend indéfiniment que les StatefulSets PostgreSQL deviennent `Healthy` avant de passer à la suite — ce qui est impossible tant que les anciens `SealedSecret` ne peuvent pas créer les Secrets attendus par les pods.
- **Pourquoi un nouveau commit ne suffisait pas à la débloquer** : Argo CD n'exécute qu'**une seule opération de synchronisation à la fois** par Application. Tant que la première opération reste bloquée en état `Running`, Argo CD détecte bien le nouveau commit (`OutOfSync from HEAD`) mais ne peut pas lancer une nouvelle synchronisation avant que l'opération bloquée ne soit annulée manuellement (`argocd app terminate-op`).
- **En production** : la durée réelle d'une telle panne n'est pas les 10 secondes nécessaires pour taper `terminate-op`, mais bien **le temps de diagnostiquer et comprendre** pourquoi le déploiement reste bloqué (enquêter sur les pods en `CreateContainerConfigError`, remonter aux `SealedSecret`, puis comprendre qu'Argo CD bloque la file sur une sync wave en cours).

#### Preuves visuelles (Partie 0.2 — Retour à la normale après rechiffrement + `terminate-op`)

![Argo CD toutes les applications Synced Healthy](captures-tp3/02a-argocd-synced-healthy.png)
> **Explication :** Une fois les secrets rechiffrés avec le certificat du nouveau cluster (clé privée sauvegardée hors Git) et les opérations bloquées annulées via `argocd app terminate-op`, les 5 applications repassent toutes **`Synced / Healthy`**.

![SealedSecrets SYNCED True et 6 pods staybook-dev en Running](captures-tp3/02b-sealedsecrets-synced-pods-running.png)
> **Explication :** Les deux `SealedSecret` sont désormais **`SYNCED: True`** et les **6 pods** de `staybook-dev` (bases PostgreSQL + services + gateway + front) tournent en **`1/1 Running`**.

---

## Partie 1 — Trivy, à la main

### Question 4
- **Nombre de failles pour `staybook-front:v1` (`alpine 3.21.3`)** : **235 failles au total** (`UNKNOWN: 0`, `LOW: 49`, `MEDIUM: 109`, `HIGH: 74`, `CRITICAL: 3`), dont **77 failles `HIGH,CRITICAL` corrigeables**.
- **Signification des colonnes** :
  - `Installed Version` : version du paquet/bibliothèque actuellement embarquée dans l'image.
  - `Fixed Version` : première version contenant le correctif de sécurité (vide si aucun correctif n'est encore publié).
  - `Status` : statut de la vulnérabilité vis-à-vis de la distribution (`fixed` = un correctif existe, `affected` = touché sans correctif disponible).
- **D'où viennent ces failles ?** Nous n'avons écrit que du HTML/CSS/JS statique et `nginx.conf` : toutes ces failles proviennent de l'**image de base** déclarée dans le `Dockerfile` (`FROM nginx:1.27-alpine`, basée sur `alpine 3.21.3` et ses paquets système comme `brotli-libs`, `busybox`, `openssl`, `libcurl`, etc.).

![Trivy image staybook-front:v1 — 77 failles HIGH/CRITICAL](captures-tp3/03a-trivy-image-front-v1-77-cves.png)
> **Explication :** Scan Trivy (`--severity HIGH,CRITICAL --ignore-unfixed`) de `staybook-front:v1` : **77 vulnérabilités graves corrigeables (`HIGH: 74, CRITICAL: 3`)**, toutes héritées de la couche OS `alpine 3.21.3` de l'image de base `nginx:1.27-alpine`.

### Question 5
- **Ce que change `--ignore-unfixed`** : il masque les vulnérabilités pour lesquelles aucune `Fixed Version` n'existe encore (statut `affected` / `will_not_fix`). Dans notre scan de `staybook-front:v1`, les 77 failles `HIGH,CRITICAL` ont toutes un correctif disponible (donc le total reste 77), mais sur d'autres images cela évite de bloquer sur des CVE sans solution.
- **Pourquoi c'est raisonnable pour un pipeline bloquant** : un développeur ne peut pas corriger une faille dont le correctif n'existe pas encore en amont ; bloquer la CI sur des failles non corrigeables paralyserait totalement les livraisons (y compris les correctifs urgents).
- **Pourquoi ne pas bloquer sur `MEDIUM` et `LOW`** : ces gravités génèrent beaucoup de bruit (ici 158 failles sur 235) et nécessitent souvent une exposition très spécifique. Bloquer uniquement sur `HIGH,CRITICAL` corrigeables concentre l'effort sur les risques exploitables tout en gardant une CI viable ; les failles moyennes/basses restent visibles dans les rapports (`Security → Code scanning`).

### Question 6
- **`alpine`** : les paquets du système d'exploitation (couche OS Alpine Linux, ex. `openssl`, `busybox`, `musl`). Cela dépend directement de la directive **`FROM`** du `Dockerfile` (`node:20-alpine`).
- **`node-pkg`** : les bibliothèques applicatives Node.js installées dans `/app/node_modules/` (ex. `body-parser`, `tar`, `express`, etc.). Cela dépend directement du fichier **`package.json`** (et de ses dépendances transitives installées par `npm install`).

### Question 7
- **Reproches de Trivy sur `front/Dockerfile`** :
  - **`DS-0002` (`HIGH`)** : *« Specify at least 1 USER command in Dockerfile with non-root user as argument »* — le conteneur s'exécute par défaut en `root` (UID 0).
  - **`DS-0026` (`LOW`)** : *« Add HEALTHCHECK instruction in your Dockerfile »* — aucune instruction `HEALTHCHECK` n'est définie (moins critique dans Kubernetes qui gère ses propres `readinessProbe`/`livenessProbe`).
- **Pourquoi `root` dans un conteneur est risqué malgré l'isolation** : les conteneurs partagent le **noyau Linux de l'hôte**. Si un attaquant compromet l'application et exploite une faille d'évasion de conteneur (*container escape*, mauvaise configuration de volume ou faille noyau), le processus qui tournait en `UID 0` dans le conteneur se retrouve avec les privilèges **`root` sur la machine hôte** (sauf *user namespaces* activés), pouvant alors compromettre l'ensemble du nœud Kubernetes et les autres pods.

![Trivy config front/ — 2 misconfigurations Dockerfile dont 1 HIGH](captures-tp3/03b-trivy-config-dockerfile-failures.png)
> **Explication :** Avant même de construire une image, `trivy config front/` analyse statiquement le `Dockerfile` et relève **2 échecs** (`LOW: 1` `DS-0026` et **`HIGH: 1` `DS-0002`** : absence de directive `USER` non-root).

### Question 8
- **Fichier lu par Trivy pour les dépendances Node** : un **lockfile** (`package-lock.json`, `yarn.lock` ou `pnpm-lock.yaml`), qui fige l'arbre exact des versions résolues (dépendances directes et transitives).
- **Existe-t-il dans `gateway/` ?** Non : `gateway/` ne contient que `package.json` (avec des plages de versions `^...`) et aucun `package-lock.json`. Trivy ne peut donc pas savoir quelles versions exactes seront téléchargées lors du build.
- **Ce que cela apprend sur `npm install` sans lockfile** : sans `package-lock.json` (et sans `npm ci`), le build n'est **pas reproductible** — deux builds à quelques jours d'intervalle peuvent installer des versions mineures/patch différentes (et potentiellement introduire des vulnérabilités ou des régressions silencieuses) qui échappent aux scans de sources avant construction.

---

## Partie 2 — L'étage sécurité de la CI

### Question 9
- **Les trois jobs du workflow `.github/workflows/front.yml`** :
  1. `securite-code` (*Sécurité 1/2*) : vérifie le `Dockerfile` avec `trivy config` (mauvaises configurations `HIGH,CRITICAL`) et scanne tout le dépôt avec `trivy fs --scanners secret` (tokens, clés, mots de passe oubliés), **avant** de construire quoi que ce soit.
  2. `build-scan-push` (*Sécurité 2/2*, `needs: securite-code`) : construit l'image localement, génère et envoie le rapport SARIF dans l'onglet *Security*, passe la **barrière** `trivy image --severity HIGH,CRITICAL --ignore-unfixed --exit-code 1`, puis (seulement si la barrière passe) construit en multi-architecture (`amd64` + `arm64`), publie sur `ghcr.io`, génère l'inventaire **SBOM** (CycloneDX) en artefact, et **signe** l'image avec **Cosign**.
  3. `update-gitops` (*CD*, `needs: build-scan-push`) : clone `staybook-gitops` avec `GITOPS_TOKEN` et met à jour le tag dans `overlays/dev/kustomization.yaml`.
- **Ce qui garantit qu'une image vulnérable n'atteint jamais `ghcr.io`** : le premier build utilise **`load: true`** (sans `push: true`), ce qui charge l'image uniquement dans le démon Docker local du runner pour la scanner. L'étape **`Scan de l'image — barrière`** tourne avec `--exit-code 1` **avant** l'étape `Connexion à ghcr.io` et le second build (`push: true`). Si une faille grave corrigeable est détectée, le job s'arrête immédiatement : l'image n'est jamais poussée sur le registre et `update-gitops` est skippé.

### Question 10
- **Qu'est-ce qu'un tag Git et qui peut le déplacer ?** Un tag Git (ex. `@v4`) est un simple pointeur lisible vers un commit. Contrairement à un SHA de commit (empreinte cryptographique immuable), **n'importe qui disposant d'un accès en écriture sur le dépôt de l'Action** (mainteneur ou attaquant ayant compromis le compte) peut déplacer le tag `v4` vers un commit malveillant.
- **L'attaque `tj-actions/changed-files` (mars 2025)** : des attaquants ont compromis les jetons d'accès du dépôt populaire `tj-actions/changed-files` et ont **déplacé tous ses tags de version** vers un commit malveillant qui dumpait la mémoire du runner pour exfiltrer les secrets CI/CD (tokens GitHub, clés AWS, npm, etc.) dans les logs publics de plus de 23 000 dépôts. **Épingler par SHA complet** (`@3d3c42e5...`) aurait protégé ces dépôts car GitHub Actions aurait continué à exécuter le commit exact audité et non le commit malveillant vers lequel le tag avait été déplacé.
- **`permissions: {}` en tête de fichier** : retire tous les droits par défaut du `GITHUB_TOKEN` (principe du **moindre privilège**). Chaque job doit ensuite demander explicitement et uniquement les permissions dont il a besoin (ex. `contents: read` pour `securite-code`, `packages: write` / `security-events: write` / `id-token: write` uniquement pour `build-scan-push`).

### Question 11
- **Job et étape en échec** (Run #3 / `26542b5`) : le job **`Sécurité 1/2 — Dockerfile et secrets`** échoue à l'étape **`Dockerfile — mauvaises configurations`** avec le message **`DS-0002 (HIGH): Specify at least 1 USER command in Dockerfile with non-root user as argument`** (exactement l'alerte observée à la question 7).
- **Les deux autres jobs** : non, `build-scan-push` et `update-gitops` ont tous les deux le statut **`skipped`**.
- **Image publiée / StayBook dev modifié ?** Non, aucune image n'a été construite ni publiée sur `ghcr.io`, et `staybook-dev` n'a pas changé.

![GitHub Actions Run 1 rouge sur Sécurité 1/2 — Dockerfile en root](captures-tp3/04-ci-run1-rouge-securite-code.png)
> **Explication :** **1er push (rouge)** — le job `Sécurité 1/2` échoue en 14s sur `trivy config` (`DS-0002 HIGH` : conteneur en `root`). Les deux jobs suivants (`Sécurité 2/2` et `CD`) sont **skippés** : aucune image n'est construite ni publiée.

### Question 12
- **Image de base qui remplace `nginx:1.27-alpine`** : `nginxinc/nginx-unprivileged:1.27-alpine`.
- **Pourquoi le port passe de `80` à `8080` dans `nginx.conf`** : sous Linux, les ports inférieurs à `1024` (ports privilégiés, comme `80` et `443`) nécessitent les privilèges `root` (ou la capacité `CAP_NET_BIND_SERVICE`). Un processus non-root ne peut ouvrir qu'un port non privilégié (`>= 1024`), comme `8080`.
- **Pourquoi `USER 101` et non `USER nginx`** : lorsque Kubernetes applique `runAsNonRoot: true`, le kubelet vérifie que l'utilisateur configuré dans l'image n'est pas `0` (`root`). Si l'image indique un nom (`USER nginx`), le kubelet ne lit pas `/etc/passwd` à l'intérieur de l'image pour résoudre le nom en UID et **refuse de démarrer le conteneur** (`container has runAsNonRoot and image has non-numeric user (nginx)`). Un **UID numérique** (`101`) permet au kubelet de vérifier sans ambiguïté que `101 != 0`.

### Question 13
- **Où le pipeline s'arrête-t-il cette fois** (Run #4 / `f2366dd`) : `Sécurité 1/2` passe au vert, mais **`Sécurité 2/2 — construire, scanner, publier, signer`** s'arrête à l'étape **`Scan de l'image — barrière`** (avec **75 failles** `HIGH,CRITICAL` corrigeables : `HIGH: 72, CRITICAL: 3` sur `nginxinc/nginx-unprivileged:1.27-alpine`).
- **Les deux problèmes étaient-ils liés ?** Non, ce sont deux classes de risques indépendantes :
  - le problème « root » est une **mauvaise configuration de déploiement** visible statiquement dans le **`Dockerfile`** (`trivy config`) ;
  - le problème « failles (CVE) » provient des **paquets OS obsolètes embarqués dans l'image** (`nginx 1.27` / `Alpine 3.21`), qui ne se voit qu'en scannant l'**image construite** (`trivy image`).

![GitHub Actions Run 2 rouge sur Sécurité 2/2 — Barrière Trivy](captures-tp3/05-ci-run2-rouge-barriere-trivy.png)
> **Explication :** **2e push (encore rouge)** — `Sécurité 1/2` passe au **VERT** (le Dockerfile est désormais non-root `USER 101`), mais `Sécurité 2/2` échoue en 39s sur la **barrière Trivy** à cause des 75 CVE `HIGH/CRITICAL` de `nginx 1.27`. Le job `CD` reste **skippé** et rien n'atteint `ghcr.io`.

### Question 14
- **La version (`1.31` au lieu de `1.27`)** : met à jour nginx et la base Alpine vers une branche maintenue dont les failles connues de 1.27 sont corrigées.
- **La variante `slim`** : embarque le strict minimum de paquets système (pas de modules/utilitaires superflus). C'est **elle qui réduit durablement le nombre de failles futures** en diminuant la **surface d'attaque** (moins de paquets installés = moins de composants susceptibles d'avoir de nouvelles CVE demain).
- **`RUN apk upgrade --no-cache`** : installe au moment du build tous les derniers correctifs de sécurité Alpine publiés *depuis* la date de construction de l'image de base officielle (en repassant temporairement `USER root` pour `apk`, puis retour à `USER 101`).

### Question 15
- **Qu'est-ce qu'un SBOM ?** Un *Software Bill of Materials* (nomenclature logicielle, ici au format standard **CycloneDX** JSON) : c'est l'inventaire complet et structuré de tous les composants logiciels présents dans l'image (paquets OS Alpine, bibliothèques, versions exactes, licences, identifiants `purl` et dépendances).
- **Utilité lors d'une faille critique (ex. `Log4Shell`, CVE-2021-44228 en décembre 2021)** : dès qu'une faille zero-day est annoncée dans une bibliothèque, interroger la base de SBOM de toutes les images en production répond en quelques secondes à la question critique : **« Quelles images et quelles applications actuellement déployées contiennent cette bibliothèque vulnérable (même en dépendance transitive) et dans quelle version ? »**, sans avoir à rescanner ou inspecter chaque serveur un par un.

![GitHub Actions Run 3 vert complet — 3 jobs réussis](captures-tp3/06-ci-run3-vert-complet.png)
> **Explication :** **3e push (VERT)** — avec `nginxinc/nginx-unprivileged:1.31-alpine-slim` + `apk upgrade`, les **3 jobs réussissent** : scan Dockerfile/secrets (14s), build + barrière Trivy + push multi-arch + SBOM CycloneDX + signature Cosign (1m 16s), et mise à jour de `overlays/dev` dans `staybook-gitops` (7s).

### Question 16
- **Les deux pods `front` coexistants dans `staybook-dev`** :
  - `front-65f7b459dd-6nqr9` (`1/1 Running`) : l'**ancien pod** (image qui écoutait sur le port 80), toujours prêt.
  - `front-7946dbf6b7-rgzj4` (`0/1 Running`) : le **nouveau pod** (`ghcr.io/nicochlebo/staybook-front:sha-bf1f477`), jamais prêt car la sonde échoue :  
    `Warning Unhealthy: Readiness probe failed: Get "http://10.244.0.38:80/": dial tcp 10.244.0.38:80: connect: connection refused`.
  - **Pourquoi ?** La nouvelle image non-root écoute désormais sur le **port `8080`**, mais le manifest `base/staybook/40-front.yaml` sonde toujours le **port `80`**.
- **Pourquoi le site répond-il quand même (`200 OK`) ?** Grâce au mécanisme de **`RollingUpdate` + `readinessProbe`** de Kubernetes : tant que le nouveau pod ne passe pas sa sonde de disponibilité, Kubernetes ne l'ajoute pas aux Endpoints du Service et **ne tue pas l'ancien pod**, qui continue de servir tout le trafic sans coupure.
- **Ce que cela apprend sur le contrat image / manifest** : une image et son manifest Kubernetes forment un **contrat d'interface** (port d'écoute, chemins de sondes, utilisateur/permissions, variables d'environnement). Modifier le port dans l'image sans adapter le manifest casse le déploiement (et la `readinessProbe` joue le rôle de filet de sécurité).

#### Preuves visuelles (Partie 2.5 — Rupture du contrat port 80 / 8080 sans coupure)

![Deux pods front coexistants dans staybook-dev : ancien 1/1 et nouveau 0/1](captures-tp3/07a-dev-front-deux-pods-coexistants.png)
> **Explication :** L'ancien pod (`front-65f7b459dd-6nqr9`, `1/1 Running`) et le nouveau (`front-7946dbf6b7-rgzj4`, `0/1 Running`) coexistent pendant plus de 4 minutes : le rollout est suspendu tant que le nouveau pod n'est pas `Ready`.

![Événement Readiness probe failed sur le port 80](captures-tp3/07b-dev-front-readiness-probe-failed.png)
> **Explication :** L'événement Kubernetes confirme la cause exacte : `Readiness probe failed: Get "http://10.244.0.38:80/": connect: connection refused` — l'image `sha-bf1f477` écoute désormais sur `8080` et non plus sur `80`.

![Site dev répond toujours HTTP=200](captures-tp3/07c-dev-front-http-200-zero-downtime.png)
> **Explication :** Malgré l'échec du nouveau pod, `http://localhost:8081` continue de répondre **`HTTP=200`** sans interruption grâce au `RollingUpdate` et à la `readinessProbe`.

### Question 17
- **Pourquoi garder `port: 80` sur le Service et ne changer que `targetPort: 8080`** : le `Service` sert de façade stable ; il reçoit le trafic sur le port `80` (et `nodePort: 30081`/`30082`) et le redirige en interne vers le port `8080` du conteneur (`targetPort`). C'est suffisant et **préférable** car aucun client externe, Ingress, ni autre microservice n'a besoin de changer son URL ou son port d'appel : le changement interne du conteneur reste totalement transparent.
- **Que se serait-il passé en prod sans promouvoir l'image dans la même PR ?** La prod tournait encore sur l'ancienne image `staybook-front:v1` qui écoute sur le port `80`. En changeant `targetPort` et la `readinessProbe` sur `8080` dans `base/staybook/40-front.yaml` sans promouvoir la nouvelle image en prod, les sondes de prod sur le port `8080` auraient toutes échoué et le Service aurait envoyé le trafic vers un port fermé (`8080`), **coupant l'accès à la production**.

### Question 18
- **Informations imposées par `.trivyignore` et rôle de la date d'expiration** : chaque entrée exige une **justification explicite** en commentaire (qui a pris la décision et pourquoi la faille ne s'applique pas ou n'est pas corrigeable) ainsi qu'une **date d'expiration (`exp:YYYY-MM-DD`)**. Passé cette date, Trivy ignore l'exemption, re-signale la faille et repasse la CI au rouge afin d'imposer une **réévaluation périodique** (éviter qu'une exception temporaire ne devienne un oubli permanent).
- **Qui devrait pouvoir modifier `.trivyignore` ?** Uniquement l'équipe **Sécurité / AppSec ou Tech Lead / Plateforme** (via un fichier `.github/CODEOWNERS` + *Branch Protection* imposant leur approbation en Pull Request), afin qu'un développeur pressé ne puisse pas simplement « faire taire » la CI pour passer en prod.
- **Différence entre « ignorer une faille » et « accepter un risque »** : *ignorer une faille* c'est masquer une alerte sans analyse ni suivi ; *accepter un risque* c'est une décision **tracée, justifiée techniquement, validée par un responsable et bornée dans le temps** (avec date d'expiration).

---

## Partie 3 — Kyverno, des règles dans Git

### Question 19
- **État de l'Application `kyverno`** : `Sync Status: Unknown`, `Health Status: Unknown` (`CONDITIONS: InvalidSpecError(2)`).
- **Les deux conditions recopiées** :
  1. `InvalidSpecError: application destination server 'https://kubernetes.default.svc' and namespace 'kyverno' do not match any of the allowed destinations in project 'platform'`
  2. `InvalidSpecError: application repo https://kyverno.github.io/kyverno is not permitted in project 'platform'`
- **Qui refuse et grâce à quel objet ?** C'est **Argo CD** qui refuse de synchroniser l'Application, grâce à l'objet **`AppProject` (`platform`)** défini dans `argocd/apps/00-projects.yaml`, qui agit comme une liste blanche des dépôts sources (`sourceRepos`) et des namespaces de destination (`destinations`).
- **Pourquoi est-ce une bonne nouvelle ?** Kyverno s'installe en tant que contrôleur d'admission doté de **privilèges critiques sur l'ensemble du cluster** (il intercepte et peut bloquer ou muter toutes les requêtes envoyées à l'API Kubernetes). Le fait qu'il soit refusé par défaut oblige une **modification explicite** (et relue par l'équipe plateforme via PR/`CODEOWNERS`) de `00-projects.yaml` avant qu'un tel composant critique puisse être ajouté au cluster.

![Refus de Kyverno par l'AppProject platform — 2 InvalidSpecError](captures-tp3/08-kyverno-refus-appproject-platform.png)
> **Explication :** Tant que `00-projects.yaml` n'autorise pas explicitement le dépôt Helm `https://kyverno.github.io/kyverno` et le namespace `kyverno`, Argo CD bloque le déploiement avec deux **`InvalidSpecError`** (`Sync Status: Unknown`).

### Question 20
- **Pourquoi `ServerSideApply=true` dans `40-kyverno.yaml` ?** Comme pour Argo CD (`kubectl apply --server-side`), les CRD de Kyverno dépassent la limite de 262 144 octets de l'annotation `kubectl.kubernetes.io/last-applied-configuration` utilisée par le *client-side apply* classique. `ServerSideApply=true` délègue le calcul du merge à l'API Server sans stocker cette annotation géante.
- **Combien de contrôleurs Kyverno installe-t-il et rôle de chacun** : **4 contrôleurs** (en plus du Job ponctuel `kyverno-migrate-resources` en `Completed`) :
  1. `kyverno-admission-controller` : intercepte en temps réel les requêtes envoyées à l'API Kubernetes (webhooks de validation et de mutation) pour accepter, modifier ou refuser les objets à l'admission.
  2. `kyverno-background-controller` : exécute les règles en arrière-plan (génération/mutation de ressources déjà existantes).
  3. `kyverno-reports-controller` : évalue les ressources existantes et publie/met à jour les `PolicyReport` et `ClusterPolicyReport`.
  4. `kyverno-cleanup-controller` : gère la suppression automatique des ressources selon des `CleanupPolicy` planifiées.
- **Que se passerait-il si les pods Kyverno étaient arrêtés (`failurePolicy`) ?** Tout dépend du champ `failurePolicy` configuré sur le webhook d'admission :
  - **`Fail`** (*fail-closed*, priorité sécurité) : si l'API Kubernetes ne peut pas joindre Kyverno, toutes les créations/modifications ciblées par le webhook sont **refusées** (le cluster ne peut plus déployer ni recréer les pods visés).
  - **`Ignore`** (*fail-open*, priorité disponibilité) : si Kyverno est injoignable, l'API laisse passer les requêtes sans contrôle (risque de contournement temporaire). Par sécurité, en production on fait tourner Kyverno en haute disponibilité (plusieurs réplicas) et on exclut les namespaces système critiques (`kube-system`, `kyverno`).

![Les 4 contrôleurs Kyverno en 1/1 Running](captures-tp3/09a-kyverno-pods-running.png)
> **Explication :** Après autorisation dans `00-projects.yaml`, Argo CD installe Kyverno : les **4 contrôleurs** (`admission`, `background`, `cleanup`, `reports`) sont `1/1 Running` et le job `migrate-resources` est `Completed`.

### Question 21
- **Anatomie d'une `ValidatingPolicy`** (ex. `policies/disallow-latest-tag.yaml`) :
  - `matchConstraints.resourceRules` : s'applique aux objets **`pods`** (`apiGroups: [""]`, `apiVersions: [v1]`) sur les opérations **`CREATE`** et **`UPDATE`**.
  - `matchConstraints.namespaceSelector` : limitée aux namespaces **`staybook-dev`** et **`staybook-prod`**.
  - `validations` : vérifie deux expressions — chaque image doit porter un tag ou un digest (`:` ou `@`), et ne doit pas se terminer par `:latest`.
  - `validationActions` : **`[Audit]`** (laisse passer la requête mais consigne la violation dans un `PolicyReport` ; passera à `[Deny]` en 3.6 pour bloquer).
- **Langage des expressions** : **CEL** (*Common Expression Language*), le langage d'expressions natif de Kubernetes (rapide, typé, sans boucle infinie).
- **Pourquoi `kube-system`, `argocd` et `concierge` sont exclus, et est-ce défendable ?**
  - `kube-system` et `argocd` hébergent des composants d'infrastructure critiques (CNI, CoreDNS, contrôleurs Argo CD / Sealed Secrets) qui ont souvent besoin de privilèges système ou de configurations propres ; les bloquer risquerait de casser le cluster ou d'empêcher la reprise.
  - `concierge` (Ollama / Qdrant) utilise des images tierces (dont `ollama/ollama:latest`) dont le cycle de vie et les besoins sont différents.
  - C'est un choix **défendable et pragmatique** en déploiement progressif (on sécurise d'abord le périmètre applicatif maîtrisé), à condition de surveiller ces namespaces à part ou d'y appliquer des règles dédiées par la suite.

![Les 3 ValidatingPolicy déployées par Argo CD en READY true](captures-tp3/09b-kyverno-validatingpolicies-ready.png)
> **Explication :** Les 3 règles `ValidatingPolicy` (`disallow-latest-tag`, `require-requests-limits`, `require-run-as-nonroot`) déployées depuis `policies/` sont actives (`READY: true`).

### Question 22
- **Ce que montrent les `PolicyReport` en mode Audit (dev et prod)** :
  - **`require-run-as-nonroot` (`high`)** échoue sur **tous les Pods** (`front`, `gateway`, `hotels-service`, `reservations-service`, `postgres-hotels-0`, `postgres-reservations-0`) dans `staybook-dev` et `staybook-prod`.
  - **`require-requests-limits` (`medium`)** échoue sur les **StatefulSets `postgres-hotels` et `postgres-reservations`** ainsi que leurs pods `postgres-*-0` (dev et prod), car ils ne déclarent pas de `resources.requests` / `limits`.
  - **`disallow-latest-tag` (`medium`)** passe à **100%** (0 échec).
- **Utilité du mode `Audit`** : mesurer précisément l'écart de conformité réel du parc existant sans provoquer d'interruption de service, prioriser les corrections à apporter, et vérifier qu'une règle ne génère pas de faux positifs.
- **Pourquoi une entreprise ne commence jamais en mode bloquant (`Deny`)** : activer `Deny` d'emblée bloquerait brutalement les déploiements, les redémarrages de pods (rollouts, pannes de nœud, autoscaling) et même des correctifs d'urgence sur des applications non encore conformes. On suit toujours le cycle **Audit → Correction → Deny**.

![PolicyReport en mode Audit dans staybook-dev montrant FAIL=2 sur PostgreSQL](captures-tp3/09c-kyverno-policyreport-audit-fail.png)
> **Explication :** En mode `Audit`, Kyverno évalue l'existant sans rien interrompre : `postgres-hotels-0` et `postgres-reservations-0` présentent chacun **`FAIL: 2`** (violation de `require-run-as-nonroot` et `require-requests-limits`) et `PASS: 1` (`disallow-latest-tag`).

### Question 23
- **Mécanisme `autogen` de Kyverno** : lorsqu'une règle vise les `pods`, Kyverno génère automatiquement des règles équivalentes pour les contrôleurs de pods parents (`Deployment`, `StatefulSet`, `DaemonSet`, `Job`, `CronJob`, `ReplicaSet`) en vérifiant leur `spec.template.spec` (sauf si explicitement désactivé avec `autogen.podControllers.controllers: []`, comme sur `require-run-as-nonroot`).
- **Intérêt de vérifier le `Deployment` plutôt que d'attendre le `Pod`** : si seul le `Pod` est refusé, `kubectl apply` / Argo CD accepte le `Deployment`, qui échoue ensuite silencieusement en boucle dans le `ReplicaSet` lors de la création des pods. Vérifier directement le `Deployment` **renvoie l'erreur immédiatement** à l'utilisateur ou à la CI au moment de la soumission du manifest (feedback rapide et pas de Deployment cassé dans le cluster).

### Question 24
- **Message d'erreur du nouveau pod `gateway-57cc94878c-bnhql`** (`STATUS: CreateContainerConfigError`) :
  `Warning Failed: Error: container has runAsNonRoot and image will run as root (pod: "gateway-57cc94878c-bnhql_staybook-dev(0f4b2fb0-87e4-49f2-bd08-01a2a72ec87d)", container: gateway)`
- **Qui refuse ?** C'est le **kubelet** (sur le nœud au démarrage du conteneur), et non Kyverno ni Argo CD. Kyverno a au contraire **accepté et muté** le pod à l'admission.
- **Comparaison du `securityContext` du Pod vs celui du Deployment** :
  - **Sur le Pod** : `spec.securityContext` vaut `{"runAsNonRoot": true, "seccompProfile": {"type": "RuntimeDefault"}}` et `spec.containers[0].securityContext` vaut `{"allowPrivilegeEscalation": false}`.
  - **Sur le Deployment** : `{}` (aucun `securityContext` déclaré dans Git).
  - **Qui l'a ajouté et où ?** C'est la `MutatingPolicy` **`harden-pods`** de **Kyverno**, qui l'injecte dynamiquement à l'admission uniquement sur l'objet **`Pod`** (grâce à `autogen.podControllers.controllers: []`), afin qu'Argo CD (qui compare les `Deployment` à Git) ne voie aucune dérive (`OutOfSync`).
- **Le site répond-il encore (`200 OK`) et pourquoi ?** Oui (`http://localhost:8081/api/hotels` renvoie `200`). Lors du `rollout restart`, le `RollingUpdate` garde l'**ancien pod `gateway-58b7f5889f-4m4xp` (`1/1 Running`)** actif tant que le nouveau pod n'est pas `Ready`.

#### Preuves visuelles (Partie 3.4 — Mutation automatique `harden-pods` et refus du kubelet)

![Nouveau pod gateway en CreateContainerConfigError pendant que l'ancien reste Running](captures-tp3/10a-mutation-gateway-createcontainerconfigerror.png)
> **Explication :** Après activation de `harden-pods` et `rollout restart`, le nouveau pod `gateway-57cc94878c-bnhql` échoue en **`CreateContainerConfigError`** tandis que l'ancien pod `gateway-58b7f5889f-4m4xp` reste `1/1 Running`.

![Événement kubelet : container has runAsNonRoot and image will run as root](captures-tp3/10b-mutation-gateway-event-runasnonroot.png)
> **Explication :** Le **kubelet** refuse de démarrer `staybook-gateway:v1` : **`Error: container has runAsNonRoot and image will run as root`**.

![securityContext injecté automatiquement par Kyverno sur le Pod](captures-tp3/10c-mutation-pod-securitycontext-injecte.png)
> **Explication :** Le `securityContext` (`runAsNonRoot: true`, `seccompProfile: RuntimeDefault`, `allowPrivilegeEscalation: false`) est bien présent sur le **Pod** alors qu'il n'existe pas dans le Deployment Git : c'est Kyverno qui l'a muté à la volée.

![API hotels toujours disponible en HTTP 200](captures-tp3/10d-mutation-api-hotels-http-200.png)
> **Explication :** `http://localhost:8081/api/hotels` renvoie toujours **`200`** : aucune coupure de service pendant la détection du problème.

### Question 25
- **La plateforme peut-elle faire fonctionner l'image sans root ?** Non : la plateforme (Kyverno) peut **imposer la contrainte** (`runAsNonRoot: true`, `allowPrivilegeEscalation: false`, `seccompProfile`) au runtime, mais elle ne peut pas deviner quel utilisateur non-root existe dans l'image, quel port utiliser ou quels dossiers nécessitent des droits d'écriture dans le conteneur.
- **Partage des responsabilités** :
  - **Équipe Plateforme** : fournit le socle sécurisé, les garde-fous d'admission (`ValidatingPolicy`), le durcissement par défaut à l'admission (`MutatingPolicy`), l'outillage CI/CD et les messages d'erreur clairs.
  - **Développeurs** : construisent des **images applicatives compatibles non-root** (utilisateur numérique `USER 1000` / `USER 101`, permissions de fichiers adaptées, port d'écoute `>= 1024`) et déclarent leurs besoins en ressources (`requests`/`limits`).

### Question 26
- **Pourquoi le push dans `staybook-src` n'a déclenché aucun pipeline** : le bloc `on.push.paths` de `.github/workflows/front.yml` ne déclenche le workflow que si un fichier sous `front/**`, `.trivyignore` ou `.github/workflows/front.yml` est modifié. Le commit touchait uniquement `gateway/`, `hotels-service/`, `reservations-service/` et `rag-service/`.
- **Est-ce satisfaisant que ces images `v2` soient construites localement sans scan ?** Non : en production, aucune image ne devrait être construite à la main sur un poste développeur ni échapper aux scans Trivy, au SBOM et à la signature Cosign (sinon une faille ou un build non reproductible contourne toute la chaîne DevSecOps).
- **Que faudrait-il ajouter ?** Un workflow GitHub Actions couvrant les quatre services Node (par exemple avec une **matrice `strategy.matrix.service`** `[gateway, hotels-service, reservations-service, rag-service]` ou un workflow réutilisable) qui applique exactement les mêmes étapes que le front : scan Dockerfile/secrets → build local → scan Trivy + SARIF + barrière → push sur `ghcr.io` → SBOM → signature Cosign → mise à jour du tag dans `staybook-gitops` (après avoir commité des `package-lock.json` et utilisé `npm ci`).

### Question 27
- **Les trois ajouts dans le manifest PostgreSQL (`10-postgres-hotels.yaml` / `11-postgres-reservations.yaml`)** :
  1. `securityContext: { runAsUser: 70, runAsGroup: 70, fsGroup: 70 }` : démarre PostgreSQL directement sous l'utilisateur `postgres` (UID `70` dans `postgres:16-alpine`) au lieu de démarrer en `root` puis de descendre de privilèges (ce qui échouait avec `runAsNonRoot: true`), et donne la propriété du volume au groupe `70` (`fsGroup`).
  2. `PGDATA: /var/lib/postgresql/data/pgdata` : place les fichiers de la base dans un **sous-dossier** du point de montage du PVC que l'utilisateur UID `70` peut créer lui-même avec les bonnes permissions `0700` (sans se heurter aux droits ou au dossier `lost+found` de la racine du volume).
  3. `resources` (`requests: cpu 50m / memory 128Mi`, `limits: memory 256Mi`) : satisfait la règle Kyverno `require-requests-limits` et protège le nœud contre un dépassement mémoire.
- **Que sont devenues les réservations précédentes ?** Comme `PGDATA` pointe vers un **nouveau sous-répertoire vide** (`/var/lib/postgresql/data/pgdata`), PostgreSQL s'est réinitialisé à neuf : les anciennes données (toujours dans l'ancien chemin du volume) ne sont plus lues et les réservations créées avant ont « disparu » côté application.
- **Ce qu'il aurait fallu faire sur une vraie base** : planifier une fenêtre de maintenance, réaliser un **dump / sauvegarde** (`pg_dump` / snapshot de volume), migrer proprement les données existantes vers le nouveau répertoire (ou restaurer le dump dans la nouvelle instance) et ajuster les droits (`chown -R 70:70`) avant de rouvrir le trafic.

### Question 28
- **Résultat des trois commandes** :
  1. `kubectl -n staybook-dev run test-latest --image=nginx:latest` : **REFUSÉE** par **`require-requests-limits`** et **`disallow-latest-tag`** :  
     `Error from server: admission webhook "vpol.validate.kyverno.svc-fail" denied the request: Policy require-requests-limits failed: Chaque conteneur doit déclarer resources.requests.cpu et resources.requests.memory.; Policy disallow-latest-tag failed: Le tag « latest » est interdit : donnez une version précise.`
  2. `kubectl -n staybook-dev create deployment test-sans-limites --image=nginx:1.31` : **REFUSÉE** (dès le `Deployment`, grâce à `autogen`) par **`require-requests-limits`** :  
     `error: failed to create deployment: admission webhook "vpol.validate.kyverno.svc-fail" denied the request: Policy require-requests-limits failed: Chaque conteneur doit déclarer resources.requests.cpu et resources.requests.memory.`
  3. `kubectl -n default run test-ailleurs --image=nginx:latest` : **ACCEPTÉE** (`pod/test-ailleurs created`), puis supprimée.
- **Pourquoi la troisième passe-t-elle ?** Le `namespaceSelector` de nos règles ne cible que `[staybook-dev, staybook-prod]` ; le namespace `default` est hors périmètre.
- **Qui a écrit les messages en français et pourquoi c'est important ?** C'est l'**équipe plateforme** qui les a rédigés dans le champ `message:` des `ValidatingPolicy` YAML dans Git. Des messages clairs, explicites et actionnables (*« donnez une version précise »*, *« doit déclarer `resources.requests.cpu` »*) permettent au développeur de **corriger immédiatement son manifest en autonomie** sans ouvrir un ticket ni chercher à contourner la sécurité.

![UID non-root vérifiés, passage en mode Deny et 3 tests d'admission Kyverno](captures-tp3/11-nonroot-ids-mode-deny-3-tests.png)
> **Explication :** Preuve complète des Parties 3.5 & 3.6 : `gateway` tourne en **`uid=1000(node)`**, `postgres-hotels-0` en **`uid=70(postgres)`** (0 échec dans tous les `PolicyReport`), les 3 règles sont en **`[Deny]`**, les 2 commandes non conformes dans `staybook-dev` sont **refusées avec des messages explicites en français**, et `test-ailleurs` dans `default` passe (hors `namespaceSelector`).

### Question 29
- **Mécanismes natifs Kubernetes** :
  - **Pod Security Admission (PSA)** : contrôleur natif activé par de simples labels sur un Namespace (`pod-security.kubernetes.io/enforce: restricted|baseline|privileged`) qui applique les profils standardisés *Pod Security Standards* (pas de privilèges, non-root, seccomp, etc.).
  - **`ValidatingAdmissionPolicy`** : contrôleur natif permettant d'écrire des règles de validation personnalisées en langage **CEL** directement dans l'API Server, sans webhook externe.
- **Ce qu'apporte Kyverno en plus (au moins 3 points vus dans cette partie)** :
  1. **La mutation (`MutatingPolicy`)** : injecter automatiquement le `securityContext` sur les pods (`harden-pods`) — PSA et `ValidatingAdmissionPolicy` valident mais ne mutent pas.
  2. **Les `PolicyReport` (scan en arrière-plan / mode Audit sur l'existant)** : produire des rapports structurés de conformité sur ce qui tourne déjà dans le cluster.
  3. **`autogen`** : traduire automatiquement une règle écrite pour les `Pod` vers les `Deployment`, `StatefulSet`, `ReplicaSet`, etc.
  4. *(Bonus vu en parties 4 et 5)* : la **CLI hors-cluster** (`kyverno apply` dans les Pull Requests) et la **vérification de signatures d'images (`ImageValidatingPolicy` / Cosign)**.

---

## Partie 4 — Les mêmes règles, avant le cluster

### Question 30
- **Les trois vérifications du workflow `.github/workflows/policy-check.yml`** :
  1. **Rendu Kustomize** (`kubectl kustomize overlays/dev` et `overlays/prod` → `rendu/dev.yaml` et `rendu/prod.yaml`) : vérifie que le YAML et les overlays compilent sans erreur.
  2. **Règles Kyverno hors cluster** (`kyverno-cli apply /regles --resource /rendu/$env.yaml`) : rejoue exactement les mêmes règles de validation et de mutation (`policies/*.yaml`, hors `ImageValidatingPolicy`) sur les manifests rendus `rendu/dev.yaml` et `rendu/prod.yaml`.
  3. **Scan Trivy informatif** (`trivy config --severity HIGH,CRITICAL rendu/`) : signale d'éventuelles mauvaises configurations Kubernetes dans les manifests rendus.
- **Pourquoi utiliser directement le dossier `policies/` du dépôt et non une copie ?** Pour conserver une **source de vérité unique** (*Single Source of Truth*) : toute nouvelle règle ou modification dans `policies/` est immédiatement appliquée à la fois dans les Pull Requests et dans le cluster par Argo CD, sans risque de divergence entre ce que contrôle la CI et ce qu'exige réellement le cluster.

### Question 31
- **Message et objet signalé par `policy-check` sur la PR `test-latest`** : le contrôle échoue sur l'objet **`Deployment/front`** (dans `staybook-prod`, rendu `rendu/prod.yaml`) sur la règle **`disallow-latest-tag`** avec le message :  
  *« Le tag « latest » est interdit : donnez une version précise. »*
- **Classement des trois moments de détection (du plus coûteux au moins coûteux)** :
  1. **Au TP 2 (en production, après déploiement)** — *le plus coûteux* : aucune règle ne bloque `:latest`, l'image part en prod, les réplicas peuvent tirer des versions différentes et les rollbacks deviennent imprévisibles (incident client).
  2. **En partie 3.6 (dans le cluster par Kyverno en mode `Deny`)** — *coût intermédiaire* : le cluster bloque l'admission, donc la prod n'est pas cassée, mais le commit fautif est déjà fusionné sur `main` et Argo CD reste en erreur `SyncFailed` jusqu'à un revert.
  3. **En partie 4.2 (dans la Pull Request via `policy-check`)** — *le moins coûteux* : l'erreur est arrêtée **avant même la fusion**, en quelques secondes (11s), directement sous les yeux du développeur ; ni `main` ni Argo CD ne sont pollués.
- **Définition de *shift left*** : littéralement « décaler vers la gauche » (sur l'axe chronologique du cycle de développement : *Code → PR → CI → Staging → Prod*). Cela consiste à exécuter les contrôles de sécurité et de conformité **le plus tôt possible** dans le cycle de vie, là où corriger une erreur est le plus rapide et le moins cher.

![Pull Request test-latest refusée par policy-check en 11s](captures-tp3/12-pr-test-latest-policy-check-rouge.png)
> **Explication :** **Shift Left en action** — la PR `test-latest` (`newTag: latest` sur la prod) est immédiatement marquée **rouge (`Failing after 11s`)** par `policy-check` avant toute fusion, puis fermée sans être mergée. On observe aussi que le bouton `Merge pull request` reste cliquable tant qu'une *Branch Protection Rule* n'est pas activée.

### Question 32
- **Réglage GitHub qui rend le bouton *Merge* non cliquable** : dans *Settings → Branches → Branch protection rules* (ou *Rulesets*) sur `main`, activer **Require status checks to pass before merging** et sélectionner le check obligatoire **`Rendu Kustomize, règles Kyverno, scan Trivy`** (`policy-check`).
- **Liste complète des protections à activer sur `main` de `staybook-gitops`** (synthèse TP 2 Q21 + Q34 + TP 3 Q32) :
  1. **Interdire les pushs directs sur `main`** (et interdire `force push` + suppression de branche).
  2. **Exiger une Pull Request** pour toute modification.
  3. **Exiger au moins une approbation humaine** (*Require approvals*, + *Dismiss stale approvals* en cas de nouveau push).
  4. **Exiger la revue par les `CODEOWNERS`** (ex. équipe Plateforme/Sécurité obligatoire pour `argocd/`, `policies/`, `.github/`).
  5. **Exiger le passage des contrôles automatisés** (*Require status checks to pass*: `policy-check`) et que la branche soit à jour (*Require branches to be up to date*).
  6. **Appliquer aussi aux administrateurs** (*Do not allow bypassing the above settings*).

---

## Partie 5 — Signature et vérification

### Question 33
- **Première commande (`--certificate-identity` = `NicoChlebo`)** : **SUCCÈS** — Cosign retourne le JSON de la signature (`docker-manifest-digest: sha256:75b9bdf...`) et confirme les 3 vérifications :
  - *The cosign claims were validated*
  - *Existence of the claims in the transparency log was verified offline* (journal public Rekor)
  - *The code-signing certificate was verified using trusted certificate authority certificates* (Fulcio / Sigstore)
- **Seconde commande (`--certificate-identity` = `attaquant`)** : **ÉCHEC** :  
  `Error: no matching attestations: failed to verify certificate identity: no matching CertificateIdentity found, last error: expected SAN value "https://github.com/attaquant/staybook-src/.github/workflows/front.yml@refs/heads/main", got "https://github.com/NicoChlebo/staybook-src/.github/workflows/front.yml@refs/heads/main"`
- **Ce qui est vérifié exactement** : pas seulement « est-ce que l'image est signée ? », mais **par QUI et par QUEL workflow précis** (l'émetteur OIDC `https://token.actions.githubusercontent.com` + l'identité exacte : dépôt `NicoChlebo/staybook-src`, fichier `.github/workflows/front.yml`, branche `refs/heads/main`).
- **Pourquoi une signature « par n'importe qui » ne vaudrait rien** : n'importe quel attaquant peut signer son image malveillante avec sa propre identité (ou son propre compte GitHub/Sigstore). Sans vérifier l'**identité du signataire**, la signature ne prouve aucune origine de confiance.

#### Preuves visuelles (Partie 5.1 — Vérification Cosign keyless)

![Cosign verify réussi avec l'identité NicoChlebo](captures-tp3/13a-cosign-verify-ok-nicochlebo.png)
> **Explication :** Vérification réussie de `ghcr.io/nicochlebo/staybook-front:sha-bf1f477` : signature valide sur le digest `sha256:75b9bdf...`, présence confirmée dans le journal public Rekor et certificat Fulcio vérifié pour `NicoChlebo/staybook-src/.github/workflows/front.yml@refs/heads/main`.

![Cosign verify refusé avec l'identité attaquant](captures-tp3/13b-cosign-verify-echec-attaquant.png)
> **Explication :** En demandant l'identité `attaquant`, Cosign rejette la vérification (`expected SAN value "...attaquant...", got "...NicoChlebo..."`) : la preuve porte bien sur **l'identité exacte du workflow signataire**.

### Question 34
- **Rôle de `id-token: write`** : autorise le job GitHub Actions à demander à GitHub un **jeton OIDC (JWT) temporaire** prouvant son identité (dépôt, workflow, branche, commit) auprès de Sigstore Fulcio, qui délivre en échange un certificat de signature éphémère (valide ~10 minutes).
- **Pourquoi signer l'empreinte (`@${{ steps.push.outputs.digest }}`, `sha256:...`) plutôt que le tag** : un **tag** Docker (même `sha-bf1f477`) est mutable et peut être réécrit sur le registre pour pointer vers une autre image ; l'**empreinte `sha256:...` (digest)** identifie cryptographiquement le contenu exact et immuable du manifeste de l'image.
- **Où est la clé privée de signature et qui doit la protéger ?** Avec la signature **keyless (sans clé)** de Cosign/Sigstore, une paire de clés éphémère est générée **en mémoire** par le runner le temps de la signature, puis **immédiatement détruite** à la fin de l'étape : il n'y a aucune clé privée persistante à stocker, faire tourner ou protéger dans les secrets CI ! La preuve repose sur le certificat court-terme horodaté dans le journal public immuable **Rekor**.

### Question 35
- **Les deux validations de `policies/verify-front-signature.yaml`** :
  1. `c.image.startsWith('ghcr.io/nicochlebo/staybook-front')` : impose que le conteneur `front` en prod provienne **exclusivement** de notre dépôt de registre `ghcr.io/nicochlebo/staybook-front`.
  2. `verifyImageSignatures(image, [attestors.pipeline]).all(n, n > 0)` : impose que l'image porte au moins une signature Cosign valide émise par notre workflow exact (`front.yml@refs/heads/main` sur `NicoChlebo/staybook-src`) et enregistrée dans Rekor.
- **Que pourrait faire un attaquant sans la première validation ?** Comme `matchImageReferences` ne cible que `ghcr.io/nicochlebo/staybook-front*`, un attaquant pourrait simplement déployer une image provenant d'un **autre registre** (ex. `docker.io/attaquant/fake-front:v1` ou une image locale `staybook-front:v1`), qui ne correspondrait pas au `glob` et **contournerait totalement** la vérification de signature !
- **Pourquoi la règle ne vise-t-elle que `staybook-prod` ?** Pour laisser de la souplesse en développement (`staybook-dev`), où les développeurs peuvent tester des images locales (`staybook-front:v2`), des branches de feature ou des builds non signés avant d'entrer dans le circuit formel de production.

![ImageValidatingPolicy verify-front-signature READY true](captures-tp3/13c-imagevalidatingpolicy-ready.png)
> **Explication :** L'`ImageValidatingPolicy` **`verify-front-signature`** est déployée par Argo CD et active (`READY: true`) sur le namespace `staybook-prod`.

### Question 36
- **Résultat des trois tentatives (`--dry-run=server`)** :
  1. `staybook-front:v1` en `staybook-prod` : **REFUSÉE** par la **1re validation (origine du registre)** :  
     `Policy verify-front-signature failed: En prod, le front doit venir de ghcr.io/nicochlebo/staybook-front.`
  2. `ghcr.io/nicochlebo/staybook-front:sha-da3e377` (tag non signé du TP 2) en `staybook-prod` : **REFUSÉE** par la **2e validation (signature Cosign)** :  
     `Policy verify-front-signature failed: Image du front non signée par le pipeline front.yml de staybook-src : refusée en prod.; verification details: ... failed to verify cosign signatures: no signatures found`
  3. `staybook-front:v2` (non signée) en `staybook-dev` : **ACCEPTÉE** (`deployment.apps/front image updated (server dry run)`) car `staybook-dev` n'est pas dans le `namespaceSelector` de cette règle.
- **Le rollback vers `v1` du TP 2 est-il encore possible ?** **Non**, car `staybook-front:v1` est une image locale non signée qui est désormais refusée en production par Kyverno.
- **Vers quoi peut-on revenir en arrière désormais, et pourquoi est-ce une garantie ?** On ne peut revenir en arrière que vers une **version précédente elle-même scannée, publiée sur `ghcr.io` et signée par le pipeline** (ex. `sha-bf1f477`). C'est une **garantie** plutôt qu'une contrainte : cela empêche un *downgrade attack* ou un rollback malheureux qui réintroduirait en production une vieille image vulnérable (`root` + 77 CVE) ou non vérifiée.

#### Preuves visuelles (Partie 5.3 — Les 3 tentatives `--dry-run=server`)

![Tentative 1 : staybook-front:v1 refusée en prod sur l'origine du registre](captures-tp3/13d-dryrun-prod-v1-refuse-registre.png)
> **Explication :** **Tentative 1 (prod, image locale `v1`)** — refusée immédiatement par la 1re validation : `En prod, le front doit venir de ghcr.io/nicochlebo/staybook-front.`

![Tentative 2 : image du TP 2 sha-da3e377 refusée en prod car non signée](captures-tp3/13e-dryrun-prod-tp2-refuse-non-signee.png)
> **Explication :** **Tentative 2 (prod, ancienne image TP 2 `sha-da3e377`)** — vient du bon registre, mais refusée par la 2e validation Cosign : `Image du front non signée... failed to verify cosign signatures: no signatures found`.

![Tentative 3 : staybook-front:v2 non signée acceptée en dev](captures-tp3/13f-dryrun-dev-v2-acceptee.png)
> **Explication :** **Tentative 3 (dev, `staybook-front:v2` non signée)** — **acceptée** (`server dry run`) car la vérification de signature ne vise que `staybook-prod`.

### Question 37
Chaîne DevSecOps complète de bout en bout entre `git push` (`StayBook v3 — sécurisé` dans `staybook-src`) et `http://localhost:8082` (prod), avec tous les contrôles traversés dans l'ordre :

```text
Développeur : git push (staybook-src/front/public/index.html -> StayBook v3 — sécurisé)
  │
  ├── [CI des sources — staybook-src / front.yml]
  │   1. Actions épinglées par SHA + permissions: {}
  │      → Arrête le détournement de tags d'Actions (type tj-actions) et l'escalade de droits du token.
  │   2. trivy config front/ (HIGH,CRITICAL)
  │      → Arrête les mauvaises configurations du Dockerfile (ex. exécution en root DS-0002).
  │   3. trivy fs --scanners secret .
  │      → Arrête les secrets, tokens ou mots de passe oubliés dans le dépôt sources.
  │   4. Build local (load: true) + trivy image --severity HIGH,CRITICAL --ignore-unfixed --ignorefile .trivyignore
  │      → Arrête toute image contenant des CVE graves corrigeables AVANT toute publication sur ghcr.io.
  │   5. Rapport SARIF → Security/Code scanning + Push multi-arch sur ghcr.io + SBOM CycloneDX + cosign sign (OIDC/Sigstore sur le digest)
  │      → Produit traçabilité, inventaire des composants et preuve cryptographique d'origine.
  │   6. update-gitops (token limité à staybook-gitops) → met à jour overlays/dev/kustomization.yaml
  │
  ├── [CI du dépôt GitOps — staybook-gitops / policy-check.yml (sur PR de promotion vers prod)]
  │   7. kubectl kustomize overlays/{dev,prod}
  │      → Arrête tout YAML invalide ou erreur Kustomize avant fusion.
  │   8. kyverno-cli apply policies/ sur rendu/{dev,prod}.yaml
  │      → Arrête dans la PR (Shift Left) toute violation des règles cluster (tag :latest, absence de requests/limits, etc.).
  │   9. trivy config rendu/ + revue humaine de la Pull Request
  │      → Signale les misconfigurations Kubernetes et garantit l'approbation avant mise en prod.
  │
  └── [Cluster Kubernetes — Argo CD + Kyverno + Kubelet]
      10. Argo CD AppProjects (staybook-dev / staybook-prod / platform)
          → Arrête tout dépôt source ou namespace de destination non autorisé.
      11. Kyverno MutatingPolicy (harden-pods)
          → Injecte automatiquement runAsNonRoot, seccompProfile: RuntimeDefault, allowPrivilegeEscalation: false sur chaque Pod.
      12. Kyverno ValidatingPolicies en mode Deny (disallow-latest-tag, require-requests-limits, require-run-as-nonroot)
          → Arrête tout manifest non conforme qui contournerait la CI (ex. kubectl apply manuel).
      13. Kyverno ImageValidatingPolicy (verify-front-signature en prod)
          → Arrête toute image ne venant pas de ghcr.io/nicochlebo/staybook-front ou non signée par front.yml@main (Cosign + Rekor).
      14. Kubelet (runAsNonRoot + readinessProbe port 8080 + RollingUpdate)
          → Empêche tout conteneur root de démarrer et garantit le basculement sans coupure vers StayBook v3 sur http://localhost:8082.
```

#### Preuves visuelles (Livraison finale de bout en bout — `StayBook v3 — sécurisé`)

![Pull Request finale promote-front-v3 avec policy-check au VERT](captures-tp3/14a-pr-promote-v3-policy-check-vert.png)
> **Explication :** La Pull Request de promotion vers la production (`sha-761c2a0`) passe **`policy-check` au VERT en 13s** (*All checks have passed*) avant la fusion.

![Production localhost:8082 servant StayBook v3 — sécurisé](captures-tp3/14b-prod-8082-staybook-v3-securise.png)
> **Explication :** Après fusion, Argo CD synchronise `staybook-prod`, Kyverno vérifie en direct la signature Cosign de `ghcr.io/nicochlebo/staybook-front:sha-761c2a0`, et la production sur **`http://localhost:8082`** sert le nouveau titre **`StayBook v3 — sécurisé`** *(l'affichage console Windows CP850 montre les caractères UTF-8 `—` et `é` encodés)*.
