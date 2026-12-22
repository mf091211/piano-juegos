# Piano: detector y juegos

Juego para aprender piano (o guitarra) en el navegador: las notas caen sobre un teclado y las tocás en tu instrumento. Detecta las notas por micrófono o por cable USB (MIDI). Tiene modo dúo para tocar con un amigo por internet.

Abrilo en Chrome o Edge: https://mf091211.github.io/piano-juegos/

## Créditos

Las obras marcadas «Completa» vienen de partituras de [Mutopia Project](https://www.mutopiaproject.org), simplificadas a una nota por mano. La mayoría son de dominio público. Las que la página marca «CC BY-SA» (por ejemplo la Sonata facile de Mozart, el Danubio azul, el Preludio en do sostenido menor de Rachmaninoff, Claro de luna de Beethoven y nocturnos de Chopin) están bajo licencia [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/); su versión simplificada se comparte bajo la misma licencia.

El modo dúo usa [PeerJS](https://peerjs.com) (MIT) para conectar los dos navegadores y [Trystero](https://github.com/dmotz/trystero) (MIT) para la lista de salas públicas.

La importación de audio usa [Basic Pitch](https://github.com/spotify/basic-pitch-ts) de Spotify (Apache-2.0) y TensorFlow.js (Apache-2.0). El audio se procesa en el navegador y no se sube a ningún lado.
