## Pla de Prevenció de Riscos Laborals i Tècnics (PRL)

## - Introducció

Aquest document estableix la identificació, avaluació i planificació preventiva dels riscos laborals i tècnics inherents al disseny, desplegament, configuració i auditoria de la infraestructura de xarxa i de l'aplicació web desenvolupada pel Grup 10 (ASIXc2BC).

El projecte es desenvolupa mitjançant metodologia Scrum durant un total de 90 hores distribuïdes en 3 Sprints, amb seguiment mitjançant ProofHub i desplegament sobre la plataforma virtual IsardVDI.

L'abast del pla inclou tant les condicions ergonòmiques i de seguretat física dels llocs de treball com la integritat operativa dels diferents serveis desplegats:

---

- **Router i Serveis Centrals (R-N10):** Encaminament IPv4, tallafoc per zones amb nftables (WAN, Intranet i DMZ), servidor DHCP (isc-dhcp-server) i servidor DNS (bind9 per a la zona empresa.local).
- **Servidors DMZ:** Servidor Web Nginx + PHP (W-N10 — 192.168.10.11) i Servidor de Bases de Dades MySQL (B-N10 — 192.168.10.12, base de dades escoles).
- **Intranet i Clients:** Servidor FTP (F-N10 — 192.168.20.13), Client Windows (PCW-N10 — 192.168.20.20 / DHCP .31) i Client Linux (PCL-N10 — 192.168.20.21 / DHCP .32).

### Avaluació de Riscos Laborals

Durant el desenvolupament i administració dels sistemes poden aparèixer diferents riscos relacionats amb l'ús continuat d'equips informàtics i amb les condicions de treball del laboratori.

<table>
<tr>
<th>Codi</th>
<th>Risc Identificat</th>
<th>Activitat / Origen al Projecte</th>
<th>Probabilitat</th>
<th>Severitat</th>
<th>Nivell de Risc</th>
</tr>

<tr>
<td>RL-01</td>
<td>Trastorns musculoesquelètics (TME)</td>
<td>Ús intensiu d'ordinador durant les 90 hores del projecte (configuració de màquines virtuals a IsardVDI, programació PHP/SQL i redacció de documentació Markdown).</td>
<td>Mitjana</td>
<td>Mitjana</td>
<td>Moderat</td>
</tr>

<tr>
<td>RL-02</td>
<td>Fatiga visual i cefalees</td>
<td>Lectura prolongada de consoles de comandes, fitxers de configuració (/etc/nftables.conf, named.conf, index.php) i taules de dades CSV/SQL amb una il·luminació inadequada.</td>
<td>Mitjana</td>
<td>Baixa</td>
<td>Tolerable</td>
</tr>

<tr>
<td>RL-03</td>
<td>Risc elèctric (contactes directes/indirectes)</td>
<td>Connexió i desconnexió d'equips informàtics, regletes d'alimentació, carregadors i punts de xarxa a l'aula tècnica.</td>
<td>Baixa</td>
<td>Alta</td>
<td>Moderat</td>
</tr>

<tr>
<td>RL-04</td>
<td>Caigudes al mateix nivell i entrebancs</td>
<td>Presència de cables de xarxa Ethernet o cables d'alimentació travessant zones de pas entre els llocs de treball.</td>
<td>Baixa</td>
<td>Mitjana</td>
<td>Tolerable</td>
</tr>

<tr>
<td>RL-05</td>
<td>Fatiga mental, sobrecàrrega i estrès per terminis</td>
<td>Pressió durant els tancaments dels Sprint 1, 2 i 3, resolució d'incidències crítiques d'encaminament/tallafoc o errors detectats durant l'auditoria final.</td>
<td>Mitjana</td>
<td>Mitjana</td>
<td>Moderat</td>
</tr>

</table>

### Avaluació de Riscos Tècnics i Operatius

A més dels riscos laborals, la infraestructura desplegada pot presentar incidències relacionades amb la seguretat, disponibilitat i integritat dels serveis.

<table>
<tr>
<th>Codi</th>
<th>Risc Tècnic</th>
<th>Causa / Escenari a l'Arquitectura G10</th>
<th>Probabilitat</th>
<th>Impacte</th>
<th>Nivell</th>
</tr>

<tr>
<td>RT-01</td>
<td>Tall total de connectivitat o aïllament d'administració</td>
<td>Error de sintaxi o política drop mal aplicada a /etc/nftables.conf de R-N10, o coexistència de regles residuals d'iptables-nft que bloquegin el trànsit entre la Intranet i la DMZ.</td>
<td>Mitjana</td>
<td>Alt</td>
<td>Alt</td>
</tr>

<tr>
<td>RT-02</td>
<td>Exposició no autoritzada de la Intranet o la BBDD</td>
<td>Error en les regles d'aïllament de nftables que permeti connexions des de la DMZ cap a la Intranet (192.168.20.0/24), o permisos excessius a MySQL més enllà de W-N10.</td>
<td>Baixa</td>
<td>Molt Alt</td>
<td>Moderat</td>
</tr>

