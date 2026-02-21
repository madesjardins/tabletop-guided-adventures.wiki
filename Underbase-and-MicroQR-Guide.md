# Underbase

I call "underbase" the small object that holds the MicroQR code on which a model base rests. It's available as an STL in the Tabletop Guided Adventures 3D printing
[shared Google drive](https://drive.google.com/drive/folders/1OIyhHzjjEru6TukzZ65LxJW7D0phgC5u?usp=drive_link) folder. It's a v001, so don't expect too much. I have yet to find a better design, but for now it seems to work.

![image](https://github.com/user-attachments/assets/c855f759-b93b-456b-9087-a8ca0414e014)

No underbase larger than small base has been done at this point but should be coming soon.

# MicroQR

Thanks to MicroQR codes, TTGA is able to follow models on the table. It only requires you to lift your model and show the underbase a fraction of a second after movement and it's scanned. Before using MicroQR, I trained a base recognition neural network. I worked a lot to label many images and it seemed like a promising thing, but I needed to label even more images and for me it was just too boring, so I tried to find another solution. Since each MicroQR can be linked to anything in the game, it's even better.

![image](https://github.com/user-attachments/assets/50614b6d-938b-48c0-98f9-4f4232ec501c)

In the MicroQR folder of the [shared Google drive](https://drive.google.com/drive/folders/1RRx01X8FfsTRncwqOt6RuemLktIigNlU?usp=drive_link), you'll find pages to print with a ranges, ex: MicroQr_Int_s16_Page_0000_0069.png. You need to download this folder and put it in the "tabletop-guided-radventures/images" folder on your computer. This is how I thought of using the different ranges:
- 0000-0999: Small bases
- 1000-1999: Medium bases 
- 2000-2999: Large bases
- 3000-3999: Extra large bases
- 4000-4999: Huge bases
- 5000-9999: Special items

If you need to generate more codes, there's a python script in the scripts folder, here's how to use it in a command prompt.
If you want to produce a page of MicroQR with values ranging from 0 to 69 encircled by a thin gray line:<br>
`python scripts\generate_micro_qr_code.py 0 --small_base`<br>
If you want to produce a page of MicroQR with values ranging from 1000 to 1069 without the circles:<br>
`python scripts\generate_micro_qr_code.py 1000`<br>