---
title: Instalación y configuración del kit de herramientas de actualización de Commerce
description: Obtenga información sobre cómo instalar el kit de herramientas de actualización de Commerce y configurar su proyecto de Adobe Commerce para actualizaciones asistidas por IA con GitHub Copilot o Claude Code.
feature: Upgrade
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: 2acc001f3a65ff45dc083b284e7089ee47344533
workflow-type: tm+mt
source-wordcount: '1960'
ht-degree: 0%
---

# Instalación y configuración

Configure el kit de herramientas de actualización de Commerce para evaluar, planificar y realizar actualizaciones de Adobe Commerce con el copiloto o el código Claude de GitHub. Elija su terminal host o un contenedor de desarrollo de Linux existente para instalar el complemento toolkit y configurar el proyecto de Commerce que utiliza su agente de codificación.

>[!NOTE]
>
>El kit de herramientas de actualización de Commerce está disponible actualmente en versión beta. Las características, los comandos y el comportamiento pueden cambiar antes de la disponibilidad general.

El kit de herramientas de actualización de Commerce usa la [herramienta de compatibilidad de actualización](../upgrade-compatibility-tool/overview.md) (UCT) para evaluar el proyecto y, a continuación, le guiará a través de la planificación y aplicación de la actualización.

## Requisitos previos

