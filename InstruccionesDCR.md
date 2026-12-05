# Recopilar logs de Nginx con AMA y una DCR

Esta prueba envia los logs de `/var/log/nginx/access.log` a Log Analytics:

```text
Nginx -> Azure Monitor Agent (AMA) -> DCR -> NginxAccess_CL
```

No envia datos a Event Hubs ni recopila logs de Artifactory.

## 0. Reiniciar el laboratorio

Este paso es destructivo: elimina `rg-siem` y **todos** sus recursos, incluidos
la VM, su disco, el workspace, la DCR y el DCE. Se perderan los datos que no
esten respaldados. No lo ejecutes si necesitas conservar algun recurso.

Desde Git Bash, revisa la suscripcion y elimina el grupo:

```bash
az account show --query '{nombre:name,id:id}' --output table
./ScriptPrueba.sh destroy
```

Revisa la lista que muestra el script y confirma escribiendo `rg-siem`.
Despues de que termine la eliminacion, crea la VM con Nginx y Log Analytics:

```bash
./ScriptPrueba.sh create
```

Si el workspace eliminado se recupera mediante borrado temporal, puede
conservar su configuracion anterior; revisa el resultado antes de continuar.

## 1. Preparar la sesion

Ejecuta los comandos en **Git Bash**, desde la carpeta que contiene
`ScriptPrueba.sh` y `dcr-nginx.json`. Necesitas Azure CLI, permisos para
administrar la VM y los recursos de Azure Monitor, y la VM y el workspace
ya creados.

```bash
az login
az account show --query '{nombre:name,id:id}' --output table

RG=rg-siem
LOCATION=northcentralus
VM=vm-siem-linux
WORKSPACE=law-siem2
TABLE=NginxAccess_CL
DCR=dcr-nginx
DCE=dce-nginx
```

Confirma que la suscripcion seleccionada es la correcta y que la VM y el
workspace existen. Si cambiaste sus nombres, ajusta las variables.

```bash
az vm show --resource-group "$RG" --name "$VM" \
  --query '{nombre:name,region:location}' --output table

az monitor log-analytics workspace show \
  --resource-group "$RG" --workspace-name "$WORKSPACE" \
  --query '{nombre:name,region:location,id:id}' --output table
```

La DCR debe estar en la misma region que el workspace. Ajusta `LOCATION` si
es necesario. La VM necesita conectividad de salida hacia Azure Monitor.

## 2. Instalar Azure Monitor Agent

### 2.1 Habilitar la identidad administrada

Consulta la identidad existente:

```bash
az vm show --resource-group "$RG" --name "$VM" \
  --query '{vm:name,identidad:identity}' --output json
```

Si la identidad es `null` o no incluye `SystemAssigned`, habilitala:

```bash
az vm identity assign --resource-group "$RG" --name "$VM"
```

Comprueba que `tipo` incluya `SystemAssigned` y que `principalId` no sea
nulo:

```bash
az vm show --resource-group "$RG" --name "$VM" \
  --query '{vm:name,tipo:identity.type,principalId:identity.principalId}' \
  --output json
```

### 2.2 Instalar y comprobar AMA

Primero consulta las extensiones que ya tiene la VM:

```bash
az vm extension list \
  --resource-group "$RG" \
  --vm-name "$VM" \
  --query '[].{nombre:name,estado:provisioningState}' \
  --output table
```

Si `AzureMonitorLinuxAgent` no aparece, instala la extension:

```bash
az vm extension set \
  --resource-group "$RG" \
  --vm-name "$VM" \
  --name AzureMonitorLinuxAgent \
  --publisher Microsoft.Azure.Monitor \
  --enable-auto-upgrade true
```

Confirma que el estado de la extension sea `Succeeded`:

```bash
az vm extension show \
  --resource-group "$RG" --vm-name "$VM" \
  --name AzureMonitorLinuxAgent \
  --query '{nombre:name,estado:provisioningState}' --output table
```

La instalacion de AMA no crea ni asocia la DCR automaticamente.

## 3. Crear el Data Collection Endpoint

Consulta primero los endpoints del grupo:

```bash
az monitor data-collection endpoint list \
  --resource-group "$RG" --output table
```

Si `dce-nginx` no existe, crealo en la misma region que el workspace:

```bash
az monitor data-collection endpoint create \
  --resource-group "$RG" \
  --name "$DCE" \
  --location "$LOCATION" \
  --public-network-access Enabled
```

Comprueba que el estado sea `Succeeded`:

```bash
az monitor data-collection endpoint show \
  --resource-group "$RG" --name "$DCE" \
  --query '{nombre:name,region:location,estado:provisioningState}' \
  --output table
```

El paso 5 agregara el ID de este DCE a la DCR. No se crea una asociacion
independiente entre el DCE y la VM. Para Custom Text Logs con endpoints
publicos el DCE no es obligatorio; Private Link puede requerir configuracion
adicional.

## 4. Crear la tabla

