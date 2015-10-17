# O que precisa ser feito?

Segue-se, uma lista de objetivos.

 * [Integração com a Timeline do Pebble](http://developer.getpebble.com/guides/timeline/)
   * Provavelmente será necessário escrever nossa própria biblioteca, pois [não parece existir](http://developer.getpebble.com/guides/timeline/timeline-libraries/) uma para java.
 * Criar aplicação de backend para interagir com a API da Timeline, que é *apenas online*.
 * Viabilizar uso do [GCM](https://developers.google.com/cloud-messaging/) para comunicação *app* <=> *backend*
   * Utilizar o serviço [GCM Cloud Connection Server](https://developers.google.com/cloud-messaging/ccs), **CCS**, pois é o único que permite comunicação assíncrona, no sentido *app* => *backend*. (O serviço alternativo, [GCM HTTP connection server](https://developers.google.com/cloud-messaging/http), apenas permite comunicação assíncrona no sentido *app* <= *backend*)
   * Material interessante sobre a implementação de aplicações que interagem com o GCM: http://www.grokkingandroid.com/upstream_messages_with_google_cloud_messaging/
 * Definir hosting para o backend
   * [Openshift](https://www.openshift.com/), I'm looking at you.
 * Criar aplicação Android
 * Criar aplicação Pebble