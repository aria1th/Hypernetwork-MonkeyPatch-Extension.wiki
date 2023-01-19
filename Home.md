Welcome to the Hypernetwork-MonkeyPatch-Extension wiki!

Here, I will introduce how to 'tune' Hypernetworks with extension.

![image](https://user-images.githubusercontent.com/35677394/213531114-6a854827-e645-4eb4-8650-fd957e53741a.png)

First, in Training tab, you can save template for your hypernetworks.

At default, the .json file will be saved at `stable-diffusion-webui\models\hypernetworks`. 
![image](https://user-images.githubusercontent.com/35677394/213531306-8c5d4dca-1df3-4320-bfbd-67c53bc5c6ca.png)

Second, in Train_gamma tab, you can save file, same way as hypernetwork template.

![image](https://user-images.githubusercontent.com/35677394/213531647-c482a1ae-ebb7-4223-a83f-7e5920dc1cc5.png)


The 'check' means the values will be saved. 'Cross' means values are not saved.

![image](https://user-images.githubusercontent.com/35677394/213531943-b34a3af3-a109-4dd0-aa03-f594b38ba1c7.png)

Train_Tuning tab

Hypernetwork selecting is optional.

Hypernetwork name is required, since hypernetworks will be automatically created from given name.

![image](https://user-images.githubusercontent.com/35677394/213532076-59b21ed7-dd2c-4b42-b344-2fdc1d6a0466.png)

Newly created hypernetworks will have _i_j suffix. 

i is index of current hypernetwork template.

j is index of current training template.


However, you can select hypernetwork and leave it empty. Then it will copy the selected hypernetwork, and train further from there.

Specially, you can specify 'dataset seed'. This fixes Random Number Generator that controls dataset orders.

![image](https://user-images.githubusercontent.com/35677394/213532545-5c18fb66-385b-43fe-8bfc-70610373b909.png)

By this setting, you can compare between settings accurately.



I strongly recommend **tensorboard logging feature**, which makes you able to compare between multiple settings and results.

![image](https://user-images.githubusercontent.com/35677394/213532835-875ed41f-c94e-4ec4-aad7-9367b679a332.png)
![image](https://user-images.githubusercontent.com/35677394/213533534-7826523c-2872-47f0-97a0-67c72b9e6478.png)

