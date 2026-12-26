[English](README.md) &nbsp; / &nbsp; **Español**

<h1 align="center">Acceso remoto desde Windows con FortiClient</h1>

<p align="center"><a href="https://youtu.be/2H8e8zFij4A">Ver el laboratorio</a> &nbsp; · &nbsp; <a href="docs/MichaelRobles_20250845_VPN-Fortigate-Client-To-Site-Documentacion-Tecnica-Profesional_P3.pdf">Informe técnico</a> &nbsp; · &nbsp; <a href="./scripts/">Archivos de configuración</a></p>

Compara Windows antes y después de conectar FortiClient. Sigue la dirección asignada a través de la política de FortiGate hasta el equipo interno.

![Topología original · Acceso remoto desde Windows con FortiClient](images/01_topologia_gns3.png)

## Cómo leer las evidencias

| Orden | Captura | Origen |
|---|---|---|
| 1 | [Política de acceso](images/04_fortigate_firewall_policies.png) | Imagen 04 |
| 2 | [Antes de conectar](images/07_forticlient_antes_de_conectar.png) | Imagen 07 |
| 3 | [Cliente conectado](images/08_forticlient_conectado.png) | Imagen 08 |
| 4 | [Dirección en Windows](images/10_ipconfig_windows.png) | Imagen 10 |
| 5 | [Ruta a PC-B](images/11_tracert_windows_a_pc_b.png) | Imagen 11 |
| 6 | [Prueba de retorno](images/13_ping_pc_b_a_cliente_vpn.png) | Imagen 13 |

Una dirección asignada solo confirma una parte de la conexión. Revisa la ruta seleccionada en Windows y el regreso desde la LAN privada.

[Todas las capturas](./images/) · [Hoja de comprobación](docs/check.es.md)

Las capturas proceden del laboratorio original. Repite las pruebas únicamente en una red aislada con tus propias direcciones y credenciales.

---

[MIT](LICENSE) · [Traducción](docs/LICENSE.es.md) para las aportaciones originales de Michael Robles. Las dependencias, marcas y obras de terceros conservan sus propias condiciones.

[Consultar el documento original](README.md#original)
