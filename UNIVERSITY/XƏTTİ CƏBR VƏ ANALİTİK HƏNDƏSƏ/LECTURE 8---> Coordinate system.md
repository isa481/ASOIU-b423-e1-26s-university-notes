# [[Xətti cəbr və Analitik həndəsə (roadmap)|BACK]] 
#linear_algebra 

The rectangular coordinate system consist two real number lines that intersect at the right angle. The horizontal number line is called **x-axis** , the vertical number line is called              **y-axis**.These 2 number lines are defined a flat surface, that is called a plane and each point in this planes is an ordered pair of real numbers (x,y).The first number is called ==🔵**x-coordinate**== the second number is called ==🔵**y-coordinate**==.

These two axes are intersected at the ==🔵**origin**== 

This coordinate system is called **==🔵Cartersian coordinate system==** named after French mathematician Rene De-Cartes

These two axes break the plane into four regions,that is called quadrants
![[LECTURE 8---_ Coordinate system 2026-11-13 19.22.34.excalidraw]]]
## Paragraph 9.2 Some simple concerning Cartesian Coordinates

1. **Distance between two points**
$$
A=(x_{1};y_{1}) \quad B=(x_{2};y_{2}) \\\\
d = \sqrt{(x_{2}-x_{1})^2-(y_{2}-y_{1})^2}
$$
2. **Division the line segment by the given ratio**
The point   $C(x;y)$   that divided the the line segment with the endpoints $A(x_{1};y_{1})$   $B(x_{2};y_{2})$ with  the ratio $\lambda$ can be found by formula  :
$$
x=\frac{x_{1}+\lambda x_{2}}{1+\lambda} \quad \quad \quad y=\frac{y_{1}+\lambda y_{2}}{1+\lambda }
$$
In the case when $\lambda=1$ we find  midpoint of the line segment :
$$
x=\frac{x_{1}+ x_{2}}{2} \quad \quad \quad y=\frac{y_{1}+ y_{2}}{2}
$$
![[LECTURE 8---_ Coordinate system 2026-11-13 19.49.16.excalidraw]]
3. **The area of triangle is fond with verticles:**
$$
A(x_{1};y_{1})\quad\quad B(x_{2}y_{2})\quad\quad C(x_{3};y_{3})\\\\
S=\begin{bmatrix}\frac{1}{2}\Delta\end{bmatrix}=\frac12 *\begin{bmatrix} x_{1} & y_{1} & 1\\ x_{2} & y_{2} & 1 \\ x_{3} & y_{3} & 1 \end{bmatrix}
$$


**==🔴TASK 1.  Find the coordinates of the point C(x;y), that divided the line segment AB, with the ratio $\lambda=3$  with the endpoints A(2;-3)  B(4;-5)==**

**==🔵SOLUTION:==**
$$
x=\frac{x_{1}+\lambda x_{2}}{1+\lambda}=\frac{2+(-9)}{4}=3,5\\\\
y=\frac{y_{1}+\lambda y_{1}}{1+\lambda}=\frac{4+(-15)}{4}=5,5

$$

**==🔴TASK 2. Find area of triangle with the verticles A(1;3),B(2;-4),C(7,-6)==**

**==🔵SOLUTION:==**
$$
S=\frac12\Delta=\frac12\begin{bmatrix} 1 & 3 & 1 \\ 2 &-4 &1 \\ 7 &-6 &1 \end{bmatrix}=\frac12*33=16,5 
$$
## Paragraph 9.3 Polar Coordinates
The another two dimensional coordinate system is Polar coordinate system.
in polar Coordinate system this coordinates are defined by distance from the origin                 $\rho$(radius) and angle between the this radius and x-axis 
![[LECTURE 8---_ Coordinate system 2026-11-14 16.22.44.excalidraw]]
**Conversion Formulas**
1. From Cartesian coordinant to Polar coordinant :
$(x;y)--->(\rho;\phi)$ 
$\phi =arctan\frac xy$     $\rho=\sqrt{x^{2}+y^{2}}$ 
2. From Polar Coordinates to Cartiesian Coordinates
$$
x=\rho cos\phi\\
y=\rho sin\phi
$$
**==🔴TASK 1.  Find Polar coordinates of the point $M(\sqrt{2};\sqrt{2})$ that given in cartesian coordinates==**

**==🔵SOLUTION:==**
$$
(x;y)--->(\rho:\phi)\\ \rho=\sqrt{x^2+y^2}=\sqrt{{(\sqrt{2})^2+(\sqrt{2})^2}}=2\\ \phi=arctan \frac{\sqrt{2}}{\sqrt{2}}=arctan(1)=\frac{\pi}{4}\\\\
Answer :(2;\frac{\pi}{4})
$$

**==🔴TASK 2. Find cartesian coordinates $N(2;\frac{\pi}{3})$,that given in polat coordinates==**

**==🔵SOLUTION:==** 
$$
(\rho;\phi)--->(x;y)\\x=\rho cos \phi=2cos\frac{\pi}{3}=2*\frac{1}{2}=1\\y=\rho sin\phi=2sin\frac\pi 3=2*\frac{\sqrt{3}}2==\sqrt3
$$
## Paragraph 9.4 Three dimensional Coordiate system
Three dimensional Coordinate system consist three axes:
- x-axis --> abscissa
- y-axis --> ordinate
- z-axis --> applicate 


1. The distance between two points in the space can be found as:
$$
d=\sqrt{(x_{1}-x_{2})^2+(y_{1}-y_{2})^2-(z_{1}-z_{2})^2} \\
endpoints----->A(x_{1},y_{1},z_{1}) \quad \quad B(x_{2},y_{2},z_{2})
$$
2. The coordinate of the point M(x,y) that is divided the line segment AB with endpoints $A(x_{1},y_{1},z_{1})$ and $B(x_{2},y_{2},z_{2})$ with the ratio $\lambda$ can be found as:
$$
x=\frac{x_{1}+\lambda x_{2}}{1+\lambda} \quad\quad y=\frac{y_{1}+\lambda y_{2}}{1+\lambda} \quad\quad z=\frac{z_{1}+\lambda z_{2}}{1+\lambda}
$$

3. Midpoint of the segment AB:
$$
x=\frac{x_{1}+x_{2}}{2} \quad \quad y=\frac{y_1+y_2}{2} \quad \quad z=\frac{z_1+z_2}{2}
$$

**==🔴TASK 1. Find coordinate if the point M that is divided the line segment $M_{1}, M_{2}$ with ratio $\lambda=5$  ==**
$M_{1}=(2,-2,5)\quad M_{2}=(3,1,-7)$ 

**==🔵SOLUTION:==**
$$
x=\frac{x_{1}+\lambda x_{2}}{1+\lambda}=\frac{2+5*3}{1+5}=\frac{15}6\\\\
y=\frac{y_{1}+\lambda y_{2}}{1+\lambda}=\frac{(-2)+5}{1+5}=\frac36=\frac12\\\\
z=\frac{5+(-35)}{1+5}=\frac{-30}{6}=-5

$$
