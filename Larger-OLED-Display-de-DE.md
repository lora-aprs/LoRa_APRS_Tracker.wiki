# Wie kann man ein größeres OLED-Display anschließen?
Erstellt von Manuel Lausmann, DO3MLA

Öfters kam die Frage auf ob man am Lora APRS Igate und dem Lora APRS Tracker ein größeres OLED 
Display anschließen kann. Diese Frage kann man eindeutig mit JA beantworten. Wichtig ist es beim 
Kauf, auf die Auflösung von 128x64 zu achten. Ein kleinerer Umbau ist auch nötig. Display um 
konfigurieren auf I2C Mode. Auslieferungszustand ist SPI BUS (Siehe Bilder)

![image](https://user-images.githubusercontent.com/3480859/187098108-e53b2049-4e14-4495-ab3a-7374b89298cf.png)

Foto Manuel Lausmann, DO3MLA

![image](https://user-images.githubusercontent.com/3480859/187098155-cb0237da-2d38-4b7e-a69f-a4961d54740d.png)

Foto Manuel Lausmann, DO3MLA

![image](https://user-images.githubusercontent.com/3480859/187098185-0cd2bcce-1c36-449c-9599-80d7dda3f118.png)

Foto Manuel Lausmann, DO3MLA

![image](https://user-images.githubusercontent.com/3480859/187098213-8d2e1db0-c2d7-47f9-9ba6-302cfbdcbff0.png)

Foto Manuel Lausmann, DO3MLA

Lötbrücke auf R5 und R3
R4 entfernt

Hier ein Beispiel von einem funktionierenden 2.42 OLED. Allerdings sind diese OLEDs bei Amazon sehr 
teuer, deshalb sollte man auf einen der vielen Chinahändler ausweichen. Wo man für dasselbe Geld 
meist zwei bekommt. Deshalb dient dieser Link nur als Beispiel!

![image](https://user-images.githubusercontent.com/3480859/187122349-5df39b34-2037-4c76-9079-483cda087103.png)

Foto Manuel Lausmann, DO3MLA und TTGO Produktliteratur

![image](https://user-images.githubusercontent.com/3480859/187122425-c8314c19-64d9-4d17-92dd-51d743267d0e.png)

Foto Klaus-Heinz Hirshelmann, DJ700


Dieses Anschlussschema funktioniert sowohl bei TTGO Lora 32 V2, (Heltec beachte GPIO 4, 15)
und auch beim TTGO T Beam V1

![image](https://user-images.githubusercontent.com/3480859/187122555-97d70228-fb06-42f7-9644-f25266503dcc.png)

Foto TTGO Produktliteratur





