Si está intentando utilizar GUN con la herramienta de compilación [vite](https://vitejs.dev/), puede obtener un par de errores. Una es que vite preempaqueta las dependencias, por lo que no puede importar algo desde dentro de ellas. Eso es exactamente lo que hacemos cuando `importamos SEA desde 'gun / sea'` y todos los` gun / lib`s también. Por lo tanto, debe agregar una lista de dependencias optimizadas incluidas a `vite.config.js` para que vite sepa que necesitará sus partes internas.

En segundo lugar, el problema con vite, que incluye el polyfill de nodo de 'codificación de texto' que se requiere en `SEA.js` y no es necesario en los navegadores modernos. Incrementa innecesariamente el tamaño del archivo de su paquete +700kB. No queremos eso. Entonces, el primer paso es excluir el paquete de la compilación. Esto funciona, pero encontrará un error de importación incorrecta. Así que aquí viene la solución señalada por el propio Evan You. Simplemente creamos un complemento personalizado, que elimina correctamente la extensión innecesaria.

Con la ayuda de @jojobyte en el canal Gun Discord, descubrimos una función bastante universal para hacer el trabajo. Así que aquí está el `vite.config.js` final que hace que Gun funcione bien con vite:

```js
const moduleExclude = match => {
  const m = id => id.indexOf(match) > -1
  return {
    name: `exclude-${match}`,
    resolveId(id) {
      if (m(id)) return id
    },
    load(id) {
      if (m(id)) return `export default {}`
    },
  }
}

export default {
  optimizeDeps: {
    include: [
      'gun',
      'gun/gun',
      'gun/sea',
      'gun/sea.js',
      'gun/lib/then',
      'gun/lib/webrtc',
      'gun/lib/radix',
      'gun/lib/radisk',
      'gun/lib/store',
      'gun/lib/rindexed',
    ],
  },
  plugins: [
    moduleExclude('text-encoding'),
  ],
}
```