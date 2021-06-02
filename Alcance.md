# Alcance
Este proyecto es un servidor de gestión de archivos para la [API Express Jobs ](https://github.com/YazLuna/APIExpressJobs).

En la API se seguirá una construcción basada en casos de uso por actores, algunos de estos CU necesitan una funcionalidad para subir algún tipo de archivo (foto, video) los cuales son los siguientes:


# Casos de uso que utilizarán el servidor de archivos (ServerExpressJobs)
**MIEMBRO ATE**
* [CU-M-1 Crear cuenta](https://drive.google.com/file/d/1epnhODnhgIhouyaOccX8pd2iIV5hqU2s/view?usp=sharing)
* [CU-M-2 Editar Cuenta](https://drive.google.com/file/d/1ZUlmtX19dRbs9kjRD5zBNh1KipwKNToP/view?usp=sharing)
* [CU-M-3 Eliminar cuenta](https://drive.google.com/file/d/1auof9dq0RlBREPPbf_C372VJ3pQBI4b4/view?usp=sharing)
* [CU-M-4 Enviar mensaje](https://drive.google.com/file/d/1GFZNRpFBte2zsQcTC8LhNU6hc-_3deNY/view?usp=sharing)

**ADMINISTRADOR**
* CU-A-1 Consultar cuentas
* [CU-A-4 Consultar servicios](https://drive.google.com/file/d/126U6MJkoxt53R3qyXZAxIrEQ1smohOHe/view?usp=sharing)

**CLIENTE**
* [CU-C-1 Solicitar Servicio](https://drive.google.com/file/d/1tSAky5_n_w3ScBl4EEcJZIec9v0kHfDf/view?usp=sharing)
* [CU-C-2 Consultar Solicitudes](https://drive.google.com/file/d/1EFtW6QzoE0h_XVDa6jQ1kzlpd7-uRZ3c/view?usp=sharing)
* [CU-C-3 Cancelar Solicitud de servicio](https://drive.google.com/file/d/1YtCkjDH11FpDWrIJ7XTFecNVALLJY7Ic/view?usp=sharing)
* [CU-C-4 Reportar servicio](https://drive.google.com/file/d/1ibjatjc3WXhO39ODqKZvPcV9x_2vzm7X/view?usp=sharing)
* [CU-C-5 Calificar trabajador](https://drive.google.com/file/d/15O8_piZs1fljHNJHqPmr0KW4HLqSibx7/view?usp=sharing)


**TRABAJADOR**
* [CU-T-1 Consultar servicio ofrecido](https://drive.google.com/file/d/1xlJ0QTNg0wAIDAjEVhFCqiRJn6Usg_7g/view?usp=sharing)
* [CU-T-2 Editar los datos del servicio](https://drive.google.com/file/d/1uegveDXCfvodMfH-gm3waPUfs92J96lq/view?usp=sharing)
* [CU-T-3 Eliminar Servicio](https://drive.google.com/file/d/1lOWfKK3NyEvXDyKsPnPEsfyyhBamV-Lj/view?usp=sharing)
* [CU-T-4 Registrar servicio ](https://drive.google.com/file/d/19uGkQo7ZB7Jh6RkV9O8aYjMiY-CiEd61/view?usp=sharing)
* [CU-T-5 Cancelar pedido de servicio](https://drive.google.com/file/d/1oogf6W8uz_rLr9G8oaUPNw5jThlF3SO9/view?usp=sharing)
* [CU-T-6 Calificar cliente](https://drive.google.com/file/d/12ms5fb-HeX6MENoiqv6CZ6c5KKFne1lO/view?usp=sharing)
* [CU-T-7 Aceptar solicitud de servicio](https://drive.google.com/file/d/1xUP8DzjzOctZLMj1QZ6Hb1U4UpXHSocD/view?usp=sharing)
* [CU-T-8 Consultar solicitudes](https://drive.google.com/file/d/1KhkV7rRP4n6qyHLbhcY4tBVY75AYbp2n/view?usp=sharing)
* CU-T-9 Administrar galería

# Funcionalidades del servidor de archivos (ServerExpressJobs)
* Añadir un archivo
* Eliminar un archivo
* Obtener un archivo 
* Obtener lista de archivos asociados a un servicio
