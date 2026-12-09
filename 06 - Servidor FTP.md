# 06 - Servidor FTP

## - Introducció

El servidor FTP permet als clients poder pujar o descarregar arxius a través del mateix servidor FTP. El que fa que dits arxius es trobin de manera segura en aquest servidor.

---

## Desplegament del servidor de Web

### Instal·lació de FTP

Per començar amb aquest servidor, hem d’instal·lar el servei de FTP.

![Instal·lació de ftp](./Imatges/Sprint1/FTP/F01-Instal·lació_FTP.png)

### Creació d'usuari i permisos al directori

Tot seguit, creem un usuari anomenat *usuariftp* el qual la seva home serà el directori compartit amb els clients.

![Creació d'usuariftp](./Imatges/Sprint1/FTP/F02-Creació_d'usuariftp.png)

I després de crear-ho creem un altre directori d’ins d’aquest anomenat arxius. A on li treiem  els permisos de escritura a tothom, i tornem a posar que el propietari del directori sigui el propi *usuariftp*.

![Canvi de permisos al directori de usuariftp](./Imatges/Sprint1/FTP/F03-Permisos_directori_usuariftp.png)

### Configuració de ftp

Seguit configurem el servei ftp a on permetrem, que només escolti per IPs de v4.
Bloqueja l’accés anònim, es permet als usuaris a modificar els arxius, engavia a l’usuari a aquest directori, i activa el mode passiu limitant les connexions dels port 40000 al 40100.

![Configuració FTP](./Imatges/Sprint1/FTP/F04-Configuració_ftp.png)

### Verificació de funcionament de FTP

Per verificar que tot això ha funcionat, anem a deixar un arxiu dins del directori, per veure que els usuaris que es fiquin per ftp el puguin veure.

![Creació d'arxiu per la verificació](./Imatges/Sprint1/FTP/F05-Creació_d'arxiu.png)

I si accedim des de un dels clients, podem veure com aquest veu que es troba en el directori “/”, ja que es troba engaviat, i si fa *ls* veu l’arxiu que acabem de crear.

![Verificació d'arxiu per la verificació](./Imatges/Sprint1/FTP/F06-Verificació_d'arxiu.png)

---

[← 05 - Servidor de BBDD](<05 - Servidor de BBDD.md>) -------------------------------------------------------------------------------------------------- [Bibliografia →](<Bibliografia.md>)
