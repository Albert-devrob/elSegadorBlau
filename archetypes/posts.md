+++
date = '{{ .Date }}'
draft = true
title = '{{ replace .File.ContentBaseName "-" " " | title }}'
# 'prosa', 'prosa-poetica' o 'poesia'
genero = 'prosa'
# Opcionales, solo dentro de Prosa: subsección (p. ej. 'Cuentos y relatos') y serie (p. ej. 'Impacto digital')
# subgenero = 'Cuentos y relatos'
# serie = 'Impacto digital'
+++
