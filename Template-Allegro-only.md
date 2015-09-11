# Mapa:
1. Source
  1. main.cpp
  2. incia.cpp
2. Headers
  1. inicia.h


# Crear una imagen con Allegro:

`img` my_img= `create_bitmap(ancho , largo);`

# Cargar una imagen con Allegro

`img` my_img= `load_bitmap(dir , NULL);`

# texto sobre una imagen:

`textout_centre_ex(my_img, font,text,ancho_text,largo_text,color_text,color_background);`

# Mostrar imagen

`blit(my_img,screen,a,b,pos_x,pos_y,ancho,largo);`
> a y b es la rotación de la imagen, dejar en 0, 0