# Opensea Meta Updater

Este es un script de Python para poner en cola la actualización de metadatos de todos los elementos dentro de una colección.  
Inspirado en el arte NFT dinámico de [RUG.WTF](https://rug.wtf/).  

¡Puede consultar todos los elementos y poner en cola la actualización de metadatos de 10,000 elementos en unos 250 segundos!

> Recientemente, Opensea ha reforzado la seguridad de su API GraphQL. Por lo tanto, es posible que el script `update.py` sea bloqueado por Cloudflare. En este caso, la única forma de enviar las actualizaciones es utilizar `manual_mutation.py`, copiar y pegar las mutaciones generadas en la consola del navegador y ejecutarlas. (Esto solo funcionará si ya has generado la lista de elementos).  
> Se está trabajando en una solución para este cambio.

<p align="center">
  <img src="https://storage.googleapis.com/opensea-static/Logomark/OpenSea-Full-Logo%20(dark)%20-%20thumb.png" width="500">
</p>

## Funcionalidad
### update.py
- Pone en cola la actualización de metadatos de todos los elementos de la colección.
> Recordatorio: Los metadatos tardarán un tiempo en actualizarse en el cliente de Opensea, ya que este proceso es para solicitar (poner en cola) la actualización de los mismos. 
### check.py
- Verifica el progreso de la actualización de metadatos en el lado de Opensea.
- Verifica duplicados y el ID de token de elementos nulos para un análisis detallado de los datos de respuesta.

## Instalación

Simplemente ejecuta:
```bash
git clone https://github.com/ttakumat/opensea-meta-updater.git
cd opensea-meta-updater
pip install -r requirements.txt
```

## Uso

### update.py

#### 1. Consultar elementos de la colección  
Consulta todos los elementos utilizando la **dirección del contrato** de la colección.  
> *Solo necesitas ejecutar esto una vez por colección, ya que los elementos consultados se guardarán.*
```bash
python update.py --create-list -c "{contract_address}"
```
#### 2. Poner en cola la actualización de metadatos
Pone en cola la actualización de metadatos de todos los elementos de la colección.
```bash
python update.py --update_metadata -c "{contract_address}"
```
#### Alternativamente, 
Puedes hacer ambas cosas en un solo comando.
```bash
python update.py --create-list --update_metadata -c "{contract_address}"
```
#### Argumentos   

| argumentos              | descripción                                                                                                                                                                                                      |
|------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| -h, --help             | muestra la ayuda y sale                                                                                                                                                                                               |
| --create-list          | Esto crea un archivo json con los datos necesarios (metadatos e ID del elemento) para solicitar actualizaciones de metadatos en Opensea. Solo debe usarse una vez por contrato a menos que se acuñen nuevos NFTs. Requiere: "--contract_address". |
| --update_metadata      | Envía una solicitud POST de cola de actualización de metadatos a Opensea. Requiere: "--contract_address".                                                                                                            |
| -c, --contract-address | Dirección del contrato de la colección NFT                                                                                                                                                                               |
| -b, --batch_size       | (opcional) Número de colas a agrupar en una sola solicitud en '--update_metadata'. El valor predeterminado es 1000.                                                                                                                     |

---

### check.py

#### Rastrear el progreso de la actualización de metadatos de Opensea
```bash
python check.py -c "{contract_address}" -s "{new_IPFS_hash}"
```
#### Obtener estadísticas de los elementos almacenados localmente
```bash
python check.py -c "{contract_address}" -s "{new_IPFS_hash}" -n --uri-check-only
```

#### Argumentos

| argumentos              | descripción                                                                |
|------------------------|----------------------------------------------------------------------------|
| -h, --help             | muestra la ayuda y sale                                                         |
| -u, --uri-check-only   | Úsalo para verificar el recuento de nuevas URIs desde el archivo guardado. Requiere: "-s"("--hash") |
| -c, --contract-address | Dirección del contrato de la colección NFT.                                        |
| -s, --hash             | (opcional) Úsalo para contar metadatos con la nueva URI.                        |
| -n, --null-ids         | (opcional) Úsalo para mostrar el ID de token de los elementos faltantes.                     |
| --cool-down            | (opcional) Segundos a esperar cuando se alcanza el límite de velocidad de la API. El valor predeterminado es 1.   |
| --delay                | (opcional) Intervalo entre cada llamada a la API. El valor predeterminado es 0.2.                      |

---


### manual_mutation.py

#### Generar archivos de mutación manual
```bash
python manual_mutation.py -c "{contract_address}"
```

## Ejemplos

### update.py

#### 1. Consultar elementos de la colección  
```bash
python update.py --create-list -c "0x6c94954d0b265f657a4a1b35dfaa8b73d1a3f199"
```
#### 2. Poner en cola la actualización de metadatos
```bash
python update.py --update_metadata -c "0x6c94954d0b265f657a4a1b35dfaa8b73d1a3f199"
```
#### 3. Consultar elementos y poner en cola la actualización de metadatos
```bash
python update.py --create-list --update_metadata -c "0x6c94954d0b265f657a4a1b35dfaa8b73d1a3f199"
```

---

### check.py

#### Rastrear el progreso de la actualización de metadatos de Opensea
```bash
python check.py -c "0x6c94954d0b265f657a4a1b35dfaa8b73d1a3f199" -s "QmT5uADipP1xmWSXXx9r7Bnzrb5gwNnuLdH8ohP3ue3qw9"
```
#### Obtener estadísticas de los elementos almacenados localmente
```bash
python check.py -c "0x6c94954d0b265f657a4a1b35dfaa8b73d1a3f199" -s "QmT5uADipP1xmWSXXx9r7Bnzrb5gwNnuLdH8ohP3ue3qw9" -n --uri-check-only
```


---
### manual_mutation.py

#### Generar archivos de mutación manual
```bash
python manual_mutation.py -c "0x6c94954d0b265f657a4a1b35dfaa8b73d1a3f199"
```

## Historial de cambios
*11/08/2021*
- Corregidas las consultas que devolvían elementos duplicados
- Añadido `check.py` para verificar el progreso de la actualización de metadatos en el lado de Opensea
- Código simplificado
- Mensajes de registro más detallados
- Optimización del tiempo de retraso y enfriamiento entre llamadas a la API

*09/08/2021*
- Lanzamiento inicial
- Creación de la lista de elementos a actualizar
- Envío de la cola de actualización

## Donaciones
Si consideras que esta librería es útil y quieres apoyar mi trabajo, no dudes en hacer una donación.
- ETH: 0x50Eb12BF8911f792F41b94C60584c30372661dF1

## Contribuciones
¡Las solicitudes de extracción (pull requests) son bienvenidas! Para cambios importantes, abre primero un problema (issue) para discutir lo que te gustaría cambiar.

## Licencia
[MIT](https://choosealicense.com/licenses/mit/)
