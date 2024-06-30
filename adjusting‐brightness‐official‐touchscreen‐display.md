{
    "title": "Cómo podemos regular el ajuste del brillo de la pantalla táctil oficial de la Raspberry Pi?",
    "slug": "adjusting-brightness-official-touchscreen-display",
    "image": "https://i.imgur.com/UTvTy26.jpg",
    "postDate": 1489311840343,
    "lastUpdate": 1692879871198,
    "tags": [
        "raspberry-pi"
    ],
    "published": true,
    "description": "Ajuste del brillo de la pantalla táctil oficial de Raspberry Pi desde la terminal",
    "authors": [
        "568ad9e942c2199d3f3253a6"
    ],
    "content": "\nEl controlador de la pantalla proporciona una interfaz a través de / sys /. \n\nPara activar la pantalla puede utilizar el comando:\n\n    echo 0 > /sys/class/backlight/rpi_backlight/bl_power\n\nY para apagarlo:\n\n    echo 1 > /sys/class/backlight/rpi_backlight/bl_power\n    \nEl brillo se puede ajustar usando:\n\n    echo n > /sys/class/backlight/rpi_backlight/brightness\n    \nDonde n es un valor entre 0 y 255.\n\n"
}