Welcome to the Spinning-Cube wiki!
The Spinning Cube project is a CLI project created in C++

The spinning cube uses maths and basic Command line and computer graphics knowledge to code a 6 faces spinning cube right in the terminal.


- Grid : The workspace is the grid in this project
- zBuffer : Buffer is an array which contains the coordinates of the grid. It is basically a 1D representation of a 2D grid. The z buffer keeps track of the depth.
- Characterbuffer : It contains the characters which will be displayed.
The buffer and character buffer work along the Z coordinates to overlap and show the character which is closest to the observer.
- A , B , C are the angles
- x , y , z are the coordinates
- xp , yp are the calculated positions of the characters which will be used as final display position of the cube

The code uses rotating matrix linear algebra to calculate the x , y , z positions of the points in the linear space as the cube rotates through angles.

std::memset is used to clear buffer memory and set it to a single value very efficiently.
usleep is used to create a delay in the code execution.

The result is a beautifully spinning cube on the terminal screen.
<img width="658" alt="cube" src="https://github.com/user-attachments/assets/9887076e-6beb-4e6e-a7ad-49d73ec7846a">

