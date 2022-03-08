Welcome to the python-minecraft-clone wiki!


This wiki page Write by CrispyFlowe

If you have problem when you using Mac:
if the size was only 1/4, like this

<img width="1440" alt="Screen Shot 2022-03-06 at 10 00 06 PM" src="https://user-images.githubusercontent.com/99111597/157190547-018c35dc-6d70-4162-91c8-58b7ebd15b60.png">

Then, you can try to change like this:

![def on_resize(self, width, height)](https://user-images.githubusercontent.com/99111597/157190654-bd41230d-8681-4f72-9514-775fecad43ec.jpeg)


                def on_resize(self, width, height):
	
		printf("Resize %d * %d", width, height)

                # before: gl.glViewport(0, 0, width, height)
		gl.glViewport(0, 0, width * 2, height * 2) # multiply width & height by 2

		self.camera.width = width
		self.camera.height = height

It will be normal:

![DISPLAY](https://user-images.githubusercontent.com/99111597/157190808-4a1dea18-e538-4bdf-9d4f-480e283f343b.jpeg)



 - CrispyFlowe


If you still have problem, you can contact me at

 * Youtube - 1: https://www.youtube.com/channel/UCzD7B_hlD90RUaCyHZzBmWg
 * Youtube - 2: https://m.youtube.com/channel/UCMJBARUQArhtbNp7v13n1RQ
 * Github: https://github.com/CrispyFlowe
 * Gmail: (1) cflowe1357@gmail.com | (2) cflowetourist@gmail.com


