# O que precisa ser feito?

Segue-se, uma lista de objetivos.

 * [Integração com a Timeline do Pebble](http://developer.getpebble.com/guides/timeline/)
   * Provavelmente será necessário escrever nossa própria biblioteca, pois [não parece existir](http://developer.getpebble.com/guides/timeline/timeline-libraries/) uma para java.
 * Criar aplicação de backend para interagir com a API da Timeline, que é *apenas online*.
 * Viabilizar uso do [GCM](https://developers.google.com/cloud-messaging/) para comunicação app <==> backend
 * Definir hosting para o backend
   * [Openshift](https://www.openshift.com/), I'm looking at you.
 * Criar aplicação Android
 * Criar aplicação Pebble