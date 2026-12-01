# [[Xətti cəbr və Analitik həndəsə (roadmap)|BACK]]
#linear_algebra 

## Paragraph 9.1 Vectors
The directed line segment drawn from the point P (**called its initial point**) to the point Q(**called terminal point**) where P and Q are distinct points. Vectors are denoted by $\overrightarrow{PQ}$ or $\overrightarrow{\delta}$ .
![[Lecture 10 ---> Vectors 2026-11-22 16.03.41.excalidraw]]
The magnitude of the vector is a length of this vector.Zero vector just a point and denoted by $\overrightarrow{0}$Magnitude of zero vector is zero.Two vectors are equal if **they have same magnitude and same direcion**.

## Paragraph 9.2 Vector arithmetic
The scalar is a quantity and equal to any real number.
1) For the number $\delta$ and non-zero vector $\overrightarrow{v}$ the scalar multiplication is a vector $\delta\overrightarrow{v}$ , which magnitude is $|\delta|*|\overrightarrow{v}|$ and direction is the same direction with the $\overrightarrow{v}$ ,if $\delta>0$ , opposite direction if $\delta<0$ 
![[Lecture 10 ---> Vectors 2026-11-22 17.22.42.excalidraw]]
2) Sum of two non-zero vector $\overrightarrow{v}$ and $\overrightarrow{w}$ is a vector $\overrightarrow{u}=\overrightarrow{v}+\overrightarrow{w}$ and defined as:
![[Lecture 10 ---> Vectors 2026-11-22 17.33.15.excalidraw]]
3)Subtraction of two non-zero vectors $\overrightarrow{v}$ and $\overrightarrow{w}$ is a vector $\overrightarrow{u}=\overrightarrow{v}-\overrightarrow{w}$ which defined as:
![[Lecture 10 ---> Vectors 2026-11-22 17.45.58.excalidraw]]
## Paragraph 9.3 Euclidean Space
1) The magnitude of the vector wuth initial point P($x_{1},y_{1}$) and terminal point Q($x_{2},y_{2}$) can be found by the formula :
$$
|\overrightarrow{PQ}|=\sqrt{(x_{2}-x_1)^2+(y_2-y_1)^2}
$$
2) For the vector $\overrightarrow{v}(a,b)$ the magnitude is:
$$
|\overrightarrow{v}|=\sqrt{a^2+b^2}
$$
3) The distance between to point P($x_{1},y_{1},z_{1}$) and Q($x_{2},y_{2},z_{2}$) in $R^{3}$ defined as:
$$
|\overrightarrow{PQ}|=\sqrt{(x_{2}-x_1)^2+(y_2-y_1)^2+(z_{2}-z_{1})^2}
$$
4) For a vector $\overrightarrow{v}=(a,b,c)$ the magnitude in $R^{3}$ is:
$$
|\overrightarrow{v}|=\sqrt{a^2+b^2+c^2}
$$
## Paragraph 9.4 Basic laws for vector algebra

1) $\overrightarrow{v}+\overrightarrow{w}=\overrightarrow{w}+\overrightarrow{v}$ ---> commutativ law
2) $(\overrightarrow{u}+\overrightarrow{v})+\overrightarrow{w}=\overrightarrow{u}+(\overrightarrow{v}+\overrightarrow{w})$ ---> associative law
3) $\overrightarrow{v}+\overrightarrow{0}=\overrightarrow{v}$ ---> additive identify 
4) $\overrightarrow{v}+\overrightarrow{-v}=\overrightarrow{0}$ ---> additive inverse
5) $\delta*(\overrightarrow{v}+\overrightarrow{w})=\delta\overrightarrow{v}+\delta\overrightarrow{w}$ ---> distributive law
6) $\delta(\mu*\overrightarrow{v})=(\delta\mu)*\overrightarrow{v}$   
	Dividing the vector $\overrightarrow{v}$ by the magnitude of this vector $|\overrightarrow{v}|$ is often called **normalizing  vector** 
	Unit vectors are the vectors which magnitude are equal to one.These vectors are $\overrightarrow{i}=(1,0,0);\overrightarrow{j}=(0,1,0);\overrightarrow{k}=(0,0,1)$.These vectors are mutually perpendicular.These vectors are called **basis vectors**

Every vector has a unique scalar combination of basis vectors.

For a vector $\overrightarrow{v}=(a,b)$ in $R^{2}$ :
$$
\overrightarrow{v}=a\overrightarrow{i}+b\overrightarrow{j}
$$
For a vector $\overrightarrow{v}=(a,b,c)\quad in\quad R^3$:
$$
\overrightarrow{v}=a\overrightarrow{i}+b\overrightarrow{j}+c\overrightarrow{k} 
$$
## Paragraph 9.5 Dot product (Scalar product)
>[!note] Definition
>The dot product of two non-zero vectors $\overrightarrow{v}$ and $\overrightarrow{w}$ is denoted by $\overrightarrow{v}\overrightarrow{w}$ and defined as :
>$$
>\overrightarrow{v}\overrightarrow{w}=|\overrightarrow{v}|*|\overrightarrow{w}|cos\phi
>$$
>Where $\phi$ is angle between these vectors $\overrightarrow{v}\quad \overrightarrow{w}$

Dot product is **a scalar, not a vector.**
>[!tip] Properties
>1)$\overrightarrow{v}*\overrightarrow{w}=\overrightarrow{w}*\overrightarrow{v}$---> Commutative Law
>2)$(\overrightarrow{u}*\overrightarrow{v})*\overrightarrow{w}=\overrightarrow{u}*(\overrightarrow{v}*\overrightarrow{w})$---> Associative law 
>3)$\overrightarrow{u}(\overrightarrow{v}+\overrightarrow{w})=\overrightarrow{u}\overrightarrow{v}+\overrightarrow{u}\overrightarrow{w}$---> Distributive law
>4)$\overrightarrow{v}*\overrightarrow{v}=|\overrightarrow{v}|^2$, where $\overrightarrow{v}$ is non-zero vector
>5)$\overrightarrow{v}*\overrightarrow{w}=0$,if and only if ther are perpendicular

>[!abstract] Theorem
>The dot product of the vectors $\overrightarrow{v}(x_1,y_1,z_1)$ and $\overrightarrow{w}(x_2,y_2,z_2)$ is a sum of products of corresponding coordinates
>$$
>\overrightarrow{v}*\overrightarrow{w} = x_1x_2 + y_1y_2 + z_1z_2
>$$
>If $\overrightarrow{v}$ and $\overrightarrow{w}$ vectors are perpendicular then:
>$$
>\overrightarrow{v}*\overrightarrow{w} = x_1x_2 + y_1y_2 + z_1z_2 = 0
>$$

The angle between two vectors $\overrightarrow{v}(x_{1},y_{1},z_{1})$ and $\overrightarrow{w}(x_{2},y_{2},z_{2})$ is defined as:
$$
\overrightarrow{v}*\overrightarrow{w}=|\overrightarrow{v}|*|\overrightarrow{w}|cos\phi \\
|\overrightarrow{v}|*|\overrightarrow{w}|cos\phi = x_{1}x_{2}+y_{1}y_{2}+z_{1}z_{2}\\
\overrightarrow{v}\overrightarrow{w} = x_{1}x_{2}+y_{1}y_{2}+z_{1}z_{2}---> if\quad\phi=90\\\\
cos\phi=\frac{x_1x_2+y_1y_2+z_1z_2}{\sqrt{x_1^2+y_1^2+z_1^2}+\sqrt{x_2^2+y_2^2+z_2^2}}

$$
