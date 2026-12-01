# STM32H5 – Ethernet avec ThreadX et NetX Duo (NUCLEO-H563ZI)

Mise en place d'une pile Ethernet sur microcontrôleur STM32H5 avec STM32CubeMX, ThreadX et NetX Duo.
L'objectif est de comprendre ce que génère CubeMX pour une interface Ethernet, de la configuration jusqu'au code,
comme première étape vers les réseaux Ethernet temps réel (TSN).

> Statut : le projet compile sans erreur ni avertissement sous STM32CubeIDE.
> Il n'a pas encore été testé sur une carte réelle.

## Matériel et logiciel

| Élément | Choix |
|---|---|
| Carte | NUCLEO-H563ZI (STM32H563ZIT6, Cortex-M33) |
| PHY Ethernet | Microchip LAN8742, interface RMII |
| Noyau temps réel | Eclipse ThreadX |
| Pile réseau | Eclipse NetX Duo (ARP, ICMP, UDP, TCP, client DHCP) |
| Outils | STM32CubeMX, STM32CubeIDE |

## Chaîne d'initialisation (`NetXDuo/App/app_netxduo.c`)

```
nx_system_initialize()            démarrage de NetX Duo
        │
nx_packet_pool_create()           tampons pour les paquets émis et reçus
        │
nx_ip_create(..., nx_stm32_eth_driver)
        │                         instance IP reliée au pilote Ethernet STM32
        │                         (contrôleur Ethernet MAC → PHY LAN8742)
nx_arp_enable / nx_icmp_enable / nx_tcp_enable / nx_udp_enable
        │
tx_thread_create()                thread principal de l'application
        │
nx_dhcp_start()                   demande d'adresse IP, attente sur un sémaphore
```

## Configuration CubeMX retenue

- Projet créé depuis le **Board Selector** (NUCLEO-H563ZI), sans TrustZone.
- **ETH** en mode RMII, interruption globale ETH activée.
- **SYS** : base de temps HAL sur TIM6, car SysTick est réservé à ThreadX.
- **THREADX** : « Generate App Init Code » activé, mémoire de l'application à 8 Ko.
- **NETXDUO** : interface Ethernet, pilote PHY LAN8742, client DHCP, « Generate Init Code » activé.

## Problèmes rencontrés et corrections

| Problème | Cause | Correction |
|---|---|---|
| `app_netxduo.c` généré vide | « Generate App Init Code » décoché dans ThreadX et NetX Duo | Activation de la génération du code d'initialisation |
| Le thread reste bloqué en attente de DHCP | CubeMX crée et attend `DHCPSemaphore` mais ne le libère jamais : le callback de changement d'adresse IP est vide | `tx_semaphore_put(&DHCPSemaphore);` dans `ip_address_change_notify_callback`, en zone `USER CODE` |
| `fatal error: lan8742.h: No such file or directory` | Le pilote du PHY (composant BSP) n'est pas copié par CubeMX | Copie de `lan8742.c` et `lan8742.h` depuis le paquet STM32CubeH5 vers `Core/Src` et `Core/Inc` |
| Avertissement `USE_NUCLEO_144 redefined` | Macro définie à la fois dans les options du compilateur et dans `stm32h5xx_nucleo_conf.h` | Suppression du doublon dans les options du préprocesseur |

Ce que j'en retiens : un générateur de configuration doit tracer clairement la frontière entre ce qu'il génère
et ce qu'il laisse à l'utilisateur, et garder cette frontière cohérente (un sémaphore créé et attendu doit aussi être libéré).

## Suite prévue

1. Réseau virtuel sous Linux (`ip netns`, `veth`) : trafic UDP avec VLAN et priorité 802.1Q, capture Wireshark.
2. Planification temporelle 802.1Qbv avec `tc taprio`, mesure de la latence et de la gigue.
3. Synchronisation 802.1AS / PTP avec `ptp4l`.
4. Générateur de configuration TSN : description des flux en YAML → vérification de cohérence → génération
   d'une commande `taprio` et d'un en-tête C pour le firmware STM32.
