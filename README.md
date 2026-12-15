# Support & Knowledge Base Stack (Docker Compose)

Deze repository bevat de Docker Compose-configuratie voor een centrale support-, documentatie- en monitoringomgeving achter een reverse proxy. De stack is volledig self-hosted en opgebouwd uit losse containers die via een geïsoleerd intern netwerk met elkaar communiceren.

---

## Architectuur & Componenten

| Service | Container naam | Applicatie / Image | Poort (Host / Intern) | Doel |
| :--- | :--- | :--- | :--- | :--- |
| **Reverse Proxy** | `reverse-proxy` | Nginx Proxy Manager (`jc21/nginx-proxy-manager`) | `443` (Web)<br>`81` (Admin) | Afhandeling van domeinnamen, routing en SSL-certificaten (zonder publieke poort 80). |
| **Wiki / KB** | `wiki` | Wiki.js (`ghcr.io/requarks/wiki:2`) | *Intern (3000)* | Kennisbank voor handleidingen, documentatie en bestandsdeling. |
| **Wiki DB** | `wiki-db` | PostgreSQL (`postgres:15-alpine`) | *Intern (5432)* | Aparte database-instantie voor Wiki.js. |
| **Ticketing** | `ticketing` | osTicket (`devinsolutions/osticket`) | *Intern (80)* | Ticketing- en helpdesksysteem met gebruikersportaal en agent-paneel (`/scp`). |
| **Ticketing DB** | `ticket-db` | MariaDB (`lscr.io/linuxserver/mariadb`) | *Intern (3306)* | Aparte database-instantie voor osTicket. |
| **Monitoring** | `status-monitor` | Uptime Kuma (`louislam/uptime-kuma:1`) | *Intern (3001)* | Real-time statuspagina en uptime-monitoring van interne/externe services. |

---

## Vereisten

* **Docker Engine** & **Docker Compose** (v2+)
* Geldige DNS-records (A/CNAME, bijvoorbeeld in FreeIPA DNS) die verwijzen naar het IP-adres van de Docker-host voor de subdomeinen.
* Beschikbare host-poorten: `81` en `443`.
* Een SSL-certificaat (Custom / Self-Signed of FreeIPA-ondertekend wildcard-certificaat) voor in mijn geval `*.shane-v.student.snwb.be`.

---

## Installatie & Uitrol

### 1. Voorbereiding
Plaats het `docker-compose.yml` bestand in de projectdirectory op de host en controleer of alle wachtwoorden, e-mailadressen (`INSTALL_EMAIL` en `ADMIN_EMAIL` moeten verschillend zijn voor osTicket) en domeinen kloppen:

```bash
mkdir -p /opt/support-stack && cd /opt/support-stack
nano docker-compose.yml
```

### 2. Containers starten
Start de volledige stack in de achtergrond (*detached mode*). Dankzij de geconfigureerde `healthcheck`-regels op `wiki-db` en `ticket-db` wachten Wiki.js en osTicket automatisch tot hun databases klaar zijn:

```bash
docker compose up -d
```

Controleer of alle containers gezond draaien:

```bash
docker compose ps
```

---

## Reverse Proxy Configureren

Alle onderliggende webapplicaties hebben geen directe poortmapping naar de host en worden uitsluitend via HTTPS ontsloten door Nginx Proxy Manager.

1. Open de admin-interface op `http://<host-ip>:81`.
2. Log in met de standaardgegevens:
   * **E-mail:** `admin@example.com`
   * **Wachtwoord:** `changeme`
3. Upload je SSL-certificaat onder **SSL Certificates > Add SSL Certificate > Custom** (key + certificaat).
4. Maak onder **Hosts > Proxy Hosts** de volgende routes aan en koppel het SSL-certificaat met **Force SSL** ingeschakeld (alle opties zijn voor mij. Pas dit aan voor jouw domeinnaam. Domeinnamen moeten ook aangepast worden in de docker-compose.yml):

