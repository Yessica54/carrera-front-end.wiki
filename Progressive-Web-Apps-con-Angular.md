# Progressive Web Apps con Angular

## Que son las PWA
Una Progressive Web App o PWA aúna lo mejor de una página web y de una aplicación nativa, ofreciendo grandes beneficios tanto al usuario como al dueño del sitio web. Su versatilidad y naturaleza progresiva aseguran una experiencia móvil perfecta desde cualquier dispositivo y sistema operativo.

## Algunas metricas
55% de usuarios abandona un sitio si este no carga en 3 segundos
La mayoria de sitios tarad 19 segundos en cargar
Sitios que cargan dentro de los 5segundos aumentan su objetivo

## Apps vs Mobile Web
La mayoría de nuestros usuarios consumen el contenido en mobile, Sin embargo la retención es mayor en Apps

## Características:

* Funciona Offline
* Speed ( Uso de cache)
* Push Notifications
* Web Based
* Deep Links ( Open App Using link) is easy to use in web, already use url/
* Small bundle.
* Easy to release and update.
* Desktop Icon

## Un service worker

Un service worker es una secuencia de comandos que tu navegador ejecuta en segundo plano, separado de una página web, abriéndoles la puerta a funciones que no necesitan una página web ni interacción de usuario.

## Comando agregar pwa 

`ng add @angular/pwa`

## Pruebas con Lighthouse

Es una herramienta de auditoria para pwa 

## Caché de assets

Para los assest caché hay dos forma de instalacion o actualizacion, esto se hace en el archivo de configuración ngsw-config.json
* lazy: a medida que el usuario va necesitando lso assest va cargandolos en cache
* prefetch: Toma todos los archivos assests y lo guarda en cache de una vez.

## Caché de requests

Al igual que los caches de los assets en el archivo de configuración ngsw-config.json, se debe agregar la configuración para para las API, ejemplo de esto:

"dataGroups": [
    {
      "name": "api",
      "urls": ["https://platzi-store.herokuapp.com/**"],
      "cacheConfig": {
        "maxSize": 3, --> numeros de request que guarda
        "maxAge": "5m", --> Timpo de guarda cache
        "strategy": "freshness",--> freshness: si no puede ir a internet lo trae de cache, performance: si esta en cache lo trae
        "timeout": "2s" --> tiempo de espera
      }
    }
  ]

## Enviando actualizaciones

Se utiliza la clase https://angular.io/api/service-worker/SwUpdate ejemplo

```js
  import { SwUpdate } from '@angular/service-worker';

@Component({
  selector: 'app-root',
  template: '<router-outlet></router-outlet>',
  styleUrls: ['./app.component.scss']
})
export class AppComponent implements OnInit {
   constructor(
    private swUpdate: SwUpdate,
  ) {
  }
  
  ngOnInit() {
    this.updatePWA();
  }

  updatePWA() {
    this.swUpdate.available
    .subscribe(value => {
      console.log('update:', value);
      window.location.reload();
    });
  }
}
```



 
