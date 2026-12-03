+++
title = 'Vídeos'

# Orden de las categorías en la página. Los nombres deben coincidir exactamente
# con el campo `categoria` de cada vídeo. Las que no estén en esta lista salen
# después, por orden alfabético.
orden_categorias = ['Somos un animal político', 'Lo societal', 'Eje individuo-grupo', 'Reflexiones recurrentes', 'Entrevistas']

# Los vídeos no tienen página propia: cada miniatura lleva directamente a YouTube.
[cascade.build]
  render = 'never'
  list = 'local'

[cascade.target]
  kind = 'page'
+++