Consulta primero las tablas existentes:

```bash
az monitor log-analytics workspace table list \
  --resource-group "$RG" --workspace-name "$WORKSPACE" \
  --query '[].name' --output table
```

Si `NginxAccess_CL` ya existe, omite su creacion y confirma que contiene las
columnas `TimeGenerated`, `RawData`, `Computer` y `FilePath`:

```bash
az monitor log-analytics workspace table show \
  --resource-group "$RG" --workspace-name "$WORKSPACE" \
  --name "$TABLE" --query 'schema.columns' --output table
```

Si no existe, creala antes de crear la DCR:

```bash
az monitor log-analytics workspace table create \
  --resource-group "$RG" \
  --workspace-name "$WORKSPACE" \
  --name "$TABLE" \
  --plan Analytics \
  --columns TimeGenerated=datetime RawData=string Computer=string FilePath=string
```

## 5. Crear la DCR

### 5.1 Generar el JSON

En la misma sesion de Git Bash del paso 1, ejecuta el siguiente bloque. Consulta
el ID y la region actuales del workspace y del DCE, y crea
`dcr-nginx-generado.json` con esos valores y el nombre de `TABLE`. La tabla
y el DCE deben existir previamente. El archivo anterior `dcr-nginx.json` no
se modifica.

```bash
DCR_FILE=dcr-nginx-generado.json
ID_PATTERN='^/subscriptions/[-A-Za-z0-9_./()[:space:]]+$'

if [ -e "$DCR_FILE" ]; then
  echo "Error: $DCR_FILE ya existe. Revisa el archivo o elige otro nombre en DCR_FILE." >&2
elif ! WORKSPACE_ID=$(az monitor log-analytics workspace show \
    --resource-group "$RG" --workspace-name "$WORKSPACE" \
    --query id --output tsv); then
  echo "Error: no se pudo consultar el ID del workspace." >&2
elif ! LOCATION=$(az monitor log-analytics workspace show \
    --resource-group "$RG" --workspace-name "$WORKSPACE" \
    --query location --output tsv); then
  echo "Error: no se pudo consultar la region del workspace." >&2
elif ! DCE_ID=$(az monitor data-collection endpoint show \
    --resource-group "$RG" --name "$DCE" \
    --query id --output tsv); then
  echo "Error: no se pudo consultar el ID del DCE." >&2
elif ! DCE_LOCATION=$(az monitor data-collection endpoint show \
    --resource-group "$RG" --name "$DCE" \
    --query location --output tsv); then
  echo "Error: no se pudo consultar la region del DCE." >&2
elif [[ ! "$WORKSPACE_ID" =~ $ID_PATTERN ]] || \
     [[ ! "$DCE_ID" =~ $ID_PATTERN ]] || \
     [[ ! "$LOCATION" =~ ^[A-Za-z0-9]+$ ]] || \
     [[ ! "$DCE_LOCATION" =~ ^[A-Za-z0-9]+$ ]] || \
     [[ ! "$TABLE" =~ ^[A-Za-z][A-Za-z0-9_]*_CL$ ]]; then
  echo "Error: un ID, una region o el nombre de la tabla no son validos." >&2
elif [ "${LOCATION,,}" != "${DCE_LOCATION,,}" ]; then
  echo "Error: el DCE y el workspace deben estar en la misma region." >&2
elif (set -o noclobber; cat > "$DCR_FILE" <<EOF
{
  "location": "$LOCATION",
  "kind": "Linux",
  "properties": {
    "dataCollectionEndpointId": "$DCE_ID",
    "streamDeclarations": {
      "Custom-$TABLE": {
        "columns": [
          {"name": "TimeGenerated", "type": "datetime"},
          {"name": "RawData", "type": "string"},
          {"name": "FilePath", "type": "string"},
          {"name": "Computer", "type": "string"}
        ]
      }
    },
    "dataSources": {
      "logFiles": [{
        "name": "nginx-access",
        "streams": ["Custom-$TABLE"],
        "filePatterns": ["/var/log/nginx/access.log"],
        "format": "text",
        "settings": {"text": {"recordStartTimestampFormat": "ISO 8601"}}
      }]
    },
    "destinations": {
      "logAnalytics": [{"name": "destino", "workspaceResourceId": "$WORKSPACE_ID"}]
    },
    "dataFlows": [{
      "streams": ["Custom-$TABLE"],
      "destinations": ["destino"],
      "transformKql": "source",
      "outputStream": "Custom-$TABLE"
    }]
  }
}
EOF
); then
  echo "JSON creado: $DCR_FILE; region: $LOCATION; tabla: $TABLE"
else
  echo "Error: no se pudo crear $DCR_FILE." >&2
fi
```

Continua solo si aparece `JSON creado`. Si el archivo ya existe y necesitas
generar otro, cambia el nombre asignado a `DCR_FILE` y vuelve a ejecutar el
bloque. Para esta prueba, el stream de entrada se llama
`Custom-NginxAccess_CL`, al igual que el stream de salida, cuando la tabla
es `NginxAccess_CL`. Si Azure devuelve un error, guarda el mensaje completo;
no se garantiza que el nombre del stream por si solo reproduzca el error.