<tr>
<td>RT-03</td>
<td>Pèrdua de configuracions o corrupció de màquines virtuals</td>
<td>Modificació incorrecta de fitxers crítics (netplan, dhcpd.conf, db.empresa.local, mysqld.cnf) o fallades d'emmagatzematge o sessió a IsardVDI.</td>
<td>Baixa</td>
<td>Alt</td>
<td>Moderat</td>
</tr>

<tr>
<td>RT-04</td>
<td>Inconsistència a la base de dades escoles o error en la càrrega CSV</td>
<td>Corrupció de caràcters (utf8mb4), duplicació de registres o errors durant la importació dels 2.709 registres d'equipaments educatius de Barcelona.</td>
<td>Mitjana</td>
<td>Mitjà</td>
<td>Moderat</td>
</tr>

<tr>
<td>RT-05</td>
<td>Fuita de credencials o claus SSH al repositori GitHub</td>
<td>Pujada accidental de claus privades de la Deploy Key o contrasenyes administratives al repositori remot durant les operacions git add, commit i push.</td>
<td>Baixa</td>
<td>Alt</td>
<td>Moderat</td>
</tr>

</table>

### Pla d'Acció i Mesures Preventives

#### Prevenció de Riscos Laborals

- **Ergonomia postural (RL-01):** Regular l'alçada de la cadira i la pantalla per mantenir l'esquena recolzada al respatller, els avantbraços a 90° sobre la taula i la part superior del monitor a l'alçada dels ulls (45–60 cm de distància).
- **Higiene visual (RL-02):** Ajustar el contrast i la temperatura de color de les pantalles, evitar reflexos directes i aplicar pauses visuals de 5 minuts cada hora de treball continuat.
- **Seguretat elèctrica i ordre a l'aula (RL-03, RL-04):** Revisar l'estat dels endolls i regletes abans de connectar equips, evitar sobrecàrregues i mantenir el cablejat fora de les zones de pas.
- **Gestió de càrrega de treball (RL-05):** Distribuir les tasques mitjançant ProofHub i realitzar revisions periòdiques per evitar colls d'ampolla durant les entregues dels sprints.

#### Prevenció de Riscos Tècnics i Contingència

- **Validació sintàctica i revisió del tallafoc (RT-01, RT-02):**
  - Executar `sudo nft --check --file /etc/nftables.conf` abans de recarregar la configuració del tallafoc.
  - Eliminar regles antigues d'iptables per evitar conflictes entre sistemes de filtratge.
  - Verificar mitjançant proves de connectivitat que la Intranet pot accedir a la DMZ i a Internet mentre que la DMZ no pot accedir directament a la Intranet.

- **Còpies de seguretat i control de versions (RT-03, RT-04):**
  - Realitzar còpies `.bak` dels fitxers crítics abans de qualsevol modificació.
  - Mantenir còpies de seguretat de la base de dades mitjançant `mysqldump`.
  - Conservar una còpia del fitxer `taula_escoles.csv` abans de realitzar noves importacions.

- **Seguretat en Git i desplegament (RT-05):**
  - Utilitzar claus SSH de només lectura per als desplegaments automàtics.
  - Emmagatzemar les claus privades exclusivament al directori `~/.ssh/`.
  - Aplicar permisos 600 a les claus i excloure-les del repositori mitjançant `.gitignore`.

### Mitjans i Recursos Necessaris

Per garantir la correcta aplicació de les mesures preventives es disposa dels següents recursos:

<table>
<tr>
<th>Categoria</th>
<th>Mitjans i Recursos Assignats</th>
</tr>

<tr>
<td>Equipament Ergonòmic i Físic</td>
<td>Llocs de treball equipats amb cadires regulables, monitors antireflectants, teclats i ratolins ergonòmics, canalització del cablejat i instal·lació elèctrica protegida.</td>
</tr>

<tr>
<td>Plataforma i Infraestructura Virtual</td>
<td>Entorn IsardVDI amb xarxes virtuals separades (ITB315 Intranet, ITB316 DMZ i Default NAT) i capacitat de clonació i restauració de màquines virtuals.</td>
</tr>

<tr>
<td>Eines de Gestió i Control</td>
<td>ProofHub per a la gestió de tasques, sprints i seguiment d'hores, i GitHub per al control de versions de documentació, configuracions i desplegaments.</td>
</tr>

<tr>
<td>Eines d'Auditoria i Diagnòstic</td>
<td>Utilitats com nft --check, named-checkzone, tcpdump, ip neigh, curl i journalctl per verificar el correcte funcionament dels serveis i detectar incidències.</td>
</tr>

</table>

---

[← Check-list](<Check-list.md>) -------------------------------------------------------------------------------------------------------------------------------------------------------------- [README →](<README.md>)
