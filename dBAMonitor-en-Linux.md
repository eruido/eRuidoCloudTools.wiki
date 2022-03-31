
Me funcionó dbamonitor en linux usando wine y el micrófono interno de mi laptop. No tengo mic usb para probar pero no creo que sea muy distinto. Te dejo los detalles a continuación

Yo uso archlinux como distribución y sólo necesité instalar el paquete wine-staging (una versión parchada de wine) y lib32-alsa-lib. Luego levanté la configuración de wine con el comando winecfg y en la pestaña de audio opción input seleccioné mi micrófono. Finalmente levanté tu aplicación con wine dbamonitor_r93.exe y a estaba registrando sin mayor configuración