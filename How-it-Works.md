The [KY-040](https://www.handsontec.com/dataspecs/module/Rotary%20Encoder.pdf) rotary encoder has a pretty straight forward design. There are two pins that are right next to each other, A and B followed by a common pin C as shown in this image. 

![Screenshot 2024-04-11 133001](https://github.com/runaroundsam/Tachometer-Rotary-Sensor/assets/14362851/163a1096-858e-410c-a7a6-583e34c3dceb)

As the disk rotates clockwise, pin A and C are connected which generates the blue waveform as seen above. As it rotates further, pin A is disconnected at the same time pin B is connected to pin C. This creates the waveforms above where the blue line and the green line are out of phase. This predictable pattern is used to dictate which direction and how many times the encoder has turned. 