Los siguientes requisitos se aplican a la instalación. Los requisitos adicionales para su primera evaluación se enumeran en [Abrir el proyecto en su agente de codificación](#open-the-project-in-your-coding-agent).

| Requisito | Detalles |
| --- | --- |
| Entorno de desarrollo | Node.js 22 o posterior y npm, instalados en su host (macOS, Linux o Windows a través de WSL) o dentro del contenedor de desarrollo de Linux del proyecto. No se admite la instalación nativa de Windows. |
| proyecto de Commerce | Una desprotección de desarrollo o local existente con `composer.json` y `bin/magento`, editable por el usuario de desarrollo normal. Para la configuración del host, la ruta del proyecto y sus directorios principales no deben contener vínculos simbólicos. |
| Codificador | Código copiloto o Claude de GitHub, instalado y autenticado. |

>[!NOTE]
>
>Utilice un entorno de desarrollo sin acceso de producción ni credenciales. No ejecute el programa de instalación como raíz ni utilice `sudo` para instalar el kit de herramientas. Antes de iniciar una actualización, haga una copia de seguridad de la base de datos local y del archivo `app/etc/env.php`.

## Qué hace la configuración

El comando `aio commerce upgrade tools-setup` descarga el kit de herramientas de npm e instala los archivos de flujo de trabajo para el agente de codificación seleccionado en el proyecto de Commerce. Comprueba la versión instalada y la integridad de los archivos administrados y, a continuación, copia `upgrade-workflow.md` y `upgrade-runbook.md` en la carpeta `docs/` del proyecto. El programa de instalación escribe los archivos del kit de herramientas, pero no instala UCT ni modifica el código de la aplicación, las dependencias npm del proyecto ni el archivo npm lock del proyecto.

Cuando se le pida que seleccione un conjunto de herramientas del agente para su proyecto, elija GitHub Copilot o Claude Code. El complemento `@adobe/commerce-upgrade-toolkit` proporciona el comando setup y es el único complemento necesario. No reemplace `aio commerce extensibility tools-setup`, que configura diferentes herramientas para la extensibilidad de Commerce.

| Agente | Archivos instalados | Marcador de versión |
| --- | --- | --- |
| Copiloto de GitHub | `.github/` instrucciones, agentes, habilidades y ayudantes | `.github/context/.commerce-upgrade-version` |
| Código Claude | `.claude/` flujos de trabajo y ayudantes, además de `CLAUDE.md` | `.claude/context/.commerce-upgrade-version` |

Continuar solo después de finalizar los informes de configuración. Un marcador de versión o paquete descargado por sí solo no prueba que la instalación se haya realizado correctamente. Resuelva los errores notificados antes de iniciar un flujo de trabajo.

## Elija dónde ejecutar el programa de instalación

Elija un entorno de configuración a continuación. En cualquier entorno, instale Adobe I/O CLI y el complemento toolkit, luego ejecute el programa de instalación y seleccione [!UICONTROL GitHub Copilot] o [!UICONTROL Claude Code]. Ambas opciones copian los archivos de flujo de trabajo en el mismo proyecto de Commerce. No es necesario instalar el kit de herramientas en ambos lugares.

Para la opción A, Node.js, Adobe I/O CLI y el complemento toolkit se ejecutan en el host. No es necesario instalarlos en el contenedor de Commerce.

- **Opción A: Terminal host**: use macOS, Linux o Windows a través de WSL. Elija esta opción si trabaja en macOS o si el contenedor de desarrollo no puede alcanzar el registro npm.
- **Opción B: contenedor de desarrollo de Linux**: utilice esta opción si prefiere instalar la CLI y el complemento dentro del contenedor. El contenedor debe tener Node.js 22 o posterior y acceso al registro npm.

| Componente | Dónde se ejecuta |
| --- | --- |
| CLI de Adobe I/O, complemento del kit de herramientas y configuración | En el host de la opción A o dentro del contenedor de desarrollo de la opción B. |
| Codificador | En el host, con acceso a los mismos archivos de flujo de trabajo instalados y de retirada de Commerce. |
| Comandos Magento, Composer y UCT | En el entorno de desarrollo existente del proyecto, a través del contenedor de comandos detectado por los flujos de trabajo o directamente en un shell de Linux sin formato. |

Después de completar la opción elegida, continúe para [Abrir el proyecto en su agente de codificación](#open-the-project-in-your-coding-agent).

## Opción A: configurar desde el terminal host

Ejecute los siguientes pasos en el terminal host. En Windows, utilice WSL en lugar de un shell nativo de Windows. El contenedor de Commerce se mantiene tal cual.

1. Compruebe Node.js y npm:

   ```bash
   node --version
   npm --version
   ```

   Antes de continuar, confirme que Node.js es la versión 22 o posterior. Si falta Node.js o es anterior a la versión 22, instálelo o actualícelo.

1. Instale la CLI de Adobe I/O y verifique lo siguiente:

   ```bash
   npm install --global @adobe/aio-cli
   aio --version
   ```

   Si `aio` ya está instalado, omita la instalación y ejecute `aio --version`. Si npm informa de `EACCES`, siga los pasos de instalación de [user-home](#install-adobe-io-cli) en lugar de `sudo`. Estos pasos también funcionan en el host.

1. Instale el complemento del kit de herramientas y verifique que la configuración esté disponible:

   ```bash
   aio plugins:install @adobe/commerce-upgrade-toolkit
   ```

   Si el complemento ya está instalado, actualícelo con `aio plugins:update` y verifique la ayuda de instalación. Las versiones de complementos anteriores a 1.0.9 rechazan los hosts de macOS.

1. Vaya a la raíz del proyecto de Commerce en el host y ejecute el programa de instalación:

   ```bash
   cd /path/to/commerce/project
   ls composer.json bin/magento
   aio commerce upgrade tools-setup
   ```

   Utilice la ruta de acceso del host del proyecto sin vínculos simbólicos en él o en sus directorios principales. Use `cd -P /path/to/commerce/project` para resolver una ruta de acceso vinculada antes de ejecutar el programa de instalación. Elija **[!UICONTROL GitHub Copilot]** o **[!UICONTROL Claude Code]** cuando se le solicite. Ver [ejemplo de salida de configuración](#example-setup-output).

Si el sistema de archivos del proyecto no puede proporcionar las escrituras protegidas requeridas por la configuración, use un volumen local o la [reserva temporal del contenedor de Linux del kit de herramientas](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/setup-guide.md#fallback-temporary-linux-container). En macOS, algunos volúmenes de red o externos no admiten las rutas de acceso `/.vol` basadas en inode necesarias.

Confirme que la configuración indica que se ha completado y, a continuación, continúe con [Abrir el proyecto en su agente de codificación](#open-the-project-in-your-coding-agent). No es necesario completar la opción B.

## Opción B: configuración dentro del contenedor de desarrollo de Linux

Ejecute los siguientes pasos dentro del shell de desarrollo de Linux del proyecto. La instalación o actualización de herramientas en el host no cambia el tiempo de ejecución del contenedor.

### Introduzca el shell de desarrollo de Linux

Inicie el entorno de desarrollo existente del proyecto. Desde el **terminal host**, introduzca su shell de Linux utilizando el comando documentado para ese entorno.

| Entorno | Ejemplo de comando shell |
| --- | --- |
| Director | `warden shell` |
| Cloud Docker para Commerce | `./bin/magento-docker bash` si lo proporciona el proyecto; de lo contrario `docker compose run --rm deploy bash`. |
| Markshust Docker Magento | `bin/bash` |
| Otros entornos de Docker Compose | Identifique el servicio de desarrollo con `docker compose ps` y luego ejecute `docker compose exec <service> bash`. |
| Otros entornos de Docker | Identifique el contenedor de desarrollo con `docker ps` y luego ejecute `docker exec -it <container> bash`. |
| Linux sin Docker | Utilice el terminal normal en la raíz del proyecto de Commerce. |

Reemplace los marcadores de posición por su servicio o nombre de contenedor real. Elija un servicio que monte un origen de Commerce, no una base de datos o un servicio de caché. Use `sh` si Bash no está disponible y siga la documentación de su entorno cuando sus ayudantes de shell difieran.

Dentro del shell de desarrollo, compruebe el sistema operativo y el tiempo de ejecución:

```bash
uname -s
node --version
npm --version
```

Continúe solo si `uname -s` informa de `Linux` y Node.js es la versión 22 o posterior. La instalación o actualización de Node.js en el host no cambia el tiempo de ejecución del contenedor.

>[!NOTE]
>
>`docker compose run --rm deploy bash` inicia un contenedor temporal. Mantenga el shell abierto durante la configuración. Conserve la página de inicio del usuario de desarrollo utilizando la configuración admitida del entorno, o espere volver a instalar la CLI y el complemento después de volver a crear el contenedor.

### Instalar CLI de Adobe I/O

Ejecute estos comandos por separado dentro del shell de desarrollo de Linux.

1. Agregue el directorio de instalación propiedad del usuario a `PATH`:

   ```bash
   export PATH="$HOME/.local/bin:$PATH"
   ```

   Mantenga esta línea en el archivo de inicio del shell del usuario de desarrollo, como `~/.bashrc` o `~/.zshrc`.

1. Instale Adobe I/O CLI:

   ```bash
   npm install --global --prefix "$HOME/.local" @adobe/aio-cli
   ```

   Si la CLI ya está instalada para este usuario de desarrollo, omita la instalación.

1. Compruebe la CLI:

   ```bash
   aio --version
   ```

### Instalación del complemento del kit de herramientas

En el mismo shell de Linux, instale el complemento y verifique que su comando de instalación esté disponible:

```bash
aio plugins:install @adobe/commerce-upgrade-toolkit
aio commerce upgrade tools-setup --help
```

Si el complemento ya está instalado, actualícelo con `aio plugins:update` y verifique la ayuda de instalación.

### Configuración del proyecto de Commerce

Ejecute el programa de instalación desde la raíz del proyecto de Commerce para instalar los flujos de trabajo del agente de codificación seleccionado.

1. Vaya a la raíz del proyecto de Commerce **dentro de Linux**:

   ```bash
   cd /path/to/commerce/project/in/container
   ls composer.json bin/magento
   ```

   Utilice la ruta del proyecto del contenedor, no una ruta de acceso de host como `/Users/...`. Omita `cd` si ya se encuentra en la raíz del proyecto.

1. Ejecutar configuración:

   ```bash
   aio commerce upgrade tools-setup
   ```

1. Select **[!UICONTROL GitHub Copilot]** o **[!UICONTROL Claude Code]** cuando se le solicite. Para seleccionar un agente explícitamente:

   ```bash
   aio commerce upgrade tools-setup --agent "GitHub Copilot"
   ```

   Para el código Claude, use `--agent "Claude Code"`. Ver [ejemplo de salida de configuración](#example-setup-output).

La CLI y el complemento se instalan en la página de inicio del usuario del contenedor, independientemente del origen de Commerce. Si ese directorio raíz no persiste, vuelva a instalar la CLI y el complemento después de volver a crear el contenedor.

Confirme que la configuración indica que se ha completado y, a continuación, continúe con [Abrir el proyecto en su agente de codificación](#open-the-project-in-your-coding-agent). No es necesario que complete la opción A.

## Abra el proyecto en el agente de codificación

Abra el mismo cierre de compra de Commerce en el copiloto de GitHub o en el código Claude y, a continuación, reinicie o vuelva a cargar la sesión del agente.

Antes de comenzar la primera evaluación, revise estos requisitos. No son necesarios para instalar el kit de herramientas.

| Requisito | Detalles |
| --- | --- |
| Copias de seguridad | Se realizó una copia de seguridad de la base de datos local y de `app/etc/env.php`, incluida la clave de cifrado, antes de iniciar cada salto de actualización. Almacenar las copias de seguridad fuera del repositorio del proyecto. |
| Investigación en documentación | Python 3 con un almacén de CA de confianza y curl, disponible donde el agente de codificación ejecuta la investigación. |
| Evaluación de compatibilidad | Una evaluación completa requiere UCT de trabajo, análisis requeridos con éxito y normalización admitida. Si falta UCT, el agente puede instalar una copia independiente en el proyecto después de aprobar los comandos exactos. |

Para cualquiera de las opciones de instalación, el agente puede ejecutarse en el host si los archivos instalados están visibles en la misma desprotección a través del montaje de enlace del proyecto o de la sincronización bidireccional. Espere a que se sincronice antes de volver a cargar.

Los flujos de trabajo detectan Warden, Cloud Docker, Markshust, otras configuraciones de Docker o un shell de Linux sin formato, y ejecutan comandos de Magento, Composer y UCT en ese entorno de desarrollo a través del contenedor adecuado, como `warden shell --`. La instalación de archivos de flujo de trabajo en el host no concede permiso para ejecutar operaciones de proyecto fuera del entorno de desarrollo aprobado.

En **chat del agente, no en el terminal**, ejecute:

```text
/upgrade-hop
```

La primera ejecución inicia la fase de evaluación, una evaluación de compatibilidad de solo lectura. El agente le pedirá su versión de edición y la de destino, o bien le recomendará un destino. Vuelva a ejecutar `/upgrade-hop` para cada fase siguiente. Continúe con [uso y actualice el flujo de trabajo](usage.md) para el flujo de trabajo completo, o ejecute `/upgrade-help` en cualquier momento para ver el siguiente paso.

También puede describir lo que desea en lenguaje sencillo, por ejemplo: &quot;Evaluar la actualización de este proyecto a Adobe Commerce 2.4.9&quot;. Ver [mensajes en lenguaje natural](usage.md#use-natural-language-prompts).

## Reducir las solicitudes de aprobación del editor (opcional)

Su agente de codificación o editor puede solicitar por separado permiso para ejecutar comandos de terminal. Para reducir estos mensajes, configure las aprobaciones para comandos exactos de solo lectura mediante la configuración de permisos del agente o editor.

Los siguientes ejemplos utilizan la instalación del código Claude:

- `node .claude/scripts/assess_tools.mjs next-steps`
- `php -v`

Para el copiloto de GitHub, use `.github/` en lugar de `.claude/` en la ruta de ayuda.

Mantenga `bin/magento --version` sujeto a aprobación por ejecución porque ejecuta PHP desde el cierre de compra y sus dependencias.

Si un comando se ejecuta a través de un contenedor de entorno, incluya el contenedor en su patrón configurado. Por ejemplo, reemplace `"/^php -v$/"` por `"/^warden shell -c 'php -v'$/"` para que coincida con `warden shell -c 'php -v'`. Deje los comandos que se ejecutan directamente en el host sin ajustar.

>[!NOTE]
>
>No apruebe comandos en sentido amplio ni active una opción de permitir todo. Mantener la aprobación limitada a comandos exactos y de solo lectura. Estos permisos no reemplazan las aprobaciones del flujo de trabajo del kit de herramientas.

## Actualizar el kit de herramientas

Actualice el complemento CLI en el mismo lugar en el que lo instaló (el host para la opción A o el contenedor para la opción B) y como el mismo usuario:

```bash
aio plugins:update
```

Las versiones de complementos anteriores a 1.0.9 rechazan los hosts de macOS, por lo que debe actualizar el complemento antes de volver a ejecutar el programa de instalación.

Desde la raíz del proyecto de Commerce en el mismo entorno, vuelva a ejecutar el programa de instalación y seleccione el mismo agente:

```bash
aio commerce upgrade tools-setup
```

El programa de instalación conserva las instrucciones y el estado de propiedad del proyecto, informa de los cambios realizados en los archivos administrados y rechaza las degradaciones. Las actualizaciones de complementos son independientes de la actualización de flujos de trabajo instalados en proyectos. Vuelva a ejecutar la configuración del proyecto después de actualizar el complemento y, a continuación, reinicie o vuelva a cargar el agente de codificación.

Antes de reanudar una instalación conservada, detenga las sesiones existentes del agente y revise las [instrucciones de reparación de instalación existente](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/security-migration.md) del kit de herramientas. La actualización de recursos gestionados no anula los permisos de host anteriormente concedidos ni elimina todos los enlaces heredados.

Consulte [solución de problemas](troubleshooting.md) si se produce un error en la instalación o actualización.

## Configurar opciones de comando {#setup-options}

Utilice estas opciones con `aio commerce upgrade tools-setup` para seleccionar el agente de codificación, el directorio del proyecto o la versión del kit de herramientas.

| Opción | Finalidad |
| --- | --- |
| `--agent`, `-a` | Select `GitHub Copilot` o `Claude Code`. Pregunta si se omite. |
| `--project`, `-p` | Select es un proyecto de Commerce existente. Valores predeterminados del directorio actual. |
| `--tools-version`, `-v` | Select proporciona una versión exacta del kit de herramientas o una etiqueta npm. El valor predeterminado es `latest`. |

## Ejemplo de salida de configuración

Los siguientes ejemplos muestran la salida de configuración para el copiloto de GitHub y el código de Claude después de instalar el complemento. Las rutas de proyecto son marcadores de posición; los números de versión, los recuentos de paquetes y el tiempo varían según la instalación.

### Copiloto de GitHub

Este ejemplo muestra una instalación completa del copiloto de GitHub, incluidos los archivos de flujo de trabajo copiados y los pasos siguientes.

```shell-session
aio commerce upgrade tools-setup

Adobe Commerce Upgrade Tools Setup

Working directory: /path/to/commerce/project
Which agent toolkit would you like to install into this project?
  1. Claude Code
  2. GitHub Copilot
Enter 1 or 2 (or a name) [1]: 2
Downloading @adobe/commerce-upgrade-toolkit@latest from npm...

added 45 packages in 1s
Downloaded toolkit v1.0.15 for GitHub Copilot
Installing toolkit in /path/to/commerce/project...

✅ Adobe Commerce Upgrade Toolkit (GitHub Copilot) setup complete

   Project:  /path/to/commerce/project

   Copied assets:
     - .github/commerce-upgrade-legal/LICENSE
     - .github/commerce-upgrade-legal/COPYRIGHT
     - .github/agents/
     - .github/skills/
     - .github/instructions/
     - .github/hooks/
     - .github/scripts/
     - .github/context/
     - .github/copilot-settings-notes.md
     - .github/copilot-instructions.md
     - docs/upgrade-workflow.md
     - docs/upgrade-runbook.md
     - .gitignore (updated)

   Next steps:
     1. Open the project in VS Code with GitHub Copilot Chat enabled.
     2. Run the upgrade-hop skill. It assesses your upgrade first (read-only), then plans, then analyses; run it again for each next phase.
     3. Run upgrade-hop-execute to implement fixes for the analysed hop; once all hops are complete it prepares the deploy runbook.
     4. Not sure what to do next? Run the upgrade-help skill anytime; see docs/upgrade-runbook.md and docs/upgrade-workflow.md.
     5. See .github/copilot-settings-notes.md for the Bash-permissions/hooks gaps Copilot cannot mechanically enforce.
   Security boundaries/repair: docs/security-migration.md (review before upgrades)
✅ Agent instruction files match toolkit v1.0.15 (github-copilot)

Commerce Upgrade Tools setup complete (v1.0.15)!
Project: /path/to/commerce/project
Agent: GitHub Copilot
Restart your coding agent, then run /upgrade-hop to begin.
```

### Código Claude

Este ejemplo utiliza un proyecto que ya contiene `CLAUDE.md`. El programa de instalación conserva el archivo existente.

```shell-session
aio commerce upgrade tools-setup

Adobe Commerce Upgrade Tools Setup

Working directory: /path/to/commerce/project
Which agent toolkit would you like to install into this project?
  1. Claude Code
  2. GitHub Copilot
Enter 1 or 2 (or a name) [1]: 1
Downloading @adobe/commerce-upgrade-toolkit@latest from npm...

added 45 packages in 3s
Downloaded toolkit v1.0.15 for Claude Code
Installing toolkit in /path/to/commerce/project...
  ℹ️  CLAUDE.md already exists — skipped (keeping existing).

✅ Adobe Commerce Upgrade Toolkit (Claude Code) setup complete

   Project:  /path/to/commerce/project

   Copied assets:
     - .claude/commerce-upgrade-legal/LICENSE
     - .claude/commerce-upgrade-legal/COPYRIGHT
     - .claude/commands/
     - .claude/agents/
     - .claude/skills/
     - .claude/guardrails/
     - .claude/hooks/
     - .claude/scripts/
     - .claude/context/
     - .claude/settings.json
     - .claude/settings.json
     - CLAUDE.md
     - docs/upgrade-workflow.md
     - docs/upgrade-runbook.md
     - .gitignore (updated)

   Next steps:
     1. Open the project in your terminal and run: claude
     2. Type /upgrade-hop. It assesses your upgrade first (read-only), then plans, then analyses; run it again for each next phase.
     3. Type /upgrade-hop-execute to implement fixes for the analysed hop; once all hops are complete it prepares the deploy runbook.
     4. Not sure what to do next? Type /upgrade-help anytime; see docs/upgrade-runbook.md and docs/upgrade-workflow.md.
   Security boundaries/repair: docs/security-migration.md (review before upgrades)
✅ Agent instruction files match toolkit v1.0.15 (claude-code)

Commerce Upgrade Tools setup complete (v1.0.15)!
Project: /path/to/commerce/project
Agent: Claude Code
Restart your coding agent, then run /upgrade-hop to begin.
```
