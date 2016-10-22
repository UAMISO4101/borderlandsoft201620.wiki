## Configuración de [Pulse Secure](https://www.pulsesecure.net/)
### Instalación

| OS        | URL           | MD5  |
| ------------- |:-------------:| -----:|
| Apple OS X     | [ps-pulse-mac-5.2r4.1-b787-installer](http://remoteaccess.uconn.edu/wp-content/uploads/sites/868/2016/03/ps-pulse-mac-5.2r4.1-b787-installer.dmg) | ed6493cbb5ae2671c561812cefe3f70f |
| Windows 32 bit     | [ps-pulse-win-5.2r4.1-b787-32bitinstaller](http://remoteaccess.uconn.edu/wp-content/uploads/sites/868/2016/03/ps-pulse-win-5.2r4.1-b787-32bitinstaller.msi)      |   292341586de6f4f6420e4818498c4311 |
| Windows 64 bit | [ps-pulse-win-5.2r4.1-b787-64bitinstaller](http://remoteaccess.uconn.edu/wp-content/uploads/sites/868/2016/03/ps-pulse-win-5.2r4.1-b787-64bitinstaller.msi)      |    6a426a48daa998ef9dd7cc9a9282eb3e |

Instalarlo con el asistente (No requiere alguna configuración especial). Si quedó instalado correctamente debe aparecer un icono en la barra de tareas

### Agregar una VPN
1. Abrir Pulse Secure y hacer clic en el botón **`+`** para agregar una nueva conexión
1. En el formulario diligenciar la siguiente información
 * **Type:** Policy Secure (VPN) or Connect Secure (VPN)
 * **Name:** VPN
 * **Server URL:** campusvirtual.uniandes.edu.co/academico
1. Click en **Add**
1. En la lista de conexiónes, click en **Connect** a la VPN creada.
1. Diligenciar sus credenciales de la universidad. El usuario **No** debe llevar el dominio *@uniandes.edu.co*
1. Si están en su máquina personal, habilitar el *checkbox* **Save Settings**

Listo. Para verificar que la conexión a la VPN se realizó se puede verificar con alguna de estas opciones:
* En la barra de tareas el icono de Pulse Secure debe aparecer una flecha
* El ping hacia **miso4101-6.virtual.uniandes.edu.co** responde correctamente

## Inicio de Sesión en [JIRA](https://www.atlassian.com/software/jira?)
1. Ir a la URL [[http://miso4101-6.virtual.uniandes.edu.co:8080/]]
2. Diligenciar su usuario y contraseña asignado

## Referencias
* [Connect Via VPN Client](http://remoteaccess.uconn.edu/vpn-overview/connect-via-vpn-client-2/) - University of Connecticut
* [Manual Instalación Junos Pulse VPN](http://moodleinstitucional.uniandes.edu.co/pluginfile.php/122410/mod_page/content/5/Manual_Instalacion_VPNJunos.pdf) - Moodle Universidad de los Andes