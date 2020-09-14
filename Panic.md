Por favor mira [this GitHub repo](https://github.com/gundb/panic-server) para documentación general.

## Guía de inicio rápido de la prueba PANIC

### Configuración inicial

Clone Gun, instale dependencias y enlace globalmente:

```bash
cd <gun root>
npm install
npm link
```

### Configuración de adición

Cada vez que cambian los paquetes de nodos, debe ejecutar lo siguiente:

```bash
cd node_modules/panic-client
npm link gun
```

### Ejecución de una prueba de pánico

Por ejemplo, si desea ejecutar la prueba `load.js`:

```bash
cd <gun root>
npm run test test/panic/load.js
```

If:

- Tu ves `Server error: Cannot find module 'gun'`; or
- La prueba `1) GUN has spawned!` fails (indicado por color rojo);

luego vuelva a la configuración.

Siéntete libre de saltar a http://chat.gun.eco si te quedas atascado.