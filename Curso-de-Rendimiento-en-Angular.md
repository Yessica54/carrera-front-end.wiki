##¿Qué es un bundle size? Tree shaking y su importancia

* **Bundle size**: cuanto pesa en bytes la aplicacion
* **Lazy loading**: fragmentar la aplicacion para cargarlas de a partes
* **Tree Shaking**: eliminar el codigo que no se utiliza. eliminar codigo que no se utilice tanto con nuestro codigo y las librerias que utilicemos.

## Implementando Webpack Bundle Analyzer

Se debe instalar la siguiente dependencia `npm i webpack-bundle-analyzer --save-dev` luego se debe generar una version de produccion con el comando ng `build --prod --stats-json` se debe verificar que quede el archivo stast-es2015.json se halla generado en la carpeta dist. se ejecuta el comando `npx webpack-bundle-analyzer dist/aplication/stast-es2015.json` para realizar el análisis, la ejecución nos indicara un puerto en donde podemos ver el análisis

##Moment vs date-fns

Con [bundlephobia.com](https://bundlephobia.com/) podemos comparar librerias y utilizar las más convenientes para el peso de nuestro app con lo consiguiente reduciendo el tiempo de carga de la misma.

## Aplicando un Performance Budget desde el Angular CLI

Performance Budget es una herramienta para colocar minimos de costo para nuestras aplicaciones. angular.json permite configurar el peso maximo de nuestros paquetes De igual manera no hace falta normalmente configurarlo ya que angular lo hace por nosotros budgets. Se puede ir al link [perf-budget-calculator](https://perf-budget-calculator.firebaseapp.com/) para visualizar el calculo del los archivos y te indica el tiempo de carga.

## Code splitting a nivel de rutas

**PreLoadAllModules **: es una estrategia de carga el cual consiste en cargar todos los módulos de nuestra aplicación cuando el browser haya terminado de cargar nuestra pantalla inicial

```JS
@NgModule({
  imports: [RouterModule.forRoot(routes, {
    preloadingStrategy: PreloadAllModules
  })],
  exports: [RouterModule]
})

la consecuencia ocurre si nuestra aplicación es grande al tener muchos módulos esta estrategia es ineficiente ya que estamos cargando demasiados datos 

```