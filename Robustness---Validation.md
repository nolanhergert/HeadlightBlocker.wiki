![image](https://github.com/user-attachments/assets/2ef0679b-250d-4023-802f-fdae3795de3d)

Point light sources from camera should roughly line up with what is perceived on LEDs, and vice versa. If they are consistently inconsistent (EMI or camera broken or something), then show an error on LCD somehow.


The timing of sending information to the lcd controller is *very* important in one particular situation...when in "sunglasses" mode. Which seems fairly likely actually. It might be worth delaying camera until after LCD update, interesting...