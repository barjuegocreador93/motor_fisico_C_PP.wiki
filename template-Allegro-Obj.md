# Mapa:
1. Source
  1. main.cpp
  2. incia.cpp
2. Headers
  1. inicia.h
  2. AllegrObj.h


# Crear un conjunto de imagnes con allegro:

`setBitmap`my_imgs;

my_imgs`.create_new_bitmap(ancho , largo, color);`

> Crea en una lista varias imágenes y ten el control sobre ellas 

# Cargar una imagen con Allegro

my_imgs`.mount_bitmap(dir1);`

my_imgs`.mount_bitmap(dir2);`

my_imgs`.mount_bitmap(dir3);`

> monta imagenes que tengas ya creadas de tu PC

# texto sobre una imagen:

my_imgs`.text_over(int iImg,string text,int ancho_text, int largo_text,int64_t color_text, int64_t color_background);`

# Mostrar imagen

my_imgs`.print(int iImg,int a ,int b,double pos_x,double pos_y,int ancho,int largo)`
> a y b es la rotación de la imagen, dejar en 0, 0