| Subdomein | Scheme | Forward Hostname | Forward Port | Extra instellingen |
| :--- | :--- | :--- | :--- | :--- |
| `wiki.shane-v.student.snwb.be` | `http` | `wiki` | `3000` | Force SSL |
| `tickets.shane-v.student.snwb.be` | `http` | `ticketing` | `80` | Force SSL |
| `status.shane-v.student.snwb.be` | `http` | `status-monitor` | `3001` | **Websockets Support** + Force SSL |

---

## Toegang & Credentials

> **Belangrijk:** Wijzig na de eerste login direct de standaard wachtwoorden van Nginx Proxy Manager en controleer de beheerdersinstellingen.

* **Wiki.js (Knowledge Base)**
  * **URL:** In mijn geval: `https://wiki.shane-v.student.snwb.be`
  * **Setup:** Bij het eerste bezoek wordt de installatiewizard getoond om het admin-account en de Site URL (Zie URL hierboven) in te stellen.

* **osTicket (Ticketing)**
  * **Gebruikersportaal:** In mijn geval: `https://tickets.shane-v.student.snwb.be`
  * **Agent / Admin-paneel:** In mijn geval: `https://tickets.shane-v.student.snwb.be/scp`
  * **Gebruiker:** `shane`
  * **Wachtwoord:** `osticket_admin_wachtwoord` *(zoals ingesteld in `ADMIN_PASSWORD`)*

* **Uptime Kuma (Statuspagina)**
  * **URL:** In mijn geval: `https://status.shane-v.student.snwb.be` 
  * **Setup:** Bij het eerste bezoek maak je een lokaal admin-account aan.

---

## Monitoring in Uptime Kuma

Omdat alle containers gekoppeld zijn aan het bridge-netwerk `internal-net`, kunnen interne services op basis van hun containernaam worden gemonitord:

1. Open Uptime Kuma en klik op **Add New Monitor**.
2. Kies als *Monitor Type* voor **HTTP(s)** of **TCP Port**.
3. Gebruik onderstaande interne endpoints:
   * **Wiki.js:** `http://wiki:3000`
   * **osTicket:** `http://ticketing:80`
   * **PostgreSQL (Wiki):** TCP check op `wiki-db:5432`
   * **MariaDB (Tickets):** TCP check op `ticket-db:3306`

---

## Persistente Opslag & Onderhoud

Alle configuratiebestanden, SSL-certificaten, uploads en databases worden opgeslagen in benoemde Docker volumes:

* `npm_data` & `npm_letsencrypt` (Nginx Proxy Manager configuratie en certificaten)
* `wiki_data` & `wiki_db_data` (Wiki.js content en PostgreSQL data)
* `ticket_data` & `ticket_db_data` (osTicket configuratie/bijlagen en MariaDB data)
* `uptime_kuma_data` (Uptime Kuma database en instellingen)

### Stack bijwerken
Om alle containers bij te werken naar de nieuwste images:

```bash
docker compose pull
docker compose up -d
docker image prune -f
```

---

## Troubleshooting

* **osTicket geeft `Access denied - Maximum failed login attempts reached`:**  
  osTicket blokkeert de PHP-sessie na 3 mislukte inlogpogingen. Open het agent-paneel (`/scp`) in een incognito-venster of wis de `OSTSESSID` cookie en controleer of `ADMIN_PASSWORD` in `docker-compose.yml` correct was ingevuld bij de initiële database-aanmaak.
* **Uptime Kuma laadt niet of blijft hangen op een laadscherm:**  
  Controleer in Nginx Proxy Manager of **Websockets Support** is ingeschakeld voor in mijn geval de proxy host `status.shane-v.student.snwb.be`.
* **Container opnieuw schoon initialiseren:**  
  Als een database- of installatiewizard tijdens de eerste uitrol is afgebroken, moeten de bijbehorende volumes eerst worden verwijderd voordat de container opnieuw wordt opgebouwd (bijv. `docker volume rm <project>_wiki_db_data <project>_wiki_data`).
