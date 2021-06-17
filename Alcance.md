# Alcance
Este proyecto es un servidor de gestión de archivos para la [API Express Jobs ](https://github.com/YazLuna/APIExpressJobs).

En la API se seguirá una construcción basada en casos de uso por actores, algunos de estos CU necesitan una funcionalidad para subir algún tipo de archivo (foto, video) los cuales son los siguientes:


# Casos de uso que utilizarán el servidor de archivos (ServerExpressJobs)
**Administrador**
* [CU-A-1 Consultar cuentas](https://drive.google.com/file/d/18h5onbjpN_fdoyHbrlCGyg0ipbO9Dqu6/view?usp=sharing)
* [CU-A-2 Bloquear cuenta](https://drive.google.com/file/d/1zUL0OyCDybe3tcPx4n9lM6V8KT1LndKl/view?usp=sharing)
* [CU-A-3 Desbloquear cuenta](https://drive.google.com/file/d/1pzZku7cCrMpj4W5dib88ixV1PuNYRwLb/view?usp=sharing)
* [CU-A-4 Consultar servicios](https://drive.google.com/file/d/126U6MJkoxt53R3qyXZAxIrEQ1smohOHe/view?usp=sharing)
* [CU-A-5 Bloquear servicio](https://drive.google.com/file/d/1BeOLizJqpJMgAmIVv4UKMg_ekO0PirtM/view?usp=sharing)
* [CU-A-6 Desbloquear servicio](https://drive.google.com/file/d/1qEFbjicaD7Iv3hJkMXxuEsgyecM1gvvG/view?usp=sharing)
* [CU-A-7 Consultar reportes](https://drive.google.com/file/d/1jQRXJpp7J9OMxG1aLXM_u3CRffZzxdKi/view?usp=sharing)

**Cliente**
* [CU-C-1 Solicitar Servicio](https://drive.google.com/file/d/1tSAky5_n_w3ScBl4EEcJZIec9v0kHfDf/view?usp=sharing)
* [CU-C-2 Consultar Solicitudes](https://drive.google.com/file/d/1EFtW6QzoE0h_XVDa6jQ1kzlpd7-uRZ3c/view?usp=sharing)
* [CU-C-3 Cancelar Solicitud de servicio](https://drive.google.com/file/d/1YtCkjDH11FpDWrIJ7XTFecNVALLJY7Ic/view?usp=sharing)
* [CU-C-4 Reportar servicio](https://drive.google.com/file/d/1ibjatjc3WXhO39ODqKZvPcV9x_2vzm7X/view?usp=sharing)
* [CU-C-5 Calificar trabajador](https://drive.google.com/file/d/15O8_piZs1fljHNJHqPmr0KW4HLqSibx7/view?usp=sharing)
* [CU-C-6 Activar cuenta de trabajador](https://drive.google.com/file/d/1pdYfFxyyuRbTQQJE2CsgvvbB_5rI7pdT/view?usp=sharing)

**Trabajador**
* [CU-T-1 Consultar servicio ofrecidos](https://drive.google.com/file/d/1xlJ0QTNg0wAIDAjEVhFCqiRJn6Usg_7g/view?usp=sharing)
* [CU-T-2 Editar datos del servicio](https://drive.google.com/file/d/1uegveDXCfvodMfH-gm3waPUfs92J96lq/view?usp=sharing)
* [CU-T-3 Eliminar Servicio](https://drive.google.com/file/d/1lOWfKK3NyEvXDyKsPnPEsfyyhBamV-Lj/view?usp=sharing)
* [CU-T-4 Registrar servicio ](https://drive.google.com/file/d/19uGkQo7ZB7Jh6RkV9O8aYjMiY-CiEd61/view?usp=sharing)
* [CU-T-5 Cancelar solicitud recibida](https://drive.google.com/file/d/1Nkyn5dQjNV0MCab6UDSqK6mAzeEFgoKY/view?usp=sharing)
* [CU-T-6 Calificar cliente](https://drive.google.com/file/d/12ms5fb-HeX6MENoiqv6CZ6c5KKFne1lO/view?usp=sharing)
* [CU-T-7 Aceptar solicitud de servicio](https://drive.google.com/file/d/1xUP8DzjzOctZLMj1QZ6Hb1U4UpXHSocD/view?usp=sharing)
* [CU-T-8 Consultar solicitudes](https://drive.google.com/file/d/1KhkV7rRP4n6qyHLbhcY4tBVY75AYbp2n/view?usp=sharing)
* [CU-T-9 Administrar galería](https://drive.google.com/file/d/19_USRJUW3KjZlLc4JvZpi_HB1TVgDNjd/view?usp=sharing)
* [CU-T-10 Generar reporte de servicios](https://drive.google.com/file/d/1KLefDg0VaHRt5epOcq_enpl1yVKklgsx/view?usp=sharing)

**Miembro ATE**
* [CU-M-1 Crear cuenta](https://drive.google.com/file/d/1epnhODnhgIhouyaOccX8pd2iIV5hqU2s/view?usp=sharing)
* [CU-M-2 Editar Cuenta](https://drive.google.com/file/d/1UBwDL5bBFMqSmZwvdXokZjrjTHeRd3jT/view?usp=sharing)
* [CU-M-3 Eliminar cuenta](https://drive.google.com/file/d/1auof9dq0RlBREPPbf_C372VJ3pQBI4b4/view?usp=sharing)
* [CU-M-4 Enviar mensaje](https://drive.google.com/file/d/1GFZNRpFBte2zsQcTC8LhNU6hc-_3deNY/view?usp=sharing)
* [CU-M-5: Recuperar cuenta](https://drive.google.com/file/d/1PDvDkCvR0HNaF18N47Czdlg5ujwAbbdS/view?usp=sharing)
* [CU-M-6: Cambiar contraseña](https://drive.google.com/file/d/1U_S-3x_OpwgUx84qUogZ-GBY3ck5M7J-/view?usp=sharing)
* [CU-M-7 Consultar comentarios](https://drive.google.com/file/d/1bDVVpMNgEyFPalB5mHiwfGPCRTudtDTV/view?usp=sharing)

# Funcionalidades del servidor de archivos (ServerExpressJobs)
* Añadir un archivo
* Eliminar un archivo
* Obtener un archivo 
* Obtener lista de archivos asociados a un servicio
