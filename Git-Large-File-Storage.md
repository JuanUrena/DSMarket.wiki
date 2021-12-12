#  Large File Storage

Para poder almacenar en git los csv sin problema utilizamos la extensión de fit LFS, unicmanete hay que instalar esta desde aquí: 
https://git-lfs.github.com/

Y para modificar los csv ya creados no hay que hacer nada más.

En el caso de que se quiera crear uno nuevo hay que añadirlo de una forma un poco especial la primera vez, podeis seguir esta guía:
https://dev.to/mishmanners/how-to-use-git-lfs-to-store-big-files-on-github-2b2e

Pero en resument es:
* git lfs track "_RUTA/ARCHIVO_"
* git add .gitattributes
* git add . (Esto prepara todo para subir, si solo quereis algo concreto añadir solo eso)
* git commit -m "XXXXXXXXXXXX"
* git push



