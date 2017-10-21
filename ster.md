Dodanie plików nagłówkowych jądra na:
`apt install linux-headers ` lub 
`apt-get install raspberrypi-kernel-headers `

Kompilacja overlaya do device-tree: https://www.raspberrypi.org/documentation/configuration/device-tree.md

Dodawanie do device-tree skompilowanego pliku .dtbo: 
pod sciezka `/boot/overlays/`, wiecej na stronie: https://www.raspberrypi.org/forums/viewtopic.php?f=29&t=99401

Na koniec dodajemy `dtoverlay=nazwaoverlaya` do pliku /boot/config.txt

Skompilowane moduły jądra znajdują się w ścieżce `/lib/modules/4.9.41-v7+/kernel/drivers/`

