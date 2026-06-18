# Instalación y Configuración de MySQL

## Información del Estudiante

- **Nombre completo:** Jhosep Filip Sanabria Rolón
- **Sistema Operativo:** Windows

## Proceso de Instalación

1. **Descarga:** Descargué el MySQL Installer para Windows (la versión completa, offline) desde la página oficial de MySQL.
2. **Configuración de usuario/contraseña:** En el paso de "Accounts and Roles" del instalador configuré la contraseña del usuario `root`.
3. **Finalización:** Terminé la instalación con el tipo de instalación "Full", que incluye MySQL Server y MySQL Workbench. Después abrí Workbench y verifiqué que la conexión "Local Instance" quedara funcionando.

## Galería de Evidencias

## Captura 1: Instalador

## ![1-instalador.jpg](C:\Users\Pc\Desktop\mysql-tarea\img\1-instalador.jpg.jpg)

### Captura 2: Configuración de la contraseña root![2-password.jpg](C:\Users\Pc\Desktop\mysql-tarea\img\2-password.jpg.jpeg)
### Captura 3: Conectando en Workbench
![3-conexion.png](C:\Users\Pc\Desktop\mysql-tarea\img\3-conexion.png.png)

### Captura 4: Workbench con la conexión abierta
![4-workbench.png](C:\Users\Pc\Desktop\mysql-tarea\img\4-workbench.png.png)

## Validación del Entorno

Para comprobar que la instalación quedó bien, abrí una pestaña Query en Workbench y ejecuté esta consulta:

```sql
-- Consulta de validación de entorno
SELECT VERSION() AS 'Versión de MySQL', 
       CURRENT_USER() AS 'Usuario Actual', 
       NOW() AS 'Fecha y Hora del Servidor';
```

### Captura 5: Resultado de la validación
![4-workbench.png](C:\Users\Pc\Desktop\mysql-tarea\img\4-workbench.png.png)

La consulta devolvió la versión de MySQL, el usuario conectado (`root@localhost`) y la fecha/hora del servidor, lo que confirma que la instalación y la conexión funcionan correctamente.