### 5.2 Crear la DCR en Azure

Si ya existe una DCR con el mismo nombre, revisala antes de continuar:

```bash
az monitor data-collection rule list \
  --resource-group "$RG" \
  --query '[].{nombre:name,region:location}' --output table
```

Si no existe, creala:

```bash
MSYS_NO_PATHCONV=1 az monitor data-collection rule create \
  --resource-group "$RG" \
  --name "$DCR" \
  --location "$LOCATION" \
  --rule-file "$DCR_FILE"
```

Si Azure CLI solicita instalar la extension `monitor-control-service`, acepta
la instalacion. `MSYS_NO_PATHCONV=1` evita que Git Bash convierta IDs de
Azure como `/subscriptions/...` en rutas locales de Windows.

Comprueba que la DCR tenga el DCE esperado:

```bash
az monitor data-collection rule show \
  --resource-group "$RG" --name "$DCR" \
  --query '{nombre:name,dce:dataCollectionEndpointId}' --output json
```

## 6. Asociar la DCR con la VM

```bash
DCR_ID=$(az monitor data-collection rule show \
  --resource-group "$RG" --name "$DCR" --query id --output tsv)
VM_ID=$(az vm show \
  --resource-group "$RG" --name "$VM" --query id --output tsv)

MSYS_NO_PATHCONV=1 az monitor data-collection rule association create \
  --name "${DCR}-to-${VM}" \
  --rule-id "$DCR_ID" \
  --resource "$VM_ID"
```

Comprueba que aparece la asociacion y que su `dataCollectionRuleId`
corresponde a la DCR:

```bash
MSYS_NO_PATHCONV=1 az monitor data-collection rule association list \
  --resource "$VM_ID" --output json
```

## 7. Validar la llegada de logs

En el portal de Azure, abre **Log Analytics workspaces**, selecciona el
workspace definido en `WORKSPACE` y abre **Logs**. Pega la siguiente consulta
y selecciona **Run** para comprobar si llegan heartbeats del agente:

```kusto
Heartbeat
| where TimeGenerated > ago(1h)
| where Computer =~ "vm-siem-linux"
| project TimeGenerated, Computer, Category
| order by TimeGenerated desc
```

Si el nombre de la VM es diferente, sustituye `vm-siem-linux` por el nombre
correspondiente. Puede tardar varios minutos. Un heartbeat confirma
comunicacion con el workspace, pero no confirma que se esten recopilando logs
de Nginx.

Genera un evento nuevo despues de instalar AMA y asociar la DCR. Este
comando utiliza **Run Command**, por lo que no requiere SSH:

```bash
TOKEN="prueba-dcr-nginx-$(date -u +%Y%m%d%H%M%S)"
echo "Identificador de prueba: $TOKEN"

az vm run-command invoke \
  --resource-group "$RG" \
  --name "$VM" \
  --command-id RunShellScript \
  --scripts "set -e; curl --silent --show-error --max-time 10 --output /dev/null 'http://127.0.0.1/?$TOKEN'; grep -F '$TOKEN' /var/log/nginx/access.log; echo PRUEBA_NGINX_OK" \
  --query 'value[].message' --output tsv
```

Confirma que la salida incluya la linea de acceso con el identificador y
`PRUEBA_NGINX_OK`. Si no aparece, revisa el resultado del comando antes de
continuar.

En el portal, abre **Log Analytics workspaces** > `law-siem2` > **Logs** y
ejecuta:

```kusto
NginxAccess_CL
| where TimeGenerated > ago(1h)
| where RawData contains "prueba-dcr-nginx-"
| project TimeGenerated, Computer, FilePath, RawData
| order by TimeGenerated desc
```

Busca el identificador exacto que mostro `echo`. La primera recopilacion
puede tardar varios minutos; vuelve a ejecutar la consulta si aun no aparece.
Encontrar ese identificador confirma la llegada del evento de prueba.

Si no llega, comprueba el estado de AMA, la asociacion, la ruta de la DCR,
los permisos de lectura del archivo y la salida de red hacia Azure Monitor.
Consulta tambien la solucion de problemas de AMA indicada abajo. La creacion
del evento en el archivo local por si sola no confirma su ingesta.

## Referencias

- [Collect text file from virtual machine with Azure Monitor](https://learn.microsoft.com/en-us/azure/azure-monitor/vm/data-collection-log-text)
- [Data collection endpoints in Azure Monitor](https://learn.microsoft.com/en-us/azure/azure-monitor/data-collection/data-collection-endpoint-overview)
- [Troubleshoot the Azure Monitor Agent on Linux VMs](https://learn.microsoft.com/en-us/azure/azure-monitor/agents/azure-monitor-agent-troubleshoot-linux-vm